---
name: Sidi Bouzid Deals
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#5c3f40'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#906f70'
  outline-variant: '#e5bdbe'
  surface-tint: '#be0037'
  primary: '#b80035'
  on-primary: '#ffffff'
  primary-container: '#e11d48'
  on-primary-container: '#fffaf9'
  inverse-primary: '#ffb3b6'
  secondary: '#9d4300'
  on-secondary: '#ffffff'
  secondary-container: '#fd761a'
  on-secondary-container: '#5c2400'
  tertiary: '#535b71'
  on-tertiary: '#ffffff'
  tertiary-container: '#6c738a'
  on-tertiary-container: '#fcfaff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdada'
  primary-fixed-dim: '#ffb3b6'
  on-primary-fixed: '#40000c'
  on-primary-fixed-variant: '#920028'
  secondary-fixed: '#ffdbca'
  secondary-fixed-dim: '#ffb690'
  on-secondary-fixed: '#341100'
  on-secondary-fixed-variant: '#783200'
  tertiary-fixed: '#dae2fd'
  tertiary-fixed-dim: '#bec6e0'
  on-tertiary-fixed: '#131b2e'
  on-tertiary-fixed-variant: '#3f465c'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '800'
    lineHeight: 40px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '800'
    lineHeight: 32px
  headline-md:
    fontFamily: Manrope
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
  title-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-bold:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.05em
  price-lg:
    fontFamily: Manrope
    fontSize: 22px
    fontWeight: '800'
    lineHeight: 28px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  margin-mobile: 16px
  margin-desktop: 32px
  gutter: 12px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style

The design system is engineered for a high-energy mobile marketplace that bridges the gap between local commerce and modern digital convenience. The brand personality is **vibrant, urgent, and community-centric**, reflecting the bustling nature of Tunisian markets while maintaining a professional, secure atmosphere for transactions.

The visual style is **Modern Minimalism with Glassmorphic accents**. It utilizes heavy whitespace to allow high-quality product photography to shine, while employing translucent layers and vibrant primary colors to signal active deals and scarcity. The UI aims to evoke a sense of excitement and trust, using the Tunisian Derja tone to feel like a "local friend" who knows where the best prices are.

## Colors

The palette is anchored by **Rose Red (#E11D48)**, chosen for its psychological connection to "Sales" and "Urgency" without the harshness of a traditional pure red. 

- **Primary (Rose Red):** Used for primary actions, price highlights, and critical "Deal" badges.
- **Secondary (Orange):** Dedicated exclusively to high-conversion highlights, limited-time offers, and discount percentages.
- **Neutral/Background:** A crisp white base with Slate-tinted grays for text and surfaces, ensuring the interface feels premium and easy to navigate during long browsing sessions.
- **Success/System:** Use standard emerald greens for confirmed transactions and safety signals.

## Typography

This design system utilizes **Manrope** for its exceptional legibility in both Latin and Arabic scripts, providing a balanced, geometric look that feels contemporary.

The typographic hierarchy prioritizes **price and discount visibility**. Large display weights are reserved for deal headlines and category names. Arabic text should be rendered with slightly increased line-height (1.5x - 1.6x) to accommodate taller glyphs and diacritics common in Derja phrasing. Use "Label-bold" for metadata like location or store names to create a distinct visual contrast against body copy.

## Layout & Spacing

The layout follows a **Fluid 4-column grid for mobile** and a **12-column centered grid for larger screens**. 

- **Vertical Rhythm:** A 4px baseline grid ensures consistent vertical alignment. Elements are stacked using increments of 8px (stack-sm, stack-md, etc.).
- **Safe Areas:** Mobile views must maintain a 16px side margin.
- **Visual Breathing Room:** Sections are separated by generous 32px or 48px padding to prevent the marketplace from feeling cluttered, which is a common pitfall for discount-heavy apps.

## Elevation & Depth

This design system uses a combination of **Tonal Layers** and **Glassmorphism** to establish hierarchy:

- **Surface 0 (Base):** The neutral background (#F8FAFC).
- **Surface 1 (Cards):** Pure White with a very soft, diffused shadow (0px 4px 20px rgba(15, 23, 42, 0.05)).
- **Glass Overlays:** Used for sticky navigation bars and "Quick View" modals. These use a 12px Backdrop Blur with 80% opacity white fill and a 1px inner border of 10% white to simulate a physical glass edge.
- **Interactive Depth:** On press, cards should visually "sink" by reducing shadow spread and slightly scaling down (0.98x).

## Shapes

The shape language is defined by **large, friendly radii** to make the app feel accessible and modern.

- **Standard Containers:** 16px (0.5rem) for input fields and small buttons.
- **Product Cards:** Use a specific 24px (1.5rem) radius for the main container to create a distinct, "premium app" feel.
- **Images:** All product photography must inherit the container's 24px radius or use 16px if nested.
- **Chips & Badges:** Use a full pill-shape (100px) for categories and status tags.

## Components

### Buttons
- **Primary:** Rose Red fill, white text, 16px radius. High-emphasis for "Buy Now" or "Contact Seller."
- **Secondary:** Ghost style with Rose Red border or light orange tint for "Add to Watchlist."

### Cards (The Hero Component)
- **Structure:** 24px corner radius, white background.
- **Features:** 1:1 Aspect ratio for images. Use a Glassmorphic badge in the top-left for "Verified" status.
- **Price Placement:** Bold primary color for current price, smaller struck-through gray for original price.

### Input Fields
- Soft gray borders (1px) that turn Rose Red on focus.
- 16px radius.
- Icons (Search, Location) should be stroke-based, 24px size, using Slate-500 color.

### Feedback & Status
- **Discount Badges:** Use the Secondary Orange (#F97316) for percentage-off tags.
- **Empty States:** Use playful illustrations following the red/orange color scheme to keep users engaged even when no deals are found.

### Navigation
- **Bottom Bar:** Glassmorphic background with active states highlighted in Rose Red. Icons should be 2px stroke width for a "light" feel.