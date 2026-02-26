# Information Architecture

## Table of Contents
- [Navigation Design](#navigation-design)
- [User Flows](#user-flows)
- [Content Hierarchy](#content-hierarchy)
- [Wayfinding](#wayfinding)
- [Search and Discovery](#search-and-discovery)
- [Sitemap Planning](#sitemap-planning)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Navigation Design

### Navigation Types
| Type | Use Case | Max Items |
|------|----------|-----------|
| **Top nav** (horizontal) | Primary pages, marketing sites | 5-7 items |
| **Side nav** (vertical) | Dashboards, admin panels, docs | 15-20 with groups |
| **Tab bar** (bottom) | Mobile primary navigation | 3-5 items |
| **Breadcrumbs** | Deep hierarchies, e-commerce | Unlimited (auto) |
| **Mega menu** | Large catalogs, enterprise sites | Grouped categories |
| **Command palette** | Power users, productivity apps | Search-driven |

### Navigation Hierarchy
```
Level 1: Primary nav (always visible) — 5-7 top destinations
Level 2: Secondary nav (sidebar or sub-nav) — contextual to section
Level 3: In-page nav (tabs, anchors) — within a page
Level 4: Contextual nav (breadcrumbs, back links) — orientation aids
```

### Mobile Navigation Patterns
- **Bottom tab bar**: 3-5 primary destinations, always visible
- **Hamburger menu**: Secondary items, settings, profile
- **Stack navigation**: Forward/back within a flow
- **Bottom sheet**: Contextual actions, filters

### Sidebar Design (SaaS/Dashboard)
```
Logo
─────────────
[Search]
─────────────
Section Label
  ├── Item 1 (icon + label)
  ├── Item 2
  └── Item 3
Section Label
  ├── Item 4
  └── Item 5
─────────────
[User Menu]
[Settings]
```

**Collapsible sidebar**: Icon-only mode (64px) ↔ Full mode (240-280px)

## User Flows

### Flow Mapping Approach
1. **Entry points**: How users arrive (URL, link, search, notification)
2. **Core path**: Shortest path to goal (happy path)
3. **Decision points**: Where users choose direction
4. **Exit points**: Completion, abandonment, error
5. **Edge cases**: Empty states, errors, loading, permissions

### Common Flow Patterns

**Authentication Flow**:
```
Landing → Login → (2FA?) → Dashboard
      ↘ Register → Verify Email → Onboarding → Dashboard
      ↘ Forgot Password → Reset Email → New Password → Login
```

**E-commerce Checkout**:
```
Product → Add to Cart → Cart Review → Shipping → Payment → Confirmation
                           ↘ Login/Guest
                           ↘ Apply Coupon
                           ↘ Edit Quantity / Remove
```

**Onboarding (Progressive)**:
```
Welcome → Step 1 (Profile) → Step 2 (Preferences) → Step 3 (Team) → Dashboard
                                                        ↘ Skip (remind later)
```

### Flow Design Rules
- Maximum 3-5 steps for any critical path
- Always show progress (steps, progress bar)
- Allow going back without losing data
- Provide skip/later options for non-critical steps
- Show summary before final action

## Content Hierarchy

### Visual Hierarchy Principles
1. **Size**: Larger elements read first
2. **Color/Contrast**: High contrast draws attention
3. **Position**: Top-left scans first (LTR), top-right (RTL)
4. **Whitespace**: Isolated elements feel important
5. **Typography weight**: Bold stands out from regular

### Scanning Patterns
- **F-pattern**: Content-heavy pages (articles, search results)
- **Z-pattern**: Marketing pages (hero → features → CTA)
- **Gutenberg diagram**: Balanced pages (top-left strong, bottom-right terminal)

### Content Prioritization
| Priority | Content Type | Visual Treatment |
|----------|-------------|------------------|
| Critical | CTA, key data, alerts | Largest, highest contrast, above fold |
| High | Navigation, headings, summaries | Prominent, clear hierarchy |
| Medium | Supporting details, descriptions | Standard body treatment |
| Low | Metadata, timestamps, secondary links | Small, muted color |

### Card Design Hierarchy
```
[Image / Visual]                    ← Attention grabber
Category / Tag                      ← Context (small, colored)
Heading Title                       ← Primary info (bold, large)
Description text excerpt...         ← Supporting detail (muted)
Author • Date • Read time           ← Metadata (smallest, lightest)
[Action Button]                     ← Clear CTA
```

## Wayfinding

### Location Indicators
- **Active nav item**: Highlighted/bold in navigation
- **Breadcrumbs**: Full path for deep pages
- **Page title**: Matches nav label exactly
- **URL structure**: Reflects content hierarchy (`/settings/notifications`)

### State Communication
- **Current location**: Bold nav item, breadcrumb trail
- **Available actions**: Visible buttons, clear labels
- **System status**: Loading, saving, error, success indicators
- **Content state**: Empty state, filtered results count, sort order

### Empty States
Every list/view needs an empty state:
```
[Illustration or Icon]
No projects yet
Create your first project to get started.
[+ New Project] (CTA button)
```

### Error States
```
[Error icon]
Something went wrong
We couldn't load your data. Please try again.
[Retry] [Contact Support]
```

## Search and Discovery

### Search UX Patterns
- **Search bar**: Always visible or one-click accessible
- **Autocomplete**: Suggest results after 2-3 characters
- **Recent searches**: Show last 5-10 searches
- **Filters**: Faceted filtering for large datasets
- **No results**: Suggestions, related content, clear filters option

### Filter Design
```
[Search input]
Filters: [Category ▾] [Date ▾] [Status ▾] [Clear all]
Showing 42 results
─────────────
Results list...
```

### Pagination vs Infinite Scroll
| Pattern | Use Case |
|---------|----------|
| **Pagination** | SEO-important, reference content, need specific page |
| **Infinite scroll** | Social feeds, image galleries, browsing-heavy |
| **Load more button** | Compromise — user-triggered, preserves scroll position |
| **Virtual list** | Very large datasets (1000+ items) |

## Sitemap Planning

### Flat vs Deep Architecture
- **Flat** (2-3 levels): Better for small sites, fewer clicks to any page
- **Deep** (4+ levels): Necessary for large content catalogs, use breadcrumbs

### URL Structure
```
/                           ← Home
/products/                  ← Category
/products/shoes/            ← Subcategory
/products/shoes/nike-air    ← Product detail
/dashboard/                 ← App section
/dashboard/analytics        ← App subsection
/settings/                  ← Settings root
/settings/profile           ← Settings page
```

### Content Grouping Methods
- **Card sorting**: Users group content into categories
- **Tree testing**: Users find items in proposed hierarchy
- **Top tasks**: Prioritize by frequency of use

## Anti-Patterns

- **Deep nesting**: More than 3 clicks to important content
- **Mystery navigation**: Icons without labels, unclear terminology
- **Inconsistent naming**: "Settings" in nav but "Preferences" on page
- **Dead ends**: Pages with no clear next action
- **Modal abuse**: Using modals for complex flows (use full pages instead)
- **Hidden navigation**: Important actions buried in menus
- **No empty states**: Blank screens when no data exists

## Checklist

- [ ] Primary navigation defined (5-7 items max)
- [ ] Secondary navigation for sub-sections
- [ ] Breadcrumbs for depth > 2 levels
- [ ] User flows mapped for all critical paths
- [ ] Progress indicators for multi-step flows
- [ ] Content hierarchy defined (visual weight per priority)
- [ ] Empty states designed for all list/data views
- [ ] Error states with recovery actions
- [ ] Search with autocomplete and filters (if applicable)
- [ ] URL structure mirrors content hierarchy
- [ ] Mobile navigation pattern selected
- [ ] Wayfinding: active states, location indicators
