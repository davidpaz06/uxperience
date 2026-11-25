# Forms

**Anchors:** P5 P6 P9 P10 P7 · N5 N6 N9 · S4 S5 S8

Forms are where users give you something: effort, data, trust. Every unnecessary field, ambiguous error or lost entry costs conversions and goodwill. Deliverable template: `templates/form-policy.md`.

The frontend skill's `form-validation.md` fixes the tooling and file placement (Zod + react-hook-form, `.schema.ts` beside the page). This reference defines the **behavior** of the form.

## Rules

- **FORM-1 Persistent, visible labels.** Every field has a label that stays visible; a placeholder is a hint, never a label. *Deviation reasonable when:* a single-field search with an icon and an accessible name (still label it for assistive tech).
- **FORM-2 Ask only what you need.** Remove fields you cannot justify; mark optional ones (not required ones, when most are required); set defaults; use `autocomplete` tokens so browsers and password managers can fill. Do not ask for the same information twice in one process (WCAG 3.3.7). *Deviation reasonable when:* a regulation or a downstream system requires the field.
- **FORM-3 Right input type and keyboard.** Use the correct `type`, `inputMode` and `enterKeyHint` so mobile shows the right keyboard; do not use `type="number"` for identifiers such as phone or card numbers.
- **FORM-4 Validation timing: reward early, punish late.** Validate a field when it loses focus the first time; once it shows an error, re-validate as the user types so the error clears the moment it's fixed; validate everything on submit. Never flag a field while the user is typing in it for the first time. *Deviation reasonable when:* constraints must be visible while typing (password strength, character counters), then show them as guidance, not as errors.
- **FORM-5 Errors next to the field, specific, and connected.** Place the message adjacent to the field, say what to fix, link it with `aria-describedby`, mark the field `aria-invalid`. On submit, move focus to the first invalid field and, for long forms, show a summary with links. (See `ERR-3`.)
- **FORM-6 Constrain instead of reject; accept flexible formats.** Use pickers, steppers and masks where they remove errors; accept spaces, dashes and case variants and normalize them (a phone number typed with spaces is a valid phone number). *Deviation reasonable when:* a mask hurts more than it helps (names, addresses).
- **FORM-7 Submit state is visible and safe.** On submit the control shows a pending state and ignores repeats; the rest of the form stays readable. Do not silently disable the button before the user understands why. (See `INT-3`, `INT-9`.)
- **FORM-8 Server errors map to fields.** Map field-level server errors to their fields; show non-field errors in a form-level message; never lose entered data (`ERR-5`).
- **FORM-9 Preserve data.** Keep values across errors, accidental navigation and refresh; autosave drafts for long forms; warn before discarding only when there are unsaved changes. *Deviation reasonable when:* sensitive fields must not persist (card numbers, one-time codes).
- **FORM-10 Passwords and authentication.** Allow paste and password managers; offer show/hide; state the rules up front, not after failure; do not require memorizing or transcribing to authenticate (WCAG 3.3.8); explain what happens on forgotten password. *Deviation reasonable when:* a security policy forbids paste; document the tradeoff.
- **FORM-11 Multi-step forms.** Show progress, allow back without losing input, validate per step, end with a review step for consequential data and a confirmation (`FL-4`, `FL-5`).
- **FORM-12 Irreversible submits get a summary.** Before committing money, deletions or legal consent, show what will happen and let the user go back (`FL-10`).
- **FORM-13 Closure.** After a successful submit, confirm what was saved or sent and where the user lands next; do not leave a filled form in place as if nothing happened.

## Decision table: validation timing

| Moment | Behavior |
| --- | --- |
| While typing, first time | No error. Guidance only (counter, strength meter) |
| On blur, first time | Validate; show error if invalid |
| While typing after an error | Re-validate live; clear the error as soon as valid |
| On submit | Validate all; focus the first invalid field; summary for long forms |
| After server response | Map errors to fields; keep values |

## React + Tailwind reference

With react-hook-form, `mode: 'onTouched'` validates on the first blur and then on every change, which is `FORM-4`:

```tsx
const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<LoginFormValues>({
  resolver: zodResolver(loginSchema),
  mode: 'onTouched',
});

<form onSubmit={handleSubmit(onSubmit)} noValidate>
  <label htmlFor="email">Email</label>
  <input
    id="email"
    type="email"
    autoComplete="email"
    inputMode="email"
    aria-invalid={errors.email ? 'true' : 'false'}
    aria-describedby={errors.email ? 'email-error' : undefined}
    {...register('email')}
  />
  {errors.email && <p id="email-error">{errors.email.message}</p>}

  <button type="submit" aria-disabled={isSubmitting} onClick={(e) => isSubmitting && e.preventDefault()}>
    {isSubmitting ? 'Signing in…' : 'Sign in'}
  </button>
</form>
```

Focus the first invalid field on submit failure: react-hook-form does this by default (`shouldFocusError: true`); keep it on. Map server field errors with `setError('email', { message })`.

## Checklist

- [ ] Every field has a persistent label; required/optional is clear.
- [ ] Types, `autocomplete`, `inputMode` correct.
- [ ] Validation follows the timing table; first invalid field gets focus on submit.
- [ ] Errors are adjacent, specific, linked to the field, announced.
- [ ] Submit shows pending and ignores repeats; server errors map to fields.
- [ ] Input survives errors, refresh and navigation (except sensitive fields).
- [ ] Multi-step forms have progress, back, review and closure.
- [ ] Password fields accept paste and password managers.
