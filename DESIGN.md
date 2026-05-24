---
name: CyberChic
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#49454f'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#7a7580'
  outline-variant: '#cbc4d0'
  surface-tint: '#68548d'
  primary: '#68548d'
  on-primary: '#ffffff'
  primary-container: '#b39ddb'
  on-primary-container: '#453268'
  inverse-primary: '#d3bcfc'
  secondary: '#3c6842'
  on-secondary: '#ffffff'
  secondary-container: '#bdefbe'
  on-secondary-container: '#426e47'
  tertiary: '#7b5549'
  on-tertiary: '#ffffff'
  tertiary-container: '#cb9d8e'
  on-tertiary-container: '#553429'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ebdcff'
  primary-fixed-dim: '#d3bcfc'
  on-primary-fixed: '#230f45'
  on-primary-fixed-variant: '#503d73'
  secondary-fixed: '#bdefbe'
  secondary-fixed-dim: '#a2d3a4'
  on-secondary-fixed: '#002109'
  on-secondary-fixed-variant: '#24502c'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#edbbac'
  on-tertiary-fixed: '#2f140b'
  on-tertiary-fixed-variant: '#613e33'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.25'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: '1.25'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style

The design system embodies a **"Soft Cyber"** aesthetic—a harmonious blend of futuristic technology and organic warmth. It is designed to feel high-end yet deeply approachable, targeting a savvy audience that values both digital sophistication and emotional comfort.

The style leverages **Minimalism** and **Glassmorphism** to maintain a clean, airy feel. To differentiate from standard "tech" aesthetics, we integrate hand-drawn, illustrative qualities inspired by the provided IP. This creates a "Soft Tech" personality: professional and systematic, yet punctuated by playful, tactile moments that evoke a "hand-crafted" digital experience.

**Key Brand Pillars:**
- **Friendly:** Accessible, warm, and human-centric.
- **Minimal:** Focused on clarity and intentional whitespace.
- **High-end:** Polished, subtle details and refined typography.
- **Soft Tech:** Futuristic concepts translated through a gentle, pastel-tinted lens.

## Colors

The palette is anchored in a "Cloud White" environment, utilizing soft pastels to guide the user's eye. 

- **Primary (Soft Purple):** Used for primary actions, active states, and brand-defining moments. It represents the "Cyber" aspect of the brand in a non-aggressive way.
- **Secondary (Mint Green):** Used for success states, secondary highlights, and balance.
- **Tertiary (Soft Peach):** Reserved for special accents or warm notifications.
- **Neutral:** A range of very light grays and off-whites that prevent the UI from feeling sterile.

Color application should prioritize high-contrast text against these pastel backgrounds to ensure accessibility while maintaining the "Soft Cyber" glow. Use subtle gradients combining the primary and secondary colors for large-scale illustrative backgrounds or hero sections.

## Typography

This design system utilizes **Plus Jakarta Sans** across all levels to maintain a cohesive, modern, and approachable feel. The typography is characterized by its wide apertures and friendly geometric shapes.

- **Headlines:** Use Bold weights with slight negative letter-spacing to create a "contained" and high-end feel.
- **Body Text:** Use Regular weights with generous line-height to ensure maximum readability and "breathability" within the layout.
- **Labels:** Use Semibold weights in smaller sizes, often paired with slightly increased letter-spacing for UI micro-copy and navigation elements.

## Layout & Spacing

The layout follows a **Fluid Grid** model with a maximum container width of 1280px for desktop.

- **Grid:** A 12-column system is used for desktop and tablet, collapsing to 4 columns on mobile.
- **Rhythm:** Spacing follows an 8px linear scale. Large-scale padding (64px+) should be used between major sections to emphasize the "Minimal" brand pillar.
- **Desktop:** 40px side margins provide a premium "frame" for the content.
- **Mobile:** Margins reduce to 16px to maximize real estate, while gutters remain at 16px to maintain airiness.

## Elevation & Depth

Hierarchy is established through **Glassmorphism** and **Tonal Layers** rather than heavy shadows.

- **Surface Layers:** Use semi-transparent white backgrounds (`rgba(255, 255, 255, 0.7)`) with a `backdrop-filter: blur(12px)` to create depth.
- **Borders:** Instead of shadows, use "Ghost Borders"—1px solid strokes with very low opacity (e.g., `rgba(0, 0, 0, 0.05)`) or tinted with the primary color.
- **Shadows:** When necessary for functional elevation (like modals), use extra-diffused, low-opacity shadows with a hint of the Primary color (Soft Purple) to maintain the "Soft Cyber" glow.

## Shapes

The shape language is **Rounded (Option 2)**, reflecting the soft, squishy textures of the IP images.

- **Standard Elements:** 0.5rem (8px) radius for inputs and small cards.
- **Large Components:** 1rem (16px) radius for main containers and featured cards.
- **Hand-drawn accents:** Where possible, incorporate "imperfect" roundedness or subtle organic wobbles in decorative background elements to mimic the hand-drawn nature of the characters.

## Components

- **Buttons:** Use high-contrast text on Primary/Secondary backgrounds. Buttons should have a "pill-like" feel (Rounded-xl). Apply a very subtle inner glow to simulate a "soft tech" physical surface.
- **Cards:** Utilize the glassmorphism style—blurred backgrounds with subtle 1px pastel borders. Cards should never have sharp corners.
- **Input Fields:** Soft gray backgrounds that transition to a light Mint Green or Purple border on focus. No heavy shadows.
- **Chips:** Highly rounded, using the accent-mint and accent-purple colors for a "soft highlight" effect.
- **Illustrations:** Use the provided IP characters as "interface guides." They should appear in empty states, onboarding, and success feedback, maintaining their soft-textured, hand-drawn aesthetic.
- **Lists:** Clean, separated by subtle 1px dividers or grouped into glassmorphic containers with generous internal padding.