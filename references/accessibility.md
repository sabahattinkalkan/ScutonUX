# Accessibility (a11y)

## Table of Contents
- [WCAG 2.2 Overview](#wcag-22-overview)
- [Color and Contrast](#color-and-contrast)
- [Keyboard Navigation](#keyboard-navigation)
- [ARIA Patterns](#aria-patterns)
- [Screen Reader Support](#screen-reader-support)
- [Forms and Inputs](#forms-and-inputs)
- [Motion and Animation](#motion-and-animation)
- [Mobile Accessibility](#mobile-accessibility)
- [Testing Tools](#testing-tools)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## WCAG 2.2 Overview

### Conformance Levels
- **A**: Minimum (must meet to be considered accessible)
- **AA**: Standard target (legal requirement in many jurisdictions)
- **AAA**: Enhanced (ideal but rarely achievable fully)

### Four Principles (POUR)
1. **Perceivable**: Content visible/hearable to all (text alternatives, captions, contrast)
2. **Operable**: Interactive with keyboard, touch, voice (no keyboard traps, sufficient time)
3. **Understandable**: Clear language, predictable behavior, error guidance
4. **Robust**: Works with assistive technologies now and in the future

## Color and Contrast

### Minimum Ratios (AA)
| Element | Ratio | Example |
|---------|-------|---------|
| Normal text (< 18px) | 4.5:1 | `#595959` on white |
| Large text (≥ 18px bold / 24px) | 3:1 | `#767676` on white |
| UI components & icons | 3:1 | Borders, icons, focus rings |
| Non-text elements | 3:1 | Charts, graphs, indicators |

### AAA Ratios
- Normal text: 7:1
- Large text: 4.5:1

### Rules
- Never use color alone to convey information (add icons, patterns, text)
- Provide sufficient contrast in both light and dark mode
- Test with color blindness simulators (protanopia, deuteranopia, tritanopia)
- Links in text: 3:1 contrast against surrounding text, plus underline or other non-color indicator

## Keyboard Navigation

### Tab Order
- Follows DOM order (avoid `tabindex` > 0)
- `tabindex="0"`: Add to tab order (custom interactive elements)
- `tabindex="-1"`: Focusable via script only (programmatic focus)
- Skip navigation link: First focusable element on page

### Focus Management
```css
/* Visible focus ring — never remove without replacement */
:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}
/* Remove focus ring for mouse clicks only */
:focus:not(:focus-visible) {
  outline: none;
}
```

### Keyboard Patterns
| Component | Keys |
|-----------|------|
| Button | Enter, Space to activate |
| Link | Enter to follow |
| Menu | Arrow keys to navigate, Enter to select, Escape to close |
| Tab list | Arrow keys between tabs, Enter/Space to activate |
| Dialog/Modal | Tab cycles within, Escape to close, focus trapped |
| Combobox | Arrow keys to navigate options, Enter to select |
| Tree view | Arrow keys (up/down navigate, right expand, left collapse) |

### Focus Trapping (Modals)
When a modal opens:
1. Move focus to first focusable element inside
2. Tab cycles only within modal (trap focus)
3. Escape closes modal
4. Focus returns to trigger element on close

## ARIA Patterns

### Essential Roles
```html
<nav aria-label="Main navigation">
<main>
<aside aria-label="Related articles">
<dialog aria-modal="true" aria-label="Confirm delete">
<div role="alert">Error: invalid email</div>
<div role="status">3 items saved</div>
```

### Live Regions
```html
<!-- Announce dynamic changes to screen readers -->
<div aria-live="polite">Search results updated: 5 items found</div>
<div aria-live="assertive">Error: Payment failed</div>
```

### Common ARIA Attributes
| Attribute | Purpose |
|-----------|---------|
| `aria-label` | Accessible name when no visible text |
| `aria-labelledby` | Reference visible text as label |
| `aria-describedby` | Additional description (help text, errors) |
| `aria-expanded` | Toggle state (accordion, dropdown) |
| `aria-hidden="true"` | Hide decorative elements from screen readers |
| `aria-current="page"` | Current page in navigation |
| `aria-selected` | Selected item in list/grid |
| `aria-invalid="true"` | Invalid form field |
| `aria-required="true"` | Required form field |

### Rule of Thumb
Use semantic HTML first. ARIA is a supplement, not a replacement:
- `<button>` instead of `<div role="button">`
- `<nav>` instead of `<div role="navigation">`
- `<input required>` instead of `<input aria-required="true">`

## Screen Reader Support

### Image Alternatives
```html
<!-- Informative: describe content -->
<img src="chart.png" alt="Revenue grew 25% from Q1 to Q2 2024">

<!-- Decorative: empty alt -->
<img src="divider.svg" alt="">

<!-- Complex: link to full description -->
<img src="diagram.png" alt="System architecture diagram" aria-describedby="arch-desc">
<div id="arch-desc">Full description of the architecture...</div>
```

### Heading Structure
```html
<h1>Page Title</h1>            <!-- One per page -->
  <h2>Section</h2>             <!-- Major sections -->
    <h3>Subsection</h3>        <!-- Sub-topics -->
```
Never skip levels (h1 → h3). Screen readers use headings as navigation.

### Hidden Content
```css
/* Visually hidden but available to screen readers */
.sr-only {
  position: absolute;
  width: 1px; height: 1px;
  padding: 0; margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

## Forms and Inputs

### Labels
Every input MUST have a label:
```html
<!-- Explicit association -->
<label for="email">Email address</label>
<input id="email" type="email" required>

<!-- Implicit association -->
<label>Email address <input type="email" required></label>
```

### Error Messages
```html
<label for="email">Email</label>
<input id="email" type="email" aria-invalid="true" aria-describedby="email-error">
<p id="email-error" role="alert">Please enter a valid email address</p>
```

### Form Requirements
- Group related fields with `<fieldset>` + `<legend>`
- Show errors inline next to the field (not just at top of form)
- Don't rely on placeholder text as the label
- Provide clear submit/error feedback

## Motion and Animation

### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### Rules
- No auto-playing animations that last > 5 seconds without pause control
- No flashing content > 3 times per second
- Provide pause/stop controls for moving content
- `prefers-reduced-motion` must be respected

## Mobile Accessibility

### Touch Targets
- Minimum 44×44pt (iOS) / 48×48dp (Android)
- 8dp minimum spacing between targets

### iOS VoiceOver
- Test swipe navigation through all elements
- Custom actions via `accessibilityCustomActions`
- `accessibilityLabel`, `accessibilityHint`, `accessibilityTraits`

### Android TalkBack
- Content descriptions on all interactive elements
- `importantForAccessibility` to control reading order
- Custom actions via `AccessibilityAction`

### React Native
```tsx
<Pressable
  accessible={true}
  accessibilityLabel="Delete item"
  accessibilityHint="Removes this item from your cart"
  accessibilityRole="button"
>
```

## Testing Tools

### Automated
- **axe DevTools**: Browser extension, CI integration
- **Lighthouse**: Built into Chrome DevTools
- **eslint-plugin-jsx-a11y**: Catch issues at lint time
- **Pa11y**: CLI tool for CI pipelines

### Manual
- **Keyboard only**: Navigate entire app without mouse
- **Screen reader**: VoiceOver (Mac), NVDA (Windows), TalkBack (Android)
- **Zoom**: Test at 200% zoom, verify no content loss
- **Color contrast**: Chrome DevTools color picker

### Testing Checklist Order
1. Automated scan (axe) — catches ~30% of issues
2. Keyboard navigation — catches ~20% more
3. Screen reader walkthrough — catches ~30% more
4. Manual contrast check — catches remaining visual issues

## Anti-Patterns

- **Removing focus outlines**: Never `outline: none` without visible alternative
- **`div` as button**: Use `<button>`. Divs lack keyboard/screen reader support.
- **Color-only indicators**: Red text for errors without icon or border
- **Auto-play audio/video**: Must have pause/mute controls
- **Mouse-only interactions**: Every hover action needs keyboard equivalent
- **Empty links/buttons**: Every interactive element needs accessible name
- **ARIA overuse**: More ARIA !== more accessible. Semantic HTML first.

## Checklist

- [ ] Color contrast AA (4.5:1 text, 3:1 UI) verified
- [ ] All images have appropriate alt text
- [ ] Heading hierarchy is logical (h1 → h2 → h3)
- [ ] All forms have labels, error messages, and descriptions
- [ ] Full keyboard navigation (tab, enter, escape, arrows)
- [ ] Focus visible on all interactive elements
- [ ] Focus trapped in modals, returned on close
- [ ] Skip navigation link present
- [ ] Screen reader tested (VoiceOver or NVDA)
- [ ] `prefers-reduced-motion` respected
- [ ] Touch targets ≥ 44pt (iOS) / 48dp (Android)
- [ ] No color-only information indicators
- [ ] ARIA roles and attributes used correctly
- [ ] Automated a11y scan passes (axe/Lighthouse)
