---
name: Barrel Boles Narrative
colors:
  surface: '#fafaf5'
  surface-dim: '#dadad5'
  surface-bright: '#fafaf5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f4ef'
  surface-container: '#eeeee9'
  surface-container-high: '#e8e8e3'
  surface-container-highest: '#e3e3de'
  on-surface: '#1a1c19'
  on-surface-variant: '#444748'
  inverse-surface: '#2f312e'
  inverse-on-surface: '#f1f1ec'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#805533'
  on-secondary: '#ffffff'
  secondary-container: '#fdc39a'
  on-secondary-container: '#794e2e'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cca730'
  on-tertiary-container: '#4f3e00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdcc5'
  secondary-fixed-dim: '#f4bb92'
  on-secondary-fixed: '#301400'
  on-secondary-fixed-variant: '#653d1e'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#fafaf5'
  on-background: '#1a1c19'
  surface-variant: '#e3e3de'
  charcoal-ink: '#1A1A1A'
  aged-oak: '#8B5E3C'
  burnished-gold: '#D4AF37'
  linen-cream: '#F5F5F0'
  heirloom-white: '#FFFFFF'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Montserrat
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Montserrat
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Montserrat
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
  button:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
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
  margin-desktop: 64px
  margin-mobile: 20px
  stack-lg: 80px
  stack-md: 48px
  stack-sm: 24px
---

## Brand & Style

The brand identity is rooted in the intersection of rustic warmth and high-end culinary precision. This design system evokes a sense of "quiet luxury"—where the quality of ingredients and service speaks louder than flashy visuals. The target audience is discerning clientele seeking bespoke catering for weddings, corporate galas, and private events who value trust and artisanal craftsmanship.

The design style is **Minimalist with Tactile accents**. It leverages heavy whitespace to create a "gallery-like" feel for food photography, punctuated by high-contrast typography and subtle physical metaphors (like wood textures and gold leafing). The result is a UI that feels as curated as a multi-course tasting menu.

## Colors

The palette is anchored by **Linen Cream** and **Heirloom White** to provide a warm, airy foundation that is less clinical than pure digital white. **Charcoal Ink** provides the "architectural" weight through typography and structural lines.

**Aged Oak** is used for secondary interactive elements and decorative motifs, grounding the digital experience in the physical reality of catering equipment and wood-fired cooking. **Burnished Gold** is reserved strictly for high-value accents: call-to-action highlights, premium badges, and subtle dividers. This restrained use of gold ensures it remains a signal of quality rather than a distraction.

## Typography

The typographic hierarchy relies on the high-contrast pairing of **Playfair Display** and **Montserrat**. Playfair Display brings a literary, editorial authority to headings, suggesting a legacy of excellence. Montserrat is used for functional text to ensure clarity and modern accessibility.

Large display headings should use a slight negative letter-spacing to appear tighter and more professional. Body text should maintain generous line heights (1.5x - 1.6x) to preserve the "breathable" quality of the layout. All small labels and navigational elements use "label-caps" with increased tracking to create a sense of organized precision.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy on desktop to ensure content remains framed like a composed plate. A 12-column grid is used with wide margins to create a sense of exclusivity—content should never feel "cramped."

Vertical rhythm is intentionally loose. Use `stack-lg` (80px) between major sections to allow the user's eyes to rest. On mobile, the layout shifts to a single-column fluid flow with 20px margins, but maintains the vertical "breathing room" by keeping section padding high. Imagery should often break the grid or overlap slightly with text blocks to create a dynamic, layered editorial feel.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layers** and **Ambient Shadows**. Surfaces are primarily flat, but "Floating Cards" (used for testimonials or featured menu items) utilize a very soft, diffused shadow: `0px 12px 32px rgba(26, 26, 26, 0.05)`. 

A key depth technique for this system is the use of **subtle gold borders**. Instead of heavy shadows, use a 1px border of `burnished-gold` at 40% opacity to lift a container off the `linen-cream` background. This creates a "gilded edge" effect reminiscent of high-end stationery.

## Shapes

The shape language balances the organic nature of food with the structured nature of service. A **Rounded (2)** setting is applied to all interactive elements and containers. 

- **Primary Buttons & Inputs:** 12px corner radius (Rounded-LG) to feel approachable but stable.
- **Image Containers:** 24px corner radius (Rounded-XL) to soften the photography.
- **Accents:** Small decorative elements like "New" tags or price chips use a full pill-shape (3) to contrast against the more architectural square-ish forms.

## Components

### Buttons
- **Primary:** Charcoal Ink background with Heirloom White text. 12px radius. No shadow, just a subtle scale-up on hover.
- **Secondary:** Transparent background with a 1px Charcoal Ink border.
- **Tertiary/Action:** Aged Oak text with a 1px Burnished Gold bottom border (underline style).

### Cards
Cards for menu items or services should have no visible border. Use the `linen-cream` surface against a white background, or vice versa, to define the shape. Apply the `rounded-xl` (24px) radius to the top corners of images within the cards.

### Input Fields
Inputs use a "floating label" style with a 1px bottom border in Charcoal Ink. When focused, the border transitions to Burnished Gold. This mimics the elegance of a handwritten guest list or menu card.

### Lists & Dividers
Use horizontal dividers sparingly. When used, they should be 1px thick, centered, and rendered in a faint Burnished Gold. List markers (bullets) should be replaced with custom Aged Oak "dot" icons or small gold leaves.

### Imagery
All photography should have a consistent "warm" temperature. Use high-aperture shots with blurred backgrounds (bokeh) to emphasize the texture of the food, aligning with the "Soft" elevation style of the UI.