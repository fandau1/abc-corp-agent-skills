# Accessibility Checklist (WCAG 2.1 AA)

Target: **WCAG 2.1 Level AA** as the minimum for all ABC Corp React UIs.

## Semantics and structure

- [ ] Use semantic HTML first (`button`, `a`, `nav`, `main`, `header`, `footer`, headings).
- [ ] ARIA only when semantics cannot express the role/state; no redundant ARIA.
- [ ] Headings form a logical outline (one `<h1>`, no skipped levels).
- [ ] Landmarks are present so screen readers can jump between regions.
- [ ] Buttons are `<button>` and links are `<a href>` — not a `div` with a click handler.

## Keyboard and focus

- [ ] Every interactive element is reachable and operable by keyboard.
- [ ] Logical tab order; no keyboard traps.
- [ ] Visible focus indicator (never `outline: none` without a replacement).
- [ ] Modals/dialogs trap focus and return it to the trigger on close.
- [ ] Focus moves deliberately on route changes (e.g. to the page heading).
- [ ] Custom widgets implement expected key handlers (Enter/Space/Escape/arrows).

## Forms

- [ ] Every input has a programmatically associated label.
- [ ] Error messages are linked with `aria-describedby` and announced.
- [ ] Required and invalid states are exposed (`aria-required`, `aria-invalid`).
- [ ] Do not rely on placeholder text as the only label.
- [ ] On failed submit, move focus to the first error or an error summary.

## Images and media

- [ ] Informative images have concise, meaningful `alt` text.
- [ ] Decorative images use `alt=""`.
- [ ] Icons that convey meaning have accessible names; icon-only buttons have `aria-label`.
- [ ] Video has captions; audio has transcripts where applicable.

## Colour and contrast

- [ ] Text meets 4.5:1 contrast (large text 3:1); UI components and graphics meet 3:1.
- [ ] Meaning is never conveyed by colour alone (use text, icons, or patterns too).
- [ ] Focus and state styles meet contrast requirements.

## Dynamic content

- [ ] Status messages and toasts use appropriate live regions (`role="status"`, `role="alert"`).
- [ ] Async loading states are announced without being noisy.
- [ ] Animations respect `prefers-reduced-motion`.

## Testing

- [ ] Automated checks (e.g. `jest-axe`, axe DevTools) run in tests/CI on key components.
- [ ] Manual checks: keyboard-only pass, screen-reader spot check, zoom to 200%.
- [ ] Automated tools do not catch everything — a manual keyboard pass is required.
