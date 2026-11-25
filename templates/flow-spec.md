# Flow spec: [Flow name]

- **Goal:** [one sentence]
- **Actor:** [who, with context: device, expertise, frequency]
- **Entry points:** [where users start]
- **Success criterion:** [measurable: completion rate, time, errors]
- **Scope / out of scope:** [what this flow covers]
- **References loaded:** [files]

## Steps

| # | Step | User goal at this step | Primary action | Exit available | Notes |
| --- | --- | --- | --- | --- | --- |
| 1 | | | | | |

## State matrix per step

### Step 1: [name]

| State | What the user sees | Actions | Copy | Rule |
| --- | --- | --- | --- | --- |
| Idle | | | | |
| Loading | | | | `PERF-3`, `LOAD-2` |
| Success | | | | |
| Empty | | | | `LOAD-6` |
| Error | | | | `ERR-2`, `ERR-3` |
| Partial | | | | |
| Offline | | | | `LOAD-9` |

## Error catalog

| Cause | Scope | Pattern | User message | Action | Retry policy | Preserved |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

## Exits and recovery

- **Back / cancel:** [behavior at each step]
- **Resume at origin:** [what happens after an interruption] (`FL-8`)
- **Preserved progress:** [what survives refresh and session expiry] (`FL-7`)

## Closure

- **Confirmation:** [what the user sees at the end]
- **Side effects stated:** [emails, charges, notifications]
- **Next step offered:** [where the user goes next]

## Assumptions

- [assumption]

## Open questions (need real user data)

- [question]

## Deviations

- [UXD-NNN or "none"]
