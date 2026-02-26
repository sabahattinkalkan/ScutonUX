# ScutonUX - AI-Powered UI/UX Design Intelligence

> A Claude Code skill that provides 20+ years of professional UI/UX design expertise through an interactive discovery process.

**ScutonUX** transforms vague design requests into systematic, well-architected UI/UX solutions. It guides you through a structured 7-step wizard to make expert-level design decisions across Web, Mobile, and Desktop platforms.

---

## Features

- **Interactive Design Wizard** — 7-step discovery process that asks the right questions before designing
- **Cross-Platform Intelligence** — Web (React, Vue, Svelte), Mobile (React Native, Flutter, SwiftUI), Desktop (Electron, Tauri)
- **Design Token Architecture** — Complete primitive → semantic → component token system
- **10+ Design Styles** — Neo-Brutalism, Glassmorphism, Dark Futuristic, Minimalist Luxury, and more
- **Component Architecture** — Atomic Design patterns with props API specs
- **Accessibility First** — WCAG 2.2 AA/AAA compliance guidance
- **UX Research Toolkit** — Personas, journey maps, competitive analysis, usability testing
- **14 Deep Reference Guides** — Typography, color theory, spacing, motion, platform guidelines
- **Design Handoff Specs** — Token-to-code mapping, component documentation, developer collaboration

## How It Works

When activated, ScutonUX guides you through **7 steps**:

| Step | What It Asks | Options |
|------|-------------|---------|
| 1. Project Type | What are you building? | E-commerce, SaaS, Landing Page, Fintech, +6 more |
| 2. Design Style | What aesthetic? | 10 curated styles + custom option |
| 3. Platform | Where will it run? | Web, Mobile, Desktop, Cross-platform |
| 4. Color Strategy | What palette? | 8-10 curated palettes + brand colors |
| 5. Tech Stack | Which framework? | React, Vue, Flutter, SwiftUI, +10 more |
| 6. Animation Level | How much motion? | Minimal → Rich → 3D |
| 7. Special Requirements | What else? | Accessibility, i18n, RTL, PWA, SEO |

Then it generates:
1. **Design Brief** — Complete project summary
2. **Design Tokens** — Full token system (colors, typography, spacing, motion)
3. **Component Architecture** — Atomic design hierarchy with specs
4. **Implementation** — Production code with the chosen tech stack

## Installation

### Method 1: Install as Claude Code Skill

```bash
# Navigate to your Claude Code skills directory
cd ~/.claude/skills/

# Clone the repository
git clone https://github.com/scuton/scutonux.git
```

Restart Claude Code. The skill will be automatically detected.

### Method 2: Install from .skill Package

```bash
# Download the .skill file from Releases
# Then install via Claude Code
claude skill install scutonux.skill
```

### Method 3: Manual Copy

1. Download or clone this repository
2. Copy the `scutonux/` folder to `~/.claude/skills/`
3. Restart Claude Code

## Usage

After installation, simply ask Claude Code to design something:

```
"Design a SaaS dashboard for analytics"
"Create a design system for my e-commerce mobile app"
"Plan the UI/UX for a fintech web application"
"Help me build a component library for React Native"
```

ScutonUX will automatically activate and start the 7-step wizard.

## Directory Structure

```
scutonux/
├── SKILL.md                          # Main skill file (interactive wizard)
├── LICENSE.txt                       # MIT License
├── README.md                         # This file
├── references/
│   ├── design-tokens.md              # Token architecture & naming
│   ├── typography-system.md          # Type scales, font pairing
│   ├── color-system.md               # Color theory, palettes, contrast
│   ├── spacing-layout.md             # Grid systems, responsive layout
│   ├── component-architecture.md     # Atomic design, composition
│   ├── platform-web.md               # React, Vue, Svelte, Angular
│   ├── platform-mobile.md            # React Native, Flutter, SwiftUI
│   ├── platform-desktop.md           # Electron, Tauri
│   ├── accessibility.md              # WCAG 2.2, ARIA, keyboard nav
│   ├── motion-interaction.md         # Animation, micro-interactions, 3D
│   ├── information-architecture.md   # Navigation, user flows
│   ├── ux-research.md                # Personas, journey maps, interviews
│   ├── user-testing.md               # A/B testing, heuristics, analytics
│   └── design-handoff.md             # Specs, documentation, collaboration
└── assets/
    └── tokens/
        ├── base-tokens.json          # Primitive token examples
        └── semantic-tokens.json      # Semantic + component token examples
```

## Reference Guides

| Guide | Lines | Topics Covered |
|-------|-------|---------------|
| Design Tokens | 266 | Token hierarchy, naming, theming, DTCG format |
| Typography | 215 | Type scale, font pairing, responsive type, vertical rhythm |
| Color System | 243 | Color theory, palette generation, contrast, dark mode |
| Spacing & Layout | 258 | 4px grid, grid systems, breakpoints, containers |
| Component Architecture | 267 | Atomic design, props API, composition patterns |
| Platform: Web | 257 | React/Next.js, Vue/Nuxt, Svelte, Angular, Astro |
| Platform: Mobile | 284 | React Native, Flutter, SwiftUI, Jetpack Compose |
| Platform: Desktop | 215 | Electron, Tauri, keyboard shortcuts, system integration |
| Accessibility | 280 | WCAG 2.2, ARIA, keyboard nav, screen readers |
| Motion & Interaction | 322 | Animation principles, easing, 3D, Framer Motion |
| Information Architecture | 233 | Navigation, user flows, content hierarchy |
| UX Research | 279 | Personas, journey maps, competitive analysis |
| User Testing | 244 | Usability testing, A/B testing, analytics |
| Design Handoff | 239 | Specs, token-to-code mapping, Storybook |

## Requirements

- [Claude Code](https://claude.ai/claude-code) (CLI)
- No additional dependencies

## License

MIT License - See [LICENSE.txt](LICENSE.txt)

## Author

**Scuton Technology** — AI-powered solutions for modern businesses.

---

# ScutonUX - Yapay Zeka Destekli UI/UX Tasarim Zekasi

> 20+ yillik profesyonel UI/UX tasarim deneyimini interaktif bir kesfif sureci ile sunan Claude Code skill'i.

**ScutonUX**, belirsiz tasarim isteklerini sistematik, iyi mimarilendirilmis UI/UX cozumlere donusturur. Web, Mobil ve Masaustu platformlari genelinde uzman duzeyinde tasarim kararlari almak icin 7 adimli yapilandirilmis bir sihirbaz ile size rehberlik eder.

## Ozellikler

- **Interaktif Tasarim Sihirbazi** — Tasarimdan once dogru sorulari soran 7 adimli kesfif sureci
- **Coklu Platform Zekasi** — Web (React, Vue, Svelte), Mobil (React Native, Flutter, SwiftUI), Masaustu (Electron, Tauri)
- **Design Token Mimarisi** — Primitive → semantic → component token sistemi
- **10+ Tasarim Stili** — Neo-Brutalism, Glassmorphism, Dark Futuristic, Minimalist Luxury ve dahasi
- **Component Mimarisi** — Atomic Design desenleri ve props API spesifikasyonlari
- **Erisilebirlik Oncelikli** — WCAG 2.2 AA/AAA uyumluluk rehberi
- **UX Arastirma Araclari** — Persona, yolculuk haritalari, rekabet analizi, kullanilabilirlik testi
- **14 Detayli Referans Rehberi** — Tipografi, renk teorisi, bosluk, animasyon, platform kilavuzlari
- **Tasarim Teslim Spesifikasyonlari** — Token-kod eslestirme, component dokumantasyonu

## Nasil Calisir

ScutonUX aktive edildiginde **7 adimda** sizi yonlendirir:

1. **Proje Turu** — E-ticaret, SaaS, Landing Page, Fintech... (10+ secenek)
2. **Tasarim Stili** — Neo-Brutalism, Glassmorphism, Dark Futuristic... (10 oneri + ozel)
3. **Platform** — Web, Mobil, Masaustu, Cross-platform
4. **Renk Stratejisi** — Hazir paletler + marka renkleri + tema tercihi
5. **Teknoloji Yigini** — React, Vue, Flutter, SwiftUI... (framework + CSS + UI library)
6. **Animasyon Seviyesi** — Minimal → Zengin → 3D
7. **Ozel Gereksinimler** — Erisilebirlik, i18n, RTL, PWA, SEO

Sonra olusturur:
- **Tasarim Ozeti** — Tam proje ozeti
- **Design Token'lar** — Tam token sistemi
- **Component Mimarisi** — Atomic design hiyerarsisi
- **Uygulama** — Secilen teknoloji yigini ile production kodu

## Kurulum

```bash
# Claude Code skills dizinine gidin
cd ~/.claude/skills/

# Repoyu klonlayin
git clone https://github.com/scuton/scutonux.git
```

Claude Code'u yeniden baslatin. Skill otomatik olarak algilanacaktir.

## Kullanim

Kurulumdan sonra Claude Code'a tasarim istegi girin:

```
"Analitik icin bir SaaS dashboard tasarla"
"E-ticaret mobil uygulamam icin bir design system olustur"
"Fintech web uygulamasi icin UI/UX planla"
"React Native icin bir component library kur"
```

ScutonUX otomatik olarak aktive olacak ve 7 adimli sihirbazi baslatacaktir.

## Lisans

MIT Lisansi - Detaylar icin [LICENSE.txt](LICENSE.txt) dosyasina bakin.

## Gelistirici

**Scuton Technology** — Modern isletmeler icin yapay zeka destekli cozumler.
