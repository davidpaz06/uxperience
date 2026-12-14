# UXperience

A Claude skill that applies UX (not UI) good practice to frontend work: flows, states, errors, forms, perceived performance, accessibility, interaction responsiveness, functional microcopy and data-heavy interaction. Anchored on Nielsen's 10 usability heuristics and Shneiderman's 8 golden rules.

Framework-agnostic rules with React + Tailwind as the reference implementation. Sibling of `frontend-react-developer`, `backend-nestjs-developer` and `sql-architect`; it never modifies them.

## What it does

- Designs flows with a complete state matrix and error catalog.
- Audits screens, flows and code against 11 working principles (P1–P11) with Nielsen's 0–4 severity scale.
- Specifies forms, loading strategies, error handling, microcopy and data-heavy views.
- Records justified departures from its own rules (Deviation Protocol, `UXD-NNN` records).
- Plans usability tests.
- Code reviews test the screen when possible and state how each finding was verified.

## Shared contract

`references/contract.md` is identical in the backend, database, frontend and UX skills; `node scripts/check-contract.mjs` detects divergences. `PERF-5` is the common criterion for optimistic UI.

## Usage

Describe a UX task, or run a command:

```
/uxperience audit <screen | flow | path>
/uxperience flow <goal>
/uxperience states <view>
/uxperience errors [scope]
/uxperience form <description>
/uxperience loading <view>
/uxperience data <view>
/uxperience review <path>
/uxperience a11y <target>
/uxperience copy <target>
/uxperience gate <feature>
/uxperience test <flow>
/uxperience deviate <rule-id>
/uxperience explain <rule-id | principle>
```

Specs for each command: `references/commands/`.

## Layout

```
SKILL.md                      persona, defaults, deviation protocol, principles, workflows, commands
references/contract.md        contract shared with the sibling skills
references/                   10 reference files with rule IDs (FL, ERR, PERF, LOAD, FORM, A11Y, INT, COPY, DATA, VER)
references/commands/          one spec per command
scripts/check-contract.mjs    detects contract divergences
templates/                    flow spec, state matrix, error catalog, form policy, audit report, UXD record, test plan
```

## Installing

Place this folder where Claude Code reads skills (for example `~/.claude/skills/uxperience/`) or package it as a `.skill` file.

## Principles at a glance

| ID | Principle | Nielsen | Shneiderman |
| --- | --- | --- | --- |
| P1 | Show system status | N1 | S3 |
| P2 | Speak the user's language | N2 | — |
| P3 | Keep control, allow reversal | N3 | S6, S7 |
| P4 | Be consistent | N4 | S1 |
| P5 | Prevent errors | N5 | S5 |
| P6 | Recognize, don't recall | N6 | S8 |
| P7 | Serve novice and expert | N7 | S2 |
| P8 | Be minimal | N8 | — |
| P9 | Make errors recoverable | N9 | — |
| P10 | Give closure | — | S4 |
| P11 | Help when needed | N10 | — |

## License

Private. Add a license before publishing.
