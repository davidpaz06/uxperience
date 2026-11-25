# `/uxperience loading`

**Purpose:** the loading and wait strategy for a view with async regions.

**Usage:** `/uxperience loading <view> [--lang <code>] [--brief]`

**Input:** the view, its regions and the expected latency of each data source.

**Loads:** `perceived-performance.md`, `content-loading.md`.

## Procedure

1. For each region estimate duration and certainty; classify it with the wait-handling table (`PERF`).
2. Decide critical versus deferred data (`LOAD-4`).
3. Choose the indicator per region (`LOAD-2`), its delay and minimum time (`PERF-3`) and its geometry (`LOAD-3`).
4. Decide optimistic or not for each mutation with the four-question test (`PERF-5`) and define rollback.
5. Decide prefetch triggers (`PERF-7`) and revalidation behavior (`LOAD-10`).
6. Define failure handling per region (`ERR-2`, `ERR-4`) and offline behavior (`LOAD-9`).

## Output

A table per region: `Region | Critical or deferred | Indicator | Delay / hold | Layout reserved | Optimistic | Prefetch | Failure handling`. Add a `state-matrix` for regions with non-trivial states.

## Notes

- Mechanics (deferred loaders, `Suspense` + `Await`) stay in the frontend skill's `loader-pattern.md`.
