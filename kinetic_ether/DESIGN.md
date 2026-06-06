---
name: Kinetic Ether
colors:
  surface: '#051424'
  surface-dim: '#051424'
  surface-bright: '#2c3a4c'
  surface-container-lowest: '#010f1f'
  surface-container-low: '#0d1c2d'
  surface-container: '#122131'
  surface-container-high: '#1c2b3c'
  surface-container-highest: '#273647'
  on-surface: '#d4e4fa'
  on-surface-variant: '#c5c6cd'
  inverse-surface: '#d4e4fa'
  inverse-on-surface: '#233143'
  outline: '#8f9097'
  outline-variant: '#44474d'
  surface-tint: '#b9c7e4'
  primary: '#b9c7e4'
  on-primary: '#233148'
  primary-container: '#0a192f'
  on-primary-container: '#74829d'
  inverse-primary: '#515f78'
  secondary: '#b4c5ff'
  on-secondary: '#002a78'
  secondary-container: '#0053db'
  on-secondary-container: '#cdd7ff'
  tertiary: '#7bd0ff'
  on-tertiary: '#00354a'
  tertiary-container: '#001c29'
  on-tertiary-container: '#008cbd'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#b9c7e4'
  on-primary-fixed: '#0d1c32'
  on-primary-fixed-variant: '#39475f'
  secondary-fixed: '#dbe1ff'
  secondary-fixed-dim: '#b4c5ff'
  on-secondary-fixed: '#00174b'
  on-secondary-fixed-variant: '#003ea8'
  tertiary-fixed: '#c4e7ff'
  tertiary-fixed-dim: '#7bd0ff'
  on-tertiary-fixed: '#001e2c'
  on-tertiary-fixed-variant: '#004c69'
  background: '#051424'
  on-background: '#d4e4fa'
  surface-variant: '#273647'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  mono-code:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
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
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
  gutter: 24px
---

## Brand & Style
The design system is engineered for a forward-thinking software agency, blending high-performance aesthetics with professional reliability. The brand personality is **Visionary, Precise, and Luminescent**. 

The visual language utilizes **Glassmorphism** and **Futuristic Minimalism** to create a sense of depth and digital sophistication. The interface should feel like a high-end HUD (Heads-Up Display), employing semi-transparent surfaces, background blurs (12px to 24px), and ultra-thin "light-leak" borders. Interactions are defined by smooth, eased transitions and subtle glowing states that guide the user's attention toward AI-driven features and call-to-actions.

## Colors
The palette is rooted in a deep, nocturnal base to allow the vibrant accents to "emit light." 

- **Primary (#0A192F):** Used for the foundation of the UI and deep container backgrounds.
- **Secondary (#2563EB):** The functional color for primary actions and interactive states.
- **Accent (#38BDF8):** Used sparingly for highlights, glow effects, and data visualization.
- **Gradients:** Use linear gradients for primary surfaces to prevent "flatness." Surface backgrounds should transition from the Primary Navy to a near-black depth.
- **Glass Effects:** Use a combination of `backdrop-filter: blur(20px)` and a 1px border using the `glass_stroke` variable to simulate light catching the edge of a transparent pane.

## Typography
Typography is layered to create clear information hierarchy. **Plus Jakarta Sans** provides a modern, geometric feel for headings, while **Inter** ensures maximum readability for technical documentation and body copy. **Geist** is introduced for labels and technical data to reinforce the "developer-centric" and futuristic aesthetic.

- Use high contrast: Headlines should be Pure White (#FFFFFF), while body text should use the Neutral Slate (#94A3B8) for better eye comfort in dark mode.
- Apply a subtle `text-shadow` (0px 0px 8px rgba(56, 189, 248, 0.3)) to display headings to give them a "self-illuminated" appearance.

## Layout & Spacing
This design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 

- **Negative Space:** Use generous `xl` spacing between sections to allow the glowing background effects to breathe.
- **Micro-interactions:** Elements should have a "floating" feel. Use the `md` spacing unit for internal padding in cards and containers to maintain a clean, airy structure.
- **Alignment:** Content should be strictly aligned to the grid, but decorative "floating" elements (blurry blobs or accent lines) can break the grid to create organic depth.

## Elevation & Depth
Depth is not communicated through traditional black shadows, but through **Tonal Stacking** and **Backdrop Blurs**.

1.  **Level 0 (Background):** The deep navy gradient.
2.  **Level 1 (Cards/Sections):** Semi-transparent surfaces (rgba(10, 25, 47, 0.7)) with a 12px blur and a subtle 1px border.
3.  **Level 2 (Modals/Popovers):** Higher transparency (rgba(15, 23, 42, 0.9)) with a 40px blur and an outer glow using the Accent Cyan at 10% opacity.
4.  **Interactive Glows:** On hover, primary elements should emit an "inner-glow" or a `box-shadow` of 0px 0px 20px rgba(37, 99, 235, 0.4) to simulate activation.

## Shapes
The shape language is refined and consistent. We use **Rounded (0.5rem)** corners as the standard for containers and inputs. 

- **Buttons:** Use the `rounded-lg` (1rem) setting to create a more approachable, modern feel compared to sharp tech interfaces.
- **Accent Lines:** Use 2px thick lines with gradient strokes (Secondary to Accent color) for separators or decorative indicators.
- **Glass Panes:** All glass-morphic shapes must have a consistent corner radius of at least 16px (rounded-lg) to soften the "tech" edge.

## Components
- **Buttons:** Primary buttons use a solid gradient from Secondary to Accent. Secondary buttons are "Ghost" style with a gradient border and a backdrop blur.
- **Chips/Tags:** Small, pill-shaped elements with a low-opacity Accent Cyan background and high-contrast text. Useful for technology stacks (e.g., "React", "AI").
- **Cards:** The core component of the system. Must feature a `backdrop-filter: blur()`, a subtle border-top highlight to catch light, and a transition effect that increases the border opacity on hover.
- **Inputs:** Darker than the container background, using a focus state that glows with the Accent Cyan. 
- **AI Status Indicators:** A custom component featuring a pulsing glow effect to represent active AI processing or "live" systems.
- **Navigation:** A sticky top-bar with a heavy glass blur effect and a bottom-border gradient stroke that spans the width of the viewport.