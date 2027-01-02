# Stage 0 Baseline: Lyr Store & Worker Redesign

Date: 2027-01-02  
Base repo commit: `24a3a9e` (code at `b50de9d`)  
Lyren compiler (`build/fresh/lyren`): `e58c17e9ab5ec1ab61262d0492ff11ea20e5309c249e23c7142cf8fd1fc14731` (2027-01-02T22:21:45+09:00)  
C++ reference (`.vendor/pluplu/pluplu`): `bc3f25c`, built via `.vendor/pluplu/Makefile` (`FTLC -std=c++23 -O3`)  
Host CPU: AMD Ryzen 5 5500 (6 cores / 12 threads, L1d 32 KiB/core, L2 512 KiB/core, L3 16 MiB)  
Perf tool: `.vendor/tools/usr/lib/linux-tools-5.15.0-217/perf`

## Fixed Inputs

| Role | File | Size | SHA-256 |
|---|---|---:|---|
| Large target (matches report ~0.60s C++) | `/home/wogikaze/.cache/aitp-bench/tests/std.ndjson` | 668 MiB (699 MB) | `8eb5251da0805458e36a54e08f2f44404dbe969809aa1dee4bdb1029c7bd1b59` |
| Large target (secondary, fast iteration) | `/home/wogikaze/.cache/aitp-bench/tests/init.ndjson` | 379 MiB (397 MB) | `08ba5bcf28eed731b5861392c6e13b1a35f1ffef94d1f1872230b3f895636883` |
| Read-only phase isolate | `init.ndjson` with `--read-only` | 379 MiB | `08ba5bcf28eed731b5861392c6e13b1a35f1ffef94d1f1872230b3f895636883` |
| Check-heavy (single-threaded kernel) | `.vendor/arena/good/perf/grind-field-kernel-cancel.ndjson` | 150 KiB | `624040b96ec59b82fc3025d5a5b718ad8404bbca4cde76350d9a5e260d9d64ed` |
| General-reader fallback (`PLU_READER=general`) | `/home/wogikaze/.cache/aitp-bench/tests/reachability.ndjson` | 19 MiB | `31d06d90f2cd6037bb03f98c771304b0530132be514ea1c63b31f3c975fda065` |

## Correctness Baseline

- `./tasks test`: all 8 suites pass (`machine`, `proc`, `options`, `base`, `bignum`, `sha256`, `level`, `native`).
- `./build/mutations`: 13 mutations and controls, 0 failed checks.
- `./build/arena`: 497 cases, 0 differences vs C++ `bc3f25c`.
- **Bug found in Stage 0**: `PLU_READER=general ./build/pluplu -j 8 reachability.ndjson` exited 1 (rejected valid input) because `par_read_bytes` ran without checking `gv_g_general_only` and injected binary markers rejected by `worker_parse_general`. Fixed immediately in Stage 0.

## End-to-End Wall-Clock Baseline (`build/wall`, 10 alternating trials after warmup, `-j 8`)

| Input | C++ min / median / max (ms) | Lyr min / median / max (ms) | Lyr / C++ (median) | Target (< 2.00x) |
|---|---:|---:|---:|---:|
| `std.ndjson` (`-j 8`) | 612.4 / **618.7** / 643.1 | 2037.7 / **2118.8** / 2140.6 | **3.42x** | < 1237 ms |
| `init.ndjson` (`-j 8`) | 380.3 / **389.8** / 437.9 | 1177.7 / **1229.5** / 1290.6 | **3.15x** | < 779 ms |

### Phase Breakdown (`-v -j 8` + `--read-only -j 8`, warm cache)

- `init.ndjson -j 8`:
  - C++: read ~0.080s (`--read-only` 0.08s, 224 MiB RSS), check ~0.300s, total ~0.38s
  - Lyr: total read (`par_read_bytes` + `read_export`) ~0.64s (`--read-only` 0.64s, 847 MiB RSS), check ~0.62s, total ~1.23s
  - Note: `par_read_bytes` runs in `entry.lyr` before `plu_prepare` records `begun`, so `tell_times`'s "read after 0.45s" omits ~0.12–0.19s of `par_read_bytes` + teardown.
- `std.ndjson -j 8`:
  - C++: read ~0.130s, check ~0.480s, total ~0.619s
  - Lyr: `read_export` ~0.76s (+ ~0.22s `par_read_bytes`/teardown = ~0.98s), check ~1.13s, total ~2.12s

## Hardware Counters & RSS (`perf stat`, `/usr/bin/time -f`, 1 run each)

| Input & Threads | Impl | Elapsed (s) | Max RSS (KiB) | instructions:u | cycles:u | branches:u | branch-misses:u | cache-misses:u |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| `init.ndjson -j 1` | C++ | 1.90 | 282,088 | 14,509M | 7,295M | 1,756M | 51.5M (2.93%) | 49.3M |
| `init.ndjson -j 1` | Lyr | 3.87 | 788,968 | 32,519M (2.24x) | 14,775M (2.03x) | 5,851M | 77.1M (1.32%) | 87.9M |
| `init.ndjson -j 8` | C++ | 0.39 | 553,920 | 15,333M | 10,529M | 1,854M | 55.5M (2.99%) | 58.3M |
| `init.ndjson -j 8` | Lyr | 1.19 | 842,660 | 33,583M (2.19x) | 21,141M (2.01x) | 6,188M | 88.5M (1.43%) | 103.4M |
| `std.ndjson -j 1` | C++ | 3.21 | 474,300 | 23,581M | 11,973M | 2,933M | 85.5M (2.91%) | 83.0M |
| `std.ndjson -j 1` | Lyr | 6.95 | 1,378,764 | 64,879M (2.75x) | 26,614M (2.22x) | 11,632M | 126.4M (1.09%) | 145.2M |
| `std.ndjson -j 8` | C++ | 0.67 | 781,044 | 24,507M | 17,354M | 3,047M | 91.8M (3.01%) | 98.0M |
| `std.ndjson -j 8` | Lyr | 2.08 | 1,422,336 | 66,207M (2.70x) | 38,489M (2.22x) | 12,027M | 148.5M (1.23%) | 173.5M |
| `grind -j 1` | C++ | 0.18 | 49,468 | 1,841M | 711M | 206M | 0.76M (0.37%) | 4.2M |
| `grind -j 1` | Lyr | 0.23 | 62,424 | 2,798M (1.52x) | 911M (1.28x) | 512M | 1.30M (0.25%) | 5.4M |

## Function-Level Profile & Targeted Machine Code (`init.ndjson -j 8`, `build/functions/named`)

### Full Run (`cycles:u`, ~21.3B total cycles across 8 threads)

1. `m79_fn_27` (`near_place` in `src/fk_intern.lyr`): **7.96%**
2. `p61_5_fkc_loose_lookup_val` (`src/fk_cache.lyr`): **6.20%**
3. `m60_fn_252` (tight loop in `src/fast_whnf.lyr`): **3.04%**
4. `m75_fn_232` + `p75_10_fk_check_arg` (`src/fast_tc.lyr`): **5.70%**
5. `m105` (`src/par_read.lyr`): **~5.5%** across 8 threads
6. `m69` (`src/reader_1.lyr` open-row finishing): **~4.0%** of total cycles = **~0.85B cycles on 1 serial thread (~0.24s wall)**
7. `p13_2_ro_node_wab` (1.89%) + `p13_2_ro_node_wa` (1.42%) = **3.31%** self cycles (plus call overhead at every call site):
   - Confirmed in `objdump -d`: both remain out-of-line calls, check `m.shared`, dereference `m.ro` (`arc`), load `nodes.ptr`/`nodes.len`, check `i < 0xfffffffe` and `i + k < len` on every single access.
8. Virtual-memory loads/stores in workers:
   - `m13_fn_49` (`ld64_shared`): **1.89%** — triggered on every worker read of frozen `ro_store` addresses (`64 .. 0x100000040`) because worker `m.w_base = 0x100000040` causes `near < vec.len m.w` to fail, falling through `ld64_slow` -> `ld64_shared` -> inline CoW slot checks -> `m.pt` check -> `m.ro` dereference -> dual bounds check.
   - `p13_2_ld64` (1.07%) + `p13_2_ld32` (0.96%) + `p13_3_st32` (0.58%) = **2.61%** (total VM load/store **~4.50%**).
9. `p52_3_val_get_u32` (1.69%) + `p52_2_val_get_wa` (0.72%) + `p52_5_val_put_2` (0.40%) + `p52_3_val_get_u64` (0.38%) = **3.19%** (`src/fk_val.lyr`).
10. `p61_2_fkc_named_get` (1.65%) + `m61_fn_32` (1.07%) + `m61_fn_28` (0.91%) (`src/fk_cache.lyr`).

### Read-Only Run (`init.ndjson --read-only -j 8`, 0.64s wall vs 0.08s C++, 3.04B cycles)

- `par_read.lyr` (`m105`): ~42% of read cycles (~1.28B across 8 threads)
- `reader_1.lyr` (`m69` open-row finish + `copy_in`): ~38% of read cycles (~1.15B on 1 thread)
- Remaining ~20% + ~150 ms kernel page faults: merging 8 per-worker `nodes` + `rest` vecs into `m.nodes` + `m.t`, plus serial `worker_parse` on remaining declarations/names/levels (847 MiB RSS vs 224 MiB C++).
