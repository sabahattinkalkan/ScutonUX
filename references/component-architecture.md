# Component Architecture

## Table of Contents
- [Atomic Design](#atomic-design)
- [Component API Design](#component-api-design)
- [Composition Patterns](#composition-patterns)
- [State Management](#state-management)
- [Naming Conventions](#naming-conventions)
- [File Structure](#file-structure)
- [Cross-Platform Components](#cross-platform-components)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Atomic Design

### Hierarchy

**Atoms** — Smallest indivisible UI elements:
- Button, Input, Textarea, Select, Checkbox, Radio
- Badge, Tag, Avatar, Icon, Spinner, Skeleton
- Tooltip, Divider, Link, Label

**Molecules** — Atoms combined for a single purpose:
- FormField (Label + Input + Error)
- SearchBar (Input + Icon + Button)
- Card (Image + Title + Body + Actions)
- MenuItem (Icon + Label + Shortcut)
- Breadcrumb (Links + Separators)
- Pagination (Buttons + Page numbers)

**Organisms** — Complex UI sections:
- Header (Logo + Nav + Search + UserMenu)
- Sidebar (NavGroup + NavItem + Collapse)
- DataTable (Header + Rows + Sort + Pagination)
- Form (FormFields + Validation + Submit)
- Modal (Overlay + Header + Body + Footer)
- Toast/Notification (Icon + Message + Action + Dismiss)

**Templates** — Page-level layout structures:
- DashboardLayout (Sidebar + TopBar + Content)
- AuthLayout (Centered card + Background)
- ContentLayout (Header + Prose + Sidebar)
- SettingsLayout (TabNav + Content panels)

**Pages** — Templates filled with real data and state.

## Component API Design

### Props Interface Principles
1. **Minimal required props**: Only truly necessary props required
2. **Sensible defaults**: Every optional prop has a useful default
3. **Variant over boolean**: `variant="primary"` not `isPrimary`
4. **Size prop**: Consistent sizing via `size="sm" | "md" | "lg"`
5. **Polymorphic `as` prop**: Render as different HTML element when needed

### Standard Props Pattern
```typescript
interface ButtonProps {
  // Variants
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger';
  size?: 'sm' | 'md' | 'lg';

  // States
  disabled?: boolean;
  loading?: boolean;

  // Content
  children: React.ReactNode;
  leftIcon?: React.ReactNode;
  rightIcon?: React.ReactNode;

  // Behavior
  onClick?: () => void;
  type?: 'button' | 'submit' | 'reset';

  // Styling
  className?: string;
  fullWidth?: boolean;
}
```

### Compound Component Pattern
For complex components with related parts:

```tsx
// Usage
<Select>
  <Select.Trigger>Choose option</Select.Trigger>
  <Select.Content>
    <Select.Item value="a">Option A</Select.Item>
    <Select.Item value="b">Option B</Select.Item>
  </Select.Content>
</Select>
```

Benefits: Flexible composition, clear relationship, no prop drilling.

## Composition Patterns

### Slot Pattern
Allow content injection at predefined positions:
```tsx
<Card>
  <Card.Header>Title</Card.Header>
  <Card.Body>Content</Card.Body>
  <Card.Footer>Actions</Card.Footer>
</Card>
```

### Render Props
When children need access to internal state:
```tsx
<Dropdown>
  {({ isOpen, toggle }) => (
    <>
      <button onClick={toggle}>Menu</button>
      {isOpen && <DropdownMenu />}
    </>
  )}
</Dropdown>
```

### Headless Components
Logic without UI — user provides all rendering:
- Radix Primitives, Headless UI, React Aria, Downshift
- Best for design systems where visual layer is fully custom

### Provider Pattern
Share configuration across component tree:
```tsx
<ThemeProvider theme={darkTheme}>
  <ToastProvider>
    <App />
  </ToastProvider>
</ThemeProvider>
```

## State Management

### Component State Tiers
1. **Local state** (`useState`): Toggle, form input, hover — single component
2. **Lifted state**: Shared between siblings — lift to parent
3. **Context**: Theme, locale, auth, toast queue — app-wide, rarely changes
4. **External store** (Zustand, Jotai, Redux): Complex cross-cutting state, frequent updates

### Form State
- Simple: Controlled inputs with `useState`
- Complex: React Hook Form, Formik, or TanStack Form
- Validation: Zod schema → type-safe validation + TypeScript inference

### Server State
- TanStack Query (React Query): Caching, refetching, optimistic updates
- SWR: Lightweight alternative
- Never mix server cache with UI state stores

## Naming Conventions

### Component Names
- PascalCase: `UserProfileCard`, `DataTable`, `SearchInput`
- Descriptive: Name describes what it IS, not what it DOES
- No redundant suffixes: `Button` not `ButtonComponent`

### Props
- camelCase: `onClick`, `isLoading`, `maxWidth`
- Boolean: `is/has/should` prefix: `isOpen`, `hasError`, `shouldAutoFocus`
- Handlers: `on` prefix: `onChange`, `onSubmit`, `onClose`

### Variants
```
size:    'xs' | 'sm' | 'md' | 'lg' | 'xl'
variant: 'primary' | 'secondary' | 'ghost' | 'outline' | 'danger'
intent:  'info' | 'success' | 'warning' | 'error'
```

### CSS Classes (BEM alternative with Tailwind)
```
// Tailwind: utility classes + component wrapper
// CSS Modules: [component]_[element]_[hash]
// BEM: block__element--modifier
```

## File Structure

### Feature-Based (Recommended)
```
components/
├── ui/                    # Atoms & Molecules (shared)
│   ├── button/
│   │   ├── button.tsx
│   │   ├── button.test.tsx
│   │   └── index.ts
│   ├── input/
│   ├── card/
│   └── index.ts           # Barrel export
├── layout/                # Templates
│   ├── dashboard-layout.tsx
│   ├── auth-layout.tsx
│   └── index.ts
└── features/              # Organisms (domain-specific)
    ├── auth/
    │   ├── login-form.tsx
    │   └── signup-form.tsx
    └── dashboard/
        ├── stats-card.tsx
        └── activity-feed.tsx
```

### Barrel Exports
```ts
// components/ui/index.ts
export { Button } from './button';
export { Input } from './input';
export { Card } from './card';
```

## Cross-Platform Components

### Shared Design Token Layer
Tokens (JSON) → Platform-specific transformations:
```
tokens.json → CSS variables (web)
            → StyleSheet (React Native)
            → ThemeData (Flutter)
            → Asset Catalogs (iOS)
            → XML resources (Android)
```

### Platform-Specific Behavior
| Concern | Web | Mobile |
|---------|-----|--------|
| Touch target | 44px min | 48px min (iOS HIG: 44pt, Material: 48dp) |
| Scrolling | overflow-y: auto | FlatList/ScrollView with momentum |
| Navigation | URL-based routing | Stack/Tab navigation |
| Text input | type attribute | keyboard type prop |
| Modals | Portal + overlay | Native modal/bottom sheet |
| Gestures | Click + hover | Tap + swipe + long press |

### React Native Specific
```tsx
// Shared component interface, platform-specific implementation
// button.tsx (shared types)
// button.web.tsx (web implementation)
// button.native.tsx (native implementation)
```

## Anti-Patterns

- **God components**: Components > 300 lines need splitting. Extract sub-components.
- **Prop drilling**: More than 2 levels deep → use Context or composition.
- **Boolean prop explosion**: `<Button primary large disabled outline>` → use variant + size props.
- **Premature abstraction**: Don't create a shared component until 3+ use cases exist.
- **Tight coupling**: Components importing from sibling feature folders = circular dependency risk.
- **Inline styles for tokens**: Use CSS variables or theme objects, not hardcoded values.
- **Missing loading/error/empty states**: Every data-driven component needs all 3 states.

## Checklist

- [ ] Component hierarchy mapped (atoms → molecules → organisms → templates)
- [ ] Props API defined with TypeScript interfaces
- [ ] Consistent variant/size naming across all components
- [ ] Compound components used for complex multi-part UI
- [ ] File structure organized (feature-based or atomic)
- [ ] Barrel exports configured for clean imports
- [ ] All interactive components have: hover, focus, active, disabled states
- [ ] Loading, error, empty states handled for data components
- [ ] Accessibility: role, aria-label, keyboard navigation per component
- [ ] Cross-platform token layer if multi-platform
