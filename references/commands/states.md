# `/uxperience states`

**Purpose:** the state matrix for one view or component.

**Usage:** `/uxperience states <view | component> [--lang <code>]`

**Input:** the view's purpose and data sources.

**Loads:** `content-loading.md`, `errors.md`.

## Procedure

1. Identify the async regions and their data sources.
2. For each region fill: idle, loading, success, empty (first-use, no-results, cleared), error, partial, offline, stale. Mark states that cannot occur and say why.
3. For each state define what the user sees, the available actions, the copy and the rule it satisfies.
4. Note transitions that need care (loading → success without layout shift, success → stale on revalidation).

## Output

`templates/state-matrix.md`, one matrix per region.

## Notes

- Use the product's language for copy (`--lang` or inferred).
- Scope loading and errors per region, not per page (`LOAD-4`).
