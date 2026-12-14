# Verification

**Anchors:** all principles (P1–P11)

How to check that a design or implementation actually delivers the experience. Heuristics find likely problems quickly and cheaply; they do not replace watching real users. Deliverables: `templates/audit-report.md`, `templates/test-plan.md`.

## Rules

- **VER-0 Say how it was verified.** Test the screen when possible; every finding states whether it was tested on screen, by an automated test or only read in code.

- **VER-1 Audit procedure.** Scope (task, user, device class) → list the tasks → walk each task once per principle → record findings with evidence → rate severity → propose fixes → note what to validate with users.
- **VER-2 Severity scale (Nielsen 0–4).** 0 = not a usability problem; 1 = cosmetic, fix if time allows; 2 = minor, low priority; 3 = major, high priority; 4 = catastrophe, fix before release. Judge by **frequency** (how often it occurs), **impact** (how hard it is to overcome) and **persistence** (whether users learn to avoid it).
- **VER-3 Findings format.** `ID | Principle | Rule | Location | Evidence | Severity | Fix`. Evidence is something observable (a step, a screenshot, a line of code), not an opinion.
- **VER-4 Heuristic checklist.** One question per principle (below).
- **VER-5 Crosswalk.** Both source lists map to the principles (below), so findings can be reported in either vocabulary.
- **VER-6 State coverage.** For every view: the state matrix is complete (`LOAD-1`), errors are cataloged (`ERR-1`), and empty states are distinguished (`LOAD-6`).
- **VER-7 Automated checks.** Accessibility scan (axe, Lighthouse), Web Vitals, a throttled-network pass, an offline pass. Automation finds a minority of issues; it is a floor, not a verdict.
- **VER-8 Manual checks.** Keyboard-only pass, screen reader smoke test, 200% zoom and 320 px reflow, reduced-motion, a small touch device, a slow connection.
- **VER-9 Usability tests.** Task-based, think-aloud, about five participants per user segment per round, then fix and repeat. Observe behavior; ask afterwards. Do not lead.
- **VER-10 Metrics.** Task success, time on task, error rate, abandonment, and a standard questionnaire such as SUS (0–100; around 68 is average). Choose metrics before the test.
- **VER-11 Know the limits.** A single-evaluator audit misses issues others would catch; findings without user data are hypotheses; say so in the report.
- **VER-12 Pre-release gate (`gate` command).** See checklist below.
- **VER-13 Recorded deviations are tracked.** UXD records are listed as accepted with their risk and review trigger; once a trigger fires, the item returns as an open finding.

## Names and crosswalk

**Nielsen's 10 usability heuristics:** N1 Visibility of system status · N2 Match between system and the real world · N3 User control and freedom · N4 Consistency and standards · N5 Error prevention · N6 Recognition rather than recall · N7 Flexibility and efficiency of use · N8 Aesthetic and minimalist design · N9 Help users recognize, diagnose, and recover from errors · N10 Help and documentation.

**Shneiderman's 8 golden rules (6th-edition wording):** S1 Strive for consistency · S2 Seek universal usability · S3 Offer informative feedback · S4 Design dialogs to yield closure · S5 Prevent errors · S6 Permit easy reversal of actions · S7 Keep users in control · S8 Reduce short-term memory load.

| Principle | Audit question (VER-4) | Nielsen | Shneiderman |
| --- | --- | --- | --- |
| P1 Show system status | After every action, can the user tell what happened and what is happening now? | N1 | S3 |
| P2 Speak the user's language | Would a first-time user understand every label and message without insider knowledge? | N2 | — |
| P3 Keep control, allow reversal | Can the user undo, cancel or leave at any point without penalty? | N3 | S6, S7 |
| P4 Be consistent | Does the same thing look, read and behave the same everywhere, and follow platform conventions? | N4 | S1 |
| P5 Prevent errors | Does the design make the common mistakes hard or impossible, and confirm only what is truly destructive? | N5 | S5 |
| P6 Recognize, don't recall | Is everything needed visible at the moment of need, without remembering across screens? | N6 | S8 |
| P7 Serve novice and expert | Can beginners succeed and experts go fast, and can people with different abilities, devices and locales use it? | N7 | S2 |
| P8 Be minimal | Is each element earning its place; is anything irrelevant competing for attention? | N8 | — |
| P9 Make errors recoverable | Does each error say what happened, why and what to do, in plain language? | N9 | — |
| P10 Give closure | Does every sequence end clearly, confirming completion and what comes next? | — | S4 |
| P11 Help when needed | Is help short, contextual and findable at the point of need? | N10 | — |

## Pre-release gate checklist

- [ ] Every view has a complete state matrix; no state left blank.
- [ ] Error catalog exists for the feature; messages follow `ERR-3`.
- [ ] Forms follow the validation timing, label, error and submit rules.
- [ ] Keyboard-only pass completes the main tasks; focus visible and managed.
- [ ] Automated accessibility scan has no serious or critical issues; contrast and target sizes checked.
- [ ] Loading, empty and offline behavior verified on a throttled network.
- [ ] Flows end with closure; destructive actions are reversible or confirmed with consequences.
- [ ] Copy reviewed: terminology, buttons, empty states, locale formats.
- [ ] Web Vitals within budget on a mid-range device profile.
- [ ] Open deviations are recorded (UXD) with risk and review trigger.

## React + Tailwind reference

Automate part of the accessibility check in tests (for example `@axe-core/playwright` in end-to-end tests, or `jest-axe` in component tests) and keep the manual passes in the release checklist. Throttle the network and CPU in the browser's developer tools before judging loading behavior.

## Checklist

- [ ] Scope and tasks stated before the audit.
- [ ] Each finding has evidence, severity and a fix.
- [ ] Recorded deviations are listed as accepted, not as defects.
- [ ] The report states its limits and what to validate with real users.
