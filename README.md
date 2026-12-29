# Accessibility UI/UX Checklist

A practical, WCAG-aware checklist for designers, developers and reviewers who want to catch accessibility problems before they reach production. It is written for a 15-minute review of a single screen or flow — not as a substitute for testing with disabled people or for a full WCAG audit.

## How to use this checklist

1. Pick one task (for example, "reset a password"), not a whole website.
2. Work through the sections in order and note pass, fail, or not applicable for each item.
3. Record the evidence: the element, what happened, and the assistive technology or input method you used.
4. Fix blockers first — anything that stops a person completing the task — then major friction, then polish.

## 1. Structure and semantics

- [ ] The page has one clear `h1`, and headings follow a logical order without skipping levels for visual size.
- [ ] Landmarks (`header`, `nav`, `main`, `footer`) are present and labelled when there is more than one of the same type.
- [ ] Lists are real lists, tables have header cells, and buttons are `<button>` elements rather than clickable `<div>`s.
- [ ] Link text describes the destination out of context; avoid repeated "click here" or "read more".
- [ ] Decorative images have empty alt text (`alt=""`); informative images describe the information, not "image of…".

## 2. Keyboard and focus

- [ ] Every interactive element can be reached and operated with the keyboard alone.
- [ ] The tab order matches the visual reading order, with no keyboard traps in menus, dialogs or carousels.
- [ ] Focus is always visible, with a clear outline that is not removed by CSS resets.
- [ ] Opening a dialog moves focus into it, closing it returns focus to the control that opened it, and `Esc` closes it.
- [ ] A "skip to content" link is the first focusable element on long pages.

## 3. Colour and contrast

- [ ] Body text meets at least 4.5:1 contrast against its background (3:1 for large text and essential UI boundaries).
- [ ] Information is never conveyed by colour alone — errors, status and required fields also use text or icons.
- [ ] Links inside paragraphs are identifiable without relying only on colour.
- [ ] The design still works in forced-colours / high-contrast mode and with a colour-vision simulator.

## 4. Forms and errors

- [ ] Every input has a persistent visible label; placeholders are hints, not labels.
- [ ] Related fields are grouped with `fieldset` and `legend` (for example, radio-button choices).
- [ ] Instructions, format examples and required-field markers appear before the field, not only after an error.
- [ ] Error messages name the field, explain the problem in plain language, and are announced to screen readers.
- [ ] Autocomplete attributes are set for name, email, address and payment fields so browsers can help.

## 5. Motion, media and timing

- [ ] Animation respects `prefers-reduced-motion`, and nothing flashes more than three times per second.
- [ ] Auto-playing carousels, videos and background motion can be paused, stopped or hidden.
- [ ] Videos have captions, audio has a transcript, and meaningful visuals in video are described or narrated.
- [ ] Session timeouts warn the user in advance and offer a way to extend the time.

## 6. Touch, zoom and reflow

- [ ] Touch targets are at least 24×24 CSS pixels, with 44×44 preferred for primary actions.
- [ ] Content reflows without horizontal scrolling at 320 CSS pixels wide (400% zoom on a 1280px screen).
- [ ] Text can be resized to 200% without loss of content or overlapping controls.
- [ ] Orientation is not locked unless the task genuinely requires it.

## 7. Content and language

- [ ] The page language is declared (`lang` attribute) and changes of language are marked up.
- [ ] Instructions do not rely on shape, position or sound alone ("use the button on the right").
- [ ] Plain language is used for headings, labels and error recovery; jargon is explained on first use.
- [ ] Consistent navigation and consistent identification are used across pages for the same actions.

## A simple testing pass

| Pass | Tool or method | What it catches |
| --- | --- | --- |
| 1 | Keyboard only | Traps, missing focus, illogical order |
| 2 | Zoom to 200% and 400% | Reflow, overlap, clipped text |
| 3 | Screen reader (NVDA, JAWS or VoiceOver) | Names, roles, announcements |
| 4 | Automated checker (axe, Lighthouse) | Contrast, missing labels, ARIA misuse |
| 5 | Reduced motion and forced colours | Animation and colour-only cues |

Automated tools typically find only a portion of issues, so treat a clean automated report as a starting point, not proof of conformance.

## Common failures worth checking first

- Focus outlines removed for aesthetics and never replaced.
- Icon-only buttons with no accessible name.
- Modal dialogs that do not trap or return focus.
- Low-contrast placeholder text used as the only label.
- Custom dropdowns that cannot be operated with arrow keys.

For background reading on why these decisions matter beyond compliance, see [how inclusive choices shape everyday product use](https://www.orbix.studio/blogs/accessibility-in-ui-ux-design).

## Disclosure

Maintained by an SEO Expert at Orbix Studio. This checklist is shared as a general educational resource; it is not legal advice and does not by itself guarantee WCAG conformance.

## Contributing

Corrections and additions are welcome via issues or pull requests. Please cite the relevant WCAG success criterion where you can, and keep examples generic rather than copying client work.

## 8. Status messages and dynamic updates

- [ ] Success, error and progress messages are announced to assistive technology (for example with a live region) without moving focus unexpectedly.
- [ ] Loading states say what is loading, and controls that are temporarily unavailable explain why or become available again when loading finishes.
- [ ] Toasts and banners stay long enough to read, can be dismissed by keyboard, and are not the only place important information appears.
- [ ] When content updates in place (filters, carts, search results), the change in results is announced in words, not only shown visually.


## 9. Data tables and charts

- [ ] Data tables use real header cells with scope, so a screen reader can announce which column and row a value belongs to.
- [ ] Charts have a short text summary of the main trend, plus the underlying numbers in a table or list when the exact values matter.
- [ ] Series in a chart are told apart by more than colour alone — labels, patterns or line styles also differ.
- [ ] Sorting and filtering controls in a table say which column is sorted, in which direction, and how many rows are now shown.
