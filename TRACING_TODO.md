# Blood Runtime & Compiler Tracing — Focused TODO & Research Alignment

> Dedicated working ledger for the `feat/runtime-tracing` implementation.
> Periodically audited against `~/projects/references/Low-Overhead macOS Runtime Tracing.pdf` (40 pp.),
> the original compiler-instrumentation design notes, `blood_tracing_design.md`, and live Apple M4 ARM64 measurements.

## Current Baseline (Commit `bc8212ca2`, Apple M4 ARM64)

| Workload | Plain | Traced (Off) | Traced (Active) | Binary Size Delta |
|---|---:|---:|---:|---:|
| `bwc` (11-run median) | 8.42 ms | 8.84 ms (+5.0%) | 9.58 ms (+13.8%) | +49 KB |
| `bsort` (11-run median) | 10.31 ms | 10.40 ms (+0.9%) | 11.84 ms (+14.8%) | +49 KB |
| `bgrep` (10T, 11-run median) | 48.53 ms | 51.34 ms (+5.8%) | 61.93 ms (+27.6% `.btr`) / 72.78 ms (+50.0% `.btrm`) | +0.1 MB |
| `blood check` warm single file (5-run median) | 0.06 s | 0.07 s | 0.07 s (plain phase-trace: 0.06 s) | +3 MB |
| `blood lint` full compiler (self-traced) | 42 MB bin | — | 3.13B calls (99.996% suppressed), 122,897 retained, 0 incomplete | +3 MB |

### Six Diagnosed Overhead Root Causes (Baseline vs. Original Research)

1. **Out-of-line `noinline` hook calls on every entry & exit even when OFF** (`compiler/llvm/llvm_rt_prelude.blood`):
   LLVM's `instrument-function-entry-inlined` / `-exit-inlined` emits unconditional `bl __cyg_profile_func_enter` and `bl __cyg_profile_func_exit` calls into `noinline` functions, forcing caller-saved register spills (`x0–x18`, `q0–q7`, `lr`) and stack frames on every instrumented function even when `ROOT_TRACE_STATE == 1`. Original research prescribed a single inlined relaxed atomic check (or NOP sled / low-spill calling convention).
2. **Blanket LLVM purity/effect suppression + `asm sideeffect` tether** (`compiler/llvm/body/function.blood`, `compiler/llvm/llvm_unit.blood`):
   Every cross-unit callee summary and `decl_attrs` was cleared blanket-wide in `--trace-instrument` builds (even for unhooked pure helpers), and every hooked function received `call void asm sideeffect "", "r"(ptr @.trace_d_...)` in its entry block.
3. **Selectivity threshold 2–4× looser than XRay's ~200-instruction baseline** (`compiler/llvm/body/function.blood`):
   Pre-inline `weight >= 96 || (leaf_has_loop && (weight >= 48 || inline_never))` instrumented 17,112 compiler functions and hot file/AST walkers (`bgrep`: 88% of 173k calls suppressed; `blood lint`: 99.996% of 3.13B calls suppressed).
4. **Heavy active hot path (`6–10× SeqCst` stores + 4 function calls + extra `Acquire` loads + 8 TLS ops)** (`std/rt/trace_ring.blood`, `compiler/llvm/llvm_rt_prelude.blood`):
   - `trace_publish` executes 6 `.SeqCst` stores per 32 B auto record and 10 `.SeqCst` stores per 64 B manual record instead of `.Relaxed` payload stores + release fence/publish.
   - 4 function calls per traced function (`caller -> __cyg_enter -> auto_enter` and `caller -> __cyg_exit -> auto_exit`).
   - `rt_trace_auto_enter` and `rt_trace_auto_exit` run `trace_guard`/`trace_leave` even on the non-reentrant TLS fast path, plus shared `TraceGlobal` `.Acquire` loads (`TG_TEXT_LOAD`, `TG_MIN`, `@__blood_trace_cat_state`) on every call.
   - Duration filtering runs *after* paying 100% of hook + TLS + shadow-stack + 2× `CLOCK_UPTIME_RAW` calls.
5. **Synchronous 768-syscall 3 MiB zero-write startup tax for `.btrm`** (`std/rt/trace_ring.blood:trace_live_fill`):
   Writes 3,145,728 zero bytes in 768 separate 4 KiB `write()` syscalls before `main()`, adding ~10 ms fixed startup latency to short CLI runs (`+50%` on 48 ms `bgrep`).
6. **Mixed steady-state vs. process-lifecycle benchmarking**:
   End-to-end 8–48 ms CLI timings mix fixed startup (`mmap`, `pthread_key_create`, catalog scan) and `atexit` flush/rename I/O with steady-state per-span/per-call cost.

---

## Prioritized Work Plan (Ranked by ROI)

### P0 — Hot-Path & Startup Performance (Target: OFF <= 1–2%, Active <= 5–10%, `.btrm` startup < 1 ms)

- [ ] **T1: Dedicated Steady-State Microbenchmark & Overhead Regression Gate**
  - Add a deterministic steady-state benchmark measuring exact `ns/op` for: (a) disabled manual span, (b) active manual span (`Span.begin`/`end`, `Site.intern`), (c) active auto enter+exit suppressed vs published, (d) multi-thread contention / wrap throughput, and (e) `.btrm` open latency — separate from CLI startup/teardown.
  - Acceptance: Repeatable before/after `ns/op` numbers and zero heap allocations on all hot paths.

- [ ] **T2: Fast `.btrm` Physical Preallocation (`F_PREALLOCATE` / `fallocate` / 64 KiB fallback)**
  - Replace 768 × 4 KiB `write()` syscalls in `trace_live_fill` with kernel physical preallocation (`fcntl(fd, F_PREALLOCATE, ...)` + `ftruncate` on macOS; `fallocate` on Linux; 64 KiB zero-chunk fallback if unsupported by filesystem), preserving 100% `SIGBUS`-free zero-filled physical blocks.
  - Acceptance: `.btrm` startup overhead drops from ~10 ms to < 1 ms; all `.btrm` & `SIGKILL` tests pass under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`.

- [ ] **T3: ARM64 Relaxed Per-Slot Seqlock Protocol + 128-Byte Cache-Line Isolation**
  - Research & prove exact ARM64 memory ordering for single-writer overwrite rings (C11/LLVM atomic seqlock semantics: `.Relaxed` payload stores bounded by `.Release` fence/stores vs reader `.Acquire` fence/loads).
  - Pad `TraceGlobal` (separate read-mostly `TG_OFF`/`TG_MIN`/`TG_TEXT_LOAD` from write-hot `TG_FLOW`/`TG_BUSY`/`TG_HITCH_*` by 128 B Apple Silicon cache lines) and cache `text_base` + `min_dur_ns` on thread-private `TraceThread`.
  - Eliminate `trace_guard`/`trace_leave` on the non-reentrant `t >= 4096` fast path of `rt_trace_auto_enter` and `rt_trace_auto_exit`.
  - Acceptance: Measurable drop in active `ns/call` (target <= 55 ns published, <= 40 ns suppressed), zero torn records under high-contention ARM64 stress.

- [ ] **T4: Fast Disabled Hook Path & Calling Convention (`preserve_most` / Cold-Split / Direct Hook)**
  - Independently research and benchmark on Apple M4 LLVM 23:
    1. Does `preserve_mostcc` on `__cyg_profile_func_enter/exit` work with LLVM `EntryExitInstrumenter` and eliminate caller-saved register spills?
    2. Can removing `noinline` on `__cyg_profile_func_enter/exit` (splitting the slow body into `@cold noinline` helpers) let LTO inline the 1-instruction `ROOT_TRACE_STATE == 1` check?
    3. Eliminate the redundant `@__blood_trace_cat_state` `Acquire` load from the hot exit/enter path once registered (or merge into a single state word / check `ROOT_TRACE_STATE` tag bit!).
  - Acceptance: Measurable drop in disabled (OFF) overhead across `bwc`, `bsort`, `bgrep`, and `blood` compiler.

- [ ] **T5: Precision LLVM Effect Attributes & Descriptor Retention Without `asm sideeffect`**
  - Research & test Mach-O `regular,live_support` + ELF `!associated` with real `ld64` / `ld.lld` / `clang` to see if `asm sideeffect` tethers can be removed from hooked function prologues without losing dead-strip safety.
  - Propagate a 1-bit `trace_eligible` fact on `CalleeAbi` (or preserve purity on unhooked small pure callees) so unhooked pure helpers retain `memory(none)` / `memory(read)` / `willreturn` even in `--trace-instrument` builds.
  - Acceptance: Unhooked pure helpers keep LLVM purity attributes in `--trace-instrument` builds; zero miscompilations; linker dead-strip + ICF + LTO tests pass.

- [ ] **T6: Data-Driven Selectivity Tuning (Post-Inline / ~200-Instruction Equivalent)**
  - Profile instrumented call counts & suppression rates across `bgrep`, `bsort`, `bwc`, and `blood lint`.
  - Tune the `trace=v3` selectivity heuristic (higher weight floor and/or tighter loop weight, avoiding tiny hot recursive walkers) to hit <= 1–2% OFF overhead and <= 5–10% ON overhead while keeping all slow functions (> 100 µs) captured.
  - Acceptance: Measured Pareto improvement across all 4 workloads with zero regression in real flamegraph/hotspot visibility.

---

### P1 — Research Parity Gaps (From 40-Page `Low-Overhead macOS Runtime Tracing.pdf`)

- [ ] **T7: Apple WWDC Dual-Tier ProMotion Hitch Detector & Rolling 1-Second Hitch Time Ratio**
  - Add configurable display refresh period (`std.perf.trace.set_refresh_period_ns(ns)`, default 16.67 ms / 8.33 ms on 120 Hz ProMotion) and wire macOS display refresh cadence into it.
  - Track Tier-1 frame warning (`dur >= refresh_ns`) + rolling 1-second Hitch Time Ratio (`excess_ms / s`, triggering async flight-recorder dump if `> 10 ms/s` with cooldown) alongside Tier-2 critical (`100 ms`).
  - Surface Hitch Time Ratio (`ms/s`) and Tier-1/Tier-2 counts in `.btr`/`.btrm` and `blood profile --trace-file` (TTY & JSON).

- [ ] **T8: macOS Metal / Display / Signpost Defensive Guards Audit & Upgrades**
  - Audit `pkg/ui/mac/metal_mac.m` against PDF §3.2–3.3:
    - Guard `addPresentedHandler:` with `respondsToSelector:` for Xcode `CaptureMTLDrawable` proxy safety (MoltenVK #2284).
    - Respect window occlusion state so occluded `presentedTime == 0.0` frames never inflate dropped/hitch counts.
    - Route routine spans to `os_signpost` `.dynamicTracing` (guarded by `os_signpost_enabled`) and Tier-1/Tier-2 hitches to `.pointsOfInterest`.
    - Emit `targetPresentationTimestamp` vs `presentedTime` delta when `CAMetalDisplayLink` / target time is available.

- [ ] **T9: Opt-In Asynchronous Main-Thread Heartbeat Watchdog (Active-Freeze Detection)**
  - Implement PDF §4.2: relaxed atomic `last_heartbeat_ns` + `is_awake` + lock-free readable active-span shadow stack (`32 × {site_id, start_ns}`), optional background watchdog thread (`std.perf.trace.watchdog_heartbeat` / `watchdog_pause` / `watchdog_resume`), automatic debugger-attached suppression (`sysctl P_TRACED` on macOS, `TracerPid` on Linux) so breakpoints never fire false dumps, and integration test injecting a 200 ms stall proving the watchdog dumps *while still blocked* identifying the in-flight span!

---

### P2 — Ergonomics, Analytics & Extended Research

- [ ] **T10: Offline NDJSON Export for DuckDB / `jq` Analytics (`blood profile --trace-file --ndjson PATH`)**
  - Add zero-overhead offline NDJSON renderer (matching PDF §6.1 schema: `ph`, `cat`, `name`, `ts_ns`, `dur_ns`, `tid`, `flow_id`, `hitch`, `depth`, `args`) so captures load directly into DuckDB (`read_ndjson`) and `jq`.

- [ ] **T11: Independent Clock & Hardware Counter Research (Apple M4 ARM64)**
  - Measure exact `ns/call` of `clock_gettime_nsec_np(CLOCK_UPTIME_RAW)` vs `mach_absolute_time()` vs `mrs cntvct_el0` (unordered vs `isb`) on this M4 host; document findings and decide whether opt-in fast clock or keeping `CLOCK_UPTIME_RAW` wins on accuracy vs overhead.

- [ ] **T12: Multi-Thread Stress, TSan / Scrub Verification, and Final Whole-Branch Audit**
  - Run high-contention ARM64 ring-wrap / thread-churn / fork / `SIGKILL` stress tests under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`, full 3-stage bootstrap, monorepo `blood check`, `check-examples`, lint ratchet, `kaizen --strict`, and multi-provider adversarial reviews.

---

## Research & Progress Log

- **2026-12-29 08:02 CET:** Initialized `TRACING_TODO.md` after full 40-page review of `Low-Overhead macOS Runtime Tracing.pdf` and baseline overhead post-mortem. Starting independent research (LLVM `preserve_most` / `EntryExitInstrumenter`, ARM64 seqlock ordering, macOS `F_PREALLOCATE` / Linux `fallocate`) and Stage-1 compiler rebuild.
