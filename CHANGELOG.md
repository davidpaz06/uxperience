# Changelog

## 1.1.0 - 2026-12-14

- Added `references/contract.md`, shared with the backend, database and frontend skills, and `scripts/check-contract.mjs`.
- Code reviews test the screen when possible and state how each finding was verified (`VER-0`).
- `errors.md` uses the frontend skill's `ApiError` instead of describing what the client lacked.
- `PERF-5` is now the common optimistic UI criterion, not a conflict between skills.

## 1.0.0 - 2026-11-25

Initial release.

- 11 working principles merging Nielsen's 10 heuristics and Shneiderman's 8 golden rules.
- Deviation Protocol with `UXD-NNN` decision records; one hard stop (deceptive patterns).
- 10 references with rule IDs: flows, errors, perceived performance, content loading, forms, accessibility, interaction responsiveness, functional microcopy, data and scaling, verification.
- 14 quick commands with specs: audit, review, a11y, copy, gate, flow, states, errors, form, loading, data, deviate, explain, test.
- 7 templates: flow spec, state matrix, error catalog, form policy, audit report, UXD record, test plan.
- Integration contract with `frontend-react-developer` (additive only; the frontend skill is never modified).
