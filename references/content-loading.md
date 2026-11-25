# Content Loading

**Anchors:** P1 P5 P8 P9 · N1 N5 N8 N9 · S3 S5

The concrete patterns for showing content while it loads, when it is missing and when the network is unreliable. The psychology and thresholds behind them are in `perceived-performance.md`. Deliverable template: `templates/state-matrix.md`.

The frontend skill's `loader-pattern.md` defines the mechanism (deferred loaders, `Suspense` + `Await`, skeleton component placement). This reference defines **what each region shows and when**.

## Rules

- **LOAD-1 Every async region defines its full state set:** idle, loading, success, empty, error, partial, offline, stale. Missing states are the most common source of broken-feeling interfaces. *Deviation reasonable when:* a state cannot occur (a static region has no loading); say so in the spec.
- **LOAD-2 Choose the indicator by the content, not by habit.** Skeleton for a region whose layout is known; spinner for a short unknown action inside a control; progress bar for a long measurable task. Never a full-page spinner for a page that can load in parts.
- **LOAD-3 Skeletons mirror the final geometry.** Same dimensions and position as the content, so nothing jumps when it arrives (target CLS ≤ 0.1). Skip the skeleton for loads that finish within the delay threshold (`PERF-3`). Mark the region busy for assistive technology.
- **LOAD-4 Critical first, secondary deferred, each region on its own.** Block only on the data without which the page makes no sense; defer the rest; loading and errors are scoped per region.
- **LOAD-5 Render incrementally and stay interactive.** Show what you have; the page remains usable while the rest arrives.
- **LOAD-6 Three different empties.** First-use (nothing yet: explain and invite the first action), no-results (a query or filter matched nothing: offer to clear or relax it), cleared (the user emptied it: confirm and offer undo or next step). Each has its own message and action (`COPY-4`).
- **LOAD-7 Reserve space for media and fonts.** Give images and embeds dimensions; lazy-load below the fold; avoid layout shift from late fonts.
- **LOAD-8 Incremental fetch keeps what's loaded.** "Load more" and infinite scroll show the pending state in place; a failed page retries in place without discarding the pages already loaded.
- **LOAD-9 Offline and slow networks degrade gracefully.** Show cached data with a stale indicator, queue user actions where safe, display sync status, and say what will happen when the connection returns. *Deviation reasonable when:* the product is useless offline (live trading); then state it clearly and block the flows that need the network.
- **LOAD-10 Revalidate quietly.** Background refresh updates content in place with a subtle indicator; it never blanks the view or moves what the user is reading or about to click.

## Decision table: which indicator

| Situation | Indicator |
| --- | --- |
| A region (list, card, table) with a known layout | Skeleton of that layout |
| A button-triggered action that takes about a second | Pending state on the button (text + spinner) |
| Navigation between pages | Subtle global progress; keep the old page until the new one is ready or show the new skeleton |
| Upload, export, import | Determinate progress, cancel, notify |
| Background refresh of visible data | Small "updating" cue; content stays |
| Content that may take > 10 s with unknown length | Indeterminate indicator + explanation + background |

## State matrix (per region)

| State | What the user sees | Actions available | Notes |
| --- | --- | --- | --- |
| Idle | Placeholder or nothing | Start | Before the first request |
| Loading | Skeleton or indicator | Cancel if long | Delay and hold (`PERF-3`) |
| Success | Content | All | |
| Empty (first-use) | Explanation + first action | Create/import | `LOAD-6` |
| Empty (no results) | What was searched + reset | Clear filters | `LOAD-6` |
| Error | Scoped message + retry | Retry, contact | `ERR-2` `ERR-3` |
| Partial | Content + notice of what's missing | Retry the missing part | |
| Offline | Cached content + offline cue | Queued actions | `LOAD-9` |
| Stale | Content + "last updated" | Refresh | `LOAD-10` |

## React + Tailwind reference

Per-section loading with the frontend skill's deferred loader (see `loader-pattern.md` there for the loader itself):

```tsx
<Suspense fallback={<UsersSkeleton />}>
  <Await resolve={users} errorElement={<SectionError message="We couldn't load the users." onRetry={revalidate} />}>
    {(rows) => (rows.length === 0 ? <EmptyUsers /> : <UsersTable data={rows} />)}
  </Await>
</Suspense>
```

A skeleton that reserves the final size and is announced as busy (use the project's design tokens for color):

```tsx
export function UsersSkeleton() {
  return (
    <div aria-busy="true" aria-live="polite">
      <span className="sr-only">Loading users</span>
      {Array.from({ length: 5 }).map((_, i) => (
        <div key={i} className="h-12 w-full motion-safe:animate-pulse rounded bg-neutral-200" aria-hidden="true" />
      ))}
    </div>
  );
}
```

Images with reserved space:

```tsx
<img src={url} width={320} height={180} loading="lazy" decoding="async" alt="" className="h-auto w-full" />
```

If the project uses TanStack Query or SWR, keeping the previous data while refetching (for example `placeholderData: keepPreviousData` in TanStack Query v5) implements `LOAD-10`.

## Checklist

- [ ] Every async region has the full state matrix.
- [ ] Skeletons match final geometry; no layout shift on arrival.
- [ ] Loading and errors are scoped per region.
- [ ] The three empties are distinct, each with a next action.
- [ ] Failed incremental fetches retry in place.
- [ ] Offline behavior defined: cached data, queued actions, sync status.
- [ ] Revalidation does not blank or move content.
