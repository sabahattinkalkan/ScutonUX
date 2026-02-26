# Design Tokens Architecture

## Table of Contents
- [Token Hierarchy](#token-hierarchy)
- [Naming Conventions](#naming-conventions)
- [Primitive Tokens](#primitive-tokens)
- [Semantic Tokens](#semantic-tokens)
- [Component Tokens](#component-tokens)
- [Theming Strategy](#theming-strategy)
- [Token Formats](#token-formats)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Token Hierarchy

Design tokens follow a 3-tier architecture. Each tier adds meaning:

```
Primitive (raw values)
  → Semantic (purpose-based)
    → Component (scoped overrides)
```

### Why 3 Tiers?
- **Primitive**: Source of truth for all raw values. Change `blue-500` once, it propagates everywhere.
- **Semantic**: Maps intent to primitives. `color-primary` → `blue-500` in brand A, `green-600` in brand B.
- **Component**: Scoped overrides when a component needs to deviate from semantic defaults.

## Naming Conventions

Use kebab-case with dot notation for nested tokens:

```
{category}.{property}.{variant}.{state}
```

Examples:
```
color.primary.default        → #2563eb
color.primary.hover          → #1d4ed8
color.primary.active         → #1e40af
color.background.default     → #ffffff
color.background.subtle      → #f8fafc
typography.heading.xl.size   → 2.25rem
typography.heading.xl.weight → 700
spacing.md                   → 16px
radius.lg                    → 12px
shadow.md                    → 0 4px 6px -1px rgba(0,0,0,0.1)
motion.duration.normal       → 200ms
motion.easing.default        → cubic-bezier(0.4, 0, 0.2, 1)
```

### Platform-Specific Naming

| Platform | Convention | Example |
|----------|-----------|---------|
| CSS | Custom properties | `--color-primary-default` |
| Tailwind | Config keys | `colors.primary.DEFAULT` |
| iOS/SwiftUI | Asset catalogs | `ColorPrimary` |
| Android/Compose | Resource names | `colorPrimary` |
| Flutter | Static const | `AppColors.primary` |
| React Native | JS objects | `tokens.color.primary.default` |

## Primitive Tokens

Raw values with no semantic meaning. The foundation palette.

### Color Primitives
Generate a full scale for each hue (50-950):
```json
{
  "blue": {
    "50": "#eff6ff", "100": "#dbeafe", "200": "#bfdbfe",
    "300": "#93c5fd", "400": "#60a5fa", "500": "#3b82f6",
    "600": "#2563eb", "700": "#1d4ed8", "800": "#1e40af",
    "900": "#1e3a8a", "950": "#172554"
  },
  "gray": {
    "50": "#f8fafc", "100": "#f1f5f9", "200": "#e2e8f0",
    "300": "#cbd5e1", "400": "#94a3b8", "500": "#64748b",
    "600": "#475569", "700": "#334155", "800": "#1e293b",
    "900": "#0f172a", "950": "#020617"
  }
}
```

### Spacing Primitives
4px base unit, geometric progression:
```
space-0: 0px    space-1: 4px    space-2: 8px    space-3: 12px
space-4: 16px   space-5: 20px   space-6: 24px   space-8: 32px
space-10: 40px  space-12: 48px  space-16: 64px  space-20: 80px
space-24: 96px  space-32: 128px
```

### Typography Primitives
```
font-size-xs: 0.75rem (12px)    font-size-sm: 0.875rem (14px)
font-size-base: 1rem (16px)     font-size-lg: 1.125rem (18px)
font-size-xl: 1.25rem (20px)    font-size-2xl: 1.5rem (24px)
font-size-3xl: 1.875rem (30px)  font-size-4xl: 2.25rem (36px)
font-size-5xl: 3rem (48px)      font-size-6xl: 3.75rem (60px)
```

## Semantic Tokens

Map primitives to purpose. These are what components consume.

### Color Semantics
```json
{
  "color": {
    "primary": { "default": "{blue.600}", "hover": "{blue.700}", "active": "{blue.800}" },
    "secondary": { "default": "{gray.600}", "hover": "{gray.700}" },
    "accent": { "default": "{amber.500}", "hover": "{amber.600}" },
    "background": { "default": "{white}", "subtle": "{gray.50}", "muted": "{gray.100}" },
    "surface": { "default": "{white}", "raised": "{white}", "overlay": "{black/50}" },
    "text": { "default": "{gray.900}", "muted": "{gray.500}", "inverse": "{white}" },
    "border": { "default": "{gray.200}", "strong": "{gray.300}" },
    "error": { "default": "{red.600}", "bg": "{red.50}", "border": "{red.200}" },
    "warning": { "default": "{amber.600}", "bg": "{amber.50}" },
    "success": { "default": "{green.600}", "bg": "{green.50}" },
    "info": { "default": "{blue.600}", "bg": "{blue.50}" }
  }
}
```

### Typography Semantics
```json
{
  "typography": {
    "display": { "size": "{font-size-6xl}", "weight": "800", "leading": "1.1" },
    "heading-xl": { "size": "{font-size-4xl}", "weight": "700", "leading": "1.2" },
    "heading-lg": { "size": "{font-size-2xl}", "weight": "700", "leading": "1.3" },
    "heading-md": { "size": "{font-size-xl}", "weight": "600", "leading": "1.4" },
    "body-lg": { "size": "{font-size-lg}", "weight": "400", "leading": "1.6" },
    "body-md": { "size": "{font-size-base}", "weight": "400", "leading": "1.5" },
    "body-sm": { "size": "{font-size-sm}", "weight": "400", "leading": "1.5" },
    "caption": { "size": "{font-size-xs}", "weight": "500", "leading": "1.4" },
    "label": { "size": "{font-size-sm}", "weight": "500", "leading": "1.4" }
  }
}
```

## Component Tokens

Override semantic tokens for specific components:

```json
{
  "button": {
    "primary": {
      "bg": "{color.primary.default}",
      "text": "{color.text.inverse}",
      "border": "transparent",
      "radius": "{radius.md}",
      "padding-x": "{space-4}",
      "padding-y": "{space-2}"
    },
    "ghost": {
      "bg": "transparent",
      "text": "{color.primary.default}",
      "hover-bg": "{color.primary.default/10}"
    }
  }
}
```

Use component tokens sparingly — only when semantic tokens don't fit.

## Theming Strategy

### Light/Dark Mode
Define semantic tokens per theme. Primitives stay the same:

```json
{
  "light": {
    "color.background.default": "{white}",
    "color.text.default": "{gray.900}",
    "color.surface.default": "{white}",
    "color.border.default": "{gray.200}"
  },
  "dark": {
    "color.background.default": "{gray.950}",
    "color.text.default": "{gray.50}",
    "color.surface.default": "{gray.900}",
    "color.border.default": "{gray.800}"
  }
}
```

### CSS Implementation
```css
:root {
  --color-bg: #ffffff;
  --color-text: #0f172a;
}
@media (prefers-color-scheme: dark) {
  :root {
    --color-bg: #020617;
    --color-text: #f8fafc;
  }
}
[data-theme="dark"] {
  --color-bg: #020617;
  --color-text: #f8fafc;
}
```

### Multi-Brand Theming
Swap semantic token mappings per brand while keeping component tokens identical:
```
Brand A: color.primary.default → blue.600
Brand B: color.primary.default → green.600
```

Components reference `color.primary.default` — brand changes propagate automatically.

## Token Formats

### Design Token Community Group (DTCG) Format
Standard JSON format for interoperability:
```json
{
  "color": {
    "primary": {
      "$type": "color",
      "$value": "#2563eb",
      "$description": "Primary brand color"
    }
  }
}
```

### Tool-Specific Exports
- **CSS**: Custom properties
- **Tailwind**: `tailwind.config.js` theme extension
- **Style Dictionary**: Platform-agnostic token pipeline
- **Figma**: Figma Variables via REST API
- **iOS**: Swift color/font extensions + Asset Catalogs
- **Android**: XML resources or Compose theme objects

## Anti-Patterns

- **Hardcoded values**: Never use `#2563eb` directly in components — always reference tokens
- **Skipping semantic layer**: Don't map primitives directly to components
- **Too many component tokens**: If every component has its own token set, the system becomes unmaintainable
- **Inconsistent naming**: Mixing camelCase, snake_case, kebab-case in the same system
- **Missing states**: Forgetting hover, active, focus, disabled states for interactive colors
- **No dark mode plan**: Adding dark mode after the fact requires rewriting all color references

## Checklist

- [ ] Primitive color scales generated (50-950 for each hue)
- [ ] Semantic color tokens defined with all states
- [ ] Typography scale with heading/body/caption hierarchy
- [ ] Spacing scale using consistent base unit (4px or 8px)
- [ ] Border radius tokens defined
- [ ] Shadow tokens with dark mode variants
- [ ] Motion tokens (duration + easing)
- [ ] Z-index scale documented
- [ ] Light and dark theme token maps created
- [ ] Token naming convention documented
- [ ] Export format chosen (CSS vars, Style Dictionary, etc.)
- [ ] Figma variables synced with code tokens
