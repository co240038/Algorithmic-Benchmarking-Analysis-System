# Algorithmic Benchmarking Analysis System

A C++17 command-line project for comparing classic sorting and searching
algorithms on reproducible integer datasets. It records elapsed time alongside
instrumented operation counts, checks results for correctness, and writes
machine-readable CSV files.

## What is implemented

**Sorting**

- Bubble sort, with an early exit when a pass makes no swaps
- Selection sort
- Insertion sort
- Shell sort, using a halving gap sequence
- Merge sort
- Counting sort
- Bucket sort, sorting values within each bucket with insertion sort

**Searching**

- Linear search
- Binary search, with a checked wrapper that rejects inputs that are not sorted
  in ascending order. The benchmark times the binary-search core separately
  after checking the dataset once.

Sorts operate in ascending order on integer values in the configured inclusive
range `[0, 100000]`. Binary search runs only when a dataset passes an ascending
order precheck; datasets that fail are reported as rejected.

## Writing your sort

Each sorting implementation lives in `sorts/<name>_sort.cpp` and defines its
function in the form `void yourSort(std::vector<int>& values, Metrics& metrics)`.
Sort in place and use the shared `Metrics` helpers for data comparisons,
writes, swaps, and auxiliary-memory accounting; their counting conventions
are documented in `metrics.h`. The benchmark registry is explicit, so a new
algorithm also needs a declaration in `sorts.h`, a registry entry in
`benchmark.cpp`, and its name added to the supported list in `build.ps1`.

## Benchmark methodology

The default suite uses input sizes `100`, `1000`, `10000`, and `100000`, and
three distributions: random, sorted, and reverse sorted. A fixed `mt19937`
seed (`2026`, combined with the input size) makes generated datasets
repeatable. The optional extended suite adds sizes `0`, `1`, `2`, `3`, and
`10`, plus nearly-sorted, all-equal, few-unique, alternating, organ-pipe,
sawtooth, and skewed distributions.

For each sort and dataset, the benchmark sorts a fresh copy and validates both
ascending order and preservation of the input multiset. It runs 15 trials for
sizes up to 1000 and 3 trials for larger sizes; the CSV reports the median,
minimum, and maximum trial time.

Search cases cover best, average, and worst cases. Average-case keys are drawn
from the dataset using a fixed seed; worst-case searches use an absent key.
Each case is measured in five batches, with the time reported per query and
the median, minimum, and maximum batch averages written to CSV.

The shared metrics count data comparisons, swaps, writes, and peak
auxiliary-memory bytes. A swap also counts as two writes. Binary-search
sortedness precheck comparisons are recorded separately. Timing uses a
steady clock and **includes instrumentation**; for searches it also includes
capturing results. Dataset generation, sort input copies, correctness
validation, and the binary-search precheck are outside the timed interval.
There is no dedicated warm-up phase.

## Build, test, and run

### Windows

Install an MSYS2 UCRT64 `g++` toolchain and make `g++` available on `PATH`
(the build script also checks the standard MSYS2 UCRT64 install location).
From the repository root, PowerShell can build, test, and run a smaller
benchmark as follows:

```powershell
.\build.ps1 -Test
.\build.ps1 -MaxN 1000 -NoOpen
```

Use `.\build.ps1 -BuildOnly` to compile without running tests or the benchmark.
`-MaxN` selects the largest default input size to include. Add `-Extended` to
include the additional small sizes and distributions. A run creates a new
directory under `results\` containing `search_results.csv`,
`sort_results.csv`, `execution_log.txt`, and `run_info.json`. The run metadata
records the compiler, flags, platform, CPU, arguments, and source-file hashes.

### Linux/macOS with GNU Make

With `g++` and GNU Make installed:

```sh
make
make test
```

Run the resulting `benchmark` executable from a new, empty, writable output
directory; it writes `search_results.csv` and `sort_results.csv` in its
current directory and will not overwrite existing files:

```sh
mkdir -p /tmp/algorithm-benchmark-run
cd /tmp/algorithm-benchmark-run
/path/to/repository/benchmark 1000
```

Pass `--extended` to enable the extended suite. The executable accepts an
optional maximum input size (default `100000`); without `--extended`, a value
below `100` selects no required sizes and is rejected.

## Example output

These are selected columns from the checked-in
[sorting results CSV](results/required-20261112-203102-682-4beb6d97/sort_results.csv);
the [run metadata](results/required-20261112-203102-682-4beb6d97/run_info.json)
records the environment and settings for that run:

```csv
algorithm,N,distribution,time_us,comparisons,correct
Bubble Sort,100,random,7.800000,4895,yes
Bubble Sort,100,sorted,0.200000,99,yes
```

These timings are observations from that recorded run, not portable
performance guarantees. Instrumentation and machine/compiler differences affect
elapsed time.

## Limitations

- Results cover only the implemented algorithms, configured integer range,
  input sizes, and distributions; they are not a general-purpose performance
  ranking.
- Instrumentation adds overhead to timed operations. There is no warm-up
  phase, and the small trial counts can make timings sensitive to system load.
- Counting sort and bucket sort rely on values being within the configured
  range. Their auxiliary-memory measurements are specific to the accounting
  conventions implemented here.
- The search implementation documents that input sizes must fit in `int`.
- Binary search requires ascending input; the benchmark rejects a dataset that
  fails its sortedness precheck rather than sorting it first.

## Future work

Possible next steps include configurable value ranges and workload sizes,
more robust warm-up and repetition controls, additional algorithms and input
distributions, and tools for aggregating or visualizing results across
machines.

## License

No license file is included, so the repository does not currently specify
open-source reuse terms. Source comments attribute modules to multiple
contributors, and the available repository history does not establish
permission from every contributor to apply a license. No vendored third-party
code or dependency manifests were found during review; a license should be
added only after the rights holders and any applicable third-party materials
have been confirmed.
