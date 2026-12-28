# M-Series Native Backend for Blood (Zero-LLVM, macOS ARM64)

Status: normative

This document specifies the architecture, LLVM-dependency audit, Blood-specific optimization plan, and phased verification gates for replacing LLVM on Apple Silicon (`aarch64-apple-darwin`) with a clean-slate, zero-LLVM optimizing backend written in Blood inside `hw_blood`.

## 1. Goals, Non-Goals, and Core Principles

- **Zero LLVM on macOS ARM64:** Compile, optimize, link, and ad-hoc codesign pure-Blood macOS ARM64 executables (`--dev` and `--release`) with zero `clang`, zero `libLLVM`, and zero `ld64` (`BLOOD_CC=/nonexistent`).
- **Runtime speed first on Apple Silicon:** Generated runtime speed on M-series hardware outranks binary size and compile time (subject to exact observable Blood semantics, required traps, ABI, and determinism). Target **`< 1.00×` upstream Blood + LLVM geomean** across micro, macro, and holdout suites (stretch target `<= 0.90×`).
- **Keep upstream LLVM intact as the oracle:** `compiler/llvm/` and the default LLVM path remain untouched until Stage 4 cutover. Every stage verifies exact observable parity (stdout, stderr, exit status, trap classification, numeric/FP behavior) against the LLVM oracle.
- **Deterministic self-hosting:** No raw map iteration during IR, MIR, symbol, or Mach-O emission. Stage 4 requires cryptographic bootstrap fixed point: `sha256(stage2) == sha256(stage3)`.
- **Scope boundary:** macOS ARM64 (`aarch64-apple-darwin`, M-series Apple Silicon) only. Other targets (`linux-x64`, `linux-arm64`, `windows-*`, `wasm32`, iOS/tvOS/visionOS/watchOS, Android) stay on the existing backends. External C/ObjC sources (`.c`/`.m`) and third-party static libraries remain an explicit boundary (linked against Apple's system linker or precompiled objects only when a package explicitly declares C/ObjC sources or frameworks).

---

## 2. Complete macOS ARM64 LLVM / Clang / ld64 Dependency Audit

Every current touchpoint where macOS ARM64 builds depend on LLVM, `libLLVM`, `clang`, or Apple `ld64`:

### 2.1 Release build pipeline (`--release`, `blood build`, `blood run`, `blood test --release`)
- **LLVM IR emission:** `compiler/llvm/` lowers `UnitInput` into text LLVM IR shards (`compiler/emit/direct.blood`, `compiler/emit/direct/bucket.blood`).
- **Object compilation:** `compiler/emit/libllvm.blood` dynamically loads `libLLVM` 18+ in-process (or falls back to spawning `clang` via `compiler/emit/cc/` and `compiler/drive_core/toolchain/clang_config.blood`) to turn `.ll` text into Mach-O `.o` object files.
- **Linking and codesigning:** `compiler/drive_core/toolchain/link_apple.blood` and `link_exec.blood` probe Xcode/CLT SDKs via `/usr/bin/xcrun`, invoke Apple `ld` (or `clang` driver) to link object shards + `libSystem.B.dylib` (+ frameworks for UI/ObjC packages), optionally invoke `dsymutil` for `--symbols`, and codesign.

### 2.2 Existing direct ARM64 dev backend (`--dev`, `compiler/asm/` + `compiler/dev_arm64/`)
Blood already lowers most user functions directly to AArch64 machine code (`compiler/asm/native.blood`, `compiler/asm/lower_arm64.blood`) and writes + ad-hoc signs a standalone `MH_EXECUTE` Mach-O binary (`compiler/dev_arm64/macho.blood`, `compiler/dev_arm64/codesig.blood`, `pkg/binfmt/codesign.blood`). However, it is **not** LLVM-free:
1. **Runtime shared library (`libblood_rt_dev.dylib`):** `compiler/dev_arm64/provision.blood` invokes `clang` to compile LLVM IR for `std` runtime units, entry glue, and `compiler/dev/bridges.blood` (which emits `@llvm.threadlocal.address.p0` and `@llvm.memcpy` thunks) into `libblood_rt_dev.dylib`.
2. **Unsupported BIR ops routed back to LLVM (`compiler/emit/dev/routes.blood`):**
   - `Crc32Ieee`, `CryptoAesCtrXor`, `CryptoGhashBlocks`, `CryptoSha512Blocks`, `CryptoSha1Blocks`
   - `VolatileLoad`, `VolatileStore`
   - `signal_safe @c_fn` functions (routed to LLVM for bare `llvm.trap()` and `hidden` visibility)
   - `HostIo` (must be resolved before image partitioning)
3. **Whole-build fallback to LLVM:** `compiler/drive/build/image.blood` (`qv2_native`) declines `--release`, `--opt`, `--symbols`, `--emit dylib|cdylib|staticlib|ir`, and packages with native C/ObjC inputs.
4. **Unoptimized codegen:** `compiler/asm/native.blood` lowers BIR straight to fixed stack-slot memory traffic with no SSA optimization, no global register allocation, no inlining/SROA, and no Apple Silicon scheduling or NEON auto-vectorization.

### 2.3 Compiler-synthesized runtime glue vs. pure-Blood `std/rt/`
A major architectural advantage of Blood is that **almost the entire runtime (`std/rt/`) is already written in pure Blood**:
- Allocator/slab/guard (`std/rt/mem.blood`, `slab.blood`, `guard.blood`, `scratch.blood`), buffers & SSO strings (`buf.blood`, `str.blood`, `cstr.blood`), arenas (`arena.blood`), arguments & I/O (`args.blood`, `io.blood`, `print.blood`, `sys.blood`, `libc.blood`), and concurrency/synchronization (`sync.blood`, `futex.blood`, `thread.blood`, `blocking.blood`, `wait_line.blood`, `task_box.blood`, `width_ctl.blood`, `lockdep.blood`, `det.blood`).

Only a compact, well-bounded set of low-level stubs and globals is synthesized as LLVM IR today (`compiler/llvm/llvm_rt_prelude.blood`, `compiler/llvm/llvm_unit.blood`, `compiler/llvm/llvm_unit_entry.blood`, `compiler/llvm/runtime/`):

| Subsystem | Synthesized symbols (`compiler/llvm/`) | External Darwin imports (`libSystem.B.dylib`) | Native ARM64 replacement |
|---|---|---|---|
| **Entry & process state** | `main`, `@__blood_argc`, `@__blood_argv`, `@__blood_environ`, `@__blood_argv_valid`, `@__blood_argv_copy`, `@__blood_buf_empty` | `malloc`/`free`, `_NSGetEnviron` or `main(argc, argv, envp)` | Emit native `_main` prologue storing `x0`/`x1`/`x2` into `__DATA` globals and calling Blood entry |
| **Darwin TLS & runtime state** | `@__blood_arena_base`, `@__blood_arena_cap`, `@__blood_arena_wm`, `@__blood_arena_drops`, `@__blood_heap_allocs`, `@__blood_heap_bytes`, `@__blood_heap_deadline`, `@__blood_steps_left`, `@__blood_in_trap`, `@__blood_trap_code`, `@__blood_active_scope`, `@__blood_rt_tls`, `@__blood_rt_state_{get,set}` | `tlv_get_addr` (`__DATA,__thread_vars` / `__thread_bss`) | Emit native Darwin TLV descriptors (`LC_SEGMENT_64` `__DATA,__thread_vars` + `__thread_bss`) and direct `ADRP`+`LDR`+`BLR` TLV access |
| **Traps, blame & symbolize** | `@__blood_rt_trap`, `@__blood_rt_write_err`, `@__blood_blame`, `@__blood_fail_report`, `@__blood_trap_*`, `@__blood_unwind_write` | `write`, `dprintf`, `_exit`, `dladdr` (optional symbolize) | Emit native cold trap stubs calling `write(2, ...)` and `_exit(101)` (plus trap-site table in `__TEXT,__const`) |
| **Arena lifecycle** | `@__blood_arena_scratch_reset`, `@__blood_arena_thread_attach`, `@__blood_arena_thread_dtor`, `@__blood_arena_foreign_exit` | `pthread_key_create`, `pthread_setspecific`, `mmap`/`munmap` | Native ARM64 helpers + `std/rt/arena.blood` compiled by M-series backend |
| **Export frames & unwind** | `@__blood_export_{enter,leave,jmp,err,unwind}`, `@__blood_hot_unwind`, `@__blood_stack_cap_unwind` | `_setjmp`/`_longjmp` (only for `@export` / dylib boundaries) | Stage 0: exit traps; Stage 1: native `setjmp`/`longjmp` frame helpers |
| **Apple Silicon crypto & SIMD** | `@__blood_sha1_arm`, `@__blood_sha256_*`, `@__blood_sha512_*`, `@__blood_aes_*`, `@__blood_ghash_*`, `@__blood_clmul_u64_pmull` | None (pure AArch64 ISA) | Emit native ARM64 instructions directly (`AESE`/`AESMC`, `SHA256H`/`H2`/`SU0`/`SU1`, `SHA512*`, `PMULL`, `CRC32B/H/W/X`, NEON `UDOT`/`SDOT`/`TBL`/`FMLA`) |
| **Stack probing** | Compiler-emitted stack probes on large frames | `___chkstk_darwin` | Reuse `___chkstk_darwin` import stub (already handled in `compiler/dev_arm64/imports.blood`) |

### 2.4 Reusable in-tree Mach-O and ARM64 building blocks
- **Keep & extract/share:** `pkg/binfmt/macho64.blood` (Mach-O parser/inspector), `pkg/binfmt/codesign.blood` (generic ad-hoc signer/verifier), and ARM64 instruction encodings from `compiler/asm/arm64.blood` + `compiler/asm/a64_extra.blood` (plus new NEON/crypto/FP encodings needed for M-series).
- **Replace (do not bolt onto):** `compiler/asm/native.blood` (stack-slot lowering) and `compiler/dev_arm64/macho.blood` (hardcoded two-dylib `libblood_rt_dev.dylib` image layout). The new backend owns a general-purpose standalone Mach-O64 executable/dylib linker supporting static internal resolution, Darwin TLV sections, arbitrary dylib imports via chained fixups, and parallel ad-hoc signing.

---

## 3. Clean-Slate Backend Architecture

### 3.1 Input Boundary (Post-Check, Post-Own, Post-Prove, Post-Link)
The M-series backend consumes the **verified closed-world program directly**, never `BirWire` text or LLVM IR:

```text
  Blood source
    -> syntax / ingest / resolve / check / own / prove (existing frontend, untouched)
    -> ClosedBundle + DirectUnitWithLeaves (UnitInput + DirectEmitEnv, verified by compiler/prove)
    -> [ --backend llvm ]    compiler/llvm + libLLVM/clang + Apple ld (Oracle)
    -> [ --backend mseries ] compiler/mseries (Zero-LLVM macOS ARM64)
         ├── Stage A: BIR -> Semantic SSA (preserves prove, own, effects, niche, arena, SIMD)
         ├── Stage B: Whole-Program Semantic Optimization Pipeline (inlining, SROA, bounds/range,
         │            effect CSE/LICM/DSE, SSO/niche folding, private ABI, NEON vectorization)
         ├── Stage C: Lowering to ARM64 MIR (virtual GPR + FPR/NEON regs, M-series isel)
         ├── Stage D: MIR Optimization, Weighted Register Allocation + Splitting, IPRA,
         │            Peepholes, Cold-Path Outlining, M-Series Instruction Scheduling
         ├── Stage E: Native Runtime Emission + AArch64 Machine Code Encoding
         └── Stage F: Standalone Mach-O64 Linker (chained fixups, Darwin TLV, ad-hoc codesign)
```

### 3.2 Two Execution Modes, Zero LLVM Anywhere
1. **Fast Dev Mode (`--backend mseries --dev`):** Runs minimal Semantic-SSA legalization + fast linear-scan MIR lowering straight to Mach-O64 (no expensive whole-program optimization passes), replacing Clang-provisioned `libblood_rt_dev.dylib` with native ARM64 runtime emission.
2. **Optimizing Release Mode (`--backend mseries --release`):** Runs the full Semantic-SSA + ARM64 MIR optimization pipeline across the closed reachable `ClosedBundle`.

### 3.3 Proposed Module Layout (`compiler/mseries/`)
All new compiler code lives in Blood under `compiler/mseries/` (following `docs/invariants.md` and `docs/style.md`):
- `compiler/mseries/driver.blood` — entry point taking `ClosedBundle` + `DirectEmitEnv`, orchestrating deterministic parallel compilation and telemetry counters.
- `compiler/mseries/ssa/` — Semantic SSA IR, BIR-to-SSA builder, phase-aware verifier (`allow_semantic: bool`), dominance/loop/CFG analysis.
- `compiler/mseries/opt/` — whole-program optimization passes (inliner, SROA/scalarizer, post-inline bounds/overflow prover, effect/alias CSE/LICM/DSE, SSO/niche/enum folding, Arena scalarization, private calling-convention planner, NEON loop vectorizer).
- `compiler/mseries/mir/` — ARM64 Machine IR, instruction selector (with M-series fusion idioms), MIR verifier, liveness, weighted GPR+NEON register allocator with live-range splitting & IPRA, peepholes, cold outlining, basic-block list scheduler.
- `compiler/mseries/a64/` — clean AArch64 + NEON + Apple Silicon crypto binary encoder (reusing/sharing verified encodings with `compiler/asm/`).
- `compiler/mseries/rt/` — native ARM64 emission for the compact synthesized runtime stubs (`_main`, Darwin TLV state/arena slots, traps/blame, export frames) linked seamlessly with compiled `std/rt/*.blood`.
- `compiler/mseries/macho/` — standalone Apple Silicon Mach-O64 `MH_EXECUTE` (and later `MH_DYLIB`) linker: 16 KiB pages, `__TEXT` (`__text`, `__stubs`, `__const`, `__cstring`), `__DATA_CONST` (`__got`), `__DATA` (`__data`, `__bss`, `__thread_vars`, `__thread_data`, `__thread_bss`), `__LINKEDIT` (`LC_DYLD_CHAINED_FIXUPS`, `LC_DYLD_EXPORTS_TRIE`, `LC_SYMTAB`, `LC_DYSYMTAB`, `LC_CODE_SIGNATURE` via `pkg/binfmt/codesign.blood`), honoring `MACOSX_DEPLOYMENT_TARGET`.

### 3.4 CLI & Driver Wiring (Adhering to `docs/invariants.md`)
- Add explicit `--backend llvm|mseries` to `VERB_SPECS` and `Command.Build` / `Command.Run` / `Command.Test` in `compiler/drive/cli_parse.blood` (default `llvm` until Stage 4).
- Thread `BackendChoice` through `ConductBuildOptions` (`compiler/emit/build.blood`) and `qv2_native` (`compiler/drive/build/image.blood`), extending the candidate gate to support `--release` and `--dev` for `mseries` on `aarch64-apple-darwin` without hidden env-var bypasses.
- Include backend identity + version in existing canonical cache keys (`compiler/drive_core/identity/stage_identity.blood`); add zero bespoke caches or `*_DOMAIN` constants outside canonical owners.

---

## 4. Exploiting Blood + Apple Silicon Together (The M-Series Advantage)

Blood's BIR carries stronger static guarantees than C, C++, or Odin — guarantees LLVM either discards during lowering or cannot prove through opaque pointers. Our Semantic-SSA + MIR pipeline preserves and exploits them all the way to machine code:

| Blood semantic guarantee (on `UnitInput` / `BirFunction`) | What LLVM loses or does conservatively | What `compiler/mseries` does on Apple Silicon |
|---|---|---|
| **Ownership, moves & loans** (`OwnershipOp`, `FnOwnership`, `BirCallMut`, `Lend`, `Consume`, `AggregateByMovePtr`) | Lowered to raw `alloca`/`memcpy`/pointer ops; LLVM must rediscover aliasing and last-use lifetimes | Zero-cost non-aliasing across calls via `BirCallMut`; kill/coalesce `Consume` values directly in RA; write `AggregateByMovePtr` directly into destination slots (zero `memcpy`); pin `LendingTemp` across calls in callee-saved GPRs |
| **Built-in prover facts** (`Bounds.Proved`/`IndexMax`, `IntAddNoWrap`, `IntDivNonZero`, `ShlInRange`, `CAP_LIMIT < 2^48`, `NonEmptyBuf`) | Static proofs apply only pre-inline; after inlining, LLVM often fails to eliminate residual bounds/overflow traps or 64-bit index wrap guards | Re-run and extend range/bounds/overflow propagation **post-inline** in Semantic SSA; exploit `len < 2^48` so `len + k` and `idx * stride` never wrap; emit bare `ADDS`/`SUBS`/`MUL`/`UDIV` and carry chains (`ADDS`/`ADC`) for `CarryArith` |
| **Effects & cold error paths** (`needs`, `fails`, `FnMemory`, `willreturn`, `BranchWeights`) | Encoded coarsely as LLVM attributes; `fails` error returns still clutter hot basic blocks and register pressure | Pure/ArgRead cross-call CSE, LICM, and reload elimination; outline cold `fails` & trap blocks (`r4`-style cold sinking); keep happy-path values in GPR/FPR registers across `try`/`?` chains |
| **Closed-world `ClosedBundle` & private ABI** | All non-inlined functions pay AAPCS64/fastcc overhead and stack round-trips for multi-word structs/slices/enums | Custom register-rich Apple Silicon private ABI (`X0..X15` + `Q0..Q7` for multi-word aggregates, unpacked `(ptr, len)` slices, and niche enums); whole-program IPRA; devirtualize `wired` service & closure calls |
| **First-class `str` (23B SSO), `buf<T>`, & `Arena`** | Every `str` byte/len access pays an inline-vs-heap discriminant check unless LLVM heroically hoists it; `Arena` looks like TLS memory traffic | Track `str` SSO vs heap provenance in SSA (eliminating hot-loop SSO checks — a measured `-705M` insn win on `2026-12-28-blood-vs-odin`); hoist `buf<T>` `ptr`/`len`/`cap` in loops; keep `Arena` bump pointer in a callee-saved register across `ArenaSave`/`ArenaRestore` |
| **Niche layouts** (`EnumAbiKind`, `CAP_LIMIT`, `STR_NICHE_FIRST`, null-ptr niche) | Bit-packed unions become opaque integer/load-store sequences | Keep niche enums in 1–3 registers with single-instruction tag tests (`CMP`/`CBZ`/`CBNZ`) and propagate proven active variant tags across branches/switches |
| **Apple Silicon M-series ISA & microarchitecture** | Generic ARM64 tuning misses Apple Silicon fusion/width opportunities (`std.f64.round` emits a 9-insn sequence in Blood `0.0.19` instead of 1-insn `fcvtas`) | Direct 1-insn `fcvtas`/`frint*`, `madd`/`msub`, `csel`/`csinc`, `ldp`/`stp` pairing; 8/16/32/64-bit widening NEON auto-vectorization + direct `UDOT`/`SDOT`/`TBL`/`FMLA`; native crypto (`AESE`/`SHA256H`/`SHA512H`/`PMULL`/`CRC32*`); M-series wide out-of-order scheduling targeting `>= 3.8–4.0 IPC` |

---

## 5. Phased Roadmap & Hard Verification Gates

Every stage closes only on objective external oracles (never self-assessment): exact observable parity against the LLVM oracle, zero-LLVM verification (`BLOOD_CC=/nonexistent`), and paired hardware/timing measurements via `bench/mseries/` and `apps/bbench/`.

| Stage | Deliverable | Hard Exit Gate |
|---|---|---|
| **Stage 0: Zero-LLVM Vertical Slice** | Wire `--backend mseries` in CLI/driver; implement minimal `compiler/mseries/` (`UnitInput` -> MIR -> A64 encoder -> native `_main`/trap/write stubs -> standalone Mach-O64 + ad-hoc codesign) for arithmetic, control flow, calls, structs, slices, strings, `Vec`, stdout, exit codes, and traps. | With `BLOOD_CC=/nonexistent` (zero `clang`/`libLLVM`/`ld`), compile and run Stage 0 test programs + initial `bench/mseries/` kernels on macOS ARM64 with **100% exit-code & BLAKE3 stdout parity** vs. LLVM oracle. |
| **Stage 1: Full Language, Runtime & Self-Hosting** | Complete all 128 `BirOp`s, native Darwin TLV (`__thread_vars`), full `std/rt` compilation, `Arena`, `Fork`/fibers (`__ulock_wait`), C-ABI/FFI (`HFA`/struct returns), `@export` frames, SIMD/crypto ops, and `std` + `compiler` test suites. | Zero-LLVM (`BLOOD_CC=/nonexistent`) compilation passes **100% of `std` and `compiler` native tests** on macOS ARM64 and builds a working Stage 1 `blood` compiler (`blood.drive.main`) that passes `bench/mseries/` parity. |
| **Stage 2: Semantic-SSA + Optimizing ARM64 MIR** | Build full Semantic-SSA IR + phase-aware verifier, whole-program inliner, SROA/aggregate scalarization, post-inline bounds/overflow/range elimination, effect-driven CSE/LICM/DSE/reload elimination, private ABI + IPRA, weighted GPR/NEON RA + splitting, cold-path outlining, M-series peepholes & list scheduler. | **100% parity** across `bench/mseries/`, `std`, `compiler`, and real workspace apps (`bgrep`, `bjq`, `bench/compress`); zero-fire pass ban (every opt pass reports live fire counts > 0); runtime within `<= 1.10×` LLVM geomean on `bench/mseries/`. |
| **Stage 3: Beat LLVM on Apple Silicon (`< 1.00×`)** | Land Blood-advantage & M-series passes: `str` SSO provenance elision, niche-tag propagation, `Arena` bump-register pinning, `OwnershipOp` move-in-place & borrow coalescing, 8/16/32/64-bit NEON auto-vectorization, M-series fusion/scheduling, and profile-guided layout. | Paired ABBA `bbench` + `bench/mseries/` geomean **`< 1.00×` LLVM `--release`** across micro, macro (`bench/compress`, CLI tools), and unseen holdout workloads (including the `hw_printer` slicing workload), with **0 parity mismatches** and faster compile times than LLVM. |
| **Stage 4: Bootstrap Fixed Point & Cutover** | Audit determinism across every pass, symbol table, and Mach-O emitter; run 3-stage zero-LLVM self-host (`stage1 -> stage2 -> stage3`); verify `blood-dev kaizen --strict`; promote `mseries` as the default macOS ARM64 backend. | **`sha256(stage2) == sha256(stage3)`** with `BLOOD_CC=/nonexistent`; 100% green test & parity matrix across the workspace. |

---

## 6. Parity & Benchmark Harness (`bench/mseries/`)

To measure every stage honestly against the LLVM oracle from Day 1, `bench/mseries/` provides a pure-Blood parity and performance suite:
- **Workloads (`bench/mseries/kernels.blood`):** 8 deterministic kernels exercising every Blood optimization axis (`bounds_sum`, `struct_sroa`, `str_sso_scan`, `enum_fails`, `arena_scratch`, `vec_sort_hash`, `fp_simd_dot`, `closure_effects`) plus negative trap fixtures (`trap_bounds`, `trap_overflow`).
- **Runner (`bench/mseries/runner.blood`):** Builds the workload binary under baseline (`llvm-release`, `llvm-dev`) and candidate backends, records build wall time, Mach-O total & `__TEXT,__text` sizes via `pkg/binfmt/macho64.blood`, gates on exact exit-code + BLAKE3 stdout parity (including trap exit parity), measures warmup + median/IQR timings and retired instructions (`std.perf.InstCounter` where supported), and writes schema-1 JSON baselines (`bench/mseries/out/`).
- **Macro & Holdout Expansion (Stages 1–3):** Pairs `bench/mseries/` with `apps/bbench` over `bench/compress`, workspace CLI apps (`apps/bgrep`, `apps/bjq`, `apps/bsort`), and real application holdouts (such as the `2026-12-28-blood-vs-odin` 3D slicer).

---

## 7. Measured Baseline & Runtime Optimization TODOs

### 7.1 Measured Runtime Performance Baseline (`1919e3db0`)

Measured on macOS ARM64 with the Stage 2 zero-LLVM compiler output (`/tmp/final-stage2-wl`, `/tmp/final-stage2-slice`) against upstream LLVM (`/tmp/final-llvm-wl`, `/tmp/blood-slicer-probe/slice_llvm`). All hashes match LLVM bit-for-bit.

`bench.mseries.workload.main` (median of 5 samples, 200 iterations):

| Kernel | LLVM | `mseries` | Ratio (`mseries / LLVM`) |
|---|---:|---:|---:|
| `struct_sroa` | 0.50 µs | 0.50 µs | 1.00× |
| `enum_fails` | 0.96 µs | 1.04 µs | 1.09× |
| `closure_effects` | 0.38 µs | 0.46 µs | 1.22× |
| `arena_scratch` | 10.42 µs | 26.17 µs | 2.51× |
| `str_sso_scan` | 27.08 µs | 69.50 µs | 2.57× |
| `fp_simd_dot` | 7.17 µs | 19.46 µs | 2.71× |
| `bounds_sum` | 7.67 µs | 27.21 µs | 3.55× |
| `vec_sort_hash` | 3.26 ms | 26.66 ms | 8.17× |

`blood_slice --synthetic --threads 4` (median of 5 runs, exact LLVM hash parity):

| Phase | LLVM | `mseries` | Ratio (`mseries / LLVM`) |
|---|---:|---:|---:|
| Spans | 0.63 µs | 2.88 µs | 4.6× |
| Intersect | 1.71 µs | 14.04 µs | 8.2× |
| Snap | 2.29 µs | 12.58 µs | 5.5× |
| Total | 4.63 µs | 29.75 µs | 6.4× |

### 7.2 Ranked Runtime Optimization TODOs

1. **[ ] Cross-function inlining of hot small helpers**
   - Inline hot small helpers (vector accessors, string and buffer helpers, tiny math helpers) in Semantic SSA.
   - **Acceptance check:** `vec_sort_hash` drops from 8.17× to `<= 2.0×` LLVM; `blood_slice` total drops from 6.4× to `<= 2.0×` LLVM; all 8 kernel hashes and all 3 `blood_slice` hashes keep exact LLVM parity; Stage 2 self-host builds and runs cleanly with zero LLVM.
2. **[ ] Native Apple Silicon NEON vector emission for `Simd` ops**
   - Replace scalar lane-by-lane lowering for `Simd` binary, unary, and lane ops with native ARM64 NEON vector instructions.
   - **Acceptance check:** `fp_simd_dot` drops from 2.71× to `<= 1.2×` LLVM with exact hash parity and native vector instructions visible in disassembly.
3. **[ ] Loop-level register promotion, LICM, and bounds-check hoisting**
   - Promote hot loop-carried values to registers, hoist loop-invariant computations, and hoist proven bounds checks out of loops.
   - **Acceptance check:** `bounds_sum` drops from 3.55× to `<= 1.3×` LLVM; `str_sso_scan` drops from 2.57× to `<= 1.3×` LLVM; trap parity (`trap_bounds`, `trap_overflow`) stays intact.
4. **[ ] Expand external test and benchmark coverage**
   - Add representative apps, benchmarks, and differential parity corpora once scouting completes (`@suite-scout` findings pending).
   - **Acceptance check:** Build and run each selected target with Stage 2 zero-LLVM `--backend mseries` and verify exact exit-code and output parity against LLVM.

### 7.3 Non-Blocking Correctness Follow-Up

- **[ ] Zero non-view owning `BirOp.CellLoad` slots**
  - Match `compiler/llvm/llvm_rt_glue.blood`, which calls `zero_value` after loading a non-view `BirOp.CellLoad` whose type satisfies `owns_buf`.
  - **Acceptance check:** Add a minimal regression test in `compiler/mseries/` verifying that a non-view owning `BirOp.CellLoad` zeroes the source cell slot, and pass `compiler/mseries/` tests and check.
