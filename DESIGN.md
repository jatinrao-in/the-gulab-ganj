---
name: Royal Heritage Design System
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e4e2e1'
  on-surface: '#1b1c1c'
  on-surface-variant: '#574142'
  inverse-surface: '#303030'
  inverse-on-surface: '#f3f0f0'
  outline: '#8b7171'
  outline-variant: '#debfbf'
  surface-tint: '#a93441'
  primary: '#6b0119'
  on-primary: '#ffffff'
  primary-container: '#8b1e2d'
  on-primary-container: '#ff9da0'
  inverse-primary: '#ffb3b4'
  secondary: '#755b00'
  on-secondary: '#ffffff'
  secondary-container: '#fed255'
  on-secondary-container: '#735a00'
  tertiary: '#35322d'
  on-tertiary: '#ffffff'
  tertiary-container: '#4c4942'
  on-tertiary-container: '#bdb8b0'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdada'
  primary-fixed-dim: '#ffb3b4'
  on-primary-fixed: '#40000b'
  on-primary-fixed-variant: '#881c2b'
  secondary-fixed: '#ffe08e'
  secondary-fixed-dim: '#ecc246'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#584400'
  tertiary-fixed: '#e7e2d9'
  tertiary-fixed-dim: '#cbc6bd'
  on-tertiary-fixed: '#1d1b16'
  on-tertiary-fixed-variant: '#494640'
  background: '#fcf9f8'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e1'
typography:
  display-lg:
    fontFamily: Cinzel
    fontSize: 64px
    fontWeight: '700'
    lineHeight: 72px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Cinzel
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 56px
  headline-md:
    fontFamily: Cinzel
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Cinzel
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-lg-mobile:
    fontFamily: Cinzel
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Poppins
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Poppins
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-lg:
    fontFamily: Poppins
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.1em
  label-md:
    fontFamily: Poppins
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The brand personality is rooted in **Royal Indian Heritage**, specifically drawing from the opulence of Rajasthani palaces and the intricate artistry of traditional mandalas. This design system aims to evoke a sense of prestigious hospitality, timelessness, and sensory richness.

The visual style is a sophisticated blend of **Tactile Luxury** and **Modern Minimalism**. We utilize physical metaphors such as gold-inlaid borders, rich paper textures (Ivory Cream), and depth through soft, ambient shadows. The interface should feel like a curated invitation to a royal feast, utilizing high-end editorial layouts and decorative motifs to distinguish the digital experience from standard commercial dining platforms.

## Colors
The palette is centered on a classic "Imperial" combination:
- **Deep Maroon (#8B1E2D):** Used for primary actions, branding elements, and high-impact accents. It represents the richness of Indian spices and textiles.
- **Antique Gold (#C9A227):** Reserved for ornamental details, borders, hover states, and iconography. It adds the "Royal" signature to the UI.
- **Ivory Cream (#F7F1E8):** The primary background color. It provides a warm, organic feel that is much more premium and readable than stark white.
- **Dark Charcoal (#2B2B2B):** Used for primary body text and deep contrast elements to ensure maximum legibility and professional weight.

## Typography
The typography strategy creates a tension between the traditional and the contemporary. 
- **Cinzel** (Headings) brings a Roman-inspired, classical stone-carved aesthetic that feels authoritative and historic. It should be used sparingly for titles and significant labels.
- **Poppins** (Body) offers a clean, geometric sans-serif counterpoint that ensures the application remains functional and highly readable on digital displays. 

Use wide letter-spacing for `label-lg` to mimic luxury branding techniques found in high-end fashion and hospitality.

## Layout & Spacing
The layout follows a **Fixed Grid** model for desktop to maintain a "book-like" editorial feel, centering content within a 1280px container. 

- **Desktop:** 12-column grid with generous 64px outer margins to allow the Ivory Cream background to frame the content. 
- **Mobile:** Single column with 20px margins. 
- **Rhythm:** We use a strict 8px base unit. Section spacing should be aggressive (80px - 120px) to give the traditional motifs and high-quality food photography "room to breathe."

## Elevation & Depth
This system avoids heavy, tech-focused shadows in favor of **Soft Ambient Depth**. 
- **Surface Layers:** The background is Ivory Cream. Floating cards use a slightly lighter tint or a very thin 1px Antique Gold border.
- **Shadows:** Use large-radius, low-opacity Maroon-tinted shadows (e.g., `rgba(139, 30, 45, 0.08)`) to create a "lifting" effect for food cards and modals.
- **Textural Depth:** Backgrounds should feature a subtle, low-contrast Mandala watermark in a slightly darker cream to create a tactile, wallpaper-like feel without distracting from the content.

## Shapes
We use **Soft (0.25rem)** roundedness for standard UI elements like buttons and input fields to maintain a formal, structured appearance. 

However, photographic elements (Food Cards, Gallery) should use **traditional decorative corners**. This is achieved through SVG masking or absolute-positioned gold corner ornaments that "clamp" the image, reinforcing the Rajasthani architectural influence.

## Components
- **Navigation:** Top-tier links in Cinzel. Hover states should trigger a subtle 1px Antique Gold underline that expands from the center, accompanied by a faint gold glow.
- **Premium Food Cards:** Images should be high-contrast. On hover, the image scales slightly (1.05x) while a gold-bordered "Quick View" button fades in. The card footer uses Deep Maroon text for the dish name.
- **Interactive Branch Cards:** These feature a mini-map silhouette in gold. Use Dark Charcoal for the primary container with Antique Gold typography for the location name.
- **Masonry Gallery:** Images are varied in aspect ratio. Use "Mandala" loaders while images are fetching. Each image frame should have a 1px Antique Gold inset border.
- **Testimonial Sliders:** Center-aligned typography. The quote marks should be oversized Mandala-inspired shapes in 5% opacity Maroon.
- **Buttons:** 
    - *Primary:* Deep Maroon background, Ivory Cream text, no border.
    - *Secondary:* Transparent background, 1px Antique Gold border, Antique Gold text.
