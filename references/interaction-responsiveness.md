# Interaction Responsiveness

**Anchors:** P1 P4 P7 · N1 N4 N7 · S1 S2 S3

Two meanings of "responsive to interaction", both covered here:

1. **Responding to input promptly:** the interface reacts to a press, tap or keystroke immediately and stays fluid.
2. **Adapting to how people interact:** touch, mouse, keyboard, stylus and assistive technology, on small and large screens.

Layout breakpoints and visual adaptation are UI. This reference covers behavior.

## Rules

- **INT-1 Acknowledge input within a frame.** A press, tap or submit changes the control's state immediately (pressed, pending); heavy work continues asynchronously. (See `PERF-6`.)
- **INT-2 Keep the main thread free.** Interaction latency (INP) stays at or below 200 ms at the 75th percentile; defer heavy computation, split long tasks, avoid rendering large trees synchronously. (See `DATA-2` for virtualization.)
- **INT-3 Prevent duplicate actions.** While an action is pending, repeat activations are ignored (or the control shows pending); the backend should be idempotent for retried requests (an idempotency key where appropriate).
- **INT-4 Debounce, throttle and cancel.** Debounce search-as-you-type (about 300 ms as a start), throttle scroll and resize handlers, and cancel stale requests so an older response never overwrites a newer one. *Deviation reasonable when:* instant results are cheap and local (filtering a small in-memory list).
- **INT-5 Hover is never essential.** Anything revealed by hover also works on touch and keyboard. Use the media features `(hover: hover)` and `(pointer: coarse)` to adapt, not user-agent sniffing.
- **INT-6 Touch.** Targets and spacing per `A11Y-7`; primary actions within thumb reach on phones; every gesture (swipe, long-press, pinch) has a visible alternative control; avoid gestures that conflict with the system's (edge swipes).
- **INT-7 The virtual keyboard must not hide the active field.** Scroll the field into view, choose the right `inputMode` and `enterKeyHint`, and keep submit reachable.
- **INT-8 Define every interaction state per control:** default, hover, focus, active, disabled, loading, selected, error. Missing states make controls feel dead or ambiguous. (How they look is UI.)
- **INT-9 Disabled controls explain themselves.** Prefer to keep a control enabled and explain what's missing when activated, or show why it is disabled next to it; a silent disabled button teaches nothing. *Deviation reasonable when:* the reason is obvious from context.
- **INT-10 Motion has a job.** Use motion for orientation, continuity or feedback; about 100–300 ms for small transitions, ease-out for entering elements; never block input while animating; provide a reduced-motion alternative (`A11Y-8`).
- **INT-11 Shortcuts for frequent users.** Offer keyboard shortcuts for repeated actions; make them discoverable (menu hints, a help overlay), never conflict with the browser or assistive technology, and keep them optional.
- **INT-12 Same gesture, same meaning, everywhere.** Consistent patterns across the app and with platform conventions (swipe to dismiss, pull to refresh only where it exists elsewhere).
- **INT-13 Preserve position and focus.** When state changes (filtering, saving, revalidating), keep scroll position and focus; do not jump the user around.
- **INT-14 Pointer cancel and error forgiveness.** Trigger actions on release (up), not press (down), so users can slide off to cancel; keep drag targets forgiving.

## Decision table: input modality

| Concern | Mouse | Touch | Keyboard | Assistive tech |
| --- | --- | --- | --- | --- |
| Reveal extra info | Hover or click | Tap | Focus | Focus + accessible description |
| Primary action reach | Anywhere | Thumb zone | Tab order | Landmark/heading access |
| Target size | ≥ 24 px | ≥ 44 px | n/a | n/a |
| Gestures | Optional | Always with an alternative | Shortcuts optional | Alternative required |
| Cancel an action | Move away before release | Slide off before lift | Escape | Escape / Cancel control |

## React + Tailwind reference

Debounced search that cancels stale requests (uses the frontend skill's `useDebounce`):

```tsx
const [query, setQuery] = useState('');
const debounced = useDebounce(query, 300);

useEffect(() => {
  if (!debounced) return;
  const controller = new AbortController();
  fetch(`${url}/users?q=${encodeURIComponent(debounced)}`, { signal: controller.signal, credentials: 'include' })
    .then((r) => r.json())
    .then(setResults)
    .catch((e) => { if (e.name !== 'AbortError') setError(toUserMessage(e)); });
  return () => controller.abort();
}, [debounced]);
```

Pending state that ignores repeats (see `FORM-7` for the form version):

```tsx
<button type="button" aria-disabled={isLoading} onClick={() => !isLoading && save()}>
  {isLoading ? 'Saving…' : 'Save'}
</button>
```

Respect motion preferences with Tailwind variants: `motion-safe:transition motion-reduce:transition-none`.

## Checklist

- [ ] Controls react within a frame; pending state is visible.
- [ ] Repeats are ignored while pending; stale responses are cancelled.
- [ ] No behavior depends on hover; every gesture has an alternative.
- [ ] Virtual keyboard does not cover the active field.
- [ ] All interaction states defined per control; disabled states explain themselves.
- [ ] Motion is purposeful, short, non-blocking, and reducible.
- [ ] Scroll position and focus preserved across state changes.
