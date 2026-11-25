# `/uxperience test`

**Purpose:** plan a usability test for a flow or feature.

**Usage:** `/uxperience test <flow | feature> [--scope flow|product] [--brief]`

**Input:** the flow, the target users and what decision the results will inform.

**Loads:** `verification.md`, `flows.md`.

## Procedure

1. State the objective as a decision ("Should we keep the 3-step signup?"), not as a topic.
2. Define participants: segments and recruitment criteria; about five per segment per round.
3. Write tasks as scenarios with a starting point and a success condition, without naming the UI.
4. Choose metrics before running: task success, time on task, errors, abandonment, and a standard questionnaire such as SUS.
5. Write the facilitation script: introduction, think-aloud instruction, neutral prompts, wrap-up questions. No leading questions.
6. Define success criteria and what each outcome would change.
7. Plan logistics: environment, device, recording consent, note-taking.

## Output

`templates/test-plan.md`, filled in.

## Notes

- Tests with five users find the big problems; they do not estimate rates. Say so.
- Recording and participant data need consent and proper handling; remind the team.
