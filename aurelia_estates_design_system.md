---
name: "Aurelia Estates — Architectural Luxury Real Estate"
description: "Warm, cinematic architectural design system blending organic minimalism, subtle glassmorphism, champagne gold accents, and oversized editorial typography."
---

## Overview

Aurelia Estates is an international luxury real estate and architectural advisory firm. The interface feels like an interactive architectural exhibition: expansive edge-to-edge photography of sculptural residences, generous negative space, warm neutral surfaces, and deep charcoal cinematic sections punctuated by champagne gold and warm bronze accents.

The design style combines **Warm Architectural Minimalism** with **Subtle Glassmorphism** for floating property cards, architectural hotspot indicators, and scroll-reactive navigation.

## Colors

The palette pairs warm architectural neutrals with deep charcoal grounds and subtle metallic accents.

- **Brand & Architectural Tokens:** `ivory-beige` (#E5DECC), `warm-cream` (#F5F1E8), `champagne-gold` (#C6A477), `architectural-taupe` (#8C8074), `warm-bronze` (#A8754D), `charcoal-black` (#171715), and `pure-white` (#FFFFFF).
- **Semantic Light & Dark Roles:** Derived to guarantee WCAG AA contrast across light editorial sections (`Warm Cream` and `Ivory Beige`) and dark cinematic hero/CTA bands (`Charcoal Black`).

```yaml
colors:
  ivory-beige: "#E5DECC"
  warm-cream: "#F5F1E8"
  champagne-gold: "#C6A477"
  architectural-taupe: "#8C8074"
  warm-bronze: "#A8754D"
  charcoal-black: "#171715"
  pure-white: "#FFFFFF"
  light:
    primary: "#755A33"
    on-primary: "#FFFFFF"
    primary-container: "#C6A477"
    on-primary-container: "#523A16"
    secondary: "#6B5C4A"
    on-secondary: "#FFFFFF"
    secondary-container: "#F1DCC5"
    on-secondary-container: "#4A3E30"
    surface: "#F5F1E8"
    surface-dim: "#E5DECC"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FAF7F0"
    surface-container: "#EFE9DC"
    surface-container-high: "#E5DECC"
    on-surface: "#171715"
    on-surface-variant: "#5C5349"
    outline: "#8C8074"
    outline-variant: "#D5CCB9"
    scrim: "#171715"
  dark:
    primary: "#C6A477"
    on-primary: "#171715"
    primary-container: "#A8754D"
    on-primary-container: "#171717"
    secondary: "#D7C3AD"
    on-secondary: "#171715"
    surface: "#171715"
    surface-dim: "#11110F"
    surface-container-lowest: "#10100E"
    surface-container-low: "#1E1D1A"
    surface-container: "#262420"
    surface-container-high: "#322F29"
    on-surface: "#F5F1E8"
    on-surface-variant: "#C9BFA9"
    outline: "#8C8074"
    outline-variant: "#3D3933"
    scrim: "#000000"
```

## Typography

A three-font editorial hierarchy:
- **Plus Jakarta Sans** (`display`, `headline`): Lightweight, wide architectural sans-serif for oversized hero typography layered over buildings and clean section headers.
- **Cormorant Garamond** (`editorial`): Refined serif for editorial quotes, estate names, and poetic subheadings.
- **DM Sans** (`body`, `label`): Crisp geometric sans-serif for property specifications, navigation, forms, and tabular figures.

```yaml
typography:
  display-hero:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 120px
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: -0.04em
  display-hero-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.08
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 64px
    fontWeight: 300
    lineHeight: 1.08
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 300
    lineHeight: 1.15
    letterSpacing: -0.02em
  editorial-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 44px
    fontWeight: 400
    lineHeight: 1.15
    letterSpacing: -0.01em
  editorial-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.25
    letterSpacing: -0.01em
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: -0.01em
  title-md:
    fontFamily: "DM Sans"
    fontSize: 18px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0em
  body-lg:
    fontFamily: "DM Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  body-md:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 1.6
    letterSpacing: 0em
  label-lg:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.04em
  label-sm:
    fontFamily: "DM Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08em
```

## Layout & Spacing

A **12-column Fluid Grid** capped at `1440px` for editorial content, with full-bleed `100vw` architectural hero and CTA bands. Generous negative space separates sections (`section: 96px`), while cards and interactive controls follow an `8px` base rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  gutter-2xl: 48px
  section: 96px
  page-margin: 48px
```

## Elevation & Depth

Depth is achieved through **tonal surface layering**, **cinematic dark gradient scrims** over photography, and **subtle frosted glassmorphism** (`backdrop-blur-md` with translucent charcoal or cream fills and hairline `1px` borders) on floating property preview cards, architectural hotspots, and the scrolled navigation bar. Avoid heavy drop shadows.

## Shapes

Organic architectural curvature inspired by sculpted concrete balconies: generous `rounded-xl` (`24px`) for property cards and modals, `rounded-lg` (`16px`) for floating glass panels, and `rounded-full` (`9999px`) for pill navigation actions, hotspot dots, and filter chips.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Purposeful, architectural motion: smooth cubic-bezier decelerations, subtle image zoom on hover (`scale-[1.03]`), and gentle reveal transitions. Always respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  image-zoom:
    duration: 700ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Tone:** Quietly confident, architectural, editorial, and personal. Avoid hyperbole or generic real estate clichés.
- **Capitalisation:** Sentence case for headlines and body copy; uppercase with wide tracking (`label-sm`) only for architectural metadata tags and locations.
- **Numbers:** Tabular numerals (`tabular-nums`) for all prices, square footage, coordinates, and achievement counters.
- **Actions:** Outcome-oriented verb phrases (`Explore Properties`, `Schedule a Private Viewing`, `Enquire Now`, `View Property`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
