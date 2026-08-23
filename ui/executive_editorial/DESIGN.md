---
name: Executive Editorial
colors:
  surface: '#fdf8f8'
  surface-dim: '#ddd9d8'
  surface-bright: '#fdf8f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f7f3f2'
  surface-container: '#f1edec'
  surface-container-high: '#ebe7e6'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#444748'
  inverse-surface: '#313030'
  inverse-on-surface: '#f4f0ef'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5e5e5b'
  on-secondary: '#ffffff'
  secondary-container: '#e1dfdb'
  on-secondary-container: '#63635f'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#40000d'
  on-tertiary-container: '#c9656e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e4e2dd'
  secondary-fixed-dim: '#c8c6c2'
  on-secondary-fixed: '#1b1c19'
  on-secondary-fixed-variant: '#474744'
  tertiary-fixed: '#ffdadb'
  tertiary-fixed-dim: '#ffb2b6'
  on-tertiary-fixed: '#40000d'
  on-tertiary-fixed-variant: '#7c2a34'
  background: '#fdf8f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 64px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Bodoni Moda
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.8'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.15em
  quote:
    fontFamily: Bodoni Moda
    fontSize: 24px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 32px
  margin-edge: 64px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 80px
  section-gap: 160px
---

## Brand & Style
The design system is anchored in the intersection of high-stakes management consulting and luxury editorial design. It targets a high-net-worth and executive audience, projecting an image of academic rigor, strategic clarity, and refined taste.

The visual style is a hybrid of **Modern Minimalism** and **Editorial Luxe**. It prioritizes extreme intentionality in whitespace to evoke a sense of calm authority. Unlike standard corporate portals, this design system utilizes asymmetric layouts and "breathing room" to signal a premium, bespoke personal brand. The emotional response should be one of trust, sophistication, and quiet confidence.

## Colors
The palette is built on a foundation of **Warm Ivory** and **Deep Charcoal** to avoid the harshness of pure black-on-white, creating a more "printed" and expensive feel.

- **Primary (Deep Charcoal):** Used for primary text and high-impact structural elements.
- **Secondary (Warm Ivory):** The primary canvas. It provides a softer, more sophisticated background than standard white.
- **Accent (Muted Burgundy):** Reserved for strategic emphasis—active states, link hover effects, or categorical highlights.
- **Tertiary (Champagne Gold):** Used with extreme restraint for fine decorative details, such as 1px borders on featured components or small icons.
- **Surface:** Pure white is used for card elements to create a subtle lift from the Warm Ivory background.

## Typography
The typography strategy relies on the high contrast between the high-waisted, elegant **Bodoni Moda** and the clean, contemporary **Hanken Grotesk**. 

Headlines should utilize generous line height to maintain an airy, editorial feel. Use `label-caps` for eyebrows and metadata to add a layer of structured professionalism. Paragraphs in `body-lg` are the default for long-form content (biography, case studies) to ensure maximum readability and a premium "magazine" feel.

## Layout & Spacing
The layout follows a **12-column fixed grid** on desktop, but with an unconventional approach to alignment. Content should often be offset—for example, a headline spanning columns 1-6 while the body text starts at column 5 and spans to 10. This creates the "asymmetric balance" typical of luxury publications like *Monocle*.

- **Desktop (1440px+):** 64px side margins, 32px gutters.
- **Tablet (768px-1024px):** 40px side margins, 24px gutters.
- **Mobile (<768px):** 20px side margins, 16px gutters, shifting to a single-column stack.

Use `section-gap` for vertical separation between major portfolio sections to enforce the "premium" feel of unhurried content delivery.

## Elevation & Depth
Depth is achieved through **Tonal Layering** and **Subtle Outlines** rather than heavy shadows.

- **Surfaces:** Use `surface_color_hex` (White) on top of the `secondary_color_hex` (Ivory) background to create a "paper on desk" effect.
- **Outlines:** Use 0.5px or 1px strokes in Deep Charcoal with 10% opacity for divider lines. 
- **Shadows:** Only one level of shadow is permitted: a "Soft Ambient" shadow for cards (Blur: 30px, Y: 10px, Color: Charcoal at 4% opacity). This creates a sense of the element floating just barely above the surface.

## Shapes
In line with a professional and architectural aesthetic, the roundedness is kept minimal. 

Standard components (buttons, input fields, cards) use a **4px radius** (`rounded-sm`). This provides just enough softness to feel modern without losing the "sharp" executive edge. Circular shapes are reserved strictly for profile imagery or small status indicators to provide a single point of organic contrast.

## Components

### Buttons
- **Primary:** Deep Charcoal background, Warm Ivory text. Sharp 4px corners. No shadow.
- **Secondary:** Transparent background, 1px Deep Charcoal border. Text in Deep Charcoal.
- **Tertiary (Ghost):** Text only in Burgundy, with a 1px Burgundy underline that expands on hover.

### Cards (Case Studies/Experience)
Cards should have no visible border by default. They rely on the subtle white-on-ivory tonal shift and the soft ambient shadow. Typography within cards should be strictly aligned to a baseline grid.

### Input Fields
Minimalist bottom-border only ("Material Line" style) or a very thin 1px border in 15% Charcoal. Labels should always use `label-caps` positioned above the field.

### Lists
Use fine 0.5px horizontal dividers between list items. Use the Champagne Gold accent for bullet points or "Key Takeaway" icons to add a hint of luxury.

### Chips/Tags
Small, rectangular tags with 2px radius. Background in 5% Charcoal or 5% Burgundy. Text in `label-caps`. These are used for "MBA Candidate," "Strategy," or "Finance" skill tags.