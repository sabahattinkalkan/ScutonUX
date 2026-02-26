# Typography System

## Table of Contents
- [Type Scale](#type-scale)
- [Font Selection](#font-selection)
- [Font Pairing](#font-pairing)
- [Responsive Typography](#responsive-typography)
- [Vertical Rhythm](#vertical-rhythm)
- [Platform-Specific Guidelines](#platform-specific-guidelines)
- [Performance](#performance)
- [Anti-Patterns](#anti-patterns)
- [Checklist](#checklist)

## Type Scale

Use a modular scale based on a ratio. Common ratios:

| Ratio | Name | Best For |
|-------|------|----------|
| 1.125 | Major Second | Compact UI, dashboards |
| 1.200 | Minor Third | General purpose, balanced |
| 1.250 | Major Third | Content-heavy, editorial |
| 1.333 | Perfect Fourth | Marketing, landing pages |
| 1.500 | Perfect Fifth | Bold headlines, dramatic |
| 1.618 | Golden Ratio | High-impact, luxury |

### Standard Scale (1.250 ratio, 16px base)
```
xs:      12px  (0.75rem)   — captions, timestamps, labels
sm:      14px  (0.875rem)  — secondary text, metadata
base:    16px  (1rem)      — body text, default
lg:      18px  (1.125rem)  — lead paragraphs, emphasized body
xl:      20px  (1.25rem)   — small headings (h5, h6)
2xl:     24px  (1.5rem)    — section headings (h4)
3xl:     30px  (1.875rem)  — page headings (h3)
4xl:     36px  (2.25rem)   — major headings (h2)
5xl:     48px  (3rem)      — hero headings (h1)
6xl:     60px  (3.75rem)   — display text
7xl:     72px  (4.5rem)    — oversized display
```

## Font Selection

### Selection Criteria
1. **Legibility**: Clear letterforms at body sizes (16px+). Test 'Il1', 'O0', 'rn/m'.
2. **Character set**: Supports required languages (Latin, Cyrillic, Arabic, CJK).
3. **Weight range**: Minimum 400 (regular) and 700 (bold). Ideal: 300-800.
4. **Variable fonts**: Prefer variable fonts for performance and fine-tuning.
5. **License**: Verify commercial license. Google Fonts = SIL Open Font License.
6. **Performance**: Subset to required characters. WOFF2 format.

### Font Categories by Style

**Neo-Brutalism**: Space Grotesk, Work Sans, DM Sans, Archivo Black, Unbounded
**Minimalist Luxury**: Cormorant Garamond, Playfair Display, Libre Baskerville, EB Garamond
**Glassmorphism**: Inter, Plus Jakarta Sans, Outfit, Satoshi (paid)
**Dark Futuristic**: JetBrains Mono, Orbitron, Rajdhani, Exo 2, Chakra Petch
**Organic/Natural**: Lora, Crimson Pro, Source Serif Pro, Merriweather
**Corporate Modern**: IBM Plex Sans, Roboto, Open Sans, Noto Sans
**Playful/Colorful**: Fredoka, Nunito, Quicksand, Baloo 2, Rubik
**Editorial/Magazine**: Instrument Serif, Young Serif, Gloock, Newsreader

### Monospace (Code/Data)
JetBrains Mono, Fira Code, Source Code Pro, IBM Plex Mono, Geist Mono

## Font Pairing

### Pairing Rules
1. **Contrast**: Pair serif display with sans-serif body (or vice versa)
2. **X-height harmony**: Similar x-height feels cohesive
3. **Era consistency**: Same era/movement fonts feel natural together
4. **Max 2-3 families**: Display + Body + (optional) Mono

### Proven Pairings

| Display | Body | Mood |
|---------|------|------|
| Playfair Display | Source Sans Pro | Elegant editorial |
| Space Grotesk | Inter | Modern tech |
| Instrument Serif | Plus Jakarta Sans | Contemporary luxury |
| Archivo Black | DM Sans | Bold brutalist |
| Cormorant Garamond | Nunito Sans | Refined classic |
| Young Serif | Work Sans | Warm modern |
| Unbounded | IBM Plex Sans | Geometric energy |
| Crimson Pro | Outfit | Sophisticated calm |

## Responsive Typography

### Fluid Typography (CSS clamp)
Scale font sizes smoothly between breakpoints:

```css
/* clamp(min, preferred, max) */
h1 { font-size: clamp(2rem, 5vw + 1rem, 3.75rem); }
h2 { font-size: clamp(1.5rem, 3vw + 0.75rem, 2.25rem); }
body { font-size: clamp(1rem, 0.5vw + 0.875rem, 1.125rem); }
```

### Breakpoint-Based Scaling

```css
/* Mobile-first */
:root { font-size: 16px; }
@media (min-width: 768px) { :root { font-size: 17px; } }
@media (min-width: 1024px) { :root { font-size: 18px; } }
```

### Line Length (Measure)
Optimal reading: **45-75 characters per line** (body text).
```css
.prose { max-width: 65ch; }
```

## Vertical Rhythm

Maintain consistent vertical spacing using a baseline grid:

```css
/* 4px baseline grid */
:root {
  --baseline: 4px;
  --line-height-body: calc(6 * var(--baseline));  /* 24px */
  --line-height-heading: calc(5 * var(--baseline)); /* 20px ratio */
}

body { line-height: 1.5; }           /* 16px × 1.5 = 24px (6 units) */
h1 { line-height: 1.1; }            /* Tight for large text */
h2, h3 { line-height: 1.2; }        /* Slightly tight */
p + p { margin-top: 1.5rem; }       /* One line-height gap */
h2 { margin-top: 3rem; }            /* Two line-heights above */
```

### Spacing Between Type Elements
- Heading above paragraph: `1.5 × body line-height`
- Paragraph to paragraph: `1 × body line-height`
- List item spacing: `0.5 × body line-height`
- Section gap: `2-3 × body line-height`

## Platform-Specific Guidelines

### Web
- Base size: 16px minimum (browser default)
- Use `rem` for font-size, `em` for related spacing
- Preload critical fonts with `<link rel="preload">`
- `font-display: swap` for FOUT prevention

### iOS (HIG)
- SF Pro (system font) for UI, custom for branding
- Dynamic Type support with `UIFontMetrics`
- Minimum touch target label: 11pt
- Text styles: Large Title (34pt), Title (28pt), Headline (17pt bold), Body (17pt), Caption (12pt)

### Android (Material 3)
- Roboto (system) or custom with `fontFamily`
- Type scale: Display (57/45/36), Headline (32/28/24), Title (22/16/14), Body (16/14), Label (14/12/11)
- Scale-independent pixels (sp) for text sizing
- Support font scaling up to 200%

### React Native
```js
const typography = {
  display: { fontSize: 48, lineHeight: 56, fontWeight: '800' },
  heading: { fontSize: 24, lineHeight: 32, fontWeight: '700' },
  body: { fontSize: 16, lineHeight: 24, fontWeight: '400' },
  caption: { fontSize: 12, lineHeight: 16, fontWeight: '500' },
};
```

### Flutter
```dart
TextTheme(
  displayLarge: TextStyle(fontSize: 57, fontWeight: FontWeight.w400),
  headlineMedium: TextStyle(fontSize: 28, fontWeight: FontWeight.w400),
  bodyLarge: TextStyle(fontSize: 16, fontWeight: FontWeight.w400, height: 1.5),
  labelSmall: TextStyle(fontSize: 11, fontWeight: FontWeight.w500),
)
```

## Performance

### Font Loading Strategy
1. **Subset**: Strip unused characters (pyftsubset or Google Fonts `&text=` param)
2. **WOFF2**: 30% smaller than WOFF. Only format needed for modern browsers.
3. **Preload**: `<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>`
4. **font-display**: `swap` (show fallback immediately) or `optional` (skip if slow)
5. **Variable fonts**: One file replaces multiple weight files

### Size Budgets
- 1 variable font family: ~50-100KB
- 2 static weights (regular + bold): ~40-80KB
- Total font budget: < 150KB for fast loading

## Anti-Patterns

- **Too many font families**: Max 3 (display + body + mono). More = slow + chaotic.
- **Missing font fallback stack**: Always include system fallbacks (`sans-serif`, `serif`, `monospace`)
- **Fixed px font sizes**: Use rem for scalability and accessibility
- **Ignoring line-height**: Default `normal` (1.2) is too tight for body text. Use 1.4-1.6.
- **All caps without letter-spacing**: Add `0.05em-0.1em` tracking for uppercase text
- **Font size below 14px**: Avoid for body text. 16px is the accessible minimum.
- **Loading all weights**: Only load weights actually used (typically 400, 500, 600, 700)

## Checklist

- [ ] Type scale defined with modular ratio
- [ ] Display and body font families selected and paired
- [ ] Font weights subset to only those used
- [ ] Line-heights set for all text styles
- [ ] Responsive typography (clamp or breakpoint-based)
- [ ] Max line-length constrained (45-75ch for body)
- [ ] Vertical rhythm aligned to baseline grid
- [ ] Font loading strategy implemented (preload + font-display)
- [ ] Platform-specific type tokens exported
- [ ] Accessibility: minimum 16px body, resizable to 200%
- [ ] Fallback font stack defined for every family
