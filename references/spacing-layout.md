# Spacing & Layout System

## Table of Contents
- [Spacing Scale](#spacing-scale)
- [Layout Strategies](#layout-strategies)
- [Grid Systems](#grid-systems)
- [Responsive Breakpoints](#responsive-breakpoints)
- [Container Patterns](#container-patterns)
- [Component Spacing](#component-spacing)
- [Platform-Specific Layout](#platform-specific-layout)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Spacing Scale

### 4px Base Unit
Every spacing value is a multiple of 4px. This creates visual consistency:

```
0:   0px       1:  4px       2:  8px       3:  12px
4:   16px      5:  20px      6:  24px      8:  32px
10:  40px      12: 48px      16: 64px      20: 80px
24:  96px      32: 128px     40: 160px     48: 192px
```

### When to Use Each Size
| Size | Pixels | Use Case |
|------|--------|----------|
| 1 | 4px | Icon padding, badge margins, tight grouping |
| 2 | 8px | Input padding, inline element gaps, compact lists |
| 3 | 12px | Button padding-y, card inner padding (compact) |
| 4 | 16px | Standard padding, form field gaps, paragraph spacing |
| 6 | 24px | Card padding, section inner margins |
| 8 | 32px | Component gaps, card-to-card spacing |
| 12 | 48px | Section padding (mobile) |
| 16 | 64px | Section padding (tablet) |
| 20-24 | 80-96px | Section padding (desktop), hero spacing |
| 32+ | 128px+ | Major section dividers, page-level spacing |

## Layout Strategies

### Flexbox vs Grid Decision
- **Flexbox**: 1-dimensional flow (nav items, button groups, inline elements)
- **Grid**: 2-dimensional structure (page layouts, card grids, dashboards)
- **Both**: Grid for page structure, Flexbox for component internals

### Common Layout Patterns

**Holy Grail (Header + Sidebar + Content + Footer)**:
```css
.layout {
  display: grid;
  grid-template: "header header" auto
                 "sidebar main" 1fr
                 "footer footer" auto
                 / 280px 1fr;
  min-height: 100dvh;
}
```

**Dashboard (Fixed Sidebar + Scrollable Content)**:
```css
.dashboard {
  display: grid;
  grid-template-columns: 280px 1fr;
  height: 100dvh;
}
.sidebar { overflow-y: auto; position: sticky; top: 0; }
.content { overflow-y: auto; }
```

**Card Grid (Responsive Auto-Fill)**:
```css
.cards {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: var(--space-6);
}
```

**Content + Sidebar (Sticky)**:
```css
.page {
  display: grid;
  grid-template-columns: 1fr 320px;
  gap: var(--space-8);
  align-items: start;
}
.aside { position: sticky; top: var(--space-4); }
```

## Grid Systems

### 12-Column Grid
Classic responsive grid. Columns collapse at breakpoints:

```css
.grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  gap: var(--space-6);
}
.col-span-4 { grid-column: span 4; }  /* 1/3 width */
.col-span-6 { grid-column: span 6; }  /* 1/2 width */
.col-span-8 { grid-column: span 8; }  /* 2/3 width */
```

### Responsive Column Mapping
| Breakpoint | Columns | Gutter | Margin |
|-----------|---------|--------|--------|
| Mobile (< 640px) | 4 | 16px | 16px |
| Tablet (640-1024px) | 8 | 24px | 32px |
| Desktop (1024-1280px) | 12 | 24px | 64px |
| Wide (> 1280px) | 12 | 32px | auto (centered) |

### Subgrid
Use CSS subgrid for aligned children across grid items:
```css
.card-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; }
.card { display: grid; grid-template-rows: subgrid; grid-row: span 3; }
```

## Responsive Breakpoints

### Standard Breakpoints
```css
--bp-sm:  640px    /* Large phones landscape */
--bp-md:  768px    /* Tablets portrait */
--bp-lg:  1024px   /* Tablets landscape, small desktops */
--bp-xl:  1280px   /* Desktops */
--bp-2xl: 1536px   /* Wide desktops */
```

### Mobile-First Approach
```css
/* Default: mobile styles */
.element { padding: var(--space-4); }

/* Tablet and up */
@media (min-width: 768px) { .element { padding: var(--space-6); } }

/* Desktop and up */
@media (min-width: 1024px) { .element { padding: var(--space-8); } }
```

### Container Queries (Modern)
Size components based on their container, not viewport:
```css
.card-container { container-type: inline-size; }
@container (min-width: 400px) {
  .card { flex-direction: row; }
}
```

## Container Patterns

### Max-Width Containers
```css
.container-sm  { max-width: 640px;  margin-inline: auto; padding-inline: var(--space-4); }
.container-md  { max-width: 768px;  margin-inline: auto; padding-inline: var(--space-4); }
.container-lg  { max-width: 1024px; margin-inline: auto; padding-inline: var(--space-6); }
.container-xl  { max-width: 1280px; margin-inline: auto; padding-inline: var(--space-6); }
.container-2xl { max-width: 1536px; margin-inline: auto; padding-inline: var(--space-8); }
```

### Content Width Guidelines
- **Prose/reading**: 65ch (~600px) max-width
- **Forms**: 480-560px max-width
- **Dashboards**: Full-width with sidebar constraint
- **Landing pages**: Section-based, varying widths

## Component Spacing

### Internal Spacing (Padding)
```
Button:       px=16, py=8 (compact) | px=20, py=12 (default) | px=24, py=16 (large)
Input:        px=12, py=8 (compact) | px=16, py=12 (default)
Card:         p=16 (compact) | p=24 (default) | p=32 (spacious)
Modal:        p=24 (body) | p=16 (header/footer)
Dropdown:     px=12, py=8 per item
Badge:        px=8, py=2 (sm) | px=12, py=4 (md)
```

### External Spacing (Gaps/Margins)
```
Form fields:  gap=16 (vertical) | gap=12 (horizontal in row)
Card grid:    gap=16 (compact) | gap=24 (default) | gap=32 (spacious)
Nav items:    gap=4 (vertical) | gap=8 (horizontal)
Section:      margin-top=48 (mobile) | 64 (tablet) | 96 (desktop)
Page header → content: gap=24 (compact) | gap=32 (default)
```

### Spacing Rhythm
Maintain consistent ratios between related spacing:
- Element padding : Element gap = 1 : 1.5
- Section padding : Inter-section gap = 1 : 2
- Tight group gap : Normal group gap = 1 : 2

## Platform-Specific Layout

### Web (CSS)
Use logical properties for RTL support:
```css
/* Instead of margin-left, use: */
margin-inline-start: var(--space-4);
padding-inline: var(--space-6);
border-block-end: 1px solid var(--border);
```

### React Native
```js
const spacing = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32, xxl: 48 };
// Use with StyleSheet
{ padding: spacing.md, gap: spacing.sm }
```

### Flutter
```dart
const spacing = EdgeInsets.all(16);
const gap = SizedBox(height: 16, width: 16);
// Or use a spacing enum
enum AppSpacing { xs(4), sm(8), md(16), lg(24), xl(32); const AppSpacing(this.value); final double value; }
```

### iOS (SwiftUI)
```swift
struct Spacing {
    static let xs: CGFloat = 4
    static let sm: CGFloat = 8
    static let md: CGFloat = 16
    static let lg: CGFloat = 24
    static let xl: CGFloat = 32
}
VStack(spacing: Spacing.md) { ... }
    .padding(Spacing.lg)
```

## Anti-Patterns

- **Inconsistent spacing**: Using 13px, 17px, 23px instead of scale values. Always snap to the 4px grid.
- **Margin collapsing surprises**: Use `gap` in flex/grid instead of margins between children.
- **Fixed pixel widths**: Use percentage, `fr`, `auto-fill`/`auto-fit` for responsive layouts.
- **Ignoring safe areas**: Mobile needs `env(safe-area-inset-*)` for notch/home indicator.
- **Magic numbers**: Every spacing value should reference a token, never a hardcoded px.
- **Padding inside margin**: Don't mix padding and margin for the same spacing purpose.

## Checklist

- [ ] Spacing scale defined (4px base, consistent progression)
- [ ] Page layout grid system chosen (12-column, auto-fill, etc.)
- [ ] Breakpoints defined and documented
- [ ] Container max-widths set for each content type
- [ ] Component internal spacing (padding) standardized
- [ ] Component external spacing (gap/margin) standardized
- [ ] Responsive spacing scaling defined
- [ ] RTL support via logical properties
- [ ] Safe area handling for mobile
- [ ] Content max-width constraints (65ch for prose)
