# `/uxperience copy`

**Purpose:** review and rewrite functional microcopy: labels, buttons, messages, empty states, confirmations, help text.

**Usage:** `/uxperience copy [target] [--lang <code>] [--focus errors|empty|buttons|dialogs] [--brief]`

**Input:** screen text, a message file, a component, or a pasted list of strings.

**Loads:** `functional-microcopy.md`, `errors.md`.

## Procedure

1. Collect the strings with their context (where they appear, what triggers them).
2. Check each against `COPY-1..13`: user's words, verb + object buttons, error anatomy, empty-state pattern, confirmation mirroring, one term per concept, locale formats.
3. Detect terminology conflicts and propose glossary entries.
4. Rewrite in the product's language (`--lang` or inferred), keeping brand voice untouched.
5. Flag strings that depend on locale (dates, numbers, plurals) and on text expansion.

## Output

Table `Where | Before | After | Rule`, followed by glossary candidates and a short list of locale or i18n risks.

## Notes

- Voice and tone are out of scope; if the project has brand guidelines, defer to them.
- Do not invent product facts (limits, prices, durations); mark placeholders explicitly.
