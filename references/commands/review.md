# `/uxperience review`

**Purpose:** review frontend code for UX gaps: missing states, unlabeled controls, silent failures, lost input.

**Usage:** `/uxperience review <path> [--severity N] [--focus <reference>] [--stack <name>]`

**Input:** a component, page or feature folder in the project.

**Loads:** `verification.md`, `accessibility.md`, `errors.md` + references matched by the code (forms, loading, data, etc.).

## Procedure

1. Read the code under the path, including its handlers, schema and loader if present.
2. Check each async region for the full state set (`LOAD-1`) and distinct empty/error states.
3. Check forms against `FORM-1..13` (labels, timing, errors, submit state, input preservation).
4. Check accessibility basics: accessible names, focus handling, live regions, keyboard operability.
5. Check error handling: user-facing messages mapped from errors (`ERR-3`), scoped placement, rollback notices.
6. Check interaction: double submit, stale responses, hover-only behavior, pending states.
7. Map every gap to a rule ID, a `file:line` and a severity.

## Output

Use the findings table of `templates/audit-report.md` with an extra `File:line` column. Group by file. End with: "Implementation is handed to `frontend-react-developer`".

## Notes

- This command does not restructure code or rename files; structure belongs to the frontend skill.
- Where the frontend skill's default conflicts with a rule here (for example optimistic UI on every mutation), report it once as a conflict with the criterion, not as a defect.
