# Commands

Entry point: `/uxperience <command> [target] [flags]`. Without a command the request is treated as Advisory (see `SKILL.md`).

## Common behavior

- **Target:** a path, URL, pasted description, screenshot or component name. If missing, ask one short question.
- **First line of every answer:** `References loaded: <file>, <file>`.
- **Citations:** recommendations cite `[P# · N#/S#]` and the rule ID.
- **Deviations:** recorded UXD decisions are respected and listed, never reported as defects. A request to depart from a rule triggers the Deviation Protocol.
- **Evidence labels:** *Rule*, *Judgment* or *Needs data*.
- **Language:** reply in the user's language; generated microcopy in the product's language (`--lang`).

## Flags

| Flag | Meaning |
| --- | --- |
| `--scope screen\|flow\|product` | Size of what is reviewed or designed. |
| `--severity N` | Minimum severity (0–4) to report. |
| `--focus <reference>` | Limit the work to one reference (for example `--focus forms`). |
| `--stack <name>` | Implementation reference stack. Default: React + Tailwind. |
| `--lang <code>` | Language of generated microcopy. |
| `--brief` | Summary only: top findings or decisions, no tables. |

## Command map

| Command | Group | Spec | Template |
| --- | --- | --- | --- |
| `audit` | Review | `audit.md` | `audit-report.md` |
| `review` | Review | `review.md` | `audit-report.md` |
| `a11y` | Review | `a11y.md` | `audit-report.md` |
| `copy` | Review | `copy.md` | — |
| `gate` | Review | `gate.md` | — |
| `flow` | Design | `flow.md` | `flow-spec.md` |
| `states` | Design | `states.md` | `state-matrix.md` |
| `errors` | Design | `errors.md` | `error-catalog.md` |
| `form` | Design | `form.md` | `form-policy.md` |
| `loading` | Design | `loading.md` | `state-matrix.md` |
| `data` | Design | `data.md` | — |
| `deviate` | Decide | `deviate.md` | `uxd-record.md` |
| `explain` | Decide | `explain.md` | — |
| `test` | Validate | `test.md` | `test-plan.md` |

Specs live in this folder; templates in `../../templates/`.

## Choosing a command

- "Is this screen/flow good?" → `audit`.
- "Check this code for UX gaps" → `review`.
- "Is it accessible?" → `a11y`.
- "Design this journey / view / form / error handling" → `flow`, `states`, `form`, `errors`.
- "How should this load or wait?" → `loading`.
- "A big table or search" → `data`.
- "Can we skip this rule?" → `deviate`. "Why does this rule exist?" → `explain`.
- "Ready to ship?" → `gate`. "How do we check with users?" → `test`.
