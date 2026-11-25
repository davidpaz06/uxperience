# `/uxperience deviate`

**Purpose:** record a justified departure from a rule, following the Deviation Protocol.

**Usage:** `/uxperience deviate <rule-id | description> [--brief]`

**Input:** the rule ID (for example `FORM-4`), or a description of what the user wants to do differently.

**Loads:** the reference that holds the rule.

## Procedure

1. Name the rule and the principle (`FORM-4 · P5`) and state in one line what it normally requires.
2. If no reason was given, ask once for the business or project reason. Distinguish a **justification** (constraint, audience, regulation, legacy, deadline with an accepted tradeoff) from a **preference**; record preferences as such.
3. State the cost: which users or metric are affected and how.
4. Offer the closest compliant alternative and when it would be worth it.
5. Apply the decision for the rest of the session.
6. Write the record: `docs/ux/decisions/UXD-NNN-<kebab-title>.md` when the project keeps docs, otherwise present it in the reply. Number sequentially.

## Output

`templates/uxd-record.md`, filled in.

## Limits

- Deceptive patterns are not deviable: refuse and explain.
- Deviations that drop accessibility below WCAG 2.2 AA are recorded with an explicit risk note (legal exposure may apply to some services).
- A record needs a review trigger (date, metric or event). Audits move expired items back to open findings.
