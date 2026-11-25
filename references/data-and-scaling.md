# Data and Scaling

**Anchors:** P6 P7 P8 P1 · N6 N7 N8 N1 · S2 S8

Lists, tables, search, filters and dashboards are where interfaces meet volume. The pattern that works at 20 rows breaks at 20,000. This reference covers the **interaction** with data at scale; query performance and data modeling belong to the backend and database skills.

## Rules

- **DATA-1 Pick the navigation pattern by task.** Pagination for goal-oriented work, comparison and when position matters; "load more" for browsing with a footer or when users sometimes want to stop; infinite scroll only for feeds where there is no end goal and no need to reach the footer. *Deviation reasonable when:* the product's norm differs (a social feed) or analytics show another pattern performs better.
- **DATA-2 Do the work on the server past a few hundred rows.** Server-side pagination, filtering and sorting; virtualize long rendered lists (TanStack Virtual, react-window). Client-side everything is fine for small, bounded sets.
- **DATA-3 List state lives in the URL.** Page, sort, filters, query and selected tab are in the URL so refresh, back and sharing work (`FL-6`).
- **DATA-4 Restore context.** Returning from a detail view restores scroll position, filters, selection and page.
- **DATA-5 Search that helps.** Debounce (`INT-4`), echo the query, highlight matches, show result counts, recover from zero results (suggest fixes, offer to clear filters), and offer recent searches (recognition over recall).
- **DATA-6 Filters are visible and reversible.** Active filters appear as removable chips; show the result count; a "Clear all" is always present; defaults are sensible and stated.
- **DATA-7 Sorting is predictable.** A sensible default, a visible indicator of column and direction, and a stable order so rows do not shuffle between loads.
- **DATA-8 Tables serve scanning.** Sticky header, discoverable row actions, column prioritization on small screens (collapse or scroll with a clear cue), density options when users live in the table. Do not hide critical actions behind hover.
- **DATA-9 Bulk actions are explicit.** A clear selection model (this page vs all matching results), a visible selected count, confirmation scaled to impact, and undo where possible.
- **DATA-10 Large operations run in the background.** Imports, exports and mass updates show progress, can be cancelled, continue if the user leaves and notify on completion (`PERF-4`).
- **DATA-11 Real-time updates don't move content under the cursor.** Show "N new items" and let the user apply them; never reorder rows while someone is reading or clicking.
- **DATA-12 Dashboards have a hierarchy.** Few headline numbers, comparison or trend for context, drill-down to detail; every number states its period and source. *Deviation reasonable when:* an operations dashboard intentionally shows dense live data.
- **DATA-13 Know the thresholds where the pattern changes.** Plan the next pattern before you need it (see table).

## Decision table: list navigation

| Situation | Pattern |
| --- | --- |
| Users compare items, jump to a specific page, need position | Pagination |
| Browsing, may stop anywhere, footer matters | "Load more" |
| Endless feed, no end goal | Infinite scroll with a way back to top and preserved position |
| Small bounded set (up to roughly 100) | Show all, with client-side filter |

## Scaling thresholds (starting points; tune with real data)

| Size | Approach |
| --- | --- |
| Up to ~100 rows | Client-side filter/sort, no pagination |
| ~100–1,000 | Server-side pagination or "load more"; client sort of the loaded page only if stated |
| ~1,000–100,000 | Server-side filter/sort/search; virtualize rendering; saved views |
| 100,000+ | Server-driven everything; faceted search; background exports; consider whether a table is the right UI |

## React + Tailwind reference

List state in the URL (the frontend skill's `routing.md` covers routing itself):

```tsx
const [params, setParams] = useSearchParams();
const page = Number(params.get('page') ?? 1);
const sort = params.get('sort') ?? 'created_desc';
const q = params.get('q') ?? '';

const update = (next: Record<string, string | undefined>) =>
  setParams((prev) => {
    const p = new URLSearchParams(prev);
    Object.entries(next).forEach(([k, v]) => (v ? p.set(k, v) : p.delete(k)));
    if (!('page' in next)) p.delete('page'); // changing filters resets the page
    return p;
  });
```

Active filters as removable chips with a result count:

```tsx
<ul aria-label="Active filters" className="flex flex-wrap gap-2">
  {chips.map((c) => (
    <li key={c.key}>
      <button type="button" onClick={() => update({ [c.key]: undefined })}>
        {c.label} <span aria-hidden="true">×</span><span className="sr-only">Remove filter {c.label}</span>
      </button>
    </li>
  ))}
</ul>
<p role="status">{total} results</p>
```

## Checklist

- [ ] Navigation pattern chosen by task and size; next threshold known.
- [ ] Page, sort, filters and query are in the URL; back and refresh work.
- [ ] Search echoes the query and recovers from zero results.
- [ ] Active filters visible and removable; result count shown.
- [ ] Bulk actions have an explicit selection model and a confirmation or undo.
- [ ] Live updates never move content under the cursor.
- [ ] Large operations run in the background with progress and notification.
