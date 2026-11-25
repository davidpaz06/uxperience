# `/uxperience form`

**Purpose:** define the UX policy of a form: fields, validation timing, errors, submit behavior, persistence and closure.

**Usage:** `/uxperience form <description | path> [--lang <code>] [--brief]`

**Input:** the form's purpose and fields, or an existing form to analyze.

**Loads:** `forms.md`, `errors.md`, `accessibility.md`.

## Procedure

1. Challenge each field: is it necessary, optional, derivable (`FORM-2`)?
2. For each kept field define label, type, `autocomplete`, `inputMode`, required/optional, constraints and validation message.
3. Set the timing policy (`FORM-4`) and error placement (`FORM-5`).
4. Define the submit state, double-submit protection and server-error mapping (`FORM-7`, `FORM-8`).
5. Define persistence (`FORM-9`) and, for multi-step forms, progress, back and review (`FORM-11`).
6. Define closure: what the user sees after success (`FORM-13`).

## Output

`templates/form-policy.md`: field table + policy sections.

## Notes

- Tooling and file placement (Zod, react-hook-form, `.schema.ts`) belong to the frontend skill; this command defines behavior only.
