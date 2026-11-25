# `/uxperience explain`

**Purpose:** explain a rule or principle so the user can judge it for their project.

**Usage:** `/uxperience explain <rule-id | principle | heuristic>`

**Input:** a rule ID (`ERR-3`), a principle (`P5`), or a heuristic (`N5`, `S4`).

**Loads:** the matching reference (`verification.md` for principle and heuristic names).

## Procedure

1. State what the rule says, in one or two lines.
2. Say why it exists: the user problem it prevents and the principle behind it.
3. Say when it does not apply (the "deviation reasonable when" condition).
4. Give one alternative and the situation where it wins.
5. Offer `deviate` if the user wants to depart from it.

## Output

At most ten lines. No tables unless comparing alternatives.

## Notes

- If the rule is a threshold (delay, duration, size), say it is a starting value to tune with data.
