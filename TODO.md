# TODO — Bringing Odin's Strengths to Blood (`hw_blood`)

Goal: keep everything Blood already does better for both humans and agents (explicit `mut`/`move` ownership, `needs`/`fails` effects, checked arithmetic, unified `blood check`/`test`/`lint`/`profile`/`pgo`), and port the specific strengths where Odin still wins on systems, low-level performance, and zero-friction control.

> **Note:** Findings below come from building a full pure-Blood 3D slicer, geometry audit/repair pipeline, independent provers, and native `pkg/ui` app on `blood 0.0.19` (`exp/blood-slicer`). Since `hw_blood` tracks newer upstream `dev`, re-verify each item against current `dev` before implementing (see `## Already Present / In Flight`).

## Already Present / In Flight

- **Do not duplicate:** `@derive(std.SoA)` already exists in `std/soa.blood` (columnar `Vec<F>` companion with `view_of` / `view_of_mut` disjoint column writes).
- **Do not duplicate:** Zero-LLVM Apple Silicon native backend work is active on branch `feat/m-series-native-backend` (`docs/m-series-native-backend.md`).
- **Keep intact:** Explicit `mut`/`move` borrowing, `needs`/`fails` effect rows, checked-by-default arithmetic, zero `unsafe` in `.blood`, and `blood lint`/`profile`.

---

## P0 — Hardware Lowerings & Zero-Overhead Safe Loops

- [ ] **Lower scalar float rounding intrinsics directly to native instructions (ARM64 `frinta`/`frintm`/`frintp`/`frintz`/`fcvtas`, x86-64 `roundsd`)**
  - *Odin strength:* `math.round` / `math.floor` / `math.ceil` / `math.trunc` emit single hardware instructions with zero surprise.
  - *Observed gap (`0.0.19`):* `std.f64.round` emitted zero ARM64 `frinta`/`fcvtas` instructions, forcing manual inline Sterbenz rounding (`x - t >= 0.5`) in hot slicer/G-code loops.
  - *Acceptance:* Confirm `round`/`floor`/`ceil`/`trunc` (and fused float-to-int rounding where exact) emit single native instructions on `darwin_arm64` and `linux_x86_64`, matching IEEE-754 edge cases (`-0.0`, `±0.5`, `0.49999999999999994`, `NaN`, `Inf`).

- [ ] **Automatic loop bounds & overflow trap elimination for narrowed slices**
  - *Odin strength:* Tight index loops stay branch-free without restructuring source code.
  - *Observed gap (`0.0.19`):* Agents had to add manual dominating guards (e.g., `ln > 700`), peel slice bindings, and sprinkle `@overflow(wrap)` to clear `LoopTrap` and `__blood_trap_integer_overflow` findings reported by `blood profile`.
  - *Acceptance:* Range propagation and dominating-guard hoisting eliminate provable bounds/overflow traps in standard `for i in 0..s.len()` loops (and fixed-stride/bounded slice loops) while preserving trap semantics for unprovable accesses. Add regression tests asserting trap counts drop without manual guards.

- [ ] **Improve split-borrow / disjoint subslice mutation in ownership checking**
  - *Odin strength:* Mutating disjoint regions of a buffer or sibling fields is effortless.
  - *Observed gap (`0.0.19`):* Mutable subslice rewrites in parallel hot paths hit `cannot_mutate_immutable_borrow` even when ranges were provably disjoint.
  - *Acceptance:* Extend ownership analysis to permit disjoint field borrows and non-overlapping `slice_mut` splits cleanly (plus a clear helper or `split_at_mut` primitive in `std/vec.blood`) without weakening aliasing safety.

---

## P1 — Odin-Grade Data Layout, Scratch Memory & Parallelism

- [ ] **Zero-friction scratch / frame arena ergonomics (`temp_allocator` equivalent over `provide { std.mem.Arena }`)**
  - *Odin strength:* `context.temp_allocator` + `free_all(context.temp_allocator)` makes transient per-layer / per-frame allocation essentially free and explicit.
  - *Why Blood can be cleaner:* `provide { std.mem.Arena }` is already scoped and declared in `needs` instead of relying on an implicit global context.
  - *Work:* Audit `std.mem.Arena` reuse/reset ergonomics (single-call mark/rewind, high-water mark retention, zero-alloc steady state on repeated loop iterations, and clear per-thread scratch support inside `std.tasks`).
  - *Acceptance:* Documented idiomatic per-layer/per-frame arena reset pattern in `docs/guide/perf.md` verified under `BLOOD_RT_SCRUB=1 BLOOD_RT_NOCACHE=1` and `@budget(max_heap_allocs: 0)` in steady state.

- [ ] **Reduce `std.tasks.PoolTasks` worker-parking overhead**
  - *Odin strength:* Predictable, low-overhead data-parallel worker pools with minimal spin/park tax on sub-millisecond chunks.
  - *Observed gap (`0.0.19`):* Loaded 8T slicer profiles showed `82.6%` of wait samples in `__ulock_wait` from aggressive worker parking on short parallel stages.
  - *Acceptance:* Add bounded spin-before-park or adaptive wake tuning measured with `blood profile --release --sample` on mixed short/long fan-out benchmarks (wall time + IPC + CPU wakeups).

- [ ] **Expand `@derive(std.SoA)` & predictable layout controls for hot kernels**
  - *Odin strength:* `#soa[]T` / `#soa[N]T`, explicit packing/alignment, and trivial array-of-struct vs struct-of-array switching.
  - *Work:* Building on `std/soa.blood`, close ergonomics gaps for bulk `reserve`/`clear`/resize, slice-narrowed hot loops over `SoA.View`, and compiler-verified struct-size/cache-line assertions (`@assert_size` / `@align` ergonomics matching Odin's `size_of`/`align_of` discipline).
  - *Acceptance:* Packing/AoS→SoA refactors work cleanly without handwritten parallel-`Vec` boilerplate, with generated code matching hand-packed structs in instruction count and RSS.

- [ ] **First-class SIMD / vector math ergonomics & ARM64 lowering**
  - *Odin strength:* Built-in array programming (`[4]f32`, swizzles, vectorized ops) lowers straight to NEON/SSE.
  - *Work:* Ensure small fixed-size vector ops (and `std.simd` / `pkg/math`) lower reliably to NEON/dotprod on Apple Silicon and x86-64-v3 without manual intrinsics or scalarized fallbacks.
  - *Acceptance:* Add codegen parity tests checking expected SIMD instructions on hot math kernels.

---

## P1 — Diagnostics, `blood lint` Accuracy & Stdlib Polish

- [ ] **Fix `blood lint` false positives discovered on real apps**
  - `while_push_grow`: recognize guarded pre-reserves (`if v.len() < n { v.reserve(n - v.len()) }`) immediately preceding `while v.len() < n { v.push(...) }`, not only unconditional `reserve`.
  - `unwired_export`: verify reachability from binary entry points (`main()`) and CLI handlers cleanly so wired library exports are not flagged as dead.
  - *Acceptance:* Regression tests in `compiler/lint/` and `compiler/drive/lint/`.

- [ ] **Close small stdlib ergonomics gaps**
  - Fill/resize helper for `Copy` elements in `std.Vec<T>` (replaces repetitive `while v.len() < n { v.push(val) }` scratch-grow loops throughout user code).
  - Verify `std.sys.Stdio.println` (line-oriented write matching `eprintln`) exists or document the canonical line-write helper.
  - Make `Vec.slice_mut` ergonomics obvious directly on mutable `Vec` and borrowed slices (avoiding non-obvious `std.Vec.slice_mut(mut v, lo, hi)` workarounds).
  - *Acceptance:* Minimal stdlib APIs covered by `std/` tests and synced with `blood guide std` / `compiler/drive/skill_drift_tests.blood`.

---

## P2 — Interop, Tooling & Production Confidence

- [ ] **Zero-copy C / Metal / GPU buffer interop polish**
  - *Odin strength:* Calling C, Objective-C, Metal, and native OS APIs takes minimal boilerplate and zero accidental copies.
  - *Work:* Tighten ergonomics and diagnostics across `@ptr`, `pkg/objc`, `pkg/gpu`, and `pkg/shader` so passing packed Blood buffers/slices into native GPU and C APIs is zero-copy, bounds-checked at the boundary, and well-documented.
  - *Acceptance:* End-to-end zero-copy buffer example (Blood slice → native Metal/GPU compute or render → readback) with allocation check (`0` extra copies).

- [x] **macOS `pkg/ui` native window-chrome parity with Windows (`performZoom:`, `performMiniaturize:`, titlebar drag) & per-node cursors**
  - *Observed gap (while porting `hw_slicer`):* Windows exposed `blood_win_set_titlebar(...)` (`pkg/ui/win/ui_win.h:312-320`), whereas `pkg/ui/mac/shell_mac.m` had no `performWindowDragWithEvent`, `performZoom:`, or `performMiniaturize:` APIs, triggered `Warning: Window move completed without beginning` on custom header drags, and had no per-node cursor API.
  - *Implemented on branch `feat/macos-window-chrome` (`dc6ba2fde` → `cc1892ca8`):* Added `MacChromeHost` sidecar (`blood_mac_window_zoom`/`minimize`/`restore`/`begin_move`/`window_state`/`titlebar_inset`/`set_titlebar`, keeping the pinned 59-symbol `WindowHost` ABI untouched), ergonomic `Window.*` wrappers, `DragEvent.mods`, and per-node `View.cursor` / confirmed `FrameData.cursors` / `Scene.cursor` (`@budget(max_heap_allocs: 0)`) with automatic `Runner` / `ui.run` / `live_relayout` cursor sync and drag-capture cursor lock.
  - *Remaining follow-up:* Optional `Cmds.minimize()` / `Cmds.zoom()` sugar on `ui.Cmds` if needed by apps that don't hold `Window` directly, and `InputKind.Resize` if needed beyond `Shell.on_change`.

- [ ] **Bounded-memory & concurrency-capped `blood test` runner (`--jobs N` + arena release between cohorts)**
  - *Observed issue:* Running `blood test pkg/ui/` (2,100+ tests) in a single process peaked at `15.3 GB` RSS and drove macOS swap to `90%+`, stalling the whole machine when other sessions were open.
  - *Work:* Add explicit worker concurrency capping (`--jobs N` / `BLOOD_TEST_JOBS`) and release/shrink compiler and cohort arenas between test batches so full-package runs stay within a bounded memory ceiling (`<= 2–3 GB` RSS).
  - *Acceptance:* Running full `blood test pkg/ui/` stays below `3 GB` peak RSS without requiring an external batching wrapper.

- [ ] **Expose Odin-style compile-time / build inspection directly in `blood profile` & `blood show`**
  - *Odin strength:* Easy to reason about exact generated code, struct padding, and inlining.
  - *Work:* Make struct layout (size, align, padding bytes, field offsets), LLVM/M-series asm/IR snippets, and inline/trap reasons one-command lookups in `blood show` / `blood profile`.
  - *Acceptance:* Running `blood show --layout pkg.Struct` (or equivalent canonical flag) prints exact size, alignment, and padding without manual IR reading.

- [ ] **Deterministic build & parity discipline for the M-series backend**
  - *Goal:* As `feat/m-series-native-backend` matures, gate it on bit-identical runtime hashes and Apple Silicon instruction/cycle wins against LLVM on real workloads (including `blood_slice` / `1brc` / compute kernels).
  - *Acceptance:* CI/bench parity check matching LLVM outputs with measured compile-time and runtime deltas.
