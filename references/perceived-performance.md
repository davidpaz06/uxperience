# Perceived Performance

**Anchors:** P1 · N1 · S3 (supports P3, P7)

Users do not experience milliseconds; they experience waiting, uncertainty and interruption. This reference is the **psychology and thresholds of waiting** and the decision to show or hide it. The concrete patterns for showing content as it loads (skeletons, regions, offline) are in `content-loading.md`.

## Rules

- **PERF-1 Use response-time thresholds as targets.** About 0.1 s feels instantaneous; about 1 s keeps the user's flow of thought; about 10 s is the limit of attention. Beyond them, change what you show, not just how fast you are. *Deviation reasonable when:* the task is inherently long and the user expects it (export, report generation); then use background work (`PERF-4`).
- **PERF-2 Feedback is proportional to the wait.** Instant: no indicator, only the result. Around a second: an indicator near the action. Longer: progress. *Why:* an indicator on a 100 ms action is itself noise.
- **PERF-3 Delay the indicator and hold it a minimum time.** Show it only after about 200–300 ms and, once shown, keep it for about 300–500 ms to avoid flicker. Starting values: tune with real data.
- **PERF-4 Determinate when you can, background when it's long.** Show real progress if the total is known; indeterminate otherwise. For long tasks, run in the background, let the user continue, notify on completion and allow cancel. *Deviation reasonable when:* the task must block (a payment confirmation); then explain why.
- **PERF-5 Optimistic UI has criteria, not a blanket rule.** Use it when the action is low-risk, very likely to succeed and easily reversible (like, toggle, reorder, add to list). Avoid it for payments, irreversible deletes, server-validated changes and multi-user conflict-prone data. Always define the rollback (`ERR-8`). *Deviation reasonable when:* the product values immediacy above strict consistency and the cost of a rollback is low.
- **PERF-6 Acknowledge input before the result.** Pressing, tapping or submitting changes the control's state within a frame; the work then continues. (See `INT-1`.)
- **PERF-7 Do the work early.** Prefetch on intent (hover, focus, viewport proximity), preload the likely next step, keep expensive data warm. *Deviation reasonable when:* bandwidth or data cost matters to the audience (metered mobile); prefetch less.
- **PERF-8 Keep previous content while refreshing.** Replace data in place with a quiet indicator rather than blanking the view (`LOAD-10`).
- **PERF-9 Motion may mask latency but never add to it.** Transitions can smooth a swap; they must not delay interaction or block input (`INT-10`).
- **PERF-10 Budget targets.** Core Web Vitals "good" at the 75th percentile: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. These are targets to verify, not substitutes for user testing.

## Decision table: how to handle a wait

| Expected duration | Certainty | User can leave? | Pattern |
| --- | --- | --- | --- |
| < 0.3 s | Any | n/a | No indicator; acknowledge input only |
| 0.3–1 s | Unknown | Yes | Inline spinner in the control that triggered it (delayed) |
| 1–10 s, page region | Known layout | Yes | Skeleton for the region (`LOAD-2`) |
| 1–10 s, action | Unknown | No | Pending state on the control, other UI usable |
| > 10 s | Measurable | Yes | Determinate progress, background, notify, cancel |
| > 10 s | Unknown | Yes | Indeterminate indicator, background, notify, cancel |

## Decision table: optimistic or not

| Question | If yes | If no |
| --- | --- | --- |
| Is failure rare (well under a few percent)? | Continue | Do not use optimistic UI |
| Can the change be undone or rolled back cleanly? | Continue | Do not use optimistic UI |
| Is the result free of server-side validation or side effects? | Continue | Show pending state instead |
| Is it free of money, permissions and legal consequences? | Use optimistic UI | Do not use optimistic UI |

## React + Tailwind reference

A small hook that implements `PERF-3` (put it in `src/shared/hooks/` per the frontend skill's structure):

```ts
import { useEffect, useRef, useState } from 'react';

export function useDelayedFlag(active: boolean, delayMs = 250, minMs = 400) {
  const [show, setShow] = useState(false);
  const shownAt = useRef(0);

  useEffect(() => {
    if (active) {
      if (show) return;
      const t = setTimeout(() => {
        shownAt.current = Date.now();
        setShow(true);
      }, delayMs);
      return () => clearTimeout(t);
    }
    if (show) {
      const remaining = Math.max(0, minMs - (Date.now() - shownAt.current));
      const t = setTimeout(() => setShow(false), remaining);
      return () => clearTimeout(t);
    }
  }, [active, show, delayMs, minMs]);

  return show;
}
```

Optimistic update with automatic rollback: either the manual pattern in the frontend skill's `component-flow.md` or React 19's `useOptimistic` for local, low-risk changes. Whichever you use, apply the criteria above first.

## Checklist

- [ ] Each wait in the feature has an entry in the wait-handling table.
- [ ] Indicators are delayed and held; nothing flickers.
- [ ] Long tasks run in background with notification and cancel.
- [ ] Optimistic UI passes the four-question test and has a defined rollback.
- [ ] Prefetch is tied to intent, not applied everywhere.
- [ ] Web Vitals measured against the budget on a throttled network.
