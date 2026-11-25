# Flows

**Anchors:** P2 P3 P4 P6 P8 P10 P11 · N2 N3 N4 N6 N8 N10 · S1 S4 S6 S7 S8

A flow is a sequence of decisions toward a goal. People abandon where effort, uncertainty or perceived risk spike, so design from the goal outward: goal → fewest steps → states at each step → exits and recovery → closure. Deliverable template: `templates/flow-spec.md`.

## Rules

- **FL-1 One primary goal and one primary action per screen.** Secondary actions exist but are subordinate in hierarchy (how that looks is UI). *Why:* a screen with competing goals makes users stop and decide. *Deviation reasonable when:* the screen is a workspace or dashboard where parallel tasks are the product.
- **FL-2 Ask late, ask little.** Request data, accounts and permissions at the moment they are needed and only what the task requires (account creation after value, notification permission after the user sees why). *Deviation reasonable when:* regulation forces up-front data (KYC), or account configuration is the product (B2B onboarding).
- **FL-3 Progressive disclosure with sensible defaults.** Show the common path; reveal advanced options on demand; pre-fill what you can infer. *Deviation reasonable when:* the audience is expert and wants everything visible (admin consoles).
- **FL-4 Position and path in multi-step flows.** Show where the user is, how much remains and what is next; allow going back without losing input. When the step count is dynamic, name the sections instead of numbering them. *Deviation reasonable when:* the flow is two steps or fewer.
- **FL-5 Closure.** Every sequence ends with an explicit end state: what happened, the result, side effects (an email was sent, a charge was made) and the natural next step. *Why:* S4, uncertainty about completion causes duplicate actions. *Deviation reasonable when:* the action is trivially visible in place (toggling a setting that shows its new state).
- **FL-6 Always an exit.** Back, cancel, close and Escape work; the browser back button behaves; meaningful state (step, tab, filters) lives in the URL. *Deviation reasonable when:* leaving would orphan a transaction in progress (payment confirmation), in which case say why and what happens if they leave.
- **FL-7 Preserve progress.** Refresh, session expiry, accidental navigation or a crash must not erase work. Autosave drafts or restore state; warn about unsaved changes only when changes exist. *Deviation reasonable when:* data is sensitive and must not persist on the device (then say so).
- **FL-8 Resume at origin.** After login, upgrade or an interrupting error, return the user to the place they were going. Validate the return target is an internal path (never redirect to an arbitrary URL). *Deviation reasonable when:* a security policy requires landing on a fixed page after authentication.
- **FL-9 Onboarding teaches in context.** Deliver a first success quickly; use empty states and inline hints before tours; tours are skippable and re-openable. *Deviation reasonable when:* regulated or safety-critical software requires mandatory training steps.
- **FL-10 Reversibility over confirmation.** Prefer Undo (soft delete, an undo notice for roughly 8–10 s) to a dialog. Use a confirmation only for irreversible or high-impact actions, and make it name the object and the consequence. Use typed confirmation for catastrophic actions (delete a workspace). *Deviation reasonable when:* backend cannot support undo or compliance demands explicit consent.
- **FL-11 Critical flows get an abandonment map.** For signup, checkout and payment: guest option when possible, total cost visible early, cart and progress preserved, clear payment-failure recovery, a receipt at the end. *Deviation reasonable when:* the flow is internal and users are captive.
- **FL-12 Consistent navigation model.** The same destination has the same label and place everywhere; the current location is always visible; deep links work; 404 offers a way forward. *Deviation reasonable when:* a section is deliberately a separate product with its own navigation.
- **FL-13 Interruptions and concurrency.** Design for double click, a second tab, back after submit and slow responses: submissions are idempotent or guarded, and the back button after a submit never re-posts. *Deviation reasonable when:* none for correctness; scope the guard to what the backend supports.

## Decision table: undo or confirm

| Action | Reversible? | Frequency | Pattern |
| --- | --- | --- | --- |
| Delete an item that can be soft-deleted | Yes | High | Undo notice, no dialog |
| Delete something with outside effects (an email already went out) | No | Any | Confirmation naming the consequence |
| Delete account or workspace | No | Rare | Typed confirmation, optionally a cooling-off period |
| Send a message or payment | No | Any | Review step, then send; offer a short cancel window if the backend allows |
| Change a setting | Yes | Any | Apply immediately and show the new state |

## React + Tailwind reference

Return the user after login (keep the guard thin; see the frontend skill's `routing.md` and `auth-pattern.md` for where it lives):

```tsx
// guard: remember where the user was going
const location = useLocation();
if (!isAuthenticated) {
  return <Navigate to="/login" replace state={{ from: location.pathname + location.search }} />;
}

// after a successful login
const isInternalPath = (p: unknown): p is string =>
  typeof p === 'string' && p.startsWith('/') && !p.startsWith('//');

const from = (location.state as { from?: string } | null)?.from;
navigate(isInternalPath(from) ? from : '/', { replace: true });
```

Keep the step in the URL so refresh and back work:

```tsx
const [params, setParams] = useSearchParams();
const step = Number(params.get('step') ?? 1);
const goTo = (next: number) => setParams({ step: String(next) }, { replace: false });
```

## Checklist

- [ ] One primary action per screen; secondary actions subordinate.
- [ ] Multi-step flows show position and allow going back without loss.
- [ ] Every flow ends with an explicit closure state.
- [ ] Exit exists at every step; browser back works; key state is in the URL.
- [ ] Progress survives refresh and session expiry.
- [ ] Return-to-origin implemented and validated as an internal path.
- [ ] Destructive actions use undo or a consequence-naming confirmation.
- [ ] Double submit and back-after-submit are guarded.
