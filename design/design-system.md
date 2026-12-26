---
name: "ClearConsign"
description: "Enterprise B2B SaaS design system for ClearConsign — Import and export, from order to delivery."
---

## Overview

ClearConsign is a multi-tenant B2B SaaS platform for importers, exporters, and international trading companies. It unifies orders, shipments, customs documents, landed cost, and multi-currency finance for trading company owners (Company Admins) and their trade, logistics, documentation, warehouse, and finance teams.

The visual direction is **Enterprise Operational Precision**, inspired by Flexport, Stripe Dashboard, and Linear. It pairs a cool slate canvas (`#F5F7FA`) and crisp white cards (`#FFFFFF`) with a deep maritime primary (`#0B4F7C`) and a high-signal amber secondary (`#F59E0B`). Every surface is flat, structured by 1px hairline borders, 8px corner radii, tabular numerals, and Lucide-style line icons. Gradients, emojis, and decorative AI-style illustrations are strictly excluded.

## Colors

The palette preserves ClearConsign's exact brand hexes (`#0B4F7C`, `#F59E0B`, `#F5F7FA`, `#FFFFFF`) and pairs them with contrast-verified companion tones for borders, subtle fills, and status badges.

- **Primary (`#0B4F7C`):** Deep maritime blue for primary actions, active navigation, and brand anchors.
- **Secondary (`#F59E0B`):** High-visibility amber for customs alerts, in-transit milestones, and key highlights.
- **Background (`#F5F7FA`) & Surface (`#FFFFFF`):** Neutral slate page canvas with pure white elevated cards and tables.

```yaml
colors:
  primary: "#0B4F7C"
  on-primary: "#FFFFFF"
  primary-hover: "#003354"
  primary-tint: "#E8F2FF"
  on-primary-tint: "#001D33"
  secondary: "#F59E0B"
  on-secondary: "#2A1700"
  secondary-tint: "#FFEEDE"
  on-secondary-tint: "#2A1700"
  background: "#F5F7FA"
  on-background: "#0B1C30"
  surface: "#FFFFFF"
  on-surface: "#0B1C30"
  surface-subtle: "#ECF1FA"
  on-surface-muted: "#41474F"
  outline: "#DDE3EC"
  outline-strong: "#C1C7D0"
  success: "#0F766E"
  on-success: "#FFFFFF"
  success-tint: "#CCFBF1"
  on-success-tint: "#134E4A"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-tint: "#FFEDEA"
  on-error-tint: "#410002"
```

## Typography

**Inter** handles all display, heading, body, and UI label roles with tight tracking on headlines and `tabular-nums` on financial and shipment metrics. **Red Hat Mono** handles reference codes, HS tariff numbers, container IDs, and landed-cost breakdowns.

Icons: Lucide

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 54px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.6px
  display-md:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.8px
  display-md-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop web layout anchored to a 12-column fixed-max-width grid (`1280px` container) with `24px` column gutters and `32px` outer page padding. All spacing derives from a strict `4px` / `8px` base unit.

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

Hierarchy relies on **tonal layering and crisp 1px borders** (`#DDE3EC`) rather than drop shadows. Page sections alternate between `#F5F7FA` (`background`) and `#FFFFFF` (`surface`). Interactive cards and tables use a 1px `outline` border and subtle hover border darkening (`outline-strong`), with zero heavy shadows, zero gradients, and zero backdrop blur.

## Shapes

Consistent **8px corner radius** (`DEFAULT`) across cards, buttons, inputs, and interactive panels, with `4px` for compact badges and `9999px` reserved for status pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp, mechanical, and restrained—no decorative loops or layout-shifting animations.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, operational, and trustworthy. Write for experienced trade, logistics, and finance operators—no marketing fluff or buzzwords ("Reimagine", "Seamlessly", "Elevate").
- **Brand & Tagline:** Always render the product name as **ClearConsign** and the tagline as **"Import and export, from order to delivery"** consistently across the logo lockup, header, and landing page.
- **Capitalisation:** Sentence case for headings, navigation, and labels; concise verb-first CTAs (`Request Demo`, `Start Free Trial`, `Track Consignment`, `Calculate Landed Cost`).
- **Data Formatting:** Use `tabular-nums` for all currency amounts (`USD 48,920.00`), weights (`14,200 kg`), container codes (`MSCU-482910-4`), and HS codes (`8471.30.01`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`

## Do's and Don'ts

- **Do** use the simple text logo **ClearConsign** paired with a clean Lucide-style icon.
- **Do** include the exact tagline **"Import and export, from order to delivery"** in the landing page hero and header/footer brand context.
- **Do** use flat surfaces (`#FFFFFF` cards on `#F5F7FA` background) with 1px `#DDE3EC` borders and 8px corner radius.
- **Don't** use any CSS gradients, background gradients, or gradient text.
- **Don't** use any emojis anywhere in UI copy, badges, or icons.
- **Don't** use AI-style illustrations or decorative blobs; represent the product through clean, structured UI previews, tables, and operational workflows.
