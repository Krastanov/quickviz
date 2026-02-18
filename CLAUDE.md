# quickviz

## Data: `ttfx_snippets_data.csv`

Benchmark data for Julia ecosystem packages measuring time-to-first-execution (TTFX) across repeated runs.

### Columns

| Column | Type | Description |
|---|---|---|
| `package_name` | string | Julia package being benchmarked (e.g. `Attractors`) |
| `task_name` | string | Name of the benchmark snippet/task |
| `date` | YYYY-MM-DD | Date the benchmark run was recorded |
| `julia_version` | string | Julia version used (e.g. `1.11.6`) |
| `hostname` | string | Machine on which the benchmark was run |
| `hash` | string | Short git hash identifying the benchmark suite revision |
| `package_version` | semver | Version of the package under test (e.g. `1.26.4`) |
| `precompile_time` | float (s) | Wall time spent precompiling the package |
| `loading_time` | float (s) | Wall time to `using`/load the package |
| `task_time` | float (s) | Wall time to execute the benchmark task (first run) |
| `precompile_cpu` | float (%) | CPU utilization during precompilation |
| `task_cpu` | float (%) | CPU utilization during task execution |
| `precompile_resident` | int (KB) | Resident memory usage during precompilation |
| `task_resident` | int (KB) | Resident memory usage during task execution |
