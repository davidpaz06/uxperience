# `/uxperience data`

**Purpose:** choose and specify the interaction pattern for lists, tables, search, filters and dashboards.

**Usage:** `/uxperience data <view> [--scope screen|product] [--brief]`

**Input:** the dataset (current and expected size), the user's tasks, available server capabilities (server-side paging, filtering, sorting).

**Loads:** `data-and-scaling.md`, `content-loading.md`.

## Procedure

1. Establish tasks and size now and in the foreseeable future.
2. Pick the navigation pattern (`DATA-1`) and whether work happens on client or server (`DATA-2`).
3. Define URL state (`DATA-3`) and context restoration (`DATA-4`).
4. Specify search, filters and sorting behavior (`DATA-5..7`).
5. Specify table behavior and small-screen strategy (`DATA-8`), and bulk actions (`DATA-9`).
6. Define long-running operations (`DATA-10`) and live-update behavior (`DATA-11`).
7. State the thresholds at which the pattern should change (`DATA-13`).

## Output

A short spec: pattern choice and justification, URL parameters, search/filter/sort rules, table and bulk rules, scaling thresholds, plus the state matrix for the main list region.

## Notes

- Query performance and indexing belong to the database skill; this command assumes the server can support the pattern and flags it when it cannot.
