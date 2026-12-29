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

## 7. Measured Progress & Remaining Optimization TODOs

### 7.1 Measured Results (`d8db1b5e9`, Waves 1–27 vs Baseline `195c4f37e` / `1919e3db0`)

Measured on macOS ARM64 with exact LLVM output/CRC/hash parity, `codesign --verify --strict`, and `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` across all targets.

**Compile speed, binary size, and memory pressure (Waves 1–27):**

| Target / Metric | LLVM Oracle | Baseline / W16 | Wave 27 (`d8db1b5e9`) | Improvement |
|---|---:|---:|---:|---|
| Stage 1 → Stage 2 backend `total_ns` | — | ~130+ s (W16: 55.73 s) | **19.50 s** (22.07 s wall) | **~6.7× faster** vs baseline (**2.86×** vs W16) |
| Stage 1 → Stage 2 `link_ns` | — | W16: 2,270 ms | **334.1 ms** | **6.8× faster** vs W16 |
| Stage 1 → Stage 2 `__text` | 39.3 MB | 103.8 MB (W16: 106.6 MB) | **98.58 MB** | **-5.2 MB** vs baseline (**-8.0 MB** vs W16) |
| `blood_slice` warm compile (Stage 1 M-series) | 41.66 s | — | **2.93 s** (567 ms backend) | **14.2× faster** than LLVM |
| `blood_slice` warm compile (Stage 2 zero-LLVM, `BLOOD_CC=/nonexistent`) | 41.66 s / 445.8 MB | W26a: 6.10 s / 431.6 MB | **4.12 s** / **415.5 MB** | **10.1× faster** & **6.8% less RSS** than LLVM; Stage 1 == Stage 2 byte-identical |
| `blood_slice` cold compile (Stage 2 zero-LLVM) | — | W26a: 53.57 s / 652.3 MB | **31.28 s** / **573.0 MB** | **1.71× faster**, **-12.1% peak RSS** |
| `blood_slice` `__text` | 1.85 MB | 4.00 MB | **2.32 MB** | **-42.0%** smaller |
| `compress` `__text` / peak RSS | — / 27 MiB | 1.43 MB / 218 MiB | **1.20 MB** / **33.5 MB** | **-16% `__text`**, **6.5× less peak RSS** |

**Runtime performance (uncontended, exact LLVM parity + SCRUB):**

| Workload | LLVM Oracle | Baseline / Early Wave | Wave 27 (`d8db1b5e9`) | Improvement |
|---|---:|---:|---:|---|
| `bhash --blake3` (105 MB) retired insts / cycles | 0.594 B / 0.196 B | W20: 12.22 B / 7.39 B | **1.775 B** / **0.983 B** (0.04 s) | **6.89× fewer insts (-85.5%)**, **7.51× fewer cycles** |
| `compress` retired insts / cycles | 4.89 B / — | 33.15 B / — | **11.54 B** / **2.71 B** (1.22 s) | **2.87× fewer insts (-65.2%)** |
| `zstd.decode.bvr` throughput | 2,056 MB/s | 185 MB/s | **1,009 MB/s** (CRC match) | **5.45× faster** |
| `zstd.encode.bvr` throughput | 338 MB/s | 103 MB/s | **146 MB/s** (CRC match) | **1.42× faster** |
| `gzip.decode.text` throughput | 2,493 MB/s | 129 MB/s | **562 MB/s** (CRC match) | **4.36× faster** |
| `gzip.encode.text` throughput | 212 MB/s | 28 MB/s (CRC mismatch) | **79 MB/s** (**CRC match**) | **2.82× faster** + fixed |
| `gzip.encode.binary` throughput | 170 MB/s | 27 MB/s (CRC mismatch) | **67 MB/s** (**CRC match**) | **2.48× faster** + fixed |
| `gzip.encode.random` throughput | 6,083 MB/s | 898 MB/s | **1,228 MB/s** (CRC match) | **1.37× faster** |
| `blood_slice --synthetic` total | 8.04 µs (7.0–8.0) | 44 µs (`1919e3db0`: 29.75 µs) | **15.29 µs** (exact 3 hashes) | **2.88× faster** (1.90× LLVM) |

### 7.2 Ranked Runtime Optimization TODOs

**Landed in `compiler/mseries/` (Waves 1–27):**
- `LC_DYLD_CHAINED_FIXUPS`, `X18` platform reservation, `stp`/`ldp` for `saved_gprs`, 64-bit/32-bit `stp`/`ldp` slot pairing, 128-bit `stp`/`ldp q` pairing, Darwin 128 B red-zone leaf frames, shared epilogues, and zero-byte `Nop` emission.
- Weighted multi-round parallel zero-clone inliner (`tiny_leaf` + `straight_leaf`), pre-emit dead-SSA pruning, dominator-tree sharing across loop-const hoisting & dom-CSE, LICM, strength reduction, 2×/4× counted loop unrolling, `ParamBorrow`/`ParamInout` invariant slice/str header hoisting, 16B/32B `Vec128` SROA (including low-align aggregates), and normalized/non-aliasing intra-block store-to-load forwarding.
- Native ARM64 + NEON emission: `MInst.AluShift`, `MSub`, `Ubfx` (`(x >> s) & mask`), `TstRR` + `Tbz`/`Tbnz` (range-guarded), full 64-bit logical bitmask & shifted-12 (`lsl #12`) immediates, 64-bit `UDiv -> UMulH+LSR`, inline LSE atomics (`ldar`/`stlr`/`ldaddal`/`dmb ish`), 4× hardware CRC-32 IEEE, `sha256*`, NEON `VecRorImm` (scratch-free when `vd != vs`), `VecSwizzle` (`tbl.16b`), and `VecBin.Zip1`/`Zip2` (`zip1`/`zip2` `.4s`/`.2d`).
- Unified thread-local runtime state (`MachoTlv __blood_rt_state_tls`), inline constant-slot `RtStateGet`/`RtStateSet` with pure `TlvAddr` CSE/LICM, native macOS futex park/wake (`os_sync_wait_on_address` / `os_sync_wake_by_address_{any,all}`), and parallel Mach-O codesign + relocation patching.

#### Remaining High-ROI Work (Beating LLVM `< 1.00×` Roadmap)

**Measured per-kernel progress (`bench.mseries.workload --measure`, 7-sample interleaved quiet run, 8-kernel geomean `1.69× → 1.53×` LLVM, `__text` `203,484 B → 188,780 B` `-7.2%`):**

| Kernel | LLVM | Pre-Wave Base | Current (`83049b738`) | Multiplier vs LLVM | Remaining Primary Deficit |
|---|---:|---:|---:|---:|---|
| `closure_effects` | 0.377 ms | 0.420 ms (1.11×) | **0.300 ms** | **0.80×** | **Faster than LLVM** (`-20%`); closure devirt + pow2/magic div + `MovImm` hoist |
| `struct_sroa` | 0.603 ms | 0.621 ms (1.03×) | **0.620 ms** | **1.03×** | Loop-invariant constant reloads |
| `enum_fails` | 1.302 ms | 1.694 ms (1.30×) | **1.692 ms** | **1.30×** | Mixed-width 1B tag + 8B payload `Result` stack round-trip |
| `arena_scratch` | 0.674 ms | 0.911 ms (1.35×) | **0.891 ms** | **1.32×** | Arena cursor pinning + scalar fill/reduction |
| `fp_simd_dot` | 2.307 ms | 5.021 ms (2.18×) | **3.840 ms** | **1.66×** | **`-23.5%` via loop-versioning bounds hoisting**; scalar FP unroll/FMA remaining |
| `str_sso_scan` | 9.482 ms | 15.093 ms (1.59×) | **15.584 ms** | **1.64×** | Short-string SSO byte loop + investigate `+0.8 ms` Wave 2 layout/IPRA delta |
| `bounds_sum` | 5.329 ms | 12.512 ms (2.35×) | **12.389 ms** | **2.32×** | `ssa_vec` landed & tested; widen pattern match to fire on `bounds_sum` inner loop |
| `vec_sort_hash` | 2.193 ms | 8.674 ms (3.95×) | **6.555 ms** | **2.99×** | **`-24.4%` via expanded RA + IPRA**; private multi-word ABI + live-range splitting next |

**Phase 1 — Closing the gap to `1.00×` (structural deficits):**

1. **[~] Expand allocatable register pools (`X0..X8`, `V0..V7`), ABI copy coalescing, and direct FP spills**
   - *Landed (`08287c293`):* Full `X0..X8` (16 GPRs) & `V0..V7` (21 FPRs) caller pools with exact backward-dataflow fixed physical-register liveness, segment-tree interference queries, ABI `hint_phys` coalescing, and FP self-copy cleanup.
   - *Remaining:* Direct 1-instruction `ldr`/`str d` scalar-FP spills (`FLoadSlot`/`FStoreSlot`).
2. **[x] Defer semantic check lowering past inlining + unified post-inline range, bounds, SSO hoisting, and multi-slice loop versioning**
   - *Landed (`08287c293`, `83049b738`):* `ssa_optimize_pre_inline` + `ssa_elide_proved_semantic_ops`, transitive `<=`/`==` range chaining, function-wide escape-checked `optp_hoist_slotaddr_loads`, and `ssa_version_loop_bounds` (with escaping header-param promotion; cut `fp_simd_dot` by `-23.5%` with exact trap parity).
3. **[~] Closure devirtualization, hot-body-only inliner budgets, cold slow-path outlining, and `Arena` fast-path**
   - *Landed (`08287c293`):* `inl_devirtualize_calls` (with 8-byte pointer-width `SlotStore`/`Store`/`Memcpy` forwarding), `*_slow` exclusion, and hot-body-only inliner budgets (`closure_effects` now `0.80×` LLVM).
   - *Remaining:* First-class `Arena` cursor pinning and mixed-width `Result`/`Option` SROA (`enum_fails`).
4. **[~] Counted-loop NEON auto-vectorizer and basic-block SLP vectorizer**
   - *Landed (`83049b738`):* `ssa_vectorize_counted_loops` (4-wide 2× `Vec128` paired-load `Add`/`Xor` reduction vectorizer + scalar remainder, Claude sign-off clean & native-tested).
   - *Remaining:* Widen `ssa_vec` matching so `bounds_sum` and `arena_scratch` inner loops fire in live builds, plus basic-block SLP vectorizer (`bhash --blake3`, `kl_eval32`).
5. **[~] Core ARM64 instruction selection, live-range splitting, shrink-wrapping, and layout**
   - *Landed (`08287c293`, `83049b738`):* Signed/unsigned pow2 div/rem lowering, MIR loop-invariant `MovImm` hoisting (lifts 4-insn division magic constants out of loops), post-RA `group_adjacent_mem_pairs`, emit-time `csinc`/`csneg`/`csinv` + `madd` fusion, bool-chain `Cmp+CSel` folding, 16 B hot loop-header alignment, and Mach-O call-graph hot-chain ordering.
   - *Remaining:* Live-range splitting around calls/loops, CFG shrink-wrapping, `ccmp`/`ccmn`, `bfi`/`sbfx`, post-indexed `ldr`/`ldp`, and native `AES`/`SHA-1`/`SHA-512`/`PMULL`.

**Phase 2 — Pushing reliably below `1.00×` (Blood + closed-world + Apple Silicon advantages):**

6. **[x] Whole-program Interprocedural Register Allocation (IPRA)**
   - *Landed (`83049b738`):* Bottom-up parallel topological emission with exact per-callee GPR+FPR clobber bitmasks (including large-frame `___chkstk_darwin` guard) so callers keep live caller-saved GPRs and 128-bit vectors across private leaf calls (`vec_sort_hash` down `-24.4%` vs base, Muse sign-off clean).
7. **[ ] Register-rich private multi-word ABI (`X0..X7` / `Q0..Q7`) and zero-stack `fails` returns**
   - *Target:* `compiler/mseries/bir_to_ssa.blood`, `compiler/mseries/ssa_to_mir.blood`, `compiler/mseries/mir.blood`.
   - Pass and return `str` (3 GPRs), slices (2 GPRs), `Option`/niche enums (1–2 GPRs), and 16–64 B structs directly in registers for private functions; return `fails` status in a dedicated register/flag without stack error cells.
   - *Acceptance check:* Zero `sret` stack traffic on private multi-word calls; exact ABI parity across `diff-fuzz` and Stage-2 self-host.
8. **[ ] First-class `str` SSO provenance, `CAP_LIMIT < 2^48` wrap proofs, and ownership/MemorySSA RC & copy elision**
   - *Target:* `compiler/mseries/bir_to_ssa.blood`, `compiler/mseries/ssa_opt_passes.blood`.
   - Feed BIR `OwnershipOp`, `BirCallMut`, `ParamBorrow` immutability, `str` SSO provenance, and `len < 2^48` directly into cross-block MemorySSA to eliminate redundant loads, `memcpy`s, overflow wrap guards, and paired retain+drop calls that LLVM cannot prove safe.
   - *Acceptance check:* `str_sso_scan`, `blood_slice`, and Stage-2 `decode_ns` drop below LLVM with `BLOOD_RT_SCRUB=1` parity.
9. **[~] First-class `Arena` cursor pinning and call-graph hot-chain Mach-O function ordering**
   - *Landed (`83049b738`):* Deterministic `order_funcs_hot_chain` Mach-O call-graph layout (keeping cold/slow/drop/trap helpers at the tail, skipping oversized functions).
   - *Remaining:* Pin the active `Arena` cursor/limit in registers across `Arena` scopes and audit `str_sso_scan` layout alignment.

**Updated Next-Wave Execution Plan (from `1.53×` → `< 0.90×` LLVM, ranked by ROI):**

| Next Wave | Track (Highest ROI First) | Primary Targets | Effort | Expected Geomean |
|---:|---|---|---|---:|
| **W3** | **Widen `ssa_vec` live-fire** (dump & fix the exact mismatch blocking `bounds_sum` and `arena_scratch`, plus 4× paired `ldp q` unroll) + **direct 1-insn `FLoadSlot`/`FStoreSlot`** + **fix `str_sso_scan` `+0.8 ms` W2 layout/IPRA delta** | `bounds_sum` (`2.32× → ~0.80×`), `arena_scratch`, `fp_simd_dot`, `str_sso_scan` | **Low** | **`1.53× → ~1.28×`** |
| **W4** | **Mixed-width `Result`/`Option` SROA** (1B tag + 8B payload split across 16B copies) + **cold-call live-range splitting & shrink-wrapping** (split hot loop live ranges around slow-path calls like `buf_grow_val` / `Map.put_slow` and skip callee-saved spills on fast paths) | `enum_fails` (`1.30× → ~0.95×`), `vec_sort_hash` (`2.99× → ~2.10×`), `blood_slice`, `bsqlite` | **Medium** | **`~1.28× → ~1.12×`** |
| **W5** | **Register-rich private multi-word ABI** (`X0..X7` / `Q0..Q7` for `str`, slices, `Option`, 16–64 B structs, and register `fails` status) + **targeted hot stdlib inlining** (`Map.lookup`/`insert` probe loop, `Vec.sort` partition) | `vec_sort_hash` (`~2.10× → ~1.25×`), Stage-2 compiler, `compress`, `bjq` | **High** | **`~1.12× → ~1.01×`** |
| **W6** | **First-class `str` SSO loop-versioning** (split inline-SSO vs heap fast loops + hoist byte bounds) + **bit-exact vectorized FP multiply** (`ldp q` + `fmul v.2d`/`v.4s` + ordered scalar sum) + **`Arena` cursor pinning & NEON bulk zero** | `str_sso_scan` (`1.64× → ~0.95×`), `fp_simd_dot` (`1.66× → ~0.98×`), `arena_scratch` (`1.32× → ~0.85×`) | **Medium** | **`~1.01× → ~0.90×`** |
| **W7** | **Basic-block SLP vectorizer** + **Ownership/MemorySSA RC & copy elision + `CAP_LIMIT < 2^48` wrap proofs** + **remaining ARM64 isel** (`ccmp`/`ccmn`, post-indexed `ldr`/`ldp`, `bfi`/`sbfx`) | `bhash`, `kl_eval32`, `blood_slice`, `struct_sroa`, Stage-2 `decode_ns` | **Medium–High** | **`~0.90× → ~0.83×`** |

**Immediate next action (Wave 3 acceptance checks):**
1. Add compact SSA block printing to `BLOOD_MSERIES_DUMP`, inspect why `ssa_vectorize_counted_loops` skipped `bounds_sum` and `arena_scratch`, and fix the matcher so both loops emit 4-wide paired `ldp q` NEON reductions (`bounds_sum <= 0.90×` LLVM, exact checksum parity).
2. Bisect the `+0.8 ms` Wave 2 delta on `str_sso_scan` (hot-chain layout vs IPRA live-range extension across `push_u64`) and eliminate the regression (`str_sso_scan <= 1.55×` LLVM before SSO loop-versioning).
3. Replace GPR-bounced scalar FP spills with direct 1-instruction `FLoadSlot`/`FStoreSlot` (`ldr`/`str d/s`) in `mir.blood` and `mir_emit.blood` (`fp_simd_dot` and float-heavy code drop spill instructions by 50%).

**Guardrails:** Gate every wave on full-iteration `--measure` kernels plus macro holdouts (`blood_slice`, `bench/compress`, `bhash`), track `__text` size and spill counts alongside runtime, delete zero-fire passes, and keep `diff-fuzz` + `BLOOD_RT_SCRUB=1` parity green.

#### Tier 4 — Conditional / Deferred (Do Not Prioritize Yet)

- **SME `FMOPA`:** Add `smstart`/`smstop`, `ZA0..ZA3`, and `d_model >= 64` streaming kernels only when Blood targets dense GEMM/tensor workloads.
- **`LDAPR` (RCpc):** Gate behind a store-load ordering audit and tests proving no lock-free queue or Chase-Lev deque relies on `LDAR` RCsc semantics (keep `LDAR` on ambiguous edges; measure gain first).
- **Late peepholes (`ccmp`, `TABLE_DELTA16`, `DC ZVA`):** Pre-screen for `> 0` live fires on real workloads; delete zero-fire hooks.

### 7.3 Correctness & Regression Follow-Ups

1. **[x] Fix `bsqlite` write/page-encode miscompilation (`mseries`)** — Resolved; `CREATE TABLE` + `INSERT` + `SELECT` passes under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` and matches LLVM cross-reads.
2. **[x] Fix `gzip.encode.text` and `gzip.encode.binary` miscompilation (`mseries`)** — Resolved; all `bench.compress.run` rows match LLVM CRCs and ratios bit-for-bit.
3. **[x] Investigate `bench.compress.run` 8× peak RSS and `brotli.decode.text` slowdown** — Peak RSS cut from `218 MiB` to `33.5 MB` (6.5× drop); `zstd.decode.bvr` reached `1,009 MB/s` (5.45× gain) and `gzip.decode.text` `562 MB/s` (4.36× gain).
4. **[x] Zero non-view owning `BirOp.CellLoad` slots** — Resolved with regression test in `compiler/mseries/bir_to_ssa_tests.blood`.
5. **[x] Multi-threaded runtime state, native futex park/wake, post-RA scratch clobber, and inlined `invariant_load` soundness** — Resolved in Waves 24–26a with regression tests (`mir_opt_tests.blood`, `ssa_inline_tests.blood`, `rt_helpers_tests.blood`); Stage 2 `BLOOD_JOBS=4` builds `blood_slice` byte-identically to Stage 1 with zero LLVM.

### 7.4 Expanded Test Suites & Parity Gates

#### Live Parity & SCRUB Matrix (`d8db1b5e9`, `BLOOD_JOBS=4`, `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`)

All targets built cleanly, passed `codesign --verify --strict`, and matched LLVM bit-for-bit under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`:

| Target | Domain | `__text` | Parity + SCRUB | Notes |
|---|---|---:|---|---|
| `apps/bhash` (`bhash.main`) | Crypto (SHA-256, BLAKE3) | 1.25 MB | **PASS** | 105 MB BLAKE3 in `0.04 s` (`1.775 B` insts, `0.983 B` cycles, 32 NEON `zip1`/`zip2`) |
| `apps/btoml` (`btoml.main`) | TOML parser | 1.61 MB | **PASS** | Exact stdout parity under SCRUB |
| `apps/bjq` (`bjq.main`) | JSON filter/eval, regex, FFI | 6.58 MB | **PASS** | Exact filter/eval parity under SCRUB |
| `apps/bawk2` (`bawk2.main`) | Bytecode VM, regex ERE | 3.43 MB | **PASS** | Exact aggregation parity under SCRUB |
| `apps/bsqlite` (`bsqlitecli.main`) | SQLite 3 storage/WAL | 7.86 MB | **PASS** | `CREATE TABLE` + `INSERT` + `SELECT` passes under SCRUB |
| `bench/compress` (`bench.compress.run.main`) | Codecs (zstd, gzip) | 1.20 MB | **PASS** | All CRCs match LLVM; `zstd.decode.bvr` `1,009 MB/s`; `33.5 MB` peak RSS; 1,542 `ubfx` |
| `blood_slice` (`blood_slice.main`) | 3D mesh slicer | 2.32 MB | **PASS** | `15.29 µs` synthetic median; Stage 1 == Stage 2 zero-LLVM byte-identical (`4.12 s` warm) |
| `blood.drive.main` (Stage 2 self-host) | Full Blood compiler | 98.58 MB | **PASS** | Built in `22.07 s` wall (`19.50 s` backend, `334 ms` link, 48,863 `ubfx`) |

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
