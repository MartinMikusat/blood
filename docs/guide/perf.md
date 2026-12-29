# Performance and Profiling

Measure first: same machine, one change, interleaved old/new runs.

## Which tool

| Question | Command |
|---|---|
| Which `blood` stage is slow? | `--self-profile` (`--self-profile-json`, `--self-profile-trace FILE`) |
| Where does time go? | `blood profile ENTRY --lines`; `--callers SUBSTR` |
| What asm does it emit? | `blood profile ENTRY --fn SUBSTR --asm` |
| What allocates / stays live? | `blood profile ENTRY --alloc`, `--heap-live` |
| Which traps/spills remain? | `blood profile ENTRY --static`; `--prove` counts pre-LLVM checks |
| PGO hot counts? | `blood profile --profdata PATH` |
| Capture trace / hitches? | `BLOOD_TRACE_OUT=out.btr`/`.btrm`, `std.perf.trace`, or `--trace-instrument` |
| Inspect a trace? | `blood profile --trace-file PATH` (`--json`, `--perfetto PATH`, `--folded PATH`, `--ndjson PATH`, `--compare BASE`) |
| Did it regress? | `--save TAG`, then `--compare TAG` (exits 2 on rise) |
| Compare two binaries? | `--against CMD` (paired runs, `--runs` even, >= 6) |

`blood profile` checks stdout (`--no-checksum` skips). Code: `std.perf.now_ns()`, `heap_allocs()`, `heap_bytes()`, `buffer_copies()`, `x.black_box()`.

## Runtime tracing

- **`std.perf.trace`:** `Site.{intern,none}`, `*_site` helpers, `Span.{begin,begin_site,begin_flow,begin_deadline,end,end_with}`, `Flow.{start,step,end,span}`, `event`/`event_with`, `flow_{start,step,end}`, `interval`, `counter`, `flush`. `HitchMetrics`/`hitch_metrics()`, `set_refresh_period_ns`, `Watchdog.{start,stop}`, `watchdog_{heartbeat,pause,resume}`. `start_to_path`/`stop` (`needs { std.sys.Fs }`) toggle capture.
- **Env knobs:** `BLOOD_TRACE_OUT=out.btr` snapshots on exit/hitch/crash; `out.btrm` is a `MAP_SHARED` live ring surviving `SIGKILL` (live-owned: `out.<pid>.btrm`). `BLOOD_TRACE_HITCH_MS=N` hitch dump threshold (default 100 ms, 30 s cooldown); `BLOOD_TRACE_MIN_US=N` drops auto spans under N µs (default 100; `0` = all); `BLOOD_TRACE_SIGNPOST=1` mirrors Metal frames to `os_signpost`.
- **Compiler tracing:** `--trace-instrument` (`build`/`run`, macOS/Linux) adds post-inlining hooks, skips small leaves/`std.rt`, embeds a discardable catalog (no DWARF/`dladdr`).
- **Inspect traces:** `blood profile --trace-file PATH` renders TTY, `--json`, `--perfetto`/`--folded`/`--ndjson` PATH, or `--compare BASE`; auto-detects `.btr`/`.btrm`; shows `WATCHDOG FREEZES:`, WWDC Hitch Time Ratio (`ms/s`), `std.tasks` causal flows, thread/category/crash summaries. Bridges: `log.TraceBridge(min_level)` (`pkg/log`) mirrors spans + `min_event_level` events; `otel.btr_to_otel` (`pkg/otel`) exports.

## Benchmarks

`blood bench [-k SUBSTR] [--samples N] [--hw] [--save TAG] [--compare REF]` runs public `bench_*` (`mut b: std.perf.Bencher` -> `u64`, no `needs`/`fails`/`requires`/type params; matched `needs` exits 1 `unsupported_service_needs`):

```blood
pub fn bench_sum(mut b: std.perf.Bencher) -> u64 {
    let acc: u64 = 0u64
    while b.step() {
        acc = acc.wrapping_add(1u64)
    }
    acc
}
```

- Release builds keep overflow checks; use rivals that do (`rustc -O -C overflow-checks=yes`), same CPU.
- Try `--lto thin` (`ld.lld` on Linux), `--opt 3`, or `--pgo generate` -> `--pgo use=merged.profdata`.
- `BLOOD_THREADS` (`1..=4096`) sets `PoolTasks` width (to `Tasks.carrier_limit()`), `BLOOD_JOBS` workers, `BLOOD_OBJ_CACHE=0` off, `BLOOD_CPU` target (`native`/`generic`/Clang name; default `x86-64-v3`/`apple-m1`).
- Warm up; check `heap_allocs()`/`buffer_copies()` stay flat.

## Budgets and overflow

- `@budget(max_steps: .., max_heap_allocs: .., max_buffer_copies: ..)`: error in `const`, trap in `fn` (`step_budget_exceeded`, `heap_budget_exceeded`, `buffer_copy_budget_exceeded`). Blocks inlining; use private wrappers.
- `@overflow(wrap)` wraps `+`/`-`/`*`/unary `-`, masks shifts (`MIN / -1`, `MIN % -1` still trap). `@overflow(trap)` default.

## Hints, SIMD, layout

- `@inline` hints, `@inline(always)` forces, `@inline(never)` stays out. Split fast paths from `@cold` slow paths (never both).
- SIMD: `std.simd.*.load_slice`/`store_slice`. On x86-64-v3 prefer two `u8x32` + `boolx32.bitmask()` over `u8x64`; check `pdep`/`pext` (Zen 1/2).
- Parallelism: `std.tasks.par_for_chunks_mut`/`par_map_dynamic`; pad atomics with `@align(128)`/`std.sync.CachePadded<T>`.
- `@derive(Eq, Ord)` compares tags first; `@derive(std.SoA)` splits fields into `Vec`s.

## Avoiding hidden clones and copies

- Borrow with `v[i]`/`v.get_view(i)` (`Vec.get`/`json.Value.get` clone; `buf.get` borrows, traps `bounds_check`).
- Byte keys: `Map<Vec<u8>, V>` + `m.index_of_slice(data[a..b])?`; `std.SecureMap<Vec<u8>, V>` for untrusted keys.
- Reuse buffers (`clear`/`truncate(0)` keep cap; `with_capacity`/`reserve`). Hot output: `std.bytes.Bytes` (`push_bytes`/`write_spare`). Bind `let b: [u8] = s` once, not per byte.
- Avoid `Vec.remove(0)` in loops (`VecDeque.pop_front`/cursor/`for x in move v`). Use `Map`/`Set` for scans; sort once, move large buffers.

## Files and sockets

- `std.sys.Poll` (`epoll`/`kqueue`/`WSAPoll`); Linux: fall back from blocked `Uring.open` to `Poll`. `Net.connect_start` is non-blocking.
- `SyncMode.Stable` flushes fully; `.Ordered` is faster, keeps write order (macOS).
- `mmap_ro_os`/`mmap_ro_fd` for immutable files; `mmap_shm_ro_fd` for externally mutated ones.
- `std.sys.caps_snapshot()` (`needs { std.sys.Caps }`) probes live kernel features, not versions.

See also: `blood guide ownership`, `blood guide traps`, `blood guide std`
