# Form policy: [Form name]

- **Purpose:** [what the form accomplishes]
- **Users and context:** [who, device, frequency]
- **References loaded:** [files]

## Fields

| Field | Label | Type | `autocomplete` | `inputMode` | Required | Constraint | Validation message | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | |

Removed fields and why: [list]

## Policy

- **Validation timing:** first blur, then live while an error is present, all on submit (`FORM-4`).
- **Error placement:** adjacent to field, linked with `aria-describedby`; summary for long forms; focus on the first invalid field (`FORM-5`).
- **Submit state:** [pending label, double-submit protection] (`FORM-7`).
- **Server errors:** [field mapping; form-level message for the rest] (`FORM-8`).
- **Persistence:** [what is kept across errors, refresh and navigation; autosave] (`FORM-9`).
- **Multi-step:** [steps, progress, back, review] (`FORM-11`).
- **Irreversible actions:** [summary and confirmation] (`FORM-12`).
- **Closure:** [what the user sees after success and where they land] (`FORM-13`).
- **Authentication specifics:** [paste allowed, password manager, show/hide] (`FORM-10`).

## Deviations

- [UXD-NNN or "none"]
