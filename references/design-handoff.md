# Design Handoff

## Table of Contents
- [Handoff Principles](#handoff-principles)
- [Specification Documents](#specification-documents)
- [Component Documentation](#component-documentation)
- [Design-to-Code Mapping](#design-to-code-mapping)
- [Collaboration Workflow](#collaboration-workflow)
- [Tools and Formats](#tools-and-formats)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Handoff Principles

### Core Rules
1. **Tokens are the contract**: Design and code share the same token values
2. **Components are the units**: Document per-component, not per-screen
3. **States are complete**: Every component shows all states (default, hover, active, disabled, error, loading, empty)
4. **Responsive is explicit**: Show behavior at each breakpoint, not just desktop
5. **Edge cases are documented**: Long text, missing data, RTL, dark mode

## Specification Documents

### Screen Spec Template
```
Screen: [Name]
Route: /path/to/screen
Status: [Design Complete | In Review | Approved]

Layout:
- Grid: 12-column, 24px gutter
- Container: max-width 1280px, centered
- Sidebar: 280px fixed (collapsible on mobile)

Components Used:
- Header (variant: dashboard)
- DataTable (columns: name, status, date, actions)
- Pagination (variant: compact)
- Empty State (variant: no-data)

Responsive Behavior:
- Desktop (>1024px): Sidebar + content grid
- Tablet (768-1024px): Sidebar collapses to icon-only
- Mobile (<768px): Sidebar becomes bottom sheet, single column

Interactions:
- Table row hover: Highlight bg (surface-hover)
- Sort click: Toggle asc/desc, update icon
- Bulk select: Checkbox in header selects all visible
```

### Spacing Annotations
```
┌─────────────────────────────┐
│ 24px padding                │
│  ┌──────────────────────┐   │
│  │ Card                 │   │
│  │  16px padding        │   │
│  │  ┌─────────────┐     │   │
│  │  │ Content      │     │   │
│  │  └─────────────┘     │   │
│  └──────────────────────┘   │
│         ↕ 16px gap          │
│  ┌──────────────────────┐   │
│  │ Next Card            │   │
│  └──────────────────────┘   │
└─────────────────────────────┘
```

## Component Documentation

### Component Spec Structure
```
Component: Button
Category: Atom

Variants:
  primary | secondary | ghost | outline | danger

Sizes:
  sm (h=32, px=12, text=14)
  md (h=40, px=16, text=14)
  lg (h=48, px=24, text=16)

Props:
  variant: 'primary' | 'secondary' | 'ghost' | 'outline' | 'danger'
  size: 'sm' | 'md' | 'lg'
  disabled: boolean
  loading: boolean
  leftIcon: ReactNode
  rightIcon: ReactNode
  fullWidth: boolean

States:
  default  → bg: primary, text: white
  hover    → bg: primary-hover
  active   → bg: primary-active
  focus    → ring: 2px primary offset 2px
  disabled → opacity: 50%, cursor: not-allowed
  loading  → spinner replaces text, disabled interaction

Accessibility:
  role: button
  aria-disabled: when disabled
  aria-busy: when loading
  keyboard: Enter/Space to activate

Tokens Used:
  bg: color.primary.default
  text: color.text.inverse
  radius: radius.md (8px)
  shadow: none (primary) | shadow.sm (secondary)
  font: typography.label (14px, 500)
  transition: motion.duration.fast (150ms)
```

### State Matrix
```
          | Default | Hover | Active | Focus | Disabled | Loading |
Primary   | ✅       | ✅     | ✅      | ✅     | ✅        | ✅       |
Secondary | ✅       | ✅     | ✅      | ✅     | ✅        | ✅       |
Ghost     | ✅       | ✅     | ✅      | ✅     | ✅        | ✅       |
Outline   | ✅       | ✅     | ✅      | ✅     | ✅        | ✅       |
Danger    | ✅       | ✅     | ✅      | ✅     | ✅        | ✅       |
```

## Design-to-Code Mapping

### Token Translation
```
Design (Figma)          →  Code (CSS/JS)
───────────────────────────────────────
Primary/600             →  var(--color-primary-default)
Body/Regular            →  var(--typography-body-md)
Spacing/16              →  var(--space-4)
Radius/Medium           →  var(--radius-md)
Shadow/Medium           →  var(--shadow-md)
```

### Component Mapping
```
Design (Figma Component) →  Code (React Component)
────────────────────────────────────────────────
.Button/Primary/Medium   →  <Button variant="primary" size="md">
.Input/Default           →  <Input />
.Card/Elevated           →  <Card variant="elevated">
.Badge/Success           →  <Badge intent="success">
```

### Responsive Mapping
```
Design Frame   →  CSS Breakpoint
──────────────────────────────
Mobile (375px) →  default (mobile-first)
Tablet (768px) →  @media (min-width: 768px)
Desktop (1280px) → @media (min-width: 1280px)
```

## Collaboration Workflow

### Design → Dev Handoff Process
```
1. Designer: Finalize designs with all states
2. Designer: Add annotations (spacing, behavior notes)
3. Designer: Update component library in Figma
4. Designer: Mark as "Ready for Dev" in project tool
5. Dev: Review spec, ask questions
6. Dev: Implement using design tokens + component library
7. Dev: Request design review (staging link)
8. Designer: Review implementation, file issues for mismatches
9. Both: Approve and merge
```

### Review Checklist (Designer → Dev)
```
□ Colors match token values (not hex-picked from screenshot)
□ Spacing follows the 4px grid
□ Typography uses defined text styles
□ Responsive behavior matches spec
□ All states implemented (hover, focus, error, loading, empty)
□ Animations match timing/easing spec
□ Accessibility: focus rings, ARIA, keyboard nav
□ Dark mode (if applicable)
□ RTL (if applicable)
□ Edge cases: long text, missing data, slow network
```

## Tools and Formats

### Design Token Sync
| Tool | Format | Platforms |
|------|--------|-----------|
| Style Dictionary | JSON → CSS/JS/iOS/Android | All |
| Tokens Studio | Figma → JSON → Code | Web, Mobile |
| Figma Variables API | Figma → JSON (direct) | Web |
| Supernova | Figma → Multi-platform | All |

### Documentation Tools
- **Storybook**: Interactive component documentation + playground
- **Chromatic**: Visual regression testing for components
- **ZeroHeight**: Design system documentation site
- **Figma Dev Mode**: Inspect specs directly in Figma

### Storybook Setup
```tsx
// button.stories.tsx
export default { title: 'UI/Button', component: Button };

export const Primary = { args: { variant: 'primary', children: 'Click me' } };
export const AllVariants = () => (
  <div style={{ display: 'flex', gap: 8 }}>
    {['primary', 'secondary', 'ghost', 'outline', 'danger'].map(v => (
      <Button key={v} variant={v}>{v}</Button>
    ))}
  </div>
);
```

## Anti-Patterns

- **Screenshot-based handoff**: Developers guessing colors/spacing from screenshots
- **Missing states**: Only showing "happy path" — no error, loading, empty, disabled
- **Desktop only**: No responsive specs → developers improvise mobile layout
- **Undocumented interactions**: "It should feel right" → specify timing, easing, triggers
- **Token drift**: Design and code using different values for the same concept
- **One-way handoff**: Design throws over the wall — needs iterative collaboration

## Checklist

- [ ] All screens have annotated specs (spacing, layout, components)
- [ ] Component library documented with all variants and states
- [ ] Design tokens synced between Figma and code
- [ ] Responsive behavior specified at each breakpoint
- [ ] Interaction specs with timing and easing values
- [ ] Edge cases documented (long text, missing data, errors)
- [ ] Accessibility requirements per component
- [ ] Storybook (or equivalent) set up for component playground
- [ ] Design review process established (staging → review → approve)
- [ ] Dark mode and RTL variations documented (if applicable)
