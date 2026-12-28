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

**Verified baseline in `compiler/mseries/` today:** already implements `LC_DYLD_CHAINED_FIXUPS`, `X18` platform reservation, `stp`/`ldp` for `saved_gprs`, `fcvtas`, `crc32*`/`sha256*`, and safe `ldar`/`stlr` (no `ldapr`).

#### Tier 1 — High ROI (Close Core Gaps vs LLVM)

1. **[ ] Weighted hot-call-site inlining, cold-path outlining, and `str`/`Arena` SSA passes**
   - *Target:* `compiler/mseries/ssa_inline.blood`, `compiler/mseries/ssa_opt.blood`, `compiler/mseries/ssa_opt_passes.blood`.
   - Inline hot small helpers (vector accessors, string and buffer helpers, tiny math helpers) weighted by loop depth and call frequency. Outline cold `fails`/trap blocks and eliminate redundant `str` SSO checks and `Arena` TLS traffic in Semantic SSA.
   - **Acceptance check:** `vec_sort_hash` drops from 8.17× to `<= 2.0×` LLVM; `blood_slice` total drops from 6.4× to `<= 2.0×` LLVM; `arena_scratch` drops from 2.51× to `<= 1.3×` LLVM; all 8 kernel hashes and 3 `blood_slice` hashes keep exact LLVM parity; pass fire counts `> 0`; Stage 2 self-host builds and runs cleanly with zero LLVM.
2. **[ ] Native Apple Silicon NEON vector emission for `Simd` ops**
   - *Target:* `compiler/mseries/a64_simd.blood`, `compiler/mseries/ssa_to_mir.blood`, `compiler/mseries/mir_emit.blood`.
   - Replace scalar lane-by-lane lowering for `Simd` binary, unary, and lane ops with native NEON vector instructions. Emit full-width `mov v.16b`, `tbl.16b`, `shrn`, `udot`/`sdot`, and paired `stp`/`ldp d` saves for `saved_doubles`.
   - **Acceptance check:** `fp_simd_dot` drops from 2.71× to `<= 1.2×` LLVM with exact hash parity and native vector instructions (plus paired `stp`/`ldp d` where live) visible in `otool -tV`.
3. **[ ] Loop-level register promotion, LICM, and bounds-check hoisting**
   - *Target:* `compiler/mseries/ssa_cfg_opt.blood`, `compiler/mseries/ssa_opt_passes.blood`, `compiler/mseries/mir_opt.blood`.
   - Promote hot loop-carried values to registers, hoist loop-invariant computations, and hoist proven bounds checks out of loops.
   - **Acceptance check:** `bounds_sum` drops from 3.55× to `<= 1.3×` LLVM; `str_sso_scan` drops from 2.57× to `<= 1.3×` LLVM; trap parity (`trap_bounds`, `trap_overflow`) stays intact.

#### Tier 2 — Register Allocation, Frame Layout, and M-Series Scheduling

4. **[ ] Hot-spill packing `< 0x1f8`, Darwin 128 B red-zone leaf frames, and CFG shrink-wrapping**
   - *Target:* `compiler/mseries/mir.blood`, `compiler/mseries/mir_emit.blood`.
   - Sort spill slots by dynamic loop weight so hot spills pack inside `[sp/x29, #0..0x1f8]` (504 B `stp`/`ldp` direct range) instead of size/index order. Fold `sub sp` into `stp x29, x30, [sp, #-N]!` when `bytes <= 504`, use the Darwin 128 B red zone for call-free leaf frames needing small slots, and shrink-wrap call-free fast switch arms to skip `stp`/`ldp x19..x28`.
   - **Acceptance check:** Zero frame-offset regressions; `sp` load/store and static prologue instruction counts drop in `otool -tV` on `vec_sort_hash` and `blood_slice`; `trap_bounds`, `trap_overflow`, and native `std`/`compiler` tests pass.
5. **[ ] Live-range splitting, macro-op fusion scheduling, and integer division fast paths**
   - *Target:* `compiler/mseries/mir.blood`, `compiler/mseries/mir_opt.blood`, `compiler/mseries/mir_emit.blood`.
   - Split live intervals around loops and calls with copy coalescing. Keep `adds`/`subs`/`ands`/`cmp`/`tst` + `b.cc` and ALU + `cbz`/`cbnz` adjacent for macro-op fusion, avoid GPR↔FPR bounces inside loops (`>= 7 c` Firestorm roundtrip), pair adjacent loads/stores with `ldp`/`stp`, and emit Lemire `fastmod`/`fastrange` plus guarded 64-bit `udiv`/`sdiv` fast paths.
   - **Acceptance check:** Interleaved ABBA 1T retired instructions and uncontended cycles improve with zero spill growth on hot procs (target `>= 3.8 IPC` on P-cores); `otool -tV` confirms fused pairs and no `___udivti3` on hot paths.

#### Tier 3 — Zero-LLVM Crypto Coverage and Launch Layout

6. **[ ] Native Apple Silicon crypto stubs (`AES`, `SHA-1`, `SHA-512`, `GHASH`, `PMULL`)**
   - *Target:* `compiler/mseries/a64_simd.blood`, `compiler/mseries/rt_extra.blood`, `compiler/mseries/bir_to_ssa.blood`.
   - Extend native emission beyond `crc32*` and `sha256*` to cover `aese`/`aesmc` (keeping `aese+aesmc` and `aese+eor` adjacent), `aesd`/`aesimc`, `pmull` (+ `pmull+eor`), `sha1*`, and `sha512*` to retire the remaining LLVM fallback ops in §2.2 and §2.3.
   - **Acceptance check:** Differential bit-exact test vectors match the LLVM oracle for SHA-1, SHA-512, AES-CTR, GHASH, and PMULL with `BLOOD_CC=/nonexistent`.
7. **[ ] Deterministic hot-first Mach-O function ordering**
   - *Target:* `compiler/mseries/macho.blood`.
   - Replace pure alphabetical function sorting with deterministic entry/hot-first, cold-last bucketed placement while keeping symbol-name tie-breaking for reproducible bootstrap hashes.
   - **Acceptance check:** Minor page faults (`/usr/bin/time -l` or `xctrace`) and cold-start wall time drop on the self-hosted `blood` CLI; `sha256(stage2) == sha256(stage3)` stays identical.

#### Tier 4 — Conditional / Deferred (Do Not Prioritize Yet)

- **SME `FMOPA`:** Add `smstart`/`smstop`, `ZA0..ZA3`, and `d_model >= 64` streaming kernels only when Blood targets dense GEMM/tensor workloads.
- **`LDAPR` (RCpc):** Gate behind a store-load ordering audit and tests proving no lock-free queue or Chase-Lev deque relies on `LDAR` RCsc semantics (keep `LDAR` on ambiguous edges; measure gain first).
- **Late peepholes (`ccmp`, `TABLE_DELTA16`, `DC ZVA`):** Pre-screen for `> 0` live fires on real workloads; delete zero-fire hooks.

### 7.3 Correctness & Regression Follow-Ups

1. **[ ] Fix `bsqlite` write/page-encode miscompilation (`mseries`)**
   - Any `CREATE TABLE` + `INSERT` writes a corrupt 8192 B database while returning `rc=0`. `bsqlitecli` built with `mseries` reads LLVM's database cleanly (`1\tabc`), but LLVM's `bsqlitecli` rejects the `mseries`-written database with `bsqlite: corrupt page, cell, or record`.
   - *Minimal repro:* `CREATE TABLE t (id INTEGER PRIMARY KEY, x TEXT); INSERT INTO t VALUES (1, 'abc');`
   - **Acceptance check:** Databases created by `mseries`-built `bsqlitecli` open and query identically under LLVM-built `bsqlitecli` (and reverse), with a minimal regression test in `compiler/mseries/`.
2. **[ ] Fix `gzip.encode.text` and `gzip.encode.binary` miscompilation (`mseries`)**
   - Both workloads produce wrong compressed bytes and CRCs (ratios drop `3.67:1 → 1.69:1` and `2.56:1 → 1.74:1`) while still decoding back to the exact plaintext CRC, pointing to a bug in the LZ77 match, hash, or bit-packing path.
   - *Minimal repro:* Run `bench.compress.run.main` built with `--backend mseries` and compare compressed CRCs against LLVM (`2779996378` vs `1709273547` on `gzip.encode.text`; `3324122971` vs `4025399385` on `gzip.encode.binary`).
   - **Acceptance check:** Compressed CRCs and ratios match LLVM bit-for-bit on all `bench.compress.run` rows, with a minimal regression test in `compiler/mseries/`.
3. **[ ] Investigate `bench.compress.run` 8× peak RSS and 87× `brotli.decode.text` slowdown**
   - Peak RSS jumps from `27 MiB` (LLVM) to `218 MiB` (`mseries`). `brotli.decode.text` drops from `960 MB/s` (LLVM) to `11 MB/s` (`mseries`, 87.3× slower).
   - **Acceptance check:** Profile both regressions before patching; cut peak RSS back toward `<= 1.5×` LLVM and close `brotli.decode.text` below `<= 3.0×` LLVM (with CRC parity intact).
4. **[ ] Zero non-view owning `BirOp.CellLoad` slots**
   - Match `compiler/llvm/llvm_rt_glue.blood`, which calls `zero_value` after loading a non-view `BirOp.CellLoad` whose type satisfies `owns_buf`.
   - **Acceptance check:** Add a minimal regression test in `compiler/mseries/` verifying that a non-view owning `BirOp.CellLoad` zeroes the source cell slot, and pass `compiler/mseries/` tests and check.

### 7.4 Expanded Test Suites & Parity Gates

#### Live Stage 2 Zero-LLVM Smoke Tests (`s2 mseries` vs `s1 llvm`, `BLOOD_JOBS=4`, default 8 MB stack)

All 5 targets built cleanly on both compilers and passed `codesign --verify --strict`:

| Target | Domain | Build `s1` LLVM / `s2` `mseries` | Size LLVM / `mseries` | Parity | Notes |
|---|---|---:|---:|---|---|
| `apps/bhash` (`bhash.main`) | Crypto (SHA-256, BLAKE3) | 22s total (both) | 942 K / 2.3 M | **PASS** | Bit-exact on 12 KB and 512 KB inputs (`0.005–0.013s`) |
| `apps/bjq` (`bjq.main`) | JSON filter/eval, regex, FFI | 13.39s / 44.77s | 3.2 M / 9.4 M | **PASS** | `filter`, `recurse`, and 500-item `big` bit-exact (`0.005–0.009s` warm) |
| `apps/bawk2` (`bawk2.main`) | Bytecode VM, regex ERE | 14.95s / 35.16s | 2.3 M / 5.9 M | **PASS** | 5,000-line `agg+regex` and `gsub` bit-exact (`0.008–0.009s` warm) |
| `apps/bsqlite` (`bsqlitecli.main`) | SQLite 3 storage/WAL | 36.50s / 107.75s | 4.3 M / 12 M | **FAIL** | `SELECT 1+2, 'hi'` passes; `CREATE TABLE`+`INSERT` writes corrupt 8192 B DB (`rc=0`) |
| `bench/compress` (`bench.compress.run.main`) | Codecs (zstd, gzip, brotli) | 7.92s / 19.70s | 1.0 M / 2.4 M | **FAIL** | `gzip.encode.text`/`binary` CRC mismatch; peak RSS `27 MiB → 218 MiB` |

`bench.compress.run` throughput and CRC snapshot:

| Row | LLVM MB/s (CRC) | `mseries` MB/s (CRC) | Ratio (LLVM / `mseries`) | CRC Match |
|---|---:|---:|---:|---|
| `zstd.decode.bvr` | 2056 (`3151500025`) | 185 (`3151500025`) | 11.1× | Yes |
| `zstd.encode.bvr` | 338 (`2801514483`) | 103 (`2801514483`) | 3.3× | Yes |
| `gzip.decode.text` | 2493 (`4020066200`) | 129 (`4020066200`) | 19.3× | Yes (coded `33654 → 73104`) |
| `gzip.encode.text` | 212 (`2779996378`) | 28 (`1709273547`) | 7.6× | **NO** |
| `gzip.encode.binary` | 170 (`3324122971`) | 27 (`4025399385`) | 6.3× | **NO** |
| `gzip.encode.random` | 6083 (`962138585`) | 898 (`962138585`) | 6.8× | Yes |
| `brotli.decode.text` | 960 (`2957665705`) | 11 (`2957665705`) | **87.3×** | Yes |

#### Ranked Verification Suites to Adopt

| Rank | Verification Gate | What It Catches | Acceptance Check |
|---:|---|---|---|
| 1 | Wire `--backend mseries` into `tools/diff-fuzz` (with `ddmin` reducer) | Regalloc/spill bugs (`> 24` live locals), nested aggregates, multi-return, closures, SIMD, cross-package ABI | `tools/diff-fuzz` runs `mseries` vs LLVM with zero unreduced mismatches |
| 2 | Standalone `runtime_soundness_matrix` | IEEE-754 edge cases, `i128`/`u128`, packed/aligned structs, unions, `defer`/CFG, SIMD, aliasing/DSE, varargs | `<subtest>=<fnv64>` output matches LLVM byte-for-byte across `--opt 0/1/2/3` |
| 3 | Bidirectional LLVM ↔ `mseries` `cdylib` ABI fuzz + C variadics | ARM64 HFA/HVA, odd-size structs, tuple returns, `i128`, and C `va_list` mismatches both directions | Both cross-link directions and C variadic oracle match LLVM exactly |
| 4 | Real-app parity matrix (`apps/*`, `bench/*`, `blood_slice`, `blood_slicer_ui`) | End-to-end compile, output, peak RSS, and `__text` size regressions across real apps | Standing parity gate covering `bhash`, `bjq`, `bawk2`, `bsqlitecli`, `bench/compress`, and slicer targets |
| 5 | Batched stdlib and codec sweeps (`blood-test-batched` + `bench/`) | Broad stdlib defects and MB/s gaps across codecs, JSON, crypto, hash, math, regex, and strings | Zero test failures and tracked throughput ratios vs LLVM |
| 6 | `mir_torture` stack/spill stress tests in `compiler/mseries/` | Large frames, guard-page probing, deep recursion, loop back-edge spills, 16 B SP alignment | All torture tests pass under default 8 MB stack |
| 7 | Silent-drop and refusal audit (`BirOp` flags + negative trap/refusal matrix) | Ignored lowering flags and false-accepts | Differential trap/refusal parity matches LLVM |
| 8 | Codegen determinism check (`BLOOD_JOBS=1` vs `4`) | Non-deterministic parallel emission or map-order drift | Byte-identical output binaries/hashes across job counts |
| 9 | Fail-closed refusal census | Hidden fallback/reject regressions masked by green runs | Census reports zero unexpected LLVM fallbacks in `--backend mseries` |

#### High-Value Blood Target Groups

- **Text, regex, VMs:** `apps/bawk2`, `apps/bgrep`, `apps/bsed`, `apps/bdiff`, `apps/bbat`, `apps/bwc`, `apps/bsort`, `pkg/regex`, `pkg/diff`, `pkg/lua`, `pkg/tree_sitter`.
- **Data and codecs:** `apps/bjq`, `apps/bcsv`, `apps/btoml`, `bench/jsonbench`, `pkg/arrow`, `pkg/parquet`, `pkg/cbor`, `pkg/msgpack`, `pkg/yaml`, `pkg/toml`.
- **Compression and archives:** `bench/compress`, `pkg/brotli`, `pkg/lz4`, `pkg/snappy`, `pkg/xz`, `pkg/tar`, `pkg/zip`.
- **Storage and databases:** `apps/bsqlite`, `bench/bsqlite/native`, `pkg/bsqlite`, `pkg/sql`, `pkg/kv`, `pkg/pg`, `pkg/redis`.
- **Crypto, networking, concurrency:** `apps/bhash`, `pkg/tls`, `pkg/crypto`, `tools/wycheproof`, `tools/tls-bogo`, `pkg/http`, `pkg/grpc`, `pkg/quic`, `bench/1brc`, `bench/tasks`.
- **Numerics, UI, FFI, systems:** `blood_slice`, `blood_slicer_ui`, `pkg/audio`, `pkg/image`, `pkg/math`, `pkg/blas`, `pkg/ui` (batched only), `pkg/terminal`, `pkg/binfmt`, `pkg/abi`, `pkg/objc`, `examples/c-host`, `examples/c-library`.
