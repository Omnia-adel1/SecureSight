## Spec

<!-- REQUIRED: Link to the spec this PR implements. -->
<!-- Example: docs/specs/03-dashboard.md#police-alerts-dashboard--teammate-a -->

**Implements spec:** docs/specs/<!-- XX-pagename.md -->

**Spec status at time of PR:** <!-- Draft | Review | Approved -->

<!-- If the spec is not yet Approved, explain why you're opening an implementation PR -->

---

## Summary

<!-- One paragraph: what did you build? Be specific about which spec section this covers. -->

---

## Changes

### Implementation
- [ ] Implemented: <!-- list the main features/components built -->
- [ ] All acceptance criteria in the spec section are satisfied
- [ ] No acceptance criteria were skipped (if any were skipped, explain below)

### Design System Compliance
- [ ] Uses dark navy background (`#0A0F1E`)
- [ ] Cyan accent (`#00E5FF`) used correctly for CTAs and highlight states
- [ ] Glassmorphism card pattern applied (background blur, border, shadow)
- [ ] Font is Inter (loaded via `index.html` Google Fonts import)
- [ ] Tailwind design tokens used — no raw hex values hardcoded in className

### Mock Data
- [ ] All dynamic data imported from `src/mock/mockData.js`
- [ ] No data arrays defined inside component files
- [ ] New mock exports (if any) are at the bottom of `mockData.js` with a comment header

### Quality
- [ ] Mobile responsive — verified at 375px and 1440px viewport widths
- [ ] No `console.log` or `debugger` statements in production code
- [ ] `npm run lint` passes with 0 errors
- [ ] No TypeErrors or React warnings in the browser console
- [ ] All animations respect `prefers-reduced-motion: reduce`

### Accessibility
- [ ] All form fields have visible `<label>` elements
- [ ] Icon-only buttons have `aria-label` attributes
- [ ] Error messages use `role="alert"` for screen reader announcement
- [ ] Keyboard navigation works for all interactive elements

---

## Skipped / Out of Scope

<!-- List any spec acceptance criteria you intentionally did NOT implement, and why. -->
<!-- Format: "FR-XX-YY — [criterion text] — Reason: ..." -->

None.

---

## Screenshots

> Add screenshots for both desktop and mobile views.
> You can drag and drop images directly into this text area.

| Desktop (1440px) | Mobile (375px) |
|---|---|
| _(screenshot)_ | _(screenshot)_ |

---

## Testing Notes

<!-- How did you test this? What edge cases did you verify? -->

- Verified login with: correct credentials (approved user), wrong password, pending-status user
- Verified form validation: empty fields, invalid email format, mismatched passwords
- Tested at viewports: 375px, 768px, 1024px, 1440px

---

## Spec Deviations

<!-- If you deviated from the spec for any reason, document it here. -->
<!-- Deviations require retroactive spec update in the same PR or a follow-up spec PR. -->

None.

---

## Reviewer Checklist

> For the reviewer — not the author.

- [ ] Implementation matches the linked spec section
- [ ] Design system compliance verified (colors, glassmorphism, font)
- [ ] Mock data sourced from `mockData.js`
- [ ] No modifications to code outside the contributor's assigned scope
- [ ] Screenshots look correct at both breakpoints
- [ ] No unresolved `[NEEDS CLARIFICATION]` items blocked implementation
