# Kavun Benchmark Report

Comparison of embeddable scripting engines for Go, focused on repeated execution of pre-compiled scripts.
Compilation cost is excluded from measurements.

## Host

| Field | Value |
|-------|-------|
| OS | darwin |
| Arch | arm64 |
| CPU | Apple M5 Pro |
| Logical CPUs | 18 |
| GOMAXPROCS | 18 |
| Total memory | 24.00 GB |
| Go version | go1.27.4 |
| Run at (UTC) | 2026-12-02T12:28:33Z |

## Summary

Primary ranking metric: each engine's time on a task divided by the fastest engine's time on that task.
Lower is better; 1.00× means "fastest on every task".

Missing-task penalty: ratio = (worst observed ratio on the task) × 2.00, rank = last + 1.

| Rank | Engine | CPU geomean | Avg rank | Worst ratio | Wins | Mem geomean | Tasks run | Missing |
|------|--------|-------------|----------|-------------|------|-------------|-----------|---------|
| 1 | kavun | 1.12× | 1.56 | 1.65× | 5 | 1.04× | 9 | 0 |
| 2 | golua | 1.29× | 3.00 | 1.71× | 1 | 73.75× | 9 | 0 |
| 3 | gopherlua | 1.33× | 2.78 | 2.68× | 2 | 52.79× | 9 | 0 |
| 4 | starlark | 1.83× | 4.11 | 3.51× | 1 | 50.97× | 9 | 0 |
| 5 | tengo | 3.02× | 4.44 | 37.34× | 0 | 380.26× | 9 | 0 |
| 6 | goja | 4.00× | 6.11 | 9.59× | 0 | 91.44× | 9 | 0 |
| 7 | risor | 5.51× | 6.00 | 152.06× | 0 | 1001.67× | 9 | 0 |

## Per-task results

### fib

_Naive recursive Fibonacci(25). Stresses function-call overhead and recursion._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | kavun | 6.98 ms | 104 B | 3 | 1.00× |
| 2 | tengo | 7.55 ms | 2.51 MB | 317814 | 1.08× |
| 3 | golua | 8.17 ms | 2.42 MB | 317817 | 1.17× |
| 4 | gopherlua | 8.84 ms | 10.52 KB | 42 | 1.27× |
| 5 | goja | 13.70 ms | 7.95 KB | 392 | 1.96× |
| 6 | risor | 15.62 ms | 4.01 MB | 243204 | 2.24× |
| 7 | starlark | 16.50 ms | 18.53 MB | 242828 | 2.36× |

### fib_tail

_Tail-recursion-shaped Fibonacci(20) with accumulator. Stresses function-call overhead at linear depth._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | kavun | 673 ns | 104 B | 3 | 1.00× |
| 2 | golua | 889 ns | 544 B | 47 | 1.32× |
| 3 | gopherlua | 1.21 µs | 2.89 KB | 12 | 1.79× |
| 4 | goja | 2.17 µs | 5.06 KB | 23 | 3.23× |
| 5 | starlark | 2.36 µs | 5.10 KB | 58 | 3.51× |
| 6 | tengo | 8.29 µs | 88.48 KB | 44 | 12.31× |
| 7 | risor | 27.81 µs | 309.24 KB | 74 | 41.30× |

### loop_sum

_Sum of integers 1..10000. Stresses loops and integer arithmetic._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | gopherlua | 124.21 µs | 234.98 KB | 938 | 1.00× |
| 2 | kavun | 164.77 µs | 104 B | 3 | 1.33× |
| 3 | golua | 172.77 µs | 234.54 KB | 30006 | 1.39× |
| 4 | starlark | 197.19 µs | 992 B | 17 | 1.59× |
| 5 | tengo | 299.37 µs | 244.44 KB | 20006 | 2.41× |
| 6 | risor | 409.21 µs | 615.82 KB | 19762 | 3.29× |
| 7 | goja | 1.19 ms | 1.07 MB | 39729 | 9.59× |

### sum_pow

_Sum of squares 1..9999 in a tight loop. Stresses loops plus integer multiplication._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | gopherlua | 174.06 µs | 313.06 KB | 1250 | 1.00× |
| 2 | kavun | 195.04 µs | 104 B | 3 | 1.12× |
| 3 | golua | 227.76 µs | 312.63 KB | 40002 | 1.31× |
| 4 | tengo | 380.69 µs | 322.53 KB | 30002 | 2.19× |
| 5 | risor | 506.73 µs | 772.02 KB | 29758 | 2.91× |
| 6 | starlark | 590.86 µs | 1018.26 KB | 40709 | 3.39× |
| 7 | goja | 1.40 ms | 1.14 MB | 49723 | 8.07× |

### closure_counter

_Closure that increments a captured counter, called 1000 times._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | kavun | 31.66 µs | 168 B | 6 | 1.00× |
| 2 | golua | 39.07 µs | 23.69 KB | 3011 | 1.23× |
| 3 | gopherlua | 42.51 µs | 23.35 KB | 94 | 1.34× |
| 4 | tengo | 51.19 µs | 103.92 KB | 2010 | 1.62× |
| 5 | starlark | 75.31 µs | 63.77 KB | 1026 | 2.38× |
| 6 | risor | 94.62 µs | 331.79 KB | 1542 | 2.99× |
| 7 | goja | 137.39 µs | 107.15 KB | 3514 | 4.34× |

### string_concat

_Build a string of 200 characters via repeated concatenation; return its length._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | starlark | 8.87 µs | 25.07 KB | 417 | 1.00× |
| 2 | gopherlua | 9.60 µs | 27.98 KB | 413 | 1.08× |
| 3 | kavun | 14.63 µs | 24.19 KB | 401 | 1.65× |
| 4 | golua | 15.20 µs | 39.85 KB | 1403 | 1.71× |
| 5 | tengo | 20.05 µs | 120.13 KB | 606 | 2.26× |
| 6 | goja | 23.06 µs | 27.94 KB | 637 | 2.60× |
| 7 | risor | 38.12 µs | 333.36 KB | 438 | 4.30× |

### string_repeat

_Build a string of 200 'x' characters using the language's idiomatic repeat builtin; return its length._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | golua | 179 ns | 400 B | 8 | 1.00× |
| 2 | kavun | 195 ns | 320 B | 4 | 1.09× |
| 3 | starlark | 283 ns | 1.05 KB | 16 | 1.58× |
| 4 | gopherlua | 478 ns | 2.93 KB | 11 | 2.68× |
| 5 | goja | 794 ns | 416 B | 8 | 4.45× |
| 6 | tengo | 6.67 µs | 88.48 KB | 10 | 37.34× |
| 7 | risor | 27.16 µs | 307.85 KB | 42 | 152.06× |

### str_contains

_1000 substring searches over a 1000-char haystack, alternating an 8-char hit and miss needle. Stresses substring search._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | kavun | 234.80 µs | 1.12 KB | 5 | 1.00× |
| 2 | starlark | 258.18 µs | 2.12 KB | 22 | 1.10× |
| 3 | tengo | 295.14 µs | 140.03 KB | 3507 | 1.26× |
| 4 | risor | 305.08 µs | 355.80 KB | 2035 | 1.30× |
| 5 | gopherlua | 336.06 µs | 28.09 KB | 1077 | 1.43× |
| 6 | golua | 345.68 µs | 63.69 KB | 6008 | 1.47× |
| 7 | goja | 433.32 µs | 134.12 KB | 6502 | 1.85× |

### array_dot

_Pre-allocate two 500-element arrays, fill via indexed loops, then compute the integer dot product via an indexed loop._

| Rank | Engine | ns/op | B/op | allocs/op | vs best |
|------|--------|-------|------|-----------|---------|
| 1 | kavun | 38.05 µs | 24.32 KB | 13 | 1.00× |
| 2 | gopherlua | 39.85 µs | 67.23 KB | 135 | 1.05× |
| 3 | golua | 44.27 µs | 72.27 KB | 4527 | 1.16× |
| 4 | starlark | 46.63 µs | 17.25 KB | 28 | 1.23× |
| 5 | tengo | 65.63 µs | 152.34 KB | 3527 | 1.73× |
| 6 | risor | 79.16 µs | 352.83 KB | 1890 | 2.08× |
| 7 | goja | 220.00 µs | 135.65 KB | 5160 | 5.78× |

