---
name: Lumina Commerce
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
  on-surface-variant: '#45464d'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#006c49'
  on-secondary: '#ffffff'
  secondary-container: '#6cf8bb'
  on-secondary-container: '#00714d'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#0b1c30'
  on-tertiary-container: '#75859d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#6ffbbe'
  secondary-fixed-dim: '#4edea3'
  on-secondary-fixed: '#002113'
  on-secondary-fixed-variant: '#005236'
  tertiary-fixed: '#d3e4fe'
  tertiary-fixed-dim: '#b7c8e1'
  on-tertiary-fixed: '#0b1c30'
  on-tertiary-fixed-variant: '#38485d'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1280px
  gutter: 24px
  margin-desktop: 40px
  margin-mobile: 16px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system focuses on establishing immediate trust and operational clarity for dropshipping entrepreneurs. The brand personality is professional, efficient, and sophisticated, positioned as a premium "quiet" partner in a high-stakes business environment.

The visual style is **Minimalist with a Corporate-Modern edge**. It prioritizes extreme clarity and high-quality whitespace to reduce cognitive load during complex inventory management tasks. Subtle depth and a restrained color palette ensure that the user's products and data remain the primary focus, while the UI serves as a precise, reliable framework.

## Colors
The palette is anchored by **Deep Slate Blue** (Primary) to convey authority and stability. **Emerald Green** (Secondary) is used exclusively for primary actions, success states, and growth indicators, providing a high-contrast focal point that signifies "forward motion."

- **Primary (#0F172A):** Headers, primary text, and heavy brand moments.
- **Secondary (#10B981):** High-priority CTAs, conversion points, and positive data trends.
- **Neutral (#F8FAFC / #FFFFFF):** Used for background surfaces and containers to maintain a "clean room" aesthetic.
- **Supportive Slate (#64748B):** Used for secondary text, icons, and non-interactive UI elements to maintain a soft visual hierarchy.

## Typography
**Inter** is utilized across all levels to leverage its exceptional legibility and systematic, tech-forward feel. 

- **Headlines:** Use tighter letter-spacing and heavier weights to create a sense of groundedness and importance.
- **Body:** Standardized at 16px for optimal readability in data-heavy environments.
- **Labels:** Small caps or medium weights are used for UI metadata and table headers to distinguish them from actionable content.
- **Mobile Scaling:** Large headlines transition to more compact sizes to ensure dashboard widgets remain visible above the fold.

## Layout & Spacing
The layout uses a **12-column fluid grid** for the dashboard and a **fixed-center grid** for the e-commerce storefront.

- **Dashboard:** A collapsible side-navigation (280px) sits to the left of a fluid content area. Elements within the dashboard utilize a 24px gutter to maintain breathing room between dense data sets.
- **Storefront:** Maximum container width of 1280px to prevent excessive line lengths on ultra-wide monitors.
- **Spacing Rhythm:** Based on an 8px base unit. Component padding should lean towards the generous side (e.g., 16px or 24px) to reinforce the premium, minimalist feel.

## Elevation & Depth
Depth is conveyed through **Ambient Shadows** and **Tonal Layering** rather than heavy borders.

1.  **Level 0 (Base):** The main background color (#F8FAFC).
2.  **Level 1 (Cards/Surface):** White (#FFFFFF) containers with a very soft, diffused shadow: `0px 4px 12px rgba(15, 23, 42, 0.04)`.
3.  **Level 2 (Dropdowns/Modals):** White containers with a more pronounced shadow to indicate focus and separation: `0px 12px 24px rgba(15, 23, 42, 0.08)`.
4.  **Interactive States:** On hover, cards should subtly lift by increasing shadow spread and shifting 2px upward on the Y-axis.

## Shapes
The shape language is consistently **Rounded**, avoiding both the sharpness of traditional enterprise software and the excessive roundness of consumer apps.

- **Standard Elements:** 0.5rem (8px) for buttons, input fields, and small cards.
- **Large Containers:** 1rem (16px) for main dashboard sections and product hero cards.
- **Interactive Indicators:** Small 4px radius for checkboxes to maintain a precise, professional look.

## Components
- **Buttons:** Primary buttons use the Emerald Green background with white text. Secondary buttons use a transparent background with a Slate Blue border. Use 48px height for primary actions and 36px for utility actions.
- **Product Cards:** Feature a full-bleed image at the top with an 8px radius. Text content below should have 16px of internal padding. Price should be highlighted in Primary Deep Blue for legibility.
- **Data Tables:** Use a "No Border" approach. Rows are separated by 1px light grey lines (#E2E8F0). Header rows use `label-sm` with a subtle grey background (#F1F5F9).
- **Navigation:** Side navigation in the dashboard uses a dark theme (Primary Color) to separate the workspace from the toolset. Active states are indicated by a 4px Emerald Green vertical bar on the left edge.
- **Input Fields:** Use a 1px border (#CBD5E1) that transitions to Primary Blue on focus. Labels sit clearly above the input using `label-md`.
- **Chips/Badges:** Used for status (e.g., "In Transit", "Delivered"). Use low-saturation background tints of the status color (e.g., light green background with dark green text) for a refined look.