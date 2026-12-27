---
name: "SmileCare Dental Clinic Design System"
description: "Clean, modern, and friendly light-mode healthcare design system anchored in teal, lightseagreen, darkslategray, and azure with Montserrat typography."
---

## Overview

SmileCare Dental Clinic is a welcoming, modern family and cosmetic dental practice. The interface communicates clinical trust, warmth, and clarity through generous whitespace, soft azure sectioning, rounded cards, and approachable Montserrat typography. Every layout relies on clean CSS Grid structures and soft ambient shadows without complex animations or visual clutter.

## Colors

The palette preserves SmileCare Dental Clinic's exact brand colors: **Teal** (`#008080`) for primary navigation, hero surfaces, and primary actions; **Light Sea Green** (`#20B2AA`) for icons, accents, and hover highlights; **Dark Slate Gray** (`#2F4F4F`) for headings and footer surfaces; **Dim Gray** (`#696969`) for readable body copy; **White** (`#FFFFFF`) for the main page background and text on teal/dark areas; and **Azure** (`#F0FFFF`) for light alternating sections.

```yaml
colors:
  teal: "#008080"
  lightseagreen: "#20B2AA"
  darkslategray: "#2F4F4F"
  dimgray: "#696969"
  azure: "#F0FFFF"
  primary: "#008080"
  on-primary: "#FFFFFF"
  primary-hover: "#006A6A"
  secondary: "#20B2AA"
  on-secondary: "#00201E"
  surface: "#FFFFFF"
  on-surface: "#2F4F4F"
  on-surface-variant: "#696969"
  surface-azure: "#F0FFFF"
  on-surface-azure: "#2F4F4F"
  surface-dark: "#2F4F4F"
  on-surface-dark: "#FFFFFF"
  surface-container-low: "#F1FFFE"
  surface-container: "#E7F3F2"
  outline: "#BDC9C8"
  outline-variant: "#D9E5E4"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
```

## Typography

**Montserrat** is used across every text role—from hero display headlines to navigation links, card titles, and footer metadata—creating a unified, friendly geometric voice.

```yaml
typography:
  display-lg:
    fontFamily: "Montserrat"
    fontSize: 44px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Montserrat"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Montserrat"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Montserrat"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Montserrat"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Montserrat"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Montserrat"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Montserrat"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Montserrat"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Montserrat"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Montserrat"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Montserrat"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Montserrat"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The desktop web layout uses a **Fixed-Max-Width Grid** (`1200px` max content width inside full-bleed section bands) on an 8px spacing scale. Sections alternate cleanly between `surface` (`#FFFFFF`) and `surface-azure` (`#F0FFFF`) with generous vertical breathing room and balanced multi-column CSS Grid rows (3 columns for service cards and doctor cards, 4 columns for Why Choose Us highlights).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 32px
```

## Elevation & Depth

Depth is conveyed through **soft ambient shadows** (`0 4px 20px rgba(47, 79, 79, 0.08)`) and gentle surface alternation (`white` cards on `azure` sections, or `azure`/`white` cards with subtle `outline-variant` borders). Avoid heavy drop shadows, glassmorphism, or dark overlays.

## Shapes

All interactive controls and content cards use friendly, generous rounded corners: pill-like or `lg` (`12px`)–`full` (`9999px`) buttons, `xl` (`16px`) service and doctor cards, and `2xl` (`24px`) hero imagery framing.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is minimal and purposeful. Only simple color, opacity, and subtle hover transitions (`150ms`–`200ms`) are used on buttons, links, and cards. No complex animations, keyframe loops, or carousels.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone of voice:** Warm, reassuring, clear, and professional—focused on patient comfort and healthy smiles without clinical jargon or hype.
- **Capitalisation:** Title Case for headings, navigation links, and primary buttons (`Book Appointment`, `Why Choose Us`, `Meet Our Doctors`); Sentence case for card descriptions and body text.
- **Button and action labels:** Action-oriented verb phrases (`Book Appointment`, `Login`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
