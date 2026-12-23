---
name: "KING PARTY Royal Design System"
description: "Royal Purple and Gold design system for KING PARTY, an Android-first bilingual (Bengali and English) social audio party application."
---

## Overview

KING PARTY embodies a regal, welcoming social audio lounge where hosts and friends gather for live voice conversations, music, mini-games, and virtual gifting. The visual language pairs deep Royal Purple authority with warm Champagne Gold accents over clean, high-legibility lavender-tinted surfaces. Designed Android-first for 390px mobile viewports, it balances celebratory stage energy with effortless one-handed navigation, crisp bilingual (English and Bengali) typography, and clear visual hierarchy.

## Colors

The palette anchors on deep Royal Purple (`#340075` / `#4C1D95`) for primary brand surfaces, headers, and active audio stages, paired with Warm Gold (`#D4AF37`) and Amber (`#9B4500`) for speaker crowns, live badges, gift highlights, and primary accents. Light mode uses a soft lavender-alabaster surface (`#FEF7FF`) with elevated white cards (`#FFFFFF`) for maximum readability during long chat and audio sessions, while dark mode provides a deep plum-velvet alternative.

- **Primary:** Royal Purple for navigation chrome, primary buttons, and live audio stage containers.
- **Gold & Secondary:** Regal Gold (`#D4AF37`) for crown badges, host seat rings, and celebratory accents; deep Amber (`#9B4500`) for accessible text and secondary actions.
- **Surfaces:** Layered tonal containers (`surface-container-lowest` to `surface-container-highest`) separate room cards, chat bubbles, and speaker seats without heavy borders.

```yaml
colors:
  gold: "#D4AF37"
  gold-soft: "#FEF3C7"
  gold-deep: "#78350F"
  live-pulse: "#DC2626"
  online-green: "#16A34A"
  light:
    primary: "#340075"
    on-primary: "#FFFFFF"
    primary-container: "#4C1D95"
    on-primary-container: "#EBDCFF"
    secondary: "#9B4500"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFDBCA"
    on-secondary-container: "#532200"
    tertiary: "#3C006A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#5A009C"
    on-tertiary-container: "#F0DBFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FEF7FF"
    on-background: "#1E1929"
    surface: "#FEF7FF"
    surface-dim: "#E0D6ED"
    surface-bright: "#FEF7FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F9F1FF"
    surface-container: "#F4EAFF"
    surface-container-high: "#EEE4FC"
    surface-container-highest: "#E8DEF6"
    on-surface: "#1E1929"
    surface-variant: "#E8DFF1"
    on-surface-variant: "#4A4452"
    outline: "#7B7483"
    outline-variant: "#CCC3D4"
    inverse-surface: "#332E3F"
    inverse-on-surface: "#F6EDFF"
    inverse-primary: "#D3BBFF"
  dark:
    primary: "#D3BBFF"
    on-primary: "#3F0689"
    primary-container: "#4C1D95"
    on-primary-container: "#EBDCFF"
    secondary: "#FFB68E"
    on-secondary: "#532200"
    secondary-container: "#AB4C00"
    on-secondary-container: "#FFE2D5"
    tertiary: "#DDB8FF"
    on-tertiary: "#490080"
    tertiary-container: "#5A009C"
    on-tertiary-container: "#F0DBFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#161121"
    on-background: "#E8DEF6"
    surface: "#161121"
    surface-dim: "#161121"
    surface-bright: "#3C3648"
    surface-container-lowest: "#100B1B"
    surface-container-low: "#1E1929"
    surface-container: "#221D2E"
    surface-container-high: "#2D2739"
    surface-container-highest: "#383244"
    on-surface: "#E8DEF6"
    surface-variant: "#4A4452"
    on-surface-variant: "#CCC3D4"
    outline: "#958E9E"
    outline-variant: "#4A4452"
    inverse-surface: "#E8DEF6"
    inverse-on-surface: "#332E3F"
    inverse-primary: "#6F46B9"
```

## Typography

A regal, expressive pairing built for bilingual clarity: **Playfair** brings ceremonial authority to the KING PARTY brand mark and featured room titles, **Alata** delivers clean geometric legibility for UI controls, chat messages, and room lists, and **Spline Sans Mono** keeps room IDs, user IDs, and live listener counts aligned with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.2px
  headline-md:
    fontFamily: "Playfair"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Alata"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Alata"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Alata"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.15px
  body-sm:
    fontFamily: "Alata"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Alata"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Alata"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Built Android-first on a fluid 390px mobile grid with 16px page gutters and 12px vertical rhythm between cards. A sticky top app bar (56px) anchors brand identity, search, language toggle, and notifications, while a fixed bottom navigation bar (64px) connects Home, Rooms, Games, Family, and Profile. Content scrolls smoothly beneath with matching bottom clearance (`88px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy relies on tonal surface stepping (`surface` → `surface-container-low` → `surface-container-lowest`) paired with subtle `1px` `outline-variant` hairlines on interactive cards. Primary audio stages and floating action buttons use soft, purple-tinted ambient elevation rather than harsh drop shadows. Modals and bottom sheets sit over a `scrim` backdrop.

## Shapes

Generous, friendly Android Material 3 corner radii give cards and speaker seats an approachable, tactile feel. Pill shapes (`full`) are reserved for status chips, raise-hand pills, and primary CTA buttons; `xl` (`20px`) frames featured room banners and bottom sheets.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and responsive. Tap feedback and mute/raise-hand toggles settle in `120ms`. Speaker seat speaking rings pulse gently only when a speaker's microphone is active. Drawers, gift trays, and room entry banners decelerate smoothly into place over `240ms`. Respect `prefers-reduced-motion` and animate only `transform` and `opacity`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Warm, celebratory, and bilingual. Interface copy supports both English and Bengali (বাংলা) seamlessly. Actions use clear verbs ("Create Room", "Join Party", "Raise Hand", "Send Gift"). Room counts and user IDs use `tabular-nums` for clean alignment. No VIP upsells, no cash-reward language, and clear community safety reminders.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Avatar** → `@components/avatar.html` — `avatar-image`, `avatar-editable`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Searchbar** → `@components/searchbar.html` — `searchbar-standard`, `searchbar-with-suggestions`
