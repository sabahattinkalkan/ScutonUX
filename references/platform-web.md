# Web Platform Patterns

## Table of Contents
- [Framework Comparison](#framework-comparison)
- [React / Next.js](#react--nextjs)
- [Vue / Nuxt](#vue--nuxt)
- [Svelte / SvelteKit](#svelte--sveltekit)
- [Angular](#angular)
- [Astro](#astro)
- [CSS Strategy](#css-strategy)
- [Performance Optimization](#performance-optimization)
- [SEO Essentials](#seo-essentials)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Framework Comparison

| Feature | React/Next.js | Vue/Nuxt | Svelte/SvelteKit | Angular | Astro |
|---------|--------------|----------|-----------------|---------|-------|
| Best for | Full apps, complex UIs | Rapid dev, approachable | Performance-critical | Enterprise, large teams | Content sites, blogs |
| Learning curve | Medium | Low-Medium | Low | High | Low |
| Bundle size (min) | ~45KB | ~33KB | ~2KB (compiled) | ~65KB | ~0KB (islands) |
| SSR support | Next.js | Nuxt | SvelteKit | Angular Universal | Built-in |
| TypeScript | Excellent | Good | Good | Native | Good |
| Ecosystem | Largest | Large | Growing | Large | Moderate |
| State management | Zustand, Jotai, Redux | Pinia | Built-in stores | RxJS, NgRx, Signals | N/A (islands) |

### When to Choose
- **React/Next.js**: Default choice for complex apps, largest ecosystem, most hiring pool
- **Vue/Nuxt**: Faster development, cleaner templates, great for mid-size projects
- **Svelte/SvelteKit**: Smallest bundles, simplest state, great DX, performance-first
- **Angular**: Enterprise with strict patterns, large teams, Google ecosystem
- **Astro**: Content-first sites, blogs, docs — ships zero JS by default

## React / Next.js

### Project Structure (App Router)
```
app/
├── layout.tsx           # Root layout
├── page.tsx             # Home page
├── (auth)/              # Route group (no URL segment)
│   ├── login/page.tsx
│   └── signup/page.tsx
├── dashboard/
│   ├── layout.tsx       # Dashboard layout with sidebar
│   ├── page.tsx         # Dashboard home
│   └── settings/page.tsx
└── api/                 # API routes
components/
├── ui/                  # Design system atoms/molecules
├── layout/              # Layout components
└── features/            # Domain-specific components
lib/
├── utils.ts             # Utility functions
├── hooks/               # Custom hooks
└── api/                 # API client
```

### Key Patterns
- **Server Components** (default): Fetch data on server, zero client JS
- **Client Components** (`'use client'`): Interactivity, hooks, browser APIs
- **Server Actions**: Form submissions and mutations
- **Streaming**: `loading.tsx` + Suspense for progressive rendering
- **Metadata API**: SEO via `generateMetadata()`

### Design System Integration
```tsx
// components/ui/button.tsx
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva('inline-flex items-center rounded-md font-medium transition-colors', {
  variants: {
    variant: {
      primary: 'bg-primary text-white hover:bg-primary-hover',
      secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary-hover',
      ghost: 'hover:bg-accent hover:text-accent-foreground',
    },
    size: {
      sm: 'h-8 px-3 text-sm',
      md: 'h-10 px-4 text-sm',
      lg: 'h-12 px-6 text-base',
    },
  },
  defaultVariants: { variant: 'primary', size: 'md' },
});
```

## Vue / Nuxt

### Key Patterns
- **Composition API**: `<script setup>` with composables
- **Auto-imports**: Components and composables auto-imported
- **Pinia**: Official state management
- **Server routes**: `/server/api/` directory

### Component Template
```vue
<script setup lang="ts">
interface Props {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
}
const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
});
</script>

<template>
  <button :class="[styles.base, styles.variant[variant], styles.size[size]]">
    <slot />
  </button>
</template>
```

## Svelte / SvelteKit

### Key Patterns
- **Runes**: `$state`, `$derived`, `$effect` for reactivity (Svelte 5)
- **No virtual DOM**: Compiles to vanilla JS
- **Load functions**: Data fetching in `+page.ts`
- **Form actions**: Server-side form handling

### Component Template
```svelte
<script lang="ts">
  interface Props {
    variant?: 'primary' | 'secondary' | 'ghost';
    size?: 'sm' | 'md' | 'lg';
    onclick?: () => void;
  }
  let { variant = 'primary', size = 'md', onclick, children }: Props = $props();
</script>

<button class="{variant} {size}" {onclick}>
  {@render children()}
</button>
```

## Angular

### Key Patterns
- **Standalone components**: No NgModules needed
- **Signals**: Fine-grained reactivity
- **Control flow**: `@if`, `@for`, `@switch` in templates
- **Dependency injection**: Service-based architecture

## Astro

### Key Patterns
- **Zero JS default**: Ships pure HTML/CSS
- **Islands**: Interactive components load only where needed
- **Framework agnostic**: Use React, Vue, Svelte components in same project
- **Content collections**: Type-safe Markdown/MDX content

## CSS Strategy

### Tailwind CSS (Recommended for most projects)
```
Pros: Utility-first, consistent design tokens, tiny production bundle, great DX
Cons: Verbose markup, learning curve, opinionated
Best: Any project with a design system
```

### CSS Modules
```
Pros: Scoped by default, standard CSS, zero runtime, works everywhere
Cons: Separate files, no utility shortcuts
Best: Projects avoiding runtime CSS-in-JS
```

### Vanilla Extract
```
Pros: Type-safe, zero runtime, CSS variables, great for design systems
Cons: Build step required, newer ecosystem
Best: Large design systems needing type safety
```

### Comparison
| Feature | Tailwind | CSS Modules | Vanilla Extract | Styled Components |
|---------|----------|-------------|-----------------|-------------------|
| Runtime | None | None | None | Yes |
| Type-safe | Partial | No | Full | Partial |
| Bundle impact | Minimal | None | None | 12KB+ runtime |
| DX | Excellent | Good | Good | Good |
| Server Components | Yes | Yes | Yes | Limited |

## Performance Optimization

### Core Web Vitals Targets
- **LCP** (Largest Contentful Paint): < 2.5s
- **INP** (Interaction to Next Paint): < 200ms
- **CLS** (Cumulative Layout Shift): < 0.1

### Image Optimization
- Use `next/image`, `nuxt-image`, or `@astrojs/image`
- Serve WebP/AVIF format, responsive srcset
- Lazy load below-fold images
- Set explicit width/height to prevent CLS

### Bundle Optimization
- Dynamic imports for heavy components: `lazy(() => import('./HeavyChart'))`
- Tree-shake unused library parts
- Analyze with `@next/bundle-analyzer` or `rollup-plugin-visualizer`

### Font Loading
```html
<link rel="preload" href="/fonts/inter.woff2" as="font" type="font/woff2" crossorigin>
```

## SEO Essentials

### Meta Tags
```tsx
export const metadata = {
  title: 'Page Title | Brand',
  description: 'Compelling 150-160 char description',
  openGraph: { title, description, image: '/og-image.jpg' },
  twitter: { card: 'summary_large_image' },
};
```

### Structured Data
```html
<script type="application/ld+json">
{ "@context": "https://schema.org", "@type": "WebPage", "name": "..." }
</script>
```

### Technical SEO
- Semantic HTML: `<main>`, `<article>`, `<nav>`, `<aside>`
- Heading hierarchy: Single `h1`, sequential `h2-h6`
- `robots.txt` and `sitemap.xml`
- Canonical URLs for duplicate content

## Anti-Patterns

- **Client-side everything**: Use server components/SSR by default, client only for interactivity
- **CSS-in-JS runtime in server components**: Use zero-runtime solutions (Tailwind, CSS Modules)
- **Unoptimized images**: Always use framework image components with responsive sizes
- **Layout shifts**: Set dimensions on images/embeds, use skeleton loaders
- **Over-fetching**: Fetch only needed data, use pagination/infinite scroll

## Checklist

- [ ] Framework selected with justification
- [ ] Project structure organized (feature-based)
- [ ] CSS strategy chosen (Tailwind recommended)
- [ ] Design tokens integrated (CSS variables or config)
- [ ] SSR/SSG strategy defined per route
- [ ] Image optimization configured
- [ ] Font loading optimized (preload + font-display)
- [ ] SEO meta tags and structured data
- [ ] Core Web Vitals targets set
- [ ] Bundle size monitored
