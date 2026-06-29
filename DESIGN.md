---
name: Structural Integrity
colors:
  surface: '#f9f9fc'
  surface-dim: '#dadadc'
  surface-bright: '#f9f9fc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f6'
  surface-container: '#eeeef0'
  surface-container-high: '#e8e8ea'
  surface-container-highest: '#e2e2e5'
  on-surface: '#1a1c1e'
  on-surface-variant: '#43474f'
  inverse-surface: '#2f3133'
  inverse-on-surface: '#f0f0f3'
  outline: '#737780'
  outline-variant: '#c3c6d1'
  surface-tint: '#3a5f94'
  primary: '#001e40'
  on-primary: '#ffffff'
  primary-container: '#003366'
  on-primary-container: '#799dd6'
  inverse-primary: '#a7c8ff'
  secondary: '#7c5800'
  on-secondary: '#ffffff'
  secondary-container: '#feb700'
  on-secondary-container: '#6b4b00'
  tertiary: '#1b1f21'
  on-tertiary: '#ffffff'
  tertiary-container: '#303436'
  on-tertiary-container: '#999c9f'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e3ff'
  primary-fixed-dim: '#a7c8ff'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#1f477b'
  secondary-fixed: '#ffdea8'
  secondary-fixed-dim: '#ffba20'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4200'
  tertiary-fixed: '#e0e3e6'
  tertiary-fixed-dim: '#c3c7ca'
  on-tertiary-fixed: '#181c1e'
  on-tertiary-fixed-variant: '#43474a'
  background: '#f9f9fc'
  on-background: '#1a1c1e'
  surface-variant: '#e2e2e5'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Montserrat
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
  label-bold:
    fontFamily: Montserrat
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Montserrat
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
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style
The brand personality for this design system is **Corporate & Modern**, rooted in the stability and precision of the construction industry. It evokes a sense of reliability, architectural strength, and institutional trust. 

The visual style utilizes high-contrast interfaces where deep navy provides a foundation for vibrant gold functional accents. The aesthetic is clean and structured, mirroring the blueprints and geometric interlocking patterns found in the brand mark. The target audience includes developers, architects, and institutional stakeholders who value robustness and clarity.

## Colors
The palette is built on a high-contrast foundation of "Foundation Navy" and "Construction Gold." 

- **Primary (Navy):** Used for headers, heavy branding elements, and primary text to establish authority.
- **Secondary (Gold):** Reserved for high-priority actions, warnings, and highlighting critical data points. It represents high visibility and premium quality.
- **Tertiary (Cool Slate):** A very light, desaturated blue used for background surfaces and section separation to prevent visual fatigue.
- **Neutral:** A range of grays from pure white for surfaces to a deep charcoal for body copy, ensuring maximum legibility.

## Typography
Montserrat is the exclusive typeface for this design system, chosen for its geometric purity and architectural feel. 

Headlines utilize heavier weights (Bold/ExtraBold) with tight letter-spacing to feel impactful and grounded. Body text remains at a Regular weight for optimal readability. Labels and "over-lines" utilize the Bold weight with uppercase styling and increased letter-spacing to mimic industrial signage and technical specifications.

## Layout & Spacing
The layout follows a **Fluid Grid** model based on an 8px rhythmic scale. 

- **Desktop:** A 12-column grid with 24px gutters. Max-width is capped at 1440px to maintain readability.
- **Tablet:** An 8-column grid with 24px gutters and 32px side margins.
- **Mobile:** A 4-column grid with 16px gutters and 16px side margins.

White space is used intentionally to separate complex data sets, moving away from dense, cluttered industrial interfaces toward a more sophisticated, spacious "Executive" view.

## Elevation & Depth
Visual hierarchy is established through **Tonal Layers** and **Low-Contrast Outlines**. 

Shadows should be used sparingly, reserved only for floating elements like modals or dropdowns. These shadows are "Ambient": very large blur radii (24px+), low opacity (10%), and tinted with the primary Navy hex to maintain a cohesive color environment. Surface tiers are created by placing white "cards" on the light-gray tertiary background, defined by 1px borders in a soft silver rather than heavy dropshadows.

## Shapes
The shape language is **Soft (0.25rem)**. 

While the logo features sharp geometric diamonds, the UI balances this with a subtle 4px corner radius to ensure the digital experience feels modern and accessible rather than aggressive. Large containers like cards may use the `rounded-lg` (8px) token, but buttons and inputs must remain strictly at the 4px base to retain a professional, engineered look.

## Components

- **Buttons:** Primary buttons are Solid Navy with White text. Secondary buttons use a Gold border with Gold text. Hover states for primary buttons should darken the navy slightly, while gold accents use a subtle brightness shift.
- **Inputs:** Standardized with a 1px slate border. On focus, the border transitions to Primary Navy with a 2px width.
- **Cards:** White backgrounds with a subtle `1px` border in `#E2E8F0`. No shadows are used for standard content cards.
- **Status Chips:** Use high-contrast backgrounds for status (e.g., Gold background with Black text for 'In Progress') to ensure immediate recognition in project management views.
- **Data Tables:** High-density with Navy headers and alternate-row striping using the Tertiary color. 
- **Progress Indicators:** Use the secondary Gold color to represent completion, contrasting against a Navy track.