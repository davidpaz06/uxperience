# Functional Microcopy

**Anchors:** P2 P4 P9 P11 · N2 N4 N9 N10 · S1

Functional microcopy is the text that makes an interface usable: labels, buttons, messages, empty states, confirmations, help. **Brand voice and tone are out of scope** (they belong to the project's brand guidelines or design system); this reference makes the words clear, consistent and actionable.

Write generated copy in the product's language (`--lang` or inferred from the project). The rules below apply in any language.

## Rules

- **COPY-1 Use the user's words.** Domain terms the audience already uses; no internal names, jargon or database vocabulary ("record", "entity", "payload"). *Deviation reasonable when:* the audience is technical and the term is the industry standard.
- **COPY-2 Buttons say what happens.** Verb + object ("Save changes", "Send invoice"); destructive actions are named plainly ("Delete project"); avoid "OK", "Submit", "Yes/No" when a specific verb fits.
- **COPY-3 Error copy follows `ERR-3`.** What happened, why if known, what to do; no blame, no codes alone.
- **COPY-4 Empty states: what this is, why it's empty, what to do next.** First-use: invite the first action. No-results: show what was searched and offer to clear it. Cleared: confirm and offer undo or next step (`LOAD-6`).
- **COPY-5 Confirmation dialogs mirror the action.** Title states the action; body states the consequence and whether it can be undone; buttons repeat the verbs ("Delete project" / "Keep project"), not "OK / Cancel".
- **COPY-6 Success messages state what happened and where to find it.** Short; no celebration for routine actions ("Invoice sent to ana@example.com", not "Success!").
- **COPY-7 One term per concept.** Keep a glossary; do not alternate "workspace / project / space" for the same thing (S1, N4). Use the same wording for the same action everywhere.
- **COPY-8 Calm, direct, no blame.** Active voice, plain sentences, no exclamation marks or humor in errors, no scary language for recoverable issues.
- **COPY-9 Help is short, contextual and findable.** Helper text and tooltips answer the question at the point it arises; tooltips never hold essential information (touch and keyboard users miss them); link to deeper help for the rest. (N10)
- **COPY-10 Formats are locale-aware and unambiguous.** Dates, numbers, currency, units and names come from the user's locale (`Intl.DateTimeFormat`, `Intl.NumberFormat`), never hand-formatted. The same language differs by market: Spanish for Spain, Venezuela and Mexico differ in vocabulary, currency and register (for example addressing groups with "vosotros" or "ustedes", or "ordenador" vs "computadora"); test copy per locale instead of assuming one Spanish.
- **COPY-11 Internationalization readiness.** Externalize strings; use plural-aware message formats rather than concatenation; allow for text expansion of roughly 30–40%; do not embed text in images.
- **COPY-12 Don't repeat the label in the placeholder or the error.** "Email" label, hint "name@company.com", error "Enter a valid email, like name@company.com".
- **COPY-13 Say how long or how much when it matters.** "This can take a few minutes", "Costs 5 credits", "3 of 5 steps done".

## Patterns

**Error:** `[What happened]. [Why, if known]. [What to do].`
**Empty (first-use):** `[What goes here]. [Benefit]. [Primary action].`
**Confirmation:** title `Delete "Q4 plan"?` · body `This removes it for everyone and can't be undone.` · buttons `Delete plan` / `Keep plan`.
**Success:** `[Result] [where / to whom].`

## Before / after

| Where | Before | After | Rule |
| --- | --- | --- | --- |
| Button | Submit | Create account | COPY-2 |
| Dialog | Are you sure? OK / Cancel | Delete "Q4 plan"? Delete plan / Keep plan | COPY-5 |
| Empty list | No data | You haven't added any clients yet. Add your first client to start invoicing. | COPY-4 |
| Error | Error: 403 | You don't have access to this report. Ask an admin to share it with you. | COPY-3 |
| Success | Success! | Invoice sent to ana@example.com | COPY-6 |
| Field error | Invalid | Enter a date as DD/MM/YYYY | COPY-12 |

## React + Tailwind reference

Locale-aware formatting, never by hand:

```ts
const money = (value: number, locale: string, currency: string) =>
  new Intl.NumberFormat(locale, { style: 'currency', currency }).format(value);

const date = (d: Date, locale: string) =>
  new Intl.DateTimeFormat(locale, { dateStyle: 'medium' }).format(d);
```

Plurals without concatenation (`Intl.PluralRules` or the project's i18n library):

```ts
const pr = new Intl.PluralRules('en');
const label = (n: number) => (pr.select(n) === 'one' ? `${n} item` : `${n} items`);
```

Keep all user-facing strings in one place per feature (a messages file) so wording stays consistent and translatable.

## Checklist

- [ ] No internal jargon; terms match the glossary.
- [ ] Buttons use verb + object; destructive actions are named.
- [ ] Error, empty, confirmation and success copy follow the patterns.
- [ ] Help text is short, contextual and not the only source of essential information.
- [ ] Dates, numbers and currency come from the locale; plurals handled.
- [ ] Copy tested per target locale, with room for expansion.
