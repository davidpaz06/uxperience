# Accessibility

**Anchors:** P7 P1 P5 · N7 N1 N5 · S2 (supports P9)

Accessibility is part of UX because it decides who can complete the task at all, and most of its practices (keyboard support, clear focus, labelled controls, readable status messages) also help everyone in poor conditions: bright sun, one hand, a broken trackpad, a slow connection.

**Baseline: WCAG 2.2 level AA.** Color, type and spacing choices belong to UI; this reference defines the behavior and the measurable thresholds those choices must meet. Legal exposure varies by product and market (for example, EU accessibility legislation applies to certain consumer services); flag it when a deviation drops below AA.

## Rules

- **A11Y-1 Native HTML first; ARIA fills gaps.** A `button`, `a`, `input`, `select`, `dialog`, `details` carries semantics, keyboard behavior and focus for free. Add ARIA only where no native element exists, and keep roles, states and properties accurate. *Deviation reasonable when:* a custom widget is unavoidable; follow the WAI-ARIA Authoring Practices pattern.
- **A11Y-2 Everything operable by keyboard.** Logical focus order, visible focus indicator that is never hidden by sticky headers (WCAG 2.4.7, 2.4.11), no keyboard traps (2.1.2), a skip link to main content (2.4.1). Provide a non-dragging alternative to any drag interaction (2.5.7).
- **A11Y-3 Manage focus on change.** Modals trap focus and restore it to the trigger on close; after a route change move focus to the new page heading or announce the new title; when an error or dynamic content demands action, move focus to it. Prefer the native `<dialog>` or a vetted library (Radix, React Aria) over a hand-rolled modal.
- **A11Y-4 Names, roles, states.** Every control has an accessible name; mark `aria-invalid`, `aria-describedby`, `aria-expanded`, `aria-busy`, `aria-current` accurately; icon-only buttons have a text alternative. Use consistent labels for the same function (`3.2.4`) and consistent help placement (`3.2.6`).
- **A11Y-5 Announce status.** Async results, toasts, validation summaries and progress use live regions (`role="status"`/`aria-live="polite"` by default; `role="alert"` only for urgent errors) so users of assistive technology are told without moving focus (WCAG 4.1.3).
- **A11Y-6 Contrast and non-color signals.** Text 4.5:1 (3:1 for large text), UI components and meaningful graphics 3:1 (1.4.3, 1.4.11); never convey meaning by color alone (1.4.1). The choice of color is UI's; verify the ratio here.
- **A11Y-7 Target size.** At least 24×24 CSS px (WCAG 2.5.8, AA); 44×44 px recommended for touch (Apple HIG 44 pt; Material 48 dp), with adequate spacing.
- **A11Y-8 Respect motion preferences.** Honor `prefers-reduced-motion`; no auto-moving content longer than 5 s without pause, stop or hide (2.2.2); no flashing.
- **A11Y-9 Reflow and zoom.** Usable at 320 CSS px wide without two-dimensional scrolling and at 200% text zoom (1.4.10, 1.4.4); do not lock orientation or disable zoom.
- **A11Y-10 Time is adjustable.** Warn before session expiry and let the user extend (2.2.1); do not make toasts or timed messages vanish before they can be read.
- **A11Y-11 Structure.** One `h1`, a coherent heading hierarchy, landmarks (`header`, `nav`, `main`, `footer`), proper table markup with headers, lists as lists.
- **A11Y-12 Alternatives for media.** Meaningful images have text alternatives; decorative ones have empty `alt`; video has captions; audio has transcripts.
- **A11Y-13 Forms and errors.** Labels, instructions and errors are programmatically associated (`3.3.1`, `3.3.2`, `3.3.3`); important or irreversible submissions are reviewable or reversible (`3.3.4`). See `forms.md`.
- **A11Y-14 Verify, don't assume.** Combine automated scans (catch roughly a third of issues at best), a keyboard-only pass and a screen reader smoke test (NVDA with Firefox or Chrome on Windows, VoiceOver with Safari on macOS and iOS). See `verification.md`.

## Quick reference: thresholds

| Item | Threshold | WCAG |
| --- | --- | --- |
| Text contrast | 4.5:1 (large text 3:1) | 1.4.3 AA |
| UI component / graphic contrast | 3:1 | 1.4.11 AA |
| Target size | ≥ 24×24 px (44×44 recommended) | 2.5.8 AA |
| Reflow | No horizontal scroll at 320 px | 1.4.10 AA |
| Text resize | Usable at 200% | 1.4.4 AA |
| Moving content | Pause/stop if > 5 s | 2.2.2 A |
| Focus | Visible and not obscured | 2.4.7, 2.4.11 AA |
| Status messages | Programmatically announced | 4.1.3 AA |

## React + Tailwind reference

Skip link and focused heading on route change:

```tsx
<a href="#main" className="sr-only focus:not-sr-only focus:absolute focus:left-2 focus:top-2">
  Skip to main content
</a>
<main id="main">…</main>
```

```tsx
// after navigation, move focus to the page heading
const headingRef = useRef<HTMLHeadingElement>(null);
useEffect(() => { headingRef.current?.focus(); }, []);
<h1 ref={headingRef} tabIndex={-1}>Users</h1>
```

Live region for async results:

```tsx
<div role="status" aria-live="polite" className="sr-only">{statusMessage}</div>
```

Reduced motion and native dialog:

```tsx
<div className="motion-safe:animate-pulse motion-reduce:animate-none" />

const ref = useRef<HTMLDialogElement>(null);
<dialog ref={ref} aria-labelledby="dlg-title" onClose={restoreFocus}>…</dialog>
// open with ref.current?.showModal(); Escape and focus trapping are native
```

## Checklist

- [ ] Whole feature usable with the keyboard only; focus always visible.
- [ ] Focus moves correctly on route change, modal open/close and errors.
- [ ] Every control has an accessible name; states are exposed.
- [ ] Status and errors are announced.
- [ ] Contrast and target sizes measured and within thresholds.
- [ ] Reduced motion honored; reflow at 320 px and 200% zoom pass.
- [ ] Automated scan clean; screen reader smoke test done.
