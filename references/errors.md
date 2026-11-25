# Errors

**Anchors:** P1 P3 P5 P9 · N1 N3 N5 N9 · S3 S5 S6

Errors are part of the product, not an exception to it. The goal is that the user knows what happened, that their work is safe and what to do next. Prevention comes first (see `forms.md`), recovery second. Deliverable template: `templates/error-catalog.md`.

The frontend skill's `component-flow.md` defines which layer catches what (API client throws, action hook propagates, component handles UX). This reference defines **what the component then shows**.

## Rules

- **ERR-1 Classify before you design.** Every error belongs to a class with its own pattern: validation, network/offline, unauthenticated (401), forbidden (403), not found (404), conflict (409), rate limit (429), server (5xx), unexpected. The class table below is the starting catalog.
- **ERR-2 Place the error at the smallest scope that fits.** Field error inline; section error in that section; transient notice as a toast; whole-page error only when nothing on the page can work; modal only for a blocking decision. *Why:* a failed widget must not take the page down. *Deviation reasonable when:* the app is a single-purpose screen where the section is the page.
- **ERR-3 Message anatomy: what happened, why (if known), what to do.** No blame, no raw backend text, no code as the only information. A reference code may appear in addition for support. *Deviation reasonable when:* the audience is technical and wants the raw detail (offer it behind "Details").
- **ERR-4 Recoverable means actionable.** Offer the recovery inside the error: retry, edit, sign in again, contact. Automatic retry only for safe, idempotent operations, with backoff and a visible state. *Deviation reasonable when:* no recovery exists; say so plainly and offer a way out.
- **ERR-5 Never lose user input on error.** Form values, drafts and selections survive a failed submit, a 401 and a network drop. *Deviation reasonable when:* data is sensitive by policy (payment fields); say what was cleared.
- **ERR-6 401 re-authenticates in context.** Prompt to sign in again and resume the interrupted action (return to origin, `FL-8`), preserving unsaved work. 403 explains the lack of permission and how to get access; it is not a generic error. 404 offers a path forward (search, home, back).
- **ERR-7 Toasts are for transient, no-action notices.** An error that needs a decision does not live in a toast. Toasts stay long enough to read (5 s minimum, longer for longer text), pause on hover and focus, and are announced to assistive technology (`A11Y-5`). *Deviation reasonable when:* the toast carries an Undo or Retry action and persists until dismissed.
- **ERR-8 Optimistic rollback tells the user.** If an optimistic change reverts, say what was reverted and why, and keep their input available to retry.
- **ERR-9 Distinguish "no data" from "failed to load".** An empty list and a failed list are different states with different messages and actions (`LOAD-6`).
- **ERR-10 Expose a support reference.** For server and unexpected errors, show a short reference id the user can quote, when your logging can correlate it. *Deviation reasonable when:* no correlation exists; do not show an id that leads nowhere.
- **ERR-11 Offline is a state, not an error.** Detect it, show it persistently and calmly, keep working with cached data where possible, and say what will sync later (`LOAD-9`).
- **ERR-12 Prevent first.** Constrain inputs, disable with an explanation, default sensibly; reserve confirmation for destructive actions.

## Class table

| Class | Typical cause | Pattern | Message focus | Recovery |
| --- | --- | --- | --- | --- |
| Validation | Invalid input | Inline at field + summary on submit | What is wrong with this field and how to fix it | Edit and resubmit |
| Network / offline | No connection, timeout | Section banner or toast + persistent offline indicator | We can't reach the server; your work is kept | Retry; queue if possible |
| 401 | Session expired | Re-auth in context | Your session ended; sign in to continue | Sign in, resume |
| 403 | No permission | In-place explanation | You don't have access to X; who can grant it | Request access |
| 404 | Missing resource | Page or section message | We can't find X; it may have moved or been removed | Search, home, back |
| 409 | Conflicting change | Inline with choice | Someone changed this; reload or keep yours | Reload, merge |
| 429 | Rate limit | Message with wait time | Too many attempts; try again in N seconds | Wait, then retry |
| 5xx | Server failure | Section banner with retry + reference | Something went wrong on our side | Retry; contact with reference |
| Unexpected | Unknown | Error boundary (section or page) | Something went wrong; your data is safe | Reload; report |

## Message formula

`[What happened]. [Why, if known]. [What to do].`

| Avoid | Prefer |
| --- | --- |
| "Error 500" | "We couldn't save your changes. The server had a problem. Try again in a moment; if it keeps failing, quote reference 7F3A." |
| "Invalid input" | "Enter a date in the format DD/MM/YYYY." |
| "Something went wrong" (alone) | "We couldn't load your orders. Check your connection and try again." |
| "You entered the wrong password" (blame) | "That password doesn't match. Try again or reset it." |

## React + Tailwind reference

The frontend skill's API client throws `Error(message)` with the backend text. To map classes the UI needs the status. Add it in the project (a frontend-skill matter; do not restructure here):

```ts
export class ApiError extends Error {
  constructor(message: string, readonly status: number) {
    super(message);
  }
}

export function toUserMessage(error: unknown): string {
  if (error instanceof TypeError) return "We can't reach the server. Check your connection and try again.";
  if (error instanceof ApiError) {
    if (error.status === 401) return 'Your session ended. Sign in to continue.';
    if (error.status === 403) return "You don't have access to this.";
    if (error.status === 404) return "We can't find what you were looking for.";
    if (error.status === 409) return 'This changed while you were working. Reload to see the latest version.';
    if (error.status === 429) return 'Too many attempts. Try again in a moment.';
    if (error.status >= 500) return 'Something went wrong on our side. Try again in a moment.';
  }
  return 'Something went wrong. Your data is safe; try again.';
}
```

A section error with retry (works with a deferred loader and `<Await errorElement>`):

```tsx
function SectionError({ message, onRetry }: { message: string; onRetry: () => void }) {
  return (
    <div role="alert" className="rounded-md border p-4">
      <p>{message}</p>
      <button type="button" onClick={onRetry}>Try again</button>
    </div>
  );
}

const { revalidate } = useRevalidator();
<Await resolve={users} errorElement={<SectionError message="We couldn't load the users." onRetry={revalidate} />}>
  {(data) => <UsersTable data={data} />}
</Await>
```

## Checklist

- [ ] Every error class in the feature has a pattern, message and recovery.
- [ ] Errors are scoped to the smallest affected region.
- [ ] No raw backend text or bare codes reach the user.
- [ ] Input survives every failure; 401 resumes where the user was.
- [ ] "Empty" and "failed" are distinct states.
- [ ] Toasts do not carry errors that need a decision; they are readable, pausable and announced.
- [ ] Rollbacks explain themselves.
