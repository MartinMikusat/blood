# Performance and Profiling

Measure first: same machine, one change, old and new runs interleaved.

## Which tool

| Question | Command |
|---|---|
| Which `blood` stage is slow? | `--self-profile` (`--self-profile-json`, `--self-profile-trace FILE`) |
| Where does time go? | `blood profile ENTRY --lines`; `--callers SUBSTR` |
| What asm does it emit? | `blood profile ENTRY --fn SUBSTR --asm` |
| What allocates / stays live? | `blood profile ENTRY --alloc`, `--heap-live` |
| Which traps/spills remain? | `blood profile ENTRY --static`; `--prove` counts pre-LLVM checks |
| PGO hot counts? | `blood profile --profdata PATH` |
| Capture runtime trace / hitches? | `BLOOD_TRACE_OUT=out.btr` (`std.perf.trace` or `--trace-instrument`) |
| Inspect a `.btr` capture? | `blood profile --trace-file out.btr` (`--json`, `--perfetto FILE`, `--folded FILE`) |
| Did it regress? | `--save TAG`, then `--compare TAG` (exits 2 on rise) |
| Compare two binaries? | `--against CMD` (paired runs, `--runs` even, >= 6) |

`blood profile` checks stdout across runs (`--no-checksum` skips it). In code: `std.perf.now_ns()`, `heap_allocs()`, `heap_bytes()`, `buffer_copies()`, and `x.black_box()`.

## Runtime tracing

- **`std.perf.trace`:** capability-free hot path: `Site.intern`, `Span.{begin,begin_site,begin_flow,begin_deadline,end,end_with}`, `event`/`event_with`, `flow_{start,step,end}`, `interval`, `counter`, `flush`. `start_to_path`/`stop` (`needs { std.sys.Fs }`) control capture programmatically.
- **Env knobs:** `BLOOD_TRACE_OUT=PATH` enables lock-free per-thread rings and flushes on exit, fatal trap, or crash signal; `BLOOD_TRACE_HITCH_MS=N` sets the deadline-hitch dump threshold (default 100 ms, 30 s cooldown); `BLOOD_TRACE_SIGNPOST=1` mirrors `pkg/ui` Metal frames to Apple `os_signpost`.
- **Compiler tracing:** `blood build --trace-instrument` and `blood run --trace-instrument` (macOS/Linux executables) instrument post-inlining, skip small leaves/`std.rt`, and embed a discardable auto-catalog (no DWARF/`dladdr`). `log.TraceBridge(min_level)` mirrors `std.Log` spans and warn/error events into `std.perf.trace`.

## Benchmarks

`blood bench [-k SUBSTR] [--samples N] [--hw] [--save TAG] [--compare REF]` runs public `bench_*` functions (`mut b: std.perf.Bencher` -> `u64`, no `needs`, `fails`, `requires`, or type params; any matched `needs` exits 1 with `unsupported_service_needs`):

```blood
pub fn bench_sum(mut b: std.perf.Bencher) -> u64 {
    let acc: u64 = 0u64
    while b.step() {
        acc = acc.wrapping_add(1u64)
    }
    acc
}
```

- Release builds keep overflow checks; compare against rivals that do too (`rustc -O -C overflow-checks=yes`) on the same CPU.
- Try `--lto thin` (`ld.lld` on Linux), `--opt 3`, or `--pgo generate` -> `--pgo use=merged.profdata`.
- `BLOOD_THREADS` (`1..=4096`) sets `PoolTasks` width up to `Tasks.carrier_limit()`, `BLOOD_JOBS` compiler workers, `BLOOD_OBJ_CACHE=0` disables object cache, `BLOOD_CPU` picks target CPU (`native`, `generic`, or Clang name; defaults `x86-64-v3` / `apple-m1`).
- Check hot-path allocations by warming up, then verifying `heap_allocs()` and `buffer_copies()` stay flat.

## Budgets and overflow

- `@budget(max_steps: .., max_heap_allocs: .., max_buffer_copies: ..)`: compile error in `const`, runtime trap in `fn` (`step_budget_exceeded`, `heap_budget_exceeded`, `buffer_copy_budget_exceeded`). Budgets block inlining; place on private test wrappers.
- `@overflow(wrap)` wraps `+`, `-`, `*`, unary `-`, and masks shifts (`MIN / -1`, `MIN % -1` still trap). `@overflow(trap)` is default.

## Hints, SIMD, layout

- `@inline` hints, `@inline(always)` forces, `@inline(never)` keeps out of line. Split `@inline` fast paths from `@cold` slow paths (never both on one fn).
- SIMD: `std.simd.*.load_slice`/`store_slice`. On x86-64-v3 prefer two `u8x32` + `boolx32.bitmask()` over `u8x64`; check `pdep`/`pext` on Zen 1/2.
- Parallelism: `std.tasks.par_for_chunks_mut`, `par_map_dynamic`; pad cross-thread atomics with `@align(128)` or `std.sync.CachePadded<T>`.
- `@derive(Eq, Ord)` compares tags first; `@derive(std.SoA)` splits struct fields into separate `Vec`s.

## Avoiding hidden clones and copies

- Borrow with `v[i]`/`v.get_view(i)` (`std.Vec.get` and `std.json.Value.get` clone; `std.buf.get` borrows and traps `bounds_check`).
- Byte keys: `Map<Vec<u8>, V>` + `m.index_of_slice(data[a..b])?`; `std.SecureMap<Vec<u8>, V>` for untrusted keys.
- Reuse buffers (`clear`/`truncate(0)` keep cap; `with_capacity`, `reserve`). Hot output: `std.bytes.Bytes` (`push_bytes`, `write_spare`). Take `let b: [u8] = s` once instead of repeated `s.byte(i)`.
- Avoid `Vec.remove(0)` in loops (`VecDeque.pop_front`, cursor, or `for x in move v`). Replace loop scans with `Map`/`Set`, sort once, and move large buffers.

## Files and sockets

- `std.sys.Poll` uses `epoll`/`kqueue`/`WSAPoll`; on Linux fall back from blocked `std.sys.Uring.open` to `Poll`. `std.sys.Net.connect_start` is non-blocking.
- `std.os.SyncMode.Stable` requests full flush; `.Ordered` is faster and preserves write order on macOS.
- `mmap_ro_os`/`mmap_ro_fd` are for immutable files; `mmap_shm_ro_fd` for externally mutated mappings.
- `std.sys.caps_snapshot()` (`needs { std.sys.Caps }`) probes live kernel features rather than version numbers.

See also: `blood guide ownership`, `blood guide traps`, `blood guide std`
