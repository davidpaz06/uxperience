# `/uxperience audit`

**Purpose:** heuristic audit of a screen, flow, prototype or live product against P1–P11.

**Usage:** `/uxperience audit [target] [--scope screen|flow|product] [--severity N] [--focus <reference>] [--brief]`

**Input:** a screen (screenshot or description), a flow, a prototype link, a running URL, or a repo path for a rendered feature.

**Loads:** `verification.md` + every reference matched by the audited area (forms for a form, errors for an error path, and so on).

## Procedure

1. Fix the scope: which task, which user, which device class. If unclear, state the assumption.
2. List the tasks the audit will walk (two to five is typical).
3. Walk each task once per principle P1–P11 using the VER-4 questions.
4. Record each finding with observable evidence and the rule ID it breaks.
5. Rate severity 0–4 by frequency, impact and persistence.
6. Cross-check recorded deviations (UXD): list them as accepted, not as findings.
7. Close with the top three fixes by severity and what to validate with real users.

## Output

Use `templates/audit-report.md`: header (scope, user, device, date), findings table, accepted deviations, top fixes, limits.

## Notes

- State that a single-evaluator audit has blind spots (`VER-11`).
- Do not audit visual style; point to the design system for that.
- With `--brief`, return the top findings and the top three fixes only.
