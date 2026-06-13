---
name: The Researcher-Creator
colors:
  surface: '#fcf8f8'
  surface-dim: '#ddd9d9'
  surface-bright: '#fcf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f3'
  surface-container: '#f1eded'
  surface-container-high: '#ebe7e7'
  surface-container-highest: '#e5e2e2'
  on-surface: '#1c1b1c'
  on-surface-variant: '#4b4451'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0f0'
  outline: '#7c7482'
  outline-variant: '#cdc3d2'
  surface-tint: '#7448a8'
  primary: '#350066'
  on-primary: '#ffffff'
  primary-container: '#4d1f80'
  on-primary-container: '#bc8ef4'
  inverse-primary: '#dab9ff'
  secondary: '#7c38c7'
  on-secondary: '#ffffff'
  secondary-container: '#b270fe'
  on-secondary-container: '#3e0074'
  tertiary: '#2a1754'
  on-tertiary: '#ffffff'
  tertiary-container: '#402e6b'
  on-tertiary-container: '#ad98dd'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#eedbff'
  primary-fixed-dim: '#dab9ff'
  on-primary-fixed: '#2a0053'
  on-primary-fixed-variant: '#5b2f8f'
  secondary-fixed: '#efdbff'
  secondary-fixed-dim: '#dab8ff'
  on-secondary-fixed: '#2b0053'
  on-secondary-fixed-variant: '#6315ad'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d1bcff'
  on-tertiary-fixed: '#220c4c'
  on-tertiary-fixed-variant: '#4e3c7a'
  background: '#fcf8f8'
  on-background: '#1c1b1c'
  surface-variant: '#e5e2e2'
  ink: '#000000'
  paper-white: '#FCF8F8'
  lavender-mist: '#F0E6FF'
  deep-amethyst: '#4D1F80'
typography:
  display-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 90px
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.03em
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 32px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  label-caps:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
  headline-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '600'
    lineHeight: 44px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-tablet: 40px
  margin-mobile: 20px
  section-gap: 160px
---

## Brand & Style
This design system is crafted for an Academic Researcher and UX/UI expert who occupies the intersection of rigorous investigation and high-end aesthetic execution. The brand persona is defined by the **Wise** and **Creator** archetypes—authoritative yet innovative, committed to clarity but unafraid of bold expression.

The visual style is **High-End Editorial**, drawing inspiration from modern Awwwards-winning portfolios. It utilizes heavy whitespace, intentional asymmetry, and a minimalist-yet-bold approach. The experience should feel like a premium digital monograph: serious enough for academia, but sophisticated enough for world-class design circles. Every interaction must feel deliberate, quiet, and deeply refined.

## Colors
The palette is built on a foundation of "Academic Purples." The primary deep amethyst (#4D1F80) provides the gravity and authority required for a research focus, while the secondary vibrant purples introduce the creative energy of a designer.

- **Primary & Secondary:** Used for key structural elements, active states, and editorial accents.
- **Neutral:** The background (#FCF8F8) is a warm "paper" white, reducing eye strain for long-form reading while feeling more premium than a clinical hex white.
- **Ink:** Pure black (#000000) is reserved for high-contrast typography and borders, ensuring a sharp, modern editorial look.

## Typography
The system utilizes **Plus Jakarta Sans** (our premium alternative to Google Sans) to achieve a modern, geometric, and highly legible aesthetic. 

- **Display Scales:** Massive font sizes are used for section introductions and impact statements, often featuring tight letter spacing to create a "locked" editorial feel.
- **Body Copy:** Set with generous line heights (1.6x) to facilitate comfortable reading of case studies and research papers.
- **Labeling:** Small-caps are used for metadata, category labels, and micro-copy to differentiate informational layers from narrative content.

## Layout & Spacing
The layout philosophy is based on a **12-column fixed grid** with an emphasis on "The Void"—using large areas of empty space to direct attention and signal prestige.

- **The Editorial Margin:** A wide 80px side margin creates a framed appearance.
- **Section Gaps:** Vertical spacing between major content blocks is intentionally oversized (160px) to give the research room to "breathe."
- **Adaptive Reflow:** On mobile, the 12-column grid collapses to a single column, but maintains a minimum of 20px margins to ensure text doesn't feel cramped against the screen edge.

## Elevation & Depth
In line with the sophisticated editorial style, this system avoids traditional heavy shadows. Depth is communicated through:

- **Tonal Layering:** Using subtle shifts between `paper-white` and `lavender-mist` to differentiate content sections.
- **Low-Contrast Outlines:** Instead of shadows, 1px borders in `tertiary_color` (low opacity) or `ink` (high opacity) define container boundaries.
- **Motion as Depth:** Elements "lift" through scale changes or subtle shifts in opacity rather than Z-axis shadows, maintaining a flat, modern aesthetic.

## Shapes
The shape language is **Soft (0.25rem)**. This subtle rounding of corners takes the "edge" off the brutalist ink borders, making the UI feel approachable and human, reflecting the "teaching" and "UX" aspects of the brand.

Interactive elements like buttons and input fields utilize this soft radius, while larger imagery may remain sharp-edged to reinforce the editorial, photographic feel.

## Components
### Buttons
Primary buttons are solid `deep-amethyst` with white text, using an elongated horizontal padding for a high-fashion look. Secondary buttons are "Ghost" style with 1px black borders and a subtle hover fill of `lavender-mist`.

### Cards
Portfolio and research cards use a "borderless" approach. Content is defined by the hierarchy of the typography and generous internal padding. Hover states trigger a subtle background tint or an image reveal.

### Lists
Lists for academic publications or CV items are minimalist, separated by 1px horizontal rules. They prioritize legibility and metadata (labels) over decorative icons.

### Inputs
Search and contact fields are strictly bottom-bordered (underline style) to mimic high-end stationery or architectural drawings.

### Interactive Micro-elements
Custom cursors (e.g., a small purple dot that expands on hover) should be used to guide the user through the investigative journey of the portfolio.