# `/uxperience errors`

**Purpose:** build the error catalog for a feature or the whole app.

**Usage:** `/uxperience errors [feature | API surface] [--lang <code>]`

**Input:** the feature, its endpoints or operations, and known failure modes.

**Loads:** `errors.md`, `functional-microcopy.md`.

## Procedure

1. List the operations and what can go wrong with each (validation, network, 401, 403, 404, 409, 429, 5xx, unexpected).
2. For each failure choose the scope and pattern (`ERR-2`): inline, section, toast, page, modal.
3. Write the user message with the formula (`ERR-3`) in the product's language.
4. Define the recovery action and retry policy (`ERR-4`): manual, automatic with backoff only if idempotent.
5. Define what is preserved (`ERR-5`) and whether a reference id is shown (`ERR-10`).
6. Note rollback behavior for optimistic operations (`ERR-8`).

## Output

`templates/error-catalog.md`: table `Cause | Scope | Pattern | User message | Action | Retry policy | Preserved`.

## Notes

- Map API errors to classes from `ApiError.status` and `ApiError.code` (see `errors.md` and `contract.md`); flag a project whose client doesn't throw it.
