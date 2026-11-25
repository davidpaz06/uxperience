# State matrix: [View or region]

- **Data source:** [endpoint / store]
- **Expected latency:** [typical and worst case]
- **Critical or deferred:** [`LOAD-4`]

| State | What the user sees | Available actions | Copy | Rule |
| --- | --- | --- | --- | --- |
| Idle | | | | |
| Loading | [skeleton / indicator, delay and hold] | [cancel?] | | `PERF-3`, `LOAD-2`, `LOAD-3` |
| Success | | | | |
| Empty: first-use | [what this is, why empty, first action] | | | `LOAD-6`, `COPY-4` |
| Empty: no results | [query echo, clear action] | | | `LOAD-6`, `DATA-5` |
| Empty: cleared | [confirmation, undo or next step] | | | `LOAD-6` |
| Error | [scoped message + retry] | | | `ERR-2`, `ERR-3`, `ERR-4` |
| Partial | [content + what's missing] | | | |
| Offline | [cached content + offline cue] | | | `LOAD-9` |
| Stale | [content + last updated] | | | `LOAD-10` |

## Transitions that need care

- [for example: loading → success without layout shift]

## States that cannot occur (and why)

- [state: reason]
