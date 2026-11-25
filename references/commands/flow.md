# `/uxperience flow`

**Purpose:** design a user flow end to end, with states, errors, exits and closure.

**Usage:** `/uxperience flow <goal> [--scope flow|product] [--stack <name>] [--lang <code>]`

**Input:** the goal in one sentence; users, entry points and constraints if known.

**Loads:** `flows.md`, `errors.md`, `content-loading.md` (+ `forms.md` when the flow has forms).

## Procedure

1. Define goal, actor, entry points and a measurable success criterion.
2. Draft the minimum path; apply `FL-2` and `FL-3` to cut steps and fields.
3. For each step, fill the state matrix (idle, loading, success, empty, error, partial, offline).
4. Build the error catalog for the flow (`ERR-1` classes that can occur).
5. Define exits and recovery: back, cancel, resume at origin, preserved progress.
6. Define closure: confirmation, side effects, next step.
7. List assumptions and decisions that need real user data.

## Output

`templates/flow-spec.md`: goal, steps table, state matrix per step, error catalog, exits and recovery, closure, assumptions, open questions.

## Notes

- For a small interaction (a single toggle) use `states` instead.
- Implementation hand-off: the flow spec goes to `frontend-react-developer`; this command does not produce code.
