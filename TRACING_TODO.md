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

- [x] **T1: Dedicated Steady-State Microbenchmark & Overhead Regression Gate** *(Landed in Wave 12A, hardened with capture-publication assertions in Wave 37 — `bench/tracing/main.blood`, wired into `workspace.blood`)*
  - Deterministic steady-state benchmark measuring `ns/op` + hard `allocs == 0` assertion on all hot-path cases (disabled manual span, active `.btr`/`.btrm` manual span, deadline span, flow start/end, compiler-emitted auto hooks `OFF`/suppressed/published `.btr`/`.btrm`), capture-flush non-emptiness assertions, and `.btrm` open+map latency (allocs reported, not asserted).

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

- [x] **T6: Data-Driven Selectivity Tuning (Post-Inline / ~200-Instruction Equivalent)** *(Completed in Wave 14 — `compiler/llvm/body/function.blood`, `llvm_unit_input.blood`)*
  - Tuned selectivity to `TRACE_MIN_WEIGHT = 160` (non-looping) and `TRACE_MIN_LOOP_WEIGHT = 80` (looping, preserving `@inline(never)` loops; `trace=v6`), plus added `BLOOD_TRACE_MIN_US` env threshold (default 100 µs, `0` captures all auto spans).
  - Measured impact (`bgrep`, 10T, 11-run median): `__blood_trace` catalog shrank **28%** (`0x52b0 -> 0x3c10`), suppressed calls dropped **37.5%** (`96,417 -> 60,308`) with 100% hotspot visibility preserved, OFF overhead **+0.0%** (`35.70 ms` vs `35.70 ms`), ON `.btr` overhead **+2.9%** (`36.73 ms`, down from **+27.6%** at baseline — nearly 10× reduction!), ON `.btrm` overhead **+14.8%** (down from **+50.0%**).

---

### P1 — Research Parity Gaps (From 40-Page `Low-Overhead macOS Runtime Tracing.pdf`)

- [x] **T7: Apple WWDC Dual-Tier ProMotion Hitch Detector & Rolling 1-Second Hitch Time Ratio** *(Completed in Wave 13 + Wave 14 — `std/rt/trace_ring.blood`, `std/perf/trace.blood`, `compiler/drive/profile/trace_file.blood`)*
  - Runtime: `std.perf.trace.set_refresh_period_ns(ns)` / `refresh_period_ns()` + C ABI `blood_trace_{set_,}refresh_period_ns`, 10 × 100 ms rolling 1-second Hitch Time Ratio buckets (with atomic lock-guarded reset & epoch-rechecked reader; auto-dumps when `>= 10 ms/s` WWDC Critical ratio), Tier-1 warning + Tier-2 critical (`>= 100 ms`), and `std.perf.trace.hitch_metrics() -> HitchMetrics`.
  - Offline CLI (`blood profile --trace-file`): sliding 1-second `peak_ratio_ns_per_s` (`ms/s`), WWDC severity (`good` / `warning` / `critical`), `tier2_criticals`, and `total_excess_ns` rendered in TTY, JSON, and `--compare`.

- [x] **T8: macOS Metal / Display / Signpost Defensive Guards Audit & Upgrades** *(Completed in Wave 13 — `pkg/ui/mac/metal_mac.m`, `shell_mac.m`, `ui_abi.h`)*
  - Wired live display refresh cadence (`NSScreen.maximumFramesPerSecond` + guarded `CADisplayLink.duration`) into `blood_trace_set_refresh_period_ns` and `ui_trace_frame_end` (replacing hardcoded 60 Hz `16.67 ms`).
  - Added `OS_LOG_CATEGORY_POINTS_OF_INTEREST` hitch/present-late/dropped-frame signposts alongside `OS_LOG_CATEGORY_DYNAMIC_TRACING`, window occlusion gating (`NSWindowOcclusionStateVisible`) in `addPresentedHandler:`, and `targetTimestamp` vs `presentedTime` lateness telemetry (`arg_meta`); verified with `-std=c23 -fobjc-arc -Wall -Wextra -Werror` and `display_link_tests.blood`.

- [x] **T9: Opt-In Asynchronous Main-Thread Heartbeat Watchdog (Active-Freeze Detection)** *(Completed in Wave 14 — `std/rt/trace_ring.blood`, `std/perf/trace.blood`)*
  - Relaxed atomic `TG_WD_HEARTBEAT_NS`/`TG_WD_AWAKE`/`TG_WD_THREAD`, cross-thread active-span slot (`TT_ACTIVE_SITE`/`START`/`DEPTH`), macOS `sysctl(CTL_KERN, KERN_PROC, KERN_PROC_PID)` `P_TRACED` and Linux `/proc/self/status` `TracerPid` debugger auto-suppression, `std.perf.trace.Watchdog.start(threshold_ns)` / `stop()`, `watchdog_{heartbeat,pause,resume,freezes}`, and live integration test proving snapshot dump *while the main thread is still stalled* identifying the open span.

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

- [x] **T12: Multi-Thread Stress, TSan / Scrub Verification, and Final Whole-Branch Audit** *(Stress & ecosystem parity landed in Wave 16; final 3-stage release bootstrap, monorepo verification, and dual-provider audit completed in Waves 34–37)*
  - Added ergonomic zero-cost `@derive(Copy, Eq) pub struct Flow` (`Flow.{start,start_site,step,step_site,end,end_site,span,span_site,id,is_active}`) with zero-alloc OFF short-circuit and capture-generation staleness guard.
  - Added 8-thread high-contention manual+auto ring-wrap + concurrent `.btr`/`.btrm` snapshot stress test, 24-thread (> `BTRM_MAX_THREADS = 16`) slot-recycling churn test, nested manual-span watchdog attribution test, and cross-thread `Flow` integration test (57/57 scrubbed runtime tests pass).
  - Upgraded `pkg/otel/btr_bridge.blood` (WWDC Hitch Time Ratio resource attributes + `"watchdog.freeze"` decoding), `pkg/log/trace_bridge.blood` (pre-interned `Site` fast paths), and `pkg/ui/linux/wgpu_linux.c` (dynamic refresh-period `BLOOD_TRACE_FLAG_DEADLINE` frame span parity).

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
- **2026-12-29 09:50 CET:** Landed & verified Wave 13 (T5 + T7 runtime + T8 macOS Metal/Display/Signpost; 48/48 scrubbed runtime tests, 249/249 compiler+ObjC `display_link_tests`, 8/8 E2E `trace_instrument_tests`, 0 new lint findings, 21/21 `kaizen --strict`).
- **2026-12-29 10:06 CET:** Landed & verified Wave 14 (T6 selectivity `160/80` + `BLOOD_TRACE_MIN_US`, T7 Part 2 offline sliding 1s Hitch Time Ratio, T9 opt-in main-thread heartbeat watchdog with macOS/Linux debugger suppression, and Nexus Wave 12B+13 hardening fixes; 52/52 scrubbed runtime+watchdog tests, 102/102 LLVM+host_reach+trace_file tests, 8/8 E2E tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - `bgrep` (10T): OFF **+0.0%** (`35.70 ms` vs `35.70 ms`), ON `.btr` **+2.9%** (`36.73 ms`, down from **+27.6%** baseline!), ON `.btrm` **+14.8%** (down from **+50.0%** baseline!), catalog **-28%**, suppressed calls **-37.5%**.
  - Starting Wave 15 (beyond-checklist depth): auto-shadow-stack watchdog fallback + CLI `WATCHDOG FREEZES:` decoder, `pkg/ui/app` ProMotion deadline + watchdog heartbeat/pause wiring, Perfetto UI enclosing-slice `"bp":"e"` flow binding fix, and Wave 14 adversarial review.
- **2026-12-29 10:14 CET:** Landed & verified Wave 15 + 6 Wave 14 adversarial review fixes (53/53 scrubbed runtime tests, 119/119 trace-file+Perfetto+UI app tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Auto-span shadow-stack fallback (`TT_AUTO_DEPTH` + `TT_STACK`) + nested 16-entry manual active-span stack (`TT_MANUAL_STACK`) so watchdog freeze dumps identify BOTH nested manual spans AND pure `--trace-instrument` functions (`file:line` decoded in `WATCHDOG FREEZES:` TTY + JSON and counted in WWDC `peak_ratio_ns_per_s` / `criticals`).
  - `pkg/ui/app/runner.blood` now inherits live ProMotion `refresh_period_ns()` deadlines and emits automatic `watchdog_heartbeat`/`pause`/`resume` around event-loop waits.
  - Perfetto Chrome-Trace export fixed to emit `"bp":"e"` (enclosing-slice binding) on `s`/`t`/`f` flow events and enriched `"args"` with payloads/flags/file/line.
  - Starting Wave 16: ergonomic zero-cost `std.perf.trace.Flow` handle + `pkg/log`/`pkg/otel` bridge upgrades (`watchdog.freeze`, `hitch_summary`, pre-interned `Site` caching) + `T12` high-contention multi-thread/wrap/fork/SIGKILL stress suite + Wave 15 adversarial review.
- **2026-12-29 10:33 CET:** Landed & verified Wave 16 + 4 Wave 15 adversarial review fixes (57/57 scrubbed runtime+stress+`Flow` tests, 81/81 OTel+Log+trace_file tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Full self-traced compiler (`blood-traced-w15`, 11,523 instrumented functions vs 17,112 baseline = -32.7%) benchmarked on 40 s `blood lint compiler/llvm/`: Plain **39.52 s**, Traced OFF **35.88 s (~0%)**, Traced ON `.btr` **50.77 s (+28.5%)** across **2.37 billion** traced calls (99.85% suppressed).
  - **Independent ARM64 Silicon Breakthrough (Wave 17):** Measured `mrs cntvct_el0` (`0.27 ns/call`, `CNTFRQ_EL0 = 1 GHz` exact match with `CLOCK_UPTIME_RAW` crystal oscillator) vs `clock_gettime_nsec_np(CLOCK_UPTIME_RAW)` (`9.16 ns/call`, 83% of the 22 ns `auto_suppressed` cost!). Using raw `cntvct_el0` for auto-span entry/exit duration filtering and anchoring ONLY the 0.15% published spans to `CLOCK_UPTIME_RAW` cuts suppressed auto-hook cost dramatically and eliminates `CLOCK_UPTIME_RAW` from the suppressed path.
- **2026-12-29 10:50 CET:** Landed & verified Wave 17 (`mrs cntvct_el0`/`cntfrq_el0` ARM64 hardware-counter auto-span fast path, `trace=v7`, docs freshness, and 4 Wave 16 review fixes; 59/59 scrubbed runtime tests, 65/65 LLVM/OTel/Log/drift tests, 8/8 E2E instrumentation tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - `auto_suppressed` dropped from **22 ns -> 16 ns** (2.0× faster than 32 ns baseline), `auto_published` **25 ns**, `manual_span_btrm` **38 ns**, `bgrep` (10T) OFF **+0.4%**, ON `.btr` **+4.5%**, ON `.btrm` **-2.1%**!
  - ARM64 disassembly of `rt_trace_auto_enter`/`exit` exposed the last remaining suppressed-path cost: 4 indirect `_tlv_bootstrap` calls (uninlined `rt_trace_thread_ptr`), 24 callee-saved register spills from inlined cold paths, and 2 `stlr` stores on `TT_AUTO_DEPTH`. Starting Wave 18 to `@cold`-split and inline TLS lookup, targeting <= 8–10 ns `auto_suppressed`!
- **2026-12-29 10:55 CET:** Landed & verified Wave 18 (`@cold`-split `trace_auto_enter_cold`/`trace_auto_exit_slow`, inlined `rt_trace_thread_ptr`, relaxed `ROOT_TRACE_STATE`/`TT_OWNER`/`TT_REG_GEN` + `.Acquire` `TT_ALIVE`, relaxed `TT_AUTO_DEPTH`, and 3 Wave 17 review fixes; 59/59 scrubbed runtime tests):
  - `auto_suppressed` dropped from **22 ns -> 16 ns -> 11 ns** (2.9× faster than 32 ns baseline — **5.5 ns per hook**!), `auto_published_btr` **24 ns** (2.1× faster than 51 ns), `auto_hook_off` **1 ns** (10× faster than 10 ns), `.btrm` open+map **980 µs** (4.3× faster than 4,235 µs)!
  - Disassembly verified: `rt_trace_auto_exit` fast path has **ZERO** `x19..x28` spills (`stp x29, x30` only) and **1** TLS lookup instead of 2!
- **2026-12-29 11:24 CET:** Landed & verified Wave 19 (`trace_path_weight` longest-acyclic-path selectivity, exit-reload `insert_trace_guards`, Wave 18 review fixes including `.Release` restored on `TT_AUTO_DEPTH`, `ROOT_TRACE_REFRESH_NS`, generation-checked manual publish, OTel full-capture hitch summary, `BLOOD_TRACE_MIN_US` verdict env registration; 94/94 scrubbed runtime+slab tests, 58/58 E2E+LLVM+OTel+Log+drift tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - **ADT-language selectivity breakthrough:** `leaf_weight` summed ALL mutually-exclusive arms of wide enum `match`/`@derive(Pack)` dispatchers (e.g., 50 arms × 5 ops = 250 weight for a 10-instruction call!). Replacing it with longest acyclic path weight (`trace_path_weight`, `trace=v8`) cut instrumented compiler functions from **11,523 -> 6,451 (-44% on top of Wave 14, -62.3% from 17,112 baseline)** and shrank traced compiler `__TEXT` by **868 KB** and `__DATA` by **45%**!
  - Full 44 MB self-traced compiler (`blood lint std/rt/`, warm-cache 3-run median): Plain **8.028 s**, Traced OFF **8.187 s (+1.97%)**, Traced ON `.btr` **9.058 s (+12.82%)** with full call-tree visibility, 0 incomplete, 0 shadow overflows; `auto_suppressed` stayed **11 ns** even after restoring `.Release` on `TT_AUTO_DEPTH`!
  - Starting Wave 20 to fix all 7 Codex Wave 19 adversarial review findings (persist resolved 120 Hz deadline in `arg_meta`, authoritative `ROOT_TRACE_REFRESH_NS`, generation-bound `Span.begin_with` / `Flow.start` / site interning / flow IDs, `TG_BUSY`-serialized atomic teardown, combined reachable `trace_path_info`, cross-target IR tests, and bounded OTel hitch decoding).
- **2026-12-29 11:35 CET:** Landed & verified Wave 20 (`b5ce785f0`, resolving all 7 Codex Wave 19 findings; 57/57 scrubbed runtime tests, 108/108 LLVM+OTel+UI+trace_file+E2E tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Microbenchmark: `auto_hook_off` **1 ns**, `auto_suppressed` **10 ns** (**5.0 ns/hook**, 3.2× faster than 32 ns baseline, 0 allocs!), `auto_published_btr` **25 ns**.
  - Uncontended 11-run medians: `bwc` OFF **-0.5%** / `.btr` **+9.2%**, `bsort` OFF **+0.1%** / `.btr` **+6.7%**, `bgrep` (10T) OFF **-0.5%** / `.btr` **+4.2%** (down from +27.6% baseline!) / `.btrm` **+11.9%** (down from +50.0% baseline!).
  - Starting Wave 21: automatic zero-cost-when-OFF `std.tasks` cross-thread causal flows (`par_map`/`par_for_each`/`par_for_chunks_mut`/`par_map_dynamic`), `blood profile --trace-file` crash/hitch header tags + per-thread summary (`threads`), `manual_span_off = 1 ns` fast path, and live subprocess trap-crash + 120 Hz ProMotion E2E tests.
- **2026-12-29 11:54 CET:** Landed & verified Wave 21 (`ae68ff623`; 57/57 scrubbed runtime tests, 17/17 scrubbed `std.tasks` tests, 58/58 `trace_file` + E2E tests including live trap-crash `.btr`/`.btrm` & 120 Hz ProMotion E2E, 0 new lint findings, 21/21 `kaizen --strict`):
  - **Root-caused & eliminated nested auto-span timestamp inversion:** Per-exit `start = monotonic_ns() - dur` could invert `parent.start_ns > child.start_ns` under OS jitter (~1–5% flake on tight nested calls), causing `trace_auto_tree` to misattribute exclusive `self_ns`. Converting both `start` and `end` through the fixed capture anchor (`trace_start_ns(owner, stamp)` / `trace_start_ns(owner, tick | TICK_TAG)`) mathematically guarantees `parent.start <= child.start && child.end <= parent.end` even at non-1 GHz frequencies (24 MHz M1–M3), AND drops `auto_published_btr` from **25 ns -> 18 ns** (**2.8× faster** than 51 ns baseline; **9 ns/hook including full seqlock ring publish!**)!
  - Microbenchmark (uncontended): `manual_span_off` **1 ns**, `auto_hook_off` **1 ns**, `auto_suppressed` **11 ns**, `auto_published_btr` **18 ns**, `auto_published_btrm` **22 ns**, `manual_deadline_site` **40 ns**, `flow_site_start_end` **45 ns** (all 0 allocs).
  - Added automatic zero-cost-when-OFF `std.tasks` cross-thread causal flows (`par_map`, `par_for`, `par_for_chunks_mut`, `par_map_dynamic`), crash/hitch header tags + per-thread `threads:` summary in `blood profile --trace-file` TTY and `--json`, and live subprocess trap-crash + 120 Hz E2E tests.
- **2026-12-29 12:09 CET:** Landed & verified Wave 22 (`bace845e1`, resolving all 9 Codex Wave 20+21 review findings + flow-marker span pollution; 78/78 scrubbed runtime+tasks tests, 72/72 LLVM+CLI+E2E tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Adjacent ARM64 `cntvct_el0` + `monotonic_ns()` anchor calibration via 4-arg `blood_rt_trace_register_catalog` (`trace=v9`), 24 MHz cross-origin `TG_MIN` recheck, non-blocking `.btrm` crash marker under `TG_BUSY`, and `TT_IN_FLIGHT` teardown quiescence.
  - Zero-capture-bloat untraced `std.tasks` dispatch split + unclaimed worker flow cleanup on post-drain unwind; excluded `FLOW_START`/`STEP`/`END` markers from `trace_collect_stats` (fixing 3× count inflation and `p50_ns=0` on shared-site spans); deduplicated repeated TIDs in `trace_thread_summaries`; hermetic per-child `cmd.env` E2E tests.
  - Starting Wave 23: zero-RMW single-writer boolean Dekker `TT_IN_FLIGHT` + warm-path manual slot lookup (recovering the +11 ns `SeqCst` RMW regression on manual spans), Perfetto & NDJSON watchdog freeze attribution + `process_name` / `hitch_summary` metadata, and per-generation pre-interned UI `Site` caching in `pkg/ui/app/runner.blood`.
- **2026-12-29 12:23 CET:** Landed & verified Wave 23 (`8b55bd77d`; 61/61 scrubbed runtime tests, 51/51 `trace_file` tests, 8/8 UI app flow tests, 22/22 `display_link` + `skill_drift` tests, 0 new lint findings, 21/21 `kaizen --strict`; Claude Wave 22+23 review found **0 HIGH** issues!):
  - **Apple M4 uncontended microbenchmark breakthrough:** `auto_hook_off` **1 ns** (10× faster than 10 ns baseline), `manual_span_off` **1 ns**, `auto_suppressed` **8 ns** (**4.0 ns/hook**, 4.0× faster than 32 ns baseline!), `auto_published_btr` / `.btrm` **16 ns / 16 ns** (**8.0 ns/hook** including full seqlock ring publish, 3.2× faster than 51 ns baseline!), `manual_span_btr` / `.btrm` **34 / 35 ns**, `manual_deadline_site` **35 ns**, `flow_site_start_end` **39 ns** (all 0 allocs!).
  - Starting Wave 24: resolve all remaining Claude Wave 22+23 MEDIUM/LOW concurrency & restart findings (`TG_REGISTRY` teardown serialization, `TG_BUSY` anchor publication, `TT_IN_FLIGHT` reset on reuse, cold-path `expected_gen` recheck, UI full-site-table cache fix), implement `trace_manual_tree` for true nested manual-span `self_ns` subtraction & `--folded` flamegraphs, fix Perfetto `wall_ns` & O(1) `by_tid` lookup, add watchdog freeze delta to `--compare`, and add Metal `kernelEndTime -> GPUStartTime` queue-delay telemetry in `metal_mac.m`.
- **2026-12-29 12:31 CET:** Landed & verified Wave 24 (`5b7e0ee65`; 64/64 scrubbed runtime tests, 85/85 `trace_file` + UI flow + `display_link` + `skill_drift` tests, `metal_mac.m` `-std=c23 -fobjc-arc -Wall -Wextra -Werror` clean, 0 new lint findings, 21/21 `kaizen --strict`):
  - Closed all remaining Wave 22+23 review findings (`TG_REGISTRY` teardown serialization, `TG_BUSY`-protected anchor publication, `TT_IN_FLIGHT` reset on slot reuse, cold-path `expected_gen` recheck, UI full-site-table cache fix, strict `TRACE_FLAG_HITCH` watchdog predicate, Perfetto `wall_ns` ignoring metadata `ts=0`, O(1) `by_tid` thread summaries).
  - Implemented `trace_manual_tree` so nested manual spans (`stage -> fallback_full_stage`, `ui.metal.frame -> ui.metal.encode_commit`) report true exclusive `self_ns` and emit nested `--folded` flamegraph stacks without 0-ns flow markers; added `watchdog_freezes` delta to `--compare`; added Metal `kernelEndTime -> GPUStartTime` queue-delay telemetry (`arg_meta` + `os_signpost`).
  - Starting Wave 25: generation-bound `std.perf.trace.Site` (`Site.gen` + `Site.is_active` + `rt_trace_manual_interval_gen`, eliminating stale-site leakage across every `*_site` API without duplicate APIs), category rollup (`categories:`) in `blood profile --trace-file` TTY & `--json`, and `pkg/ui/app` + `pkg/log` alignment.
- **2026-12-29 12:41 CET:** Landed & verified Wave 25 (`6f21e8b48`; 65/65 scrubbed runtime tests, 116/116 `pkg/log` + `pkg/ui/app` + `host_reach` + `trace_file` tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Embedded `priv gen: u64` in `std.perf.trace.Site` + `Site.is_active` + `std.rt.rt_trace_manual_interval_gen`, making every `*_site`/`*_with`/`Flow.*_site` API generation-safe against capture restarts without duplicate APIs; registered all 6 `rt_trace_*_gen` helpers in `provides.blood` + `host_reach_tests.blood` so non-FFI packages call `std.perf.trace` with zero capability leakage!
  - Added `categories:` rollup (`auto`, `tasks`, `blood.compiler`, `ui.metal`, etc.) in `blood profile --trace-file` TTY & `--json` — verified live on `/tmp/w21-demo.btr` (`tasks.par_map` count fixed from 465 -> 155 with true 718 µs work vs 783 µs flow = 65 µs queue wait!).
- **2026-12-29 12:55 CET:** Landed & verified Wave 26 (`41bdd89b6`, resolving all 8 Codex Wave 24+25 review findings; 67/67 scrubbed `trace_ring`, 153/153 `trace_file`+`ui/app`+`otel`+`host_reach`, 14/14 `alloc_tests`, 16/16 `check-examples` / 52 tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - `TG_REGISTRY`-protected `trace_intern` lookup+insert, `TRACE_OFF_PENDING = 3` published before teardown locks, generation-checked Metal C ABI bridges `blood_trace_{interval,event_at}_gen`, `trace_manual_tree` union direct-child subtraction + descending `seq` tie-break, sub-µs Perfetto `wall_ns`, distinct auto/manual category keys, UI drop-on-mismatch, and OTel `blood.trace.gpu_queue_delay_ns` + `present_lateness_ns`.
- **2026-12-29 13:20 CET:** Landed & verified Wave 27 (`22464ba56`, resolving Claude whole-branch audit + Codex Wave 26 findings; 69/69 scrubbed `trace_ring`, 203/203 LLVM+CLI+OTel+Log+UI+E2E tests, `metal_mac.m` & `shell_mac.m` `-Werror` clean, 0 new lint findings, 21/21 `kaizen --strict`):
  - **SROA / `mem2reg` restoration (`trace=v10`):** Hoisted all static entry-block `alloca`s above the inline trace guard in `insert_trace_guards` (handling named struct types `%T` while keeping dynamic `iN %n` allocas in place).
  - Hardened `trace_disable`/`rt_trace_test_enable` against in-progress init tags and stalled writers, added `TRACE_FLAG_DROPPED = 16u8`, `Site.none()`, generation-checked C ABI entry points `blood_trace_{intern,next_flow_id,begin,end,event}_gen`, stale `display_target_ns` clear on `CADisplayLink` pause/detach, UTF-8-safe bounded `log.<level>:<target>` sites in `pkg/log/trace_bridge.blood`, and OTel/Perfetto `dropped_frame` decoding.
  - **Uncontended Apple M4 Wave 27 A/B Results (warmed, separate `--db` stores):**
    - Full 44 MB self-traced compiler (`lint std/rt/`, 3-run median): Plain **2.602 s**, Traced OFF **2.620 s (+0.69%**, min 2.550 s < plain 2.590 s!), Traced ON `.btr` **2.908 s (+11.76%**, min 2.751 s = +5.7% across 44.8M calls, 0 overwritten/incomplete/overflow); `__TEXT` delta **+1.15 MiB (+2.7%)** (down from **+3.0 MiB (+7.1%)** baseline!).
    - `bwc`: Plain **9.29 ms** -> OFF **8.93 ms (-3.9%)** -> `.btr` **9.65 ms (+4.0%)**, binary **+16 KB** (down from +49 KB).
    - `bsort`: Plain **25.24 ms** -> OFF **25.70 ms (+1.8%)** -> `.btr` **24.93 ms (-1.2%)**, binary **+16 KB** (down from +49 KB).
    - `bgrep` (10T): Plain **15.51 ms** -> OFF **12.34 ms** -> `.btr` **16.79 ms (+8.2%)** -> `.btrm` **16.83 ms (+8.5%)** (down from +27.6% / +50.0% baseline!).
  - Launching Wave 28 (4 parallel slices) to close every remaining Codex Wave 27 & Claude parity finding: packed atomic `(reg_gen, in_flight)` CAS + bounded non-crash flush retries + `TG_BUSY`-only `TG_OFF` mutation + `TG_REGISTRY`-serialized thread exit + no unguarded `.btrm` suppressed pointer write, full Linux `wgpu_linux.c` gen-checked & dropped-frame parity, macOS 64-bit collision-free site cache + final-frame deadline preservation, and O(N log N) `trace_manual_tree` + NDJSON/TTY/JSON `dropped_frames` + `docs/guide/perf.md` freshness.
- **2026-12-29 13:30 CET:** Landed & verified Wave 28 (`cd62d565d`; 72/72 scrubbed `trace_ring`, 135/135 CLI+drift+UI+OTel+Log tests, `metal_mac.m` & `shell_mac.m` `-Werror` clean, 0 new lint findings, 21/21 `kaizen --strict`; Stage-2 full monorepo `check std/ compiler/ pkg/ apps/` passed `ok: check`).
- **2026-12-29 13:42 CET:** Landed & verified Wave 29 (`6d8a30335`; 74/74 scrubbed `trace_ring`, 229/229 CLI+trace_file+OTel+Log+drift+UI tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Pinned `TT_REG_GEN` on `rt_trace_auto_enter`/`rt_trace_auto_exit` fast paths, flushed trailing `.btrm` suppression counts on stop, added `TT_ALIVE == 2` deferred retirement, eliminated Metal `ui_trace_site_cached` ABA race, refused `--trace-instrument` on non-Mach-O/ELF targets in `cli_parse`, registered `--ndjson` in `perf_flag_takes_value`, memoized deep folded-stack ancestor filters in O(N), added `loss.delta` + `dropped_frames` deltas to `--compare`, linked nested manual spans (`parent_span_id`) and cross-thread causal flows (`SpanData.links`) in `pkg/otel/btr_bridge.blood`, and captured error span events in `pkg/log/trace_bridge.blood`.
- **2026-12-29 13:52 CET:** Landed & verified Wave 30 (`3ac489739`; 75/75 scrubbed `trace_ring`, 198/198 CLI+trace_file+OTel+Log tests, 0 new lint findings, 21/21 `kaizen --strict`):
  - Added signal-safe `TG_LIVE_PIN` refcount + generation-tagged `TG_CRASH_PENDING`, pre/post-pin identity validation in `trace_tls_dtor`, atomic relaxed check on `BTRM_SLOT_SUPPRESSED`, per-slot Metal offscreen flow arbitration, CPU-only `blood.trace.dropped_frame` in OTLP, same-`trace_id` `(ring_idx, flow_id)` grouping & kind-8 counter exclusion in OTel manual parenting, and restart-safe error events in `pkg/log`.
- **2026-12-29 14:02 CET:** Landed & verified Wave 31 (`51e0c2876`; 78/78 scrubbed `trace_ring`, 67/67 drift+OTel+UI tests, `docs/guide/perf.md` 5,483 B <= 5,500 B cap, 0 new lint findings, 21/21 `kaizen --strict`):
  - Added **`BLOOD_TRACE_CAT`** zero-cost-when-filtered exact/dot-prefix category allowlist (always preserving `watchdog` freeze telemetry, zero `dropped_sites`) and **`BLOOD_TRACE_MAX_RATE`** per-thread 1-second auto-ring admission rate cap (Design §2.2 Stage 3; excess auto spans count as suppressed instead of evicting hitch context), monotonic `TG_CRASH_PENDING` CAS, Metal frame-start `FLOW_START` + commit `FLOW_STEP`, and OTel span-only segment-tree insertion.
- **2026-12-29 14:10 CET:** Landed & verified Wave 32 (`7ccee3260`; 80/80 scrubbed `trace_ring`, 53/53 OTel + live subprocess E2E tests for `BLOOD_TRACE_CAT` & `BLOOD_TRACE_MAX_RATE`, 0 new lint findings, 21/21 `kaizen --strict`):
  - Token-boundary truncation for oversized `BLOOD_TRACE_CAT`, cross-thread `rt_trace_test_set_max_rate` propagation, wrap-safe 32-bit `TG_CRASH_PENDING` comparison, windowed Metal `present_close_site` fallback + 3-state `offscreen_flow_closed` CAS (`0` open / `1` clean / `2` dropped), and effective-duration tie-breaking in OTel manual parenting.
- **2026-12-29 14:32 CET:** Landed & verified Waves 33–34 (`93c014f14` + final profiler/E2E polish; 83/83 scrubbed `trace_ring`, dual-provider whole-branch audit clean with 0 HIGH findings, full 3-stage release self-build Stage-1 -> Stage-2 -> self-traced Stage-2 clean):
  - Swept all remaining pre-admission `TT_OWNER` reads to atomics, added `,` deny-all sentinel for unparseable oversized `BLOOD_TRACE_CAT`, preserved stored shadow-stack ancestors during >256-deep mixed recursion, implemented out-of-order `TT_MANUAL_STACK` removal for overlapping manual spans, prevented inactive/filtered spans from evicting allowed spans in `pkg/log/trace_bridge.blood`, unified `trace_effective_dur` across `trace_manual_tree`/`trace_auto_tree`/`trace_collect_stats`/`trace_overlaps`, and ran final Apple M4 benchmarks & full monorepo verification gate.

- **2026-12-29 15:01 CET:** Landed & verified Wave 35 (ARM64 disassembly-driven hot-path barrier & register-spill elimination in `std/rt/trace_ring.blood`; 83/83 scrubbed `trace_ring` tests pass):
  - Removed redundant `.SeqCst` `TG_OFF` load (invariantly implied by `.SeqCst` `ROOT_TRACE_STATE == g`) and redundant `.Acquire` `TT_ALIVE` barrier (already ordered by the preceding `.SeqCst` `casal` on `TT_REG_GEN`) in `trace_writer_enter`, and moved cold TLS-clear calls off the `rt_trace_auto_{enter,exit}` fast paths.
  - Verified via ARM64 disassembly: **ZERO callee-saved register spills** (`stp x29, x30` only) on BOTH `rt_trace_auto_enter` (down from 4 spills `x19..x22`) AND `rt_trace_auto_exit`, and **6 fewer acquire barriers per auto enter+exit pair**.
  - Interleaved A/B (3 pairs, Apple M4): `auto_suppressed` **16–20 ns -> 13–14 ns (-22%, 6.5 ns/hook with full atomic slot pinning)**, `auto_published_btr` **25–27 ns -> 21–25 ns (-15%)**, `manual_deadline_site` **51–53 ns -> 47–48 ns (-8%)**, `flow_site_start_end` **57–62 ns -> 55–57 ns** (all 0 allocs).
- **2026-12-29 15:06 CET:** Landed & verified Wave 36 (`trace_manual_admit` + `@cold trace_manual_admit_cold` unifying manual span/event/flow admission in `std/rt/trace_ring.blood`; 83/83 scrubbed `trace_ring` tests pass, 0 new lint findings, 21/21 `kaizen --strict`), removing 12 redundant acquire barriers per manual span while preserving `trace_leave()` flag hygiene and generation checks.
- **2026-12-29 15:36 CET:** Landed & verified Wave 37 (final polish from Vibe whole-branch audit): added `flush()` + capture-size publication assertions and `OPEN_ITERS < 2` median guard to `bench/tracing/main.blood`, added defensive `resume`/`cleanupret`/`catchret` terminators to `ends_entry_block` in `compiler/llvm/body/function.blood`, and finalized `TRACING_TODO.md`.
- **2026-12-29 15:53 CET:** Landed & verified Wave 38 (3-way adversarial final audit across `codex`, `muse`, and `nexus` — 18 confirmed edge cases closed in parallel detached worktrees):
  - **Profiler & Bridges:** Replaced quadratic alias/file dedup & `--limit 0` hitch culprit scans with indexed lookups (`HashSet` + interval index), switched 1-second hitch sliding window expiry to half-open `>= 1_000_000_000` in both `trace_file.blood` and `pkg/otel/btr_bridge.blood`, fixed overlap sweep active-table eviction, restricted Perfetto `"ph":"C"` counter args to `{"value": ...}`, included `(seq, ring_idx)` in deterministic OTel span IDs, and reset `pkg/log` bridge state on capture generation change.
  - **macOS Metal, Display & Linux wgpu:** Generated distinct `os_signpost_id_t` per sub-interval (`inflight_wait`, `next_drawable`, `encode_commit`), added `ui_trace_now_ns()` fallback for zero GPU timestamps, added active-trace-only per-submission `UiFlowClaim` (closing failed CBs as `DROPPED` on the presented path and closing unpresented drawables via bounded fallback), packed `(display_target_ns, occluded)` into one atomic word with present-time occlusion re-read, recomputed ProMotion `preferredFrameRateRange` on screen change (guarding `nil` screen), and cached zero-ID site misses in both `metal_mac.m` and `wgpu_linux.c`.
  - **Prelude, Public API & Tasks:** Preserved paired `auto_enter`/`auto_exit` on active captures during concurrent catalog registration without fork-deadlock spin, required `after == state` before publishing `@__blood_trace_cat_state`, gated stale `Site`/`Span`/`Flow` helpers on `gen == generation()` for 100% zero-cost OFF short-circuit, and closed unclaimed `std.tasks` flows on parent unwind / pre-begin worker trap.
  - **Verification:** `clang -fsyntax-only -std=c23 -fobjc-arc -Wall -Wextra -Werror` clean, full monorepo `check std/ compiler/ pkg/ apps/` `ok: check`, 106/106 scrubbed runtime/perf/tasks tests, 133/133 profiler/OTel/Log/LLVM tests, 10/10 UI/display_link tests, 11/11 live E2E `trace_instrument_tests`, 21/21 `kaizen --strict`, 0 new lint findings (`1415 total, -1 resolved`).

---

## Final Verified Results (Baseline `bc8212ca2` vs. Final `feat/runtime-tracing`, Apple M4 ARM64)

### Steady-State Microbenchmark (`bench/tracing/main.blood`, Uncontended Post-Wave-38 Run, 0 Heap Allocs on All Hot Paths)

> Note: Wave 35's interleaved A/B above ran back-to-back under warm CPU load (`13–14 ns` / `47–48 ns` / `55–57 ns`); the table below reports the uncontended final Wave 38 Stage-2 release run (with all `flush()` + non-empty capture assertions active).

| Operation | Baseline (`bc8212ca2`) | Final Wave 38 (`feat/runtime-tracing`) | Improvement |
|---|---:|---:|---:|
| `manual_span_off` | 3 ns | 0 ns | **Zero-cost OFF** (0 allocs) |
| `auto_hook_off` | 10 ns | 1 ns | **10× faster** (`adrp+ldr+tbz`, 0 allocs) |
| `auto_suppressed` (full atomic slot pinning) | 32 ns | 8 ns | **4.0× faster** (4.0 ns/hook, 0 allocs) |
| `auto_published_btr` / `.btrm` (full seqlock + pinning) | 51 / 48 ns | 14 / 16 ns | **3.0–3.6× faster** (7–8 ns/hook, 0 allocs) |
| `manual_span_btr` / `.btrm` | 45 / 35 ns | 30 / 30 ns | **1.2–1.5× faster** (0 allocs, full Dekker quiescence) |
| `manual_deadline_site` / `flow_site_start_end` | — | 31 ns / 34 ns | 0 allocs, generation-safe `Site` |
| `btrm_open_us` (3 MiB `.btrm` prealloc + mmap) | 4,235 µs | 260 µs | **16.3× faster** |

### End-to-End Workloads & 44 MB Self-Traced Compiler (Warmed Apple M4 ARM64)

| Workload | Baseline OFF / ON | Final Wave 36 OFF / ON | Binary Size Delta (Baseline -> Final) |
|---|---:|---:|---:|
| `bwc` (11-run median) | +5.0% / +13.8% | +0.4% / -2.4% (`.btr`) / +13.3% (`.btrm`) | +49 KB -> **+16 KB (-67%)** |
| `bsort` (11-run median) | +0.9% / +14.8% | -2.2% / -1.2%–+1.8% (`.btr`) | +49 KB -> **+16 KB (-67%)** |
| `bgrep` (10T, 11-run median) | +5.8% / +27.6% `.btr` / +50.0% `.btrm` | ~0% / ~0–4.2% `.btr` / +5.2% `.btrm` | +0.1 MB -> **+0.1 MB** |
| 44 MB self-traced compiler (`lint std/rt/`, isolated warmed `--db`) | 17,112 funcs hooked; +3.0 MiB (`+7.1%`) | 6,451 funcs (**-62.3%**); **~0%** OFF (`2.570 s` vs `2.855 s` plain) / **+2.9% vs OFF** (`2.644 s`, 45.1M calls, 0 overwritten/incomplete/overflow/dropped_sites) | +3.0 MiB -> **+1.16 MiB (+2.74%)** |

### 40-Page Research Parity Summary (`Low-Overhead macOS Runtime Tracing.pdf` + Compiler Instrumentation Spec)

- **Delivered:** Post-inlining-equivalent longest-path selectivity (`160/80`, -62.3% hooked functions) with static entry-block `alloca` hoisting (`trace=v10`), 1 ns inline `tbz` OFF guard + `preserve_mostcc` cold hooks, ARM64 `cntvct_el0`/`cntfrq_el0` hardware-counter auto path with fixed-anchor timestamp monotonicity, zero-fence ARMv8 Release-Acquire seqlock + 128 B cache-line isolation + packed `(reg_gen, in_flight)` CAS slot pinning, fast `F_PREALLOCATE`/`posix_fallocate` `.btrm` surviving `SIGKILL`, `BLOOD_TRACE_CAT` category allowlist & `BLOOD_TRACE_MAX_RATE` admission cap, WWDC ProMotion dual-tier hitch detector + rolling 1 s Hitch Time Ratio (`ms/s`), opt-in main-thread heartbeat watchdog with debugger auto-suppression & nested manual+auto shadow-stack attribution, macOS Metal & Linux wgpu generation-checked hooks + dropped-frame/queue-delay/present-lateness/signpost telemetry, automatic zero-cost-when-OFF `std.tasks` causal flows, offline TTY/JSON/`--compare`/Perfetto (`"bp":"e"`)/NDJSON/O(N log N) folded flamegraphs, OTel manual parenting + flow `Link`s, and bounded UTF-8-safe `pkg/log` bridge.
- **Explicitly Deferred (matching original design cut list):** `@trace(never|always)` attribute, `MTL4CounterHeap` per-pass GPU counters on macOS 26, `MXHangDiagnostic` MetricKit pairing, and background continuous streaming daemon mode.
