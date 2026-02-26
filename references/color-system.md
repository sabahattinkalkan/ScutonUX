# Color System

## Table of Contents
- [Color Theory Foundations](#color-theory-foundations)
- [Palette Generation](#palette-generation)
- [Semantic Color Mapping](#semantic-color-mapping)
- [Contrast and Accessibility](#contrast-and-accessibility)
- [Dark Mode Strategy](#dark-mode-strategy)
- [Curated Palettes](#curated-palettes)
- [Platform Implementation](#platform-implementation)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Color Theory Foundations

### Color Models
- **HSL** (Hue, Saturation, Lightness): Best for programmatic palette generation. Adjust L for shades, S for vibrancy.
- **OKLCH** (Lightness, Chroma, Hue): Perceptually uniform. Same L value = same perceived brightness across hues. Modern CSS supports it.
- **Hex/RGB**: Storage and display format. Not ideal for manipulation.

### Harmony Schemes
- **Monochromatic**: Single hue, varying lightness/saturation. Safe, cohesive, can feel flat.
- **Analogous**: Adjacent hues (30-60 degrees apart). Natural, harmonious.
- **Complementary**: Opposite hues (180 degrees). High contrast, energetic.
- **Split-Complementary**: Base + two adjacent to its complement. Balanced tension.
- **Triadic**: Three equally spaced hues (120 degrees). Vibrant, needs careful balance.

### 60-30-10 Rule
- **60%** — Dominant (backgrounds, large surfaces)
- **30%** — Secondary (cards, sidebars, supporting elements)
- **10%** — Accent (CTAs, alerts, highlights)

## Palette Generation

### Scale Generation (50-950)
For each brand hue, generate an 11-step scale:

**OKLCH Method** (perceptually consistent):
```
50:  L=0.97, C=0.02  — Lightest tint (backgrounds)
100: L=0.93, C=0.04
200: L=0.87, C=0.08
300: L=0.78, C=0.12
400: L=0.68, C=0.16
500: L=0.58, C=0.18  — Base color
600: L=0.50, C=0.16  — Primary actions
700: L=0.42, C=0.14
800: L=0.34, C=0.12
900: L=0.26, C=0.10
950: L=0.18, C=0.08  — Darkest shade
```

### Neutral Scale
Every palette needs a neutral scale. Tint neutrals with primary hue for cohesion:
```
gray-50:  mix(white, primary, 2%)   — warmth from primary
gray-100: mix(#f1f5f9, primary, 3%)
...
gray-900: mix(#0f172a, primary, 5%)
```

### Functional Colors
Always include status colors independent of brand:
- **Error**: Red hue (0-10 degrees) — `#dc2626` family
- **Warning**: Amber hue (35-45 degrees) — `#d97706` family
- **Success**: Green hue (140-160 degrees) — `#16a34a` family
- **Info**: Blue hue (210-230 degrees) — `#2563eb` family

Each needs: default, light bg (50), border (200), dark text (700).

## Semantic Color Mapping

Map raw palette to intent:

```
color.primary       → Brand primary action (CTA buttons, links)
color.secondary     → Supporting actions (secondary buttons)
color.accent        → Highlights, badges, decorative
color.background    → Page/app background
color.surface       → Cards, modals, elevated containers
color.text          → Primary, secondary, disabled, inverse text
color.border        → Dividers, input borders, card outlines
color.error/warning/success/info → Status indicators
```

### State Variations
Every interactive color needs:
```
default   → Normal state
hover     → Darken 1 step (600 → 700)
active    → Darken 2 steps (600 → 800)
focus     → Ring/outline using primary with alpha
disabled  → Reduce opacity to 50% or use gray
```

## Contrast and Accessibility

### WCAG Requirements
| Level | Normal Text (< 18px) | Large Text (≥ 18px bold / 24px) | UI Components |
|-------|----------------------|----------------------------------|--------------|
| AA | 4.5:1 | 3:1 | 3:1 |
| AAA | 7:1 | 4.5:1 | N/A |

### Quick Contrast Reference
- White text on colored bg: Use 600+ shades (lightness ≤ 0.50)
- Dark text on colored bg: Use 50-200 shades (lightness ≥ 0.87)
- Gray text on white: Minimum `#595959` (gray-600) for AA

### Testing Tools
- Chrome DevTools: Inspect > color picker shows contrast ratio
- `contrast-ratio.com` for quick checks
- Axe DevTools for automated audit
- OKLCH helps: equal L values = predictable contrast across hues

## Dark Mode Strategy

### Approach: Semantic Token Swap
Don't invert every color. Remap semantic tokens:

| Token | Light | Dark |
|-------|-------|------|
| background.default | white | gray-950 |
| surface.default | white | gray-900 |
| surface.raised | white | gray-800 |
| text.default | gray-900 | gray-50 |
| text.muted | gray-500 | gray-400 |
| border.default | gray-200 | gray-800 |
| primary.default | blue-600 | blue-400 |

### Dark Mode Rules
1. **Reduce saturation**: Bright, saturated colors strain eyes on dark backgrounds. Shift to 300-400 shades.
2. **Elevate with lightness, not shadow**: Dark surfaces use lighter backgrounds for elevation (gray-900 → gray-800 → gray-700).
3. **Avoid pure black (#000)**: Use gray-950 (`#020617`) for softer contrast.
4. **Avoid pure white text**: Use gray-50 (`#f8fafc`) for reduced eye strain.
5. **Status colors lighten**: Error red-600 → red-400, success green-600 → green-400.

### CSS Implementation
```css
:root { color-scheme: light dark; }

/* System preference */
@media (prefers-color-scheme: dark) {
  :root { --bg: var(--gray-950); --text: var(--gray-50); }
}

/* Manual toggle override */
[data-theme="dark"] { --bg: var(--gray-950); --text: var(--gray-50); }
[data-theme="light"] { --bg: white; --text: var(--gray-900); }
```

## Curated Palettes

### By Project Type

**E-commerce / Retail**
- Primary: Warm tones (orange, coral) or trust blue
- Accent: Sale red, cart green
- Neutral: Warm grays
- Example: `#f97316` (orange) + `#1e293b` (slate) + `#f8fafc`

**SaaS / Dashboard**
- Primary: Blue or indigo (trust, professionalism)
- Accent: Green (success), amber (warning), violet (premium)
- Neutral: Cool grays
- Example: `#4f46e5` (indigo) + `#0f172a` (dark slate) + `#f1f5f9`

**Health / Wellness**
- Primary: Teal or soft green (calm, health)
- Accent: Warm coral or soft blue
- Neutral: Warm grays with green tint
- Example: `#0d9488` (teal) + `#fafaf9` (warm white) + `#f87171` (soft red accent)

**Fintech / Banking**
- Primary: Deep blue or navy (stability, trust)
- Accent: Green (profit), red (loss)
- Neutral: Cool, desaturated
- Example: `#1e3a5f` (navy) + `#10b981` (emerald) + `#f0f4f8`

**Creative / Portfolio**
- Primary: Bold single color or black
- Accent: One vibrant contrast
- Neutral: Near-white or near-black
- Example: `#000000` (black) + `#ff6b35` (vibrant orange) + `#fafafa`

## Platform Implementation

### CSS Custom Properties
```css
:root {
  --color-primary: oklch(0.55 0.18 250);
  --color-primary-hover: oklch(0.48 0.16 250);
  --color-bg: oklch(0.99 0.005 250);
}
```

### Tailwind CSS
```js
// tailwind.config.js
colors: {
  primary: { DEFAULT: '#2563eb', 50: '#eff6ff', /* ... */ 900: '#1e3a8a' },
  surface: { DEFAULT: 'var(--color-surface)' }
}
```

### React Native
```js
export const colors = {
  primary: { default: '#2563eb', hover: '#1d4ed8' },
  background: { default: '#ffffff', dark: '#020617' },
};
```

### SwiftUI
```swift
extension Color {
    static let primary = Color("Primary") // from Asset Catalog
    static let surface = Color("Surface")
}
```

## Anti-Patterns

- **Too many accent colors**: 1-2 accents maximum. More creates visual noise.
- **Insufficient contrast**: Never use gray-400 text on white — fails WCAG AA.
- **Color as only indicator**: Always pair color with icons/text for colorblind users.
- **Inconsistent opacity usage**: Define alpha tokens (`/10`, `/20`, `/50`) instead of ad-hoc opacity.
- **Ignoring ambient light**: Test palettes on real devices in bright and dim lighting.
- **Brand color for large surfaces**: Brand colors are often too saturated for backgrounds. Tint to 50-100 shade.
- **No neutral warmth**: Pure gray (#808080) feels cold. Tint with primary hue.

## Checklist

- [ ] Primary, secondary, accent colors selected
- [ ] Full scale (50-950) generated for each brand hue
- [ ] Neutral scale tinted with primary hue
- [ ] Functional colors (error, warning, success, info) with bg/border/text variants
- [ ] Semantic color tokens mapped to all intents
- [ ] Interactive states defined (hover, active, focus, disabled)
- [ ] WCAG AA contrast verified for all text/background pairs
- [ ] Dark mode token map created
- [ ] Color-only indicators paired with text/icons
- [ ] Platform-specific color format exported
- [ ] Alpha/opacity tokens standardized
