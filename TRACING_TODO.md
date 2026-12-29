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

- [x] **T1: Dedicated Steady-State Microbenchmark & Overhead Regression Gate** *(Landed in Wave 12A — `bench/tracing/main.blood`, wired into `workspace.blood`)*
  - Deterministic steady-state benchmark measuring `ns/op` + hard `allocs == 0` assertion for disabled manual span, active `.btr`/`.btrm` manual span, deadline span, flow start/end, compiler-emitted auto hooks (`OFF`, suppressed, published `.btr`/`.btrm`), and `.btrm` open+map latency.

- [x] **T2: Fast `.btrm` Physical Preallocation (`F_PREALLOCATE` / `posix_fallocate` / 16 KiB fallback)** *(Landed in Wave 12A — `std/rt/trace_ring.blood`)*
  - Replaced 768 × 4 KiB `write()` syscalls with Darwin variadic `fcntl(fd, F_PREALLOCATE, req)` + `ftruncate`, Linux `posix_fallocate`, and 16 KiB zero-chunk fallback.
  - Measured impact: `.btrm` open+map median dropped from **4,235 µs -> 914–1,360 µs (3.1–4.6× faster)**; `bgrep` `.btrm` overhead dropped from **+50.0% -> +19.2%**; all scrubbed runtime tests pass (42/42).

- [x] **T3: ARM64 Relaxed Per-Slot Seqlock Protocol + 128-Byte Cache-Line Isolation** *(Completed in Wave 12A + 12B — `std/rt/trace_ring.blood`, `std/perf/trace.blood`)*
  - Replaced `dmb ish` fence stall with zero-fence C11 Release-Acquire (`stlr`/`stlur` on `slot=0`, payload words, `slot=seq`, `hw=seq`; reader `.Acquire` loads), isolated 128-byte read-mostly `TG_*` lines from write-hot counters, cached `TT_MIN_CACHE`, added lightweight non-atomic TLS reentrancy + null-owner guards on auto hooks, and added pre-interned `*_site` API (`Span.begin_deadline_site`, `Span.begin_flow_site`, `flow_{start,step,end}_site`, `interval_site`, `counter_site`).
  - Measured impact (Apple M4): `auto_suppressed` **32 ns -> 22 ns** (~3.7 ns above 2× `CLOCK_UPTIME_RAW`), `auto_published` **51 ns -> 26 ns** (`.btr` == `.btrm`), `manual_deadline_site` **34 ns**, `flow_site_start_end` **33 ns**, 400k-record concurrent stress test 0 torn records.

- [x] **T4: Fast Disabled Hook Path & Calling Convention (`preserve_mostcc` + inline `tbz` guard)** *(Completed in Wave 12A + 12B — `compiler/llvm/body/function.blood`, `llvm_rt_prelude.blood`, `workspace_paths.blood`)*
  - Inline relaxed atomic load + bit-0 OFF tag (`1` never started, `g | 1` after `stop()`) lowers to 3 instructions (`adrp` + `ldr` + `tbz`) on ARM64 with zero spills; `preserve_mostcc` cold hooks with monotonic `@__blood_trace_cat_state` fast check (`trace=v4`); fixed directory/file/raw-ident `blood build --trace-instrument <dir>` bug in `workspace_paths.blood`.
  - Measured impact (Apple M4): `auto_hook_off` **10 ns -> 1 ns (10× faster)**; `bgrep` OFF **+5.8% -> +0.2–4.6%**, ON `.btr` **+27.6% -> +6.7–9.0%**, ON `.btrm` **+50.0% -> +17.6–19.2%**; `bsort` OFF **~0–1%**, ON `.btr` **+4.7–5.1%**; `bwc` OFF **~0–2.6%**, ON `.btr` **~0–9.4%**; `.btrm` open+map **4,235 µs -> 793–833 µs (5.1× faster)**.

- [x] **T5: Precision LLVM Effect Attributes for Unhooked Pure Callees** *(Completed in Wave 13 — `compiler/llvm/llvm_unit.blood`, `body/function.blood`, `llvm_unit_input.blood`)*
  - Preserved LLVM `memory(...)` / `willreturn` / `decl_attrs` on provably unhooked callees (`cold`, non-`Ordinary` `fork_role`, `switch_arm_inline`, `is_trace_excluded_sym`) and unhooked pure definitions in `--trace-instrument` builds (`trace=v5`).
  - Fixed the `weight == 96` boundary overlap between `SWITCH_ARM_INLINE_MAX_WEIGHT` (`<= 96`) and `trace_instrument_eligible` (`>= 96`), added a safeguard against whole-module `decl_attrs`, and verified with regression tests + E2E LTO suite.

- [ ] **T6: Data-Driven Selectivity Tuning (Post-Inline / ~200-Instruction Equivalent)**
  - Profile instrumented call counts & suppression rates across `bgrep`, `bsort`, `bwc`, and `blood lint`.
  - Tune the `trace=v3` selectivity heuristic (higher weight floor and/or tighter loop weight, avoiding tiny hot recursive walkers) to hit <= 1–2% OFF overhead and <= 5–10% ON overhead while keeping all slow functions (> 100 µs) captured.
  - Acceptance: Measured Pareto improvement across all 4 workloads with zero regression in real flamegraph/hotspot visibility.

---

### P1 — Research Parity Gaps (From 40-Page `Low-Overhead macOS Runtime Tracing.pdf`)

- [~] **T7: Apple WWDC Dual-Tier ProMotion Hitch Detector & Rolling 1-Second Hitch Time Ratio** *(Runtime landed in Wave 13; offline CLI analytics in Wave 14)*
  - Runtime: `std.perf.trace.set_refresh_period_ns(ns)` / `refresh_period_ns()` + C ABI `blood_trace_{set_,}refresh_period_ns`, 10 × 100 ms rolling 1-second Hitch Time Ratio buckets (auto-dumping when `>= 10 ms/s` WWDC Critical ratio), Tier-1 warning (`dur > effective_deadline`) + Tier-2 critical (`>= 100 ms`), and `std.perf.trace.hitch_metrics() -> HitchMetrics` (48/48 scrubbed runtime tests pass).
  - Remaining (Wave 14): surface sliding 1s peak Hitch Time Ratio (`ms/s`) and Tier-1/Tier-2 counts in `blood profile --trace-file` (TTY, JSON, `--compare`).

- [x] **T8: macOS Metal / Display / Signpost Defensive Guards Audit & Upgrades** *(Completed in Wave 13 — `pkg/ui/mac/metal_mac.m`, `shell_mac.m`, `ui_abi.h`)*
  - Wired live display refresh cadence (`NSScreen.maximumFramesPerSecond` + guarded `CADisplayLink.duration`) into `blood_trace_set_refresh_period_ns` and `ui_trace_frame_end` (replacing hardcoded 60 Hz `16.67 ms`).
  - Added `OS_LOG_CATEGORY_POINTS_OF_INTEREST` hitch/present-late/dropped-frame signposts alongside `OS_LOG_CATEGORY_DYNAMIC_TRACING`, window occlusion gating (`NSWindowOcclusionStateVisible`) in `addPresentedHandler:`, and `targetTimestamp` vs `presentedTime` lateness telemetry (`arg_meta`); verified with `-std=c23 -fobjc-arc -Wall -Wextra -Werror` and `display_link_tests.blood`.

- [ ] **T9: Opt-In Asynchronous Main-Thread Heartbeat Watchdog (Active-Freeze Detection)**
  - Implement PDF §4.2: relaxed atomic `last_heartbeat_ns` + `is_awake` + lock-free readable active-span shadow stack (`32 × {site_id, start_ns}`), optional background watchdog thread (`std.perf.trace.watchdog_heartbeat` / `watchdog_pause` / `watchdog_resume`), automatic debugger-attached suppression (`sysctl P_TRACED` on macOS, `TracerPid` on Linux) so breakpoints never fire false dumps, and integration test injecting a 200 ms stall proving the watchdog dumps *while still blocked* identifying the in-flight span!

---

### P2 — Ergonomics, Analytics & Extended Research

- [x] **T10: Offline NDJSON Export for DuckDB / `jq` Analytics (`blood profile --trace-file --ndjson PATH`)** *(Completed in Wave 12B — `compiler/drive/profile/trace_file.blood`, `cli_parse.blood`)*
  - Uniform-schema single-line JSON per record (`ph`, `cat`, `name`, `ts_ns`, `dur_ns`, `tid`, `depth`, `flow_id`, `hitch`, `gpu`, `unwound`, `arg0`, `arg1`, `arg_meta`, `file`, `line`), sorted deterministically by `(ts_ns, tid, seq)`, `--fn` filterable, wired through `--ndjson PATH` with CLI validation, docs (`docs/guide/perf.md`), and full unit/CLI tests.

- [x] **T11: Independent Clock & Hardware Counter Research (Apple M4 ARM64)** *(Completed 2026-12-29 08:08 CET)*
  - Measured on Apple M4 (`CNTFRQ_EL0 = 1 GHz`, `mach_timebase = 125/3`):
    - `clock_gettime_nsec_np(CLOCK_UPTIME_RAW)`: **9.16 ns/call** (18.32 ns/pair) — *faster* than serialized `isb; mrs cntvct_el0` (**9.85 ns/call**).
    - `mach_absolute_time()`: **5.30 ns/call** (Apple Privacy Manifest restricted API).
    - `mrs cntvct_el0` (unordered): **0.27 ns/call** (can reorder across measured instructions).
  - Verdict: Keep `CLOCK_UPTIME_RAW` as canonical clock (beats `isb; cntvct`, zero Privacy Manifest burden, exact `CACurrentMediaTime` / Metal `GPUStartTime` parity).

- [ ] **T12: Multi-Thread Stress, TSan / Scrub Verification, and Final Whole-Branch Audit**
  - Run high-contention ARM64 ring-wrap / thread-churn / fork / `SIGKILL` stress tests under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1`, full 3-stage bootstrap, monorepo `blood check`, `check-examples`, lint ratchet, `kaizen --strict`, and multi-provider adversarial reviews.

---

## Research & Progress Log

- **2026-12-29 08:02 CET:** Initialized `TRACING_TODO.md` after full 40-page review of `Low-Overhead macOS Runtime Tracing.pdf` and baseline overhead post-mortem.
- **2026-12-29 08:08 CET:** Completed independent Apple M4 clock research (T11) and verified LLVM 23 ARM64 / Linux x86_64 / Linux ARM64 inline guard + `preserve_mostcc` shrink-wrapping.
- **2026-12-29 08:30 CET:** Landed & verified Wave 12A (T1 + T2 + T3 Phase 1 + T4 Phase 1; 42/42 scrubbed runtime tests, 10/10 LLVM trace tests, 8/8 E2E instrumentation tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - `bgrep` (10T): OFF **+5.8% -> +0.2%**, ON `.btr` **+27.6% -> +6.7%**, ON `.btrm` **+50.0% -> +19.2%**.
  - `bsort`: OFF **+0.9% -> -0.5%**, ON `.btr` **+14.8% -> +4.7%**, ON `.btrm` **+11.6%**.
  - `bwc`: OFF **+5.0% -> +2.6%**, ON `.btr` **+13.8% -> +9.4%**.
  - `.btrm` open+map median: **4,235 µs -> 914–1,360 µs**.
  - ARM64 disassembly caught 3 next-wave wins (`dmb ish` stall in `trace_publish`, bit-0 OFF tag for `stop()` -> single `tbnz`, and directory-targeted `blood build --trace-instrument <dir>` bug in `workspace_paths.blood`).
- **2026-12-29 09:36 CET:** Landed & verified Wave 12B (T3 Phase 2 + T4 Phase 2 + T10 NDJSON + Nexus Wave 12A review fixes; 44/44 scrubbed runtime tests, 42/42 trace-file tests, 31/31 profile tests, 21/21 skill-drift tests, 19/19 E2E+LLVM+workspace-path tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - `auto_hook_off` **10 ns -> 1 ns** (`adrp` + `ldr` + `tbz`!), `auto_suppressed` **32 ns -> 22 ns**, `auto_published` **51 ns -> 26 ns** (zero `dmb ish` — ARMv8.4 `stlr`/`stlur`), `manual_deadline_site` **34 ns**, `flow_site_start_end` **33 ns**, `.btrm` open+map **4,235 µs -> 793–833 µs**.
  - Verified live `blood build --release --trace-instrument apps/bgrep` + `blood profile --trace-file --ndjson` (528 uniform-schema JSON lines).
  - Starting Wave 13: T5 (precision LLVM effects for unhooked pure callees), T7 (WWDC dual-tier ProMotion hitch detector + rolling 1s Hitch Time Ratio), T8 (macOS Metal/Display/Signpost defensive upgrades), and Wave 12B post-merge cross-review.
- **2026-12-29 09:50 CET:** Landed & verified Wave 13 (T5 + T7 runtime + T8 macOS Metal/Display/Signpost; 48/48 scrubbed runtime tests, 249/249 compiler+ObjC `display_link_tests`, 8/8 E2E `trace_instrument_tests`, 0 new lint findings, 21/21 `kaizen --strict`). Starting Wave 14: T6 (data-driven selectivity tuning), T7 Part 2 (offline Hitch Time Ratio in `blood profile --trace-file`), T9 (opt-in main-thread heartbeat watchdog with debugger suppression), and Wave 12B+13 adversarial cross-review.
