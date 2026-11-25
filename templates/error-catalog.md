# Error catalog: [Feature or app]

- **Operations covered:** [list]
- **Product language for messages:** [code]

| Cause | Class | Scope | Pattern | User message | Action | Retry policy | Preserved | Support ref |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Invalid email format | Validation | Field | Inline | Enter an email like name@company.com. | Edit | n/a | Entered value | no |
| No connection | Network | Section | Banner + offline cue | We can't reach the server. Your work is kept. | Retry | Manual; auto with backoff if idempotent | Form and drafts | no |
| Session expired | 401 | Page | Re-auth in context | Your session ended. Sign in to continue. | Sign in | After login, resume | Unsaved work | no |
| No permission | 403 | Section | In-place explanation | You don't have access to this. Ask an admin to share it. | Request access | n/a | n/a | no |
| Server failure | 5xx | Section | Banner + retry | We couldn't save your changes. Try again in a moment. | Retry | Manual | Entered data | yes |

(Rows above are examples; replace them with the feature's real causes.)

## Rules applied

`ERR-1` classes · `ERR-2` scope · `ERR-3` message anatomy · `ERR-4` recovery · `ERR-5` input preserved · `ERR-10` support reference.

## Rollback notices (optimistic operations)

| Operation | What reverts | Message | User can retry with their input? |
| --- | --- | --- | --- |
| | | | |
