# `/uxperience gate`

**Purpose:** a pass/fail UX checklist before a release.

**Usage:** `/uxperience gate [feature | path | URL] [--scope screen|flow|product]`

**Input:** the feature or release candidate.

**Loads:** `verification.md` + references matched by the feature.

## Procedure

1. Run the pre-release checklist (`verification.md`, VER-12) item by item against the evidence available (code, build, screenshots, test results).
2. Mark each item: pass, fail, or not verifiable with the given input (say what is needed).
3. Identify blockers: severity 3–4 findings, and any fail on state coverage, keyboard access, error handling or data loss.
4. List open deviations (UXD) and whether their review trigger has fired.

## Output

A checklist with pass/fail/unknown per item; a "Blockers" list first; then non-blocking items; then deviations.

## Notes

- A gate does not replace an audit or user testing; it is a minimum bar.
- Never mark an item as passed without evidence.
