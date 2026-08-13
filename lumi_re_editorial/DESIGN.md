---
name: Lumière Editorial
colors:
  surface: '#fff8f5'
  surface-dim: '#dfd9d6'
  surface-bright: '#fff8f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f9f2ef'
  surface-container: '#f3ecea'
  surface-container-high: '#ede7e4'
  surface-container-highest: '#e8e1de'
  on-surface: '#1d1b1a'
  on-surface-variant: '#444748'
  inverse-surface: '#33302e'
  inverse-on-surface: '#f6efec'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#181919'
  on-primary: '#ffffff'
  primary-container: '#2d2d2d'
  on-primary-container: '#959494'
  inverse-primary: '#c8c6c6'
  secondary: '#6a5b58'
  on-secondary: '#ffffff'
  secondary-container: '#f3deda'
  on-secondary-container: '#70615e'
  tertiary: '#231700'
  on-tertiary: '#ffffff'
  tertiary-container: '#3d2a00'
  on-tertiary-container: '#af9158'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e4e2e1'
  primary-fixed-dim: '#c8c6c6'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#f3deda'
  secondary-fixed-dim: '#d6c2be'
  on-secondary-fixed: '#241917'
  on-secondary-fixed-variant: '#514441'
  tertiary-fixed: '#ffdea4'
  tertiary-fixed-dim: '#e4c285'
  on-tertiary-fixed: '#261900'
  on-tertiary-fixed-variant: '#5a4312'
  background: '#fff8f5'
  on-background: '#1d1b1a'
  surface-variant: '#e8e1de'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 84px
    fontWeight: '400'
    lineHeight: 92px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 54px
    letterSpacing: -0.01em
  headline-xl:
    fontFamily: Playfair Display
    fontSize: 60px
    fontWeight: '400'
    lineHeight: 68px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '400'
    lineHeight: 48px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 30px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  caption:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 64px
  margin-tablet: 32px
  margin-mobile: 20px
  section-gap: 160px
---

## Brand & Style

The design system is rooted in high-end editorial aesthetics, blending the structural discipline of a fashion magazine with the fluidity of modern digital experiences. The personality is sophisticated, calm, and intentionally curated, targeting a luxury fashion audience that values understated elegance over loud ornamentation.

The visual style is **Minimalist with Tactile Editorial influences**. It utilizes expansive whitespace to allow imagery to breathe, mimicking the "bleed" layouts of physical print. The interface relies on precise alignment, deliberate asymmetry, and subtle motion to create a sense of effortless luxury. Interaction should feel soft and intentional, avoiding jarring transitions in favor of graceful fades and smooth scaling.

## Colors

The palette is designed to frame fashion photography without competing with it. 

- **Charcoal Black (#2D2D2D)** serves as the primary anchor for typography and structural elements, providing high contrast against the softer backgrounds.
- **Warm Cream (#FFF8F5)** is the foundational canvas color, offering a softer, more organic feel than pure white.
- **Soft Blush (#F9E4E0)** is used for subtle background containers, secondary buttons, and hover states to introduce a feminine, tactile warmth.
- **Gold Accent (#C9A96E)** is reserved for high-level highlights, such as active navigation indicators, unique labels, or delicate borders.

Avoid using pure black (#000000) to maintain the editorial "ink on paper" feel.

## Typography

Typography is the primary driver of the "Editorial" feel. **Playfair Display** provides the romantic, high-contrast serif look necessary for headlines, while **Inter** ensures functional readability for body copy and interface labels.

- **Headlines:** Use large-scale serif type for headers. Asymmetric placement or overlapping with images is encouraged.
- **Body Text:** Keep line lengths between 60-75 characters to ensure a comfortable reading experience.
- **Labels:** Use uppercase Inter with generous letter spacing for navigation and metadata to create a "tag" aesthetic common in luxury branding.
- **Italics:** Use the italic variant of Inter for photo captions and side-notes to add a layer of sophistication.

## Layout & Spacing

The layout philosophy follows a **Modular Editorial Grid**. This isn't a strict 12-column grid but rather a flexible system that prioritizes negative space.

- **Desktop:** A 12-column grid with wide 32px gutters. Hero sections often use an 8-column offset to create white space on one side.
- **Rhythm:** Vertical spacing between sections (Section Gap) is intentionally large (160px+) to ensure each project or collection feels like a new "chapter."
- **Margins:** Generous outer margins (64px) act as a frame for the content, emphasizing the portfolio as a curated gallery.
- **Mobile:** Content collapses into a single column, but padding remains generous (20px) to maintain the airy feel.

## Elevation & Depth

This design system avoids heavy shadows and traditional depth metaphors. Instead, it uses **Tonal Layering** and **Subtle Overlaps**:

- **Surfaces:** Depth is created by placing elements (like text or small images) slightly overlapping larger image containers.
- **Outlines:** Use ultra-thin 1px borders in Gold (#C9A96E) or Soft Blush (#F9E4E0) at 30% opacity to define containers without adding visual weight.
- **Backgrounds:** Use the Warm Cream for the main body and Soft Blush for full-width sectional transitions to indicate a change in content context.
- **Active States:** Instead of shadows, use a slight scale-up (1.02x) or a soft fade to denote interactivity.

## Shapes

The shape language is **Sharp (0)**. 

To maintain the architectural and high-fashion aesthetic, all buttons, image containers, and input fields must have 0px corner radii. This creates a crisp, disciplined look that aligns with high-end magazine spreads. 

Circular shapes are permitted *only* for specific navigational icons or "Floating Action" badges (e.g., a "Scroll to Top" or "View Video" play button) to provide a soft counterpoint to the rigid grid.

## Components

### Buttons
- **Primary:** Charcoal Black background, Warm Cream text, sharp corners. On hover, the background transitions to the Gold accent.
- **Secondary:** Transparent background with a 1px Charcoal Black border.
- **Text Link:** Underlined serif text that grows in thickness on hover.

### Image Containers
- Images should use a "reveal on scroll" animation. 
- Aspect ratios are strictly 4:5 (portrait) or 16:9 (landscape).
- Hovering over a portfolio image should trigger a subtle zoom-in effect restricted within the sharp frame.

### Navigation
- A "sticky" top bar that is transparent until scroll, then transitions to a Warm Cream background with a thin Blush bottom border.
- Menu items use `label-caps` typography.

### Form Fields
- Inputs are 1px bottom-borders only (Charcoal Black), omitting side and top borders for a cleaner, "stationery" look.
- Labels remain small and uppercase above the input line.

### Cards & Collections
- Cards do not have background colors or shadows. Content is defined by the image and a left-aligned serif title below it. 
- Metadata (Year, Category) follows in `label-caps` at 60% opacity.