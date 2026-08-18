---
name: Flowloom
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0c0f0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#c8c4d8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#928ea1'
  outline-variant: '#474555'
  surface-tint: '#c5c0ff'
  primary: '#c5c0ff'
  on-primary: '#2600a1'
  primary-container: '#6d5ef8'
  on-primary-container: '#ffffff'
  inverse-primary: '#5543df'
  secondary: '#c8c6c7'
  on-secondary: '#313031'
  secondary-container: '#4a494a'
  on-secondary-container: '#bab8b9'
  tertiary: '#ffb785'
  on-tertiary: '#502500'
  tertiary-container: '#b85d00'
  on-tertiary-container: '#fffeff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e4dfff'
  primary-fixed-dim: '#c5c0ff'
  on-primary-fixed: '#140067'
  on-primary-fixed-variant: '#3c22c7'
  secondary-fixed: '#e5e2e3'
  secondary-fixed-dim: '#c8c6c7'
  on-secondary-fixed: '#1c1b1c'
  on-secondary-fixed-variant: '#474647'
  tertiary-fixed: '#ffdcc6'
  tertiary-fixed-dim: '#ffb785'
  on-tertiary-fixed: '#301400'
  on-tertiary-fixed-variant: '#713700'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-xl:
    fontFamily: Inter
    fontSize: 72px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Inter
    fontSize: 56px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-xl:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.035em
  headline-lg:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '500'
    lineHeight: '1.3'
    letterSpacing: -0.025em
  headline-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: -0.015em
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  section-sm: 96px
  section-lg: 160px
  gutter: 24px
---

## Brand & Style

The design system is engineered for a high-fidelity, developer-centric experience. It prioritizes clarity, precision, and technical sophistication, drawing heavy influence from modern "dark-mode" engineering tools. The aesthetic is rooted in **Minimalism** with a focus on functional elegance.

The UI should evoke a sense of deep focus and premium craftsmanship. It utilizes a "dark-first" approach where depth is communicated through subtle shifts in surface luminosity and hairline borders rather than heavy shadows or vibrant colors. A signature **subtle dot grid** (24px spacing, 4% opacity) is applied to the base background layer to provide a sense of mathematical structure and scale.

## Colors

The palette is strictly monochromatic with a singular high-energy accent. 

- **Base Colors:** The background uses a near-black `#0A0A0B`. Content surfaces leverage a slightly lifted `#121214` to create hierarchy.
- **Accent:** Deep Violet `#6D5EF8` is reserved for primary actions, active navigation states, and focus indicators. It should be used sparingly to maintain high signal-to-noise ratios.
- **Borders:** All UI borders must use 1px hairline strokes at 8% opacity of the neutral foreground color. This ensures a "etched" look that is visible but never distracting.
- **Glows:** For high-impact areas, use soft radial gradients of the primary color (8-12% opacity) to provide depth and draw the user's eye to AI-driven insights or active agent statuses.

## Typography

This design system utilizes **Inter** exclusively to ensure a systematic, utilitarian feel.

- **Headlines:** Use tight tracking (negative letter spacing) for all headlines above 20px to create a compact, editorial impact. Medium (500) and Semibold (600) weights are the standard for titles.
- **Body:** Standardized at 1.6 line-height to ensure maximum readability during long-form technical documentation or agent logs.
- **Code:** While Inter is used for the UI, code blocks should use a compatible monospaced font (like JetBrains Mono or Geist Mono) at 14px with 1.5 line-height.
- **Labels:** Small labels (12px) should use a medium weight and slight positive letter spacing for clarity in compact UI environments like sidebars or status badges.

## Layout & Spacing

The layout is built on a strict **8px base grid**. 

- **Rhythm:** Use increments of 8px for all internal component spacing (8, 16, 24, 32).
- **Grid:** A 12-column fluid grid is used for dashboard layouts, with a maximum content width of 1440px. 
- **Section Padding:** Marketing and high-level landing pages use aggressive vertical spacing (96px to 160px) to establish a premium, airy feel and allow the minimal elements to breathe.
- **Mobile Adaption:** For mobile, reduce section padding to 48px and decrease `display-xl` font size to 40px (`headline-xl`).

## Elevation & Depth

This design system avoids traditional drop shadows in favor of **Tonal Layering** and **Ambient Glows**.

- **Surfaces:** Depth is achieved by lifting surfaces. Level 0 is the background (`#0A0A0B`), Level 1 is the container (`#121214`), and Level 2 (modals/popovers) uses `#1A1A1C`.
- **Borders:** Every elevated surface must have a 1px hairline border (`rgba(250, 250, 250, 0.08)`).
- **Shadows:** When necessary (e.g., floating menus), use a "large-blur, low-opacity" shadow: `0px 24px 48px rgba(0, 0, 0, 0.5)`.
- **Interactive States:** Use a soft, 1px solid primary color border or a subtle external glow (`0px 0px 12px rgba(109, 94, 248, 0.2)`) to indicate focus.

## Shapes

The shape language is controlled and modern.

- **Small (8px):** Used for buttons, input fields, and small tags.
- **Medium (12px - 16px):** Used for cards, code blocks, and primary containers.
- **Large (20px - 24px):** Reserved for high-level sections, modals, or large hero image containers.
- **Pill:** Only used for status indicators (e.g., "Active", "Deploying") where a distinct visual departure from the grid is needed.

## Components

- **Buttons:** 
  - *Primary:* Solid Deep Violet with white text. 8px radius. No gradient.
  - *Secondary:* Transparent background with 1px hairline border. Subtle white hover state.
- **Cards:** Background `#121214`, 1px hairline border, 12px or 16px radius. No shadow unless hovering.
- **Input Fields:** Dark background (`#0A0A0B`), hairline border. On focus, the border transitions to Deep Violet with a 20% opacity glow.
- **Code Blocks:** High-contrast background (`#000000`). Syntax highlighting should use a muted version of the Deep Violet accent combined with cool grays. Hairline border required.
- **Navigation:** Minimalist top-bar (64px height) with 8% opacity bottom border. Links use `label-sm` with a transition to full white on hover.
- **Chips/Status:** Small 12px font, 4px vertical padding, pill-shaped or 4px radius. Use the Deep Violet for "active" or "success" states via a small 6px dot indicator.