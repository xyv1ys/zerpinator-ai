# Anara Landing Page Design System

This document outlines the comprehensive design system extracted from the analyzed landing page. The design features a premium, editorial aesthetic characterized by a monochromatic base, a striking crimson red accent, bold geometric typography, high-contrast layouts, generous negative space, and modern glassmorphism details.

---

## 1. Color Palette

The color system is predominantly monochromatic (high-contrast black, whites, and grays) with a single dramatic accent color representing the Joker brand identity.

| Color Role | Color Name | Hex Code | Preview | Usage / Context |
| :--- | :--- | :--- | :--- | :--- |
| **Canvas Background** | Slate Canvas | `#F2F4F7` | ![#F2F4F7](https://via.placeholder.com/15/F2F4F7/000000?text=+) | The outer workspace backdrop surrounding the main interface card. |
| **Card Container BG** | Pure White | `#FFFFFF` | ![#FFFFFF](https://via.placeholder.com/15/FFFFFF/000000?text=+) | The background of the primary layout container card. |
| **Primary Text / Dark UI** | Charcoal Ink | `#111111` | ![#111111](https://via.placeholder.com/15/111111/000000?text=+) | Brand headings, logo backgrounds, active pagination, and UI borders. |
| **Secondary Text** | Medium Gray | `#555555` | ![#555555](https://via.placeholder.com/15/555555/000000?text=+) | Paragraph body copy and general description text. |
| **Muted Text / UI** | Slate Muted | `#94A3B8` | ![#94A3B8](https://via.placeholder.com/15/94A3B8/000000?text=+) | Inactive pagination numbers, subheadings, and scroll mouse labels. |
| **Brand Accent** | Joker Crimson | `#B52222` | ![#B52222](https://via.placeholder.com/15/B52222/000000?text=+) | Small UI indicator dots, Joker smile details, and high-importance highlights. |
| **Subtle Watermark** | Ghost Gray | `#F9F9F9` | ![#F9F9F9](https://via.placeholder.com/15/F9F9F9/000000?text=+) | Massive "DC" background brand watermark. Minimal contrast ratio (approx. 1.05:1). |
| **Glass Backdrop** | Frosted White | `rgba(255,255,255,0.7)` | ![#FFFFFFB3](https://via.placeholder.com/15/FFFFFFB3/000000?text=+) | Backdrop color for interactive hotspots/tags overlaying the image. |

### Color Usage Patterns
- **High Contrast**: Dark titles (`#111111`) sit on pure white (`#FFFFFF`) to ensure immediate legibility and a sharp editorial look.
- **Brand Accents**: Red (`#B52222`) is used sparingly (micro-dots and the makeup smile) to guide attention without overwhelming the design.
- **Glassmorphism**: Semi-transparent white (`rgba(255,255,255,0.7)`) is layered over the monochrome subject portrait, combined with a blur effect to maintain text readability.

---

## 2. Typography

The system uses a pairing of a highly stylized, ultra-bold display typeface and a highly readable, geometric sans-serif for interface elements and body text.

### Font Families
- **Display Font**: **Syne** (or *Clash Display*, *Integral CF*)
  - Characterized by wide, extended geometric letterforms and a heavy weight. Used exclusively for primary titles like "Joker".
- **Interface & Body Font**: **Inter** (or *Plus Jakarta Sans*, *Montserrat*)
  - A clean, highly legible, modern neo-grotesque sans-serif. Used for navigation, descriptions, pagination, and tags.

### Typography Scale

| Style Name | Font Family | Size (px/rem) | Weight | Line Height | Letter Spacing | Case |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **H1 (Display)** | Syne | `72px` / `4.5rem` | `800` (Extra Bold) | `1.1` | `-0.02em` | Sentence |
| **H2 (Section)** | Inter | `16px` / `1rem` | `600` (Semi-Bold) | `1.4` | `normal` | Sentence |
| **Body Text** | Inter | `13px` / `0.8125rem`| `400` (Regular) | `1.6` | `0.01em` | Sentence |
| **Subtitle** | Inter | `12px` / `0.75rem` | `500` (Medium) | `1.2` | `0.05em` | Title Case |
| **Nav Link** | Inter | `14px` / `0.875rem`| `500` (Medium) | `1.0` | `normal` | Capitalized |
| **Tag Text** | Inter | `13px` / `0.8125rem`| `600` (Semi-Bold) | `1.0` | `0.02em` | Sentence |
| **Muted UI Label**| Inter | `12px` / `0.75rem` | `400` (Regular) | `1.2` | `normal` | Sentence |

---

## 3. Spacing System

The layout relies on a clean, scalable **8px grid** to establish harmonious spatial relationships.

### Spacing Scale
- `4px` ($space-1): Micro-adjustments, badge internal spacing.
- `8px` ($space-2): Dot gaps, label internal padding, icon-to-text spacing.
- `12px` ($space-3): Hotspot inner padding (vertical), list items.
- `16px` ($space-4): Hotspot inner padding (horizontal), pagination spacing.
- `24px` ($space-6): Nav bar text-link separation, section margin-bottom.
- `32px` ($space-8): Inner card padding, minor component offsets.
- `48px` ($space-12): Standard padding for layout blocks.
- `64px` ($space-16): Outer card container padding (margins from edges).
- `80px` ($space-20): Large structural separation between headers and body content.

### Grid & Layout Patterns
- **Split Hero Layout**: The layout divides the card horizontally:
  - **Left Section (approx. 35% width)**: Houses branding, nav, typography hierarchy, and mouse indicator.
  - **Center Section (approx. 50% width)**: Focuses on the main visual asset (Joker image) with floating hotspots.
  - **Right Section (approx. 15% width)**: Minimalist vertical navigation and branding accents.
- **Vertical Alignment**: Strict left-alignment is maintained for all elements in the left column. The pagination system is center-aligned vertically on the right grid line.

---

## 4. Component Library

### Navigation Container (Top-Left Pill)
A floating navigation widget that groups branding and primary links.
- **Structure**: Horizontal flexbox container.
- **Dimensions**: Dynamic width, height `48px`.
- **Background**: `#FFFFFF`.
- **Border Radius**: `9999px` (pill shape).
- **Padding**: `4px 24px 4px 4px` (left-aligned circular logo, right-aligned nav links).
- **Border**: `1px solid rgba(0, 0, 0, 0.05)`.
- **Box Shadow**: `0px 8px 16px rgba(0, 0, 0, 0.03)`.
- **Inside Elements**:
  - **DC Logo Circle**: Circular black container (`width: 40px`, `height: 40px`, `border-radius: 50%`) with white "DC" typography centered inside.
  - **Nav Items**: Horizontal links spaced `24px` apart. Text style: Nav Link. Color: `#111111` (inactive links may be `#555555`).

```html
<!-- Navigation Pill Structure -->
<nav class="nav-pill">
  <div class="logo-circle">DC</div>
  <ul class="nav-links">
    <li><a href="#" class="active">Home</a></li>
    <li><a href="#">Movie</a></li>
    <li><a href="#">About</a></li>
    <li><a href="#">Blog</a></li>
  </ul>
</nav>
```

### Interactive Hotspot Tags
Floating contextual info badges positioned relative to specific coordinate markers on the image.
- **Structure**: Rounded badges with a micro-indicator dot.
- **Dimensions**: Auto-width, padding `10px 16px`.
- **Background**: `rgba(255, 255, 255, 0.7)` with `backdrop-filter: blur(12px)`.
- **Border**: `1px solid rgba(255, 255, 255, 0.5)`.
- **Border Radius**: `12px`.
- **Box Shadow**: `0px 4px 12px rgba(0, 0, 0, 0.04)`.
- **Inside Elements**:
  - **Indicator Dot**: Circular dot (`width: 6px`, `height: 6px`, `border-radius: 50%`, color: `#111111` or `#B52222`).
  - **Text**: Spaced `8px` to the right of the dot. Text style: Tag Text. Color: `#111111`.

```html
<!-- Hotspot Tag -->
<div class="hotspot-tag" style="top: 30%; left: 65%;">
  <span class="indicator-dot"></span>
  <span class="tag-label">Intelligence</span>
</div>
```

### Vertical Pagination Stack
Minimalist vertical paginator indicating scroll/slide states.
- **Structure**: Vertical flex alignment containing labels and dots.
- **Text Labels**: "01" (top) and "05" (bottom) in Muted UI Label style.
- **Dot Stack**: Spaced `16px` vertically.
  - **Active Dot**: A central dark dot (`#111111`, `width: 4px`, `height: 4px`, `border-radius: 50%`) enclosed inside an outer hairline ring (`border: 1px solid #111111`, `width: 14px`, `height: 14px`, `border-radius: 50%`).
  - **Inactive Dot**: Simple dark gray dot (`#94A3B8`, `width: 4px`, `height: 4px`, `border-radius: 50%`).

### Scroll Mouse Indicator
A visual anchor in the bottom-left indicating scrollable interactive states.
- **Icon**: A vertical pill container (`width: 14px`, `height: 22px`, `border: 1.5px solid #111111`, `border-radius: 8px`).
  - **Inside**: Scroll wheel line/dot (`background: #111111`, `width: 2px`, `height: 4px`, absolute placement top-middle).
- **Text**: "Scroll Mouse" positioned `8px` to the right. Text style: Muted UI Label. Color: `#111111`.

---

## 5. Visual Patterns

### Border Radius Values
- Outer Card Frame: `40px` (`32px` minimum on smaller viewports).
- Navigation Pill: `9999px` (circular pill).
- Hotspot Cards: `12px` (rounded corner).
- Mouse Icon: `8px`.
- Brand Logo / Avatar: `50%` (perfect circle).

### Shadow & Elevation
- **Level 1 (Hotspots & Nav Pill)**: Subtle depth to float over the subject.
  ```css
  box-shadow: 0px 8px 24px rgba(0, 0, 0, 0.04);
  ```
- **Level 2 (Main Card)**: Highly diffused, premium drop shadow to separate the layout card from the canvas.
  ```css
  box-shadow: 0px 48px 96px -16px rgba(0, 0, 0, 0.06), 0px 16px 32px -8px rgba(0, 0, 0, 0.03);
  ```

### Interactive States & Micro-animations
- **Nav Links**: Subtle hover color transition from Slate Muted (`#94A3B8`) to Charcoal Ink (`#111111`) with an underline animation or a scale effect.
- **Hotspot Tags**: On hover, increase backdrop opacity to `rgba(255, 255, 255, 0.95)`, add a slight scale-up (`scale(1.03)`), and transform the indicator dot color to Brand Accent (`#B52222`).
- **Pagination**: The outer active ring transitions smoothly to the active index with a vertical translation animation.

---

## 6. Layout Principles

- **Editorial Hierarchy**: The display heading "Joker" is scaled to dominate the layout, establishing an immediate focal point. Text weights range from extra bold (`800`) down to light/regular (`400`) to create structured readability.
- **Subject Layering**: The primary character portrait sits in the center, overlapping the background brand watermark. The subject's hair/shoulder extends to the bottom of the card, creating depth and a 3D effect.
- **Responsive Adaptability**:
  - **Desktop (1440px+)**: Full three-column grid layout with absolute hotspot placements.
  - **Tablet (768px - 1024px)**: Transition to standard vertical scrolling. The image remains centered, tags scale down, and the left column stacks above/below the visual asset.
  - **Mobile (under 768px)**: Simple vertical hierarchy. The Joker portrait serves as the header background, typography is overlaid, and hotspot tags become clickable badges below the image.

---

## 7. Design Tokens (CSS Variables)

Here is the structured token dictionary ready to be imported into `index.css` or a design system library.

```css
:root {
  /* Colors */
  --color-canvas-bg: #f2f4f7;
  --color-card-bg: #ffffff;
  --color-primary-text: #111111;
  --color-secondary-text: #555555;
  --color-muted-text: #94a3b8;
  --color-accent: #b52222;
  --color-watermark: #f9f9f9;
  --color-glass-bg: rgba(255, 255, 255, 0.7);
  --color-glass-border: rgba(255, 255, 255, 0.5);

  /* Fonts */
  --font-display: "Syne", -apple-system, sans-serif;
  --font-interface: "Inter", -apple-system, sans-serif;

  /* Font Weights */
  --fw-regular: 400;
  --fw-medium: 500;
  --fw-semibold: 600;
  --fw-extrabold: 800;

  /* Font Sizes */
  --fs-xs: 0.75rem;     /* 12px */
  --fs-sm: 0.8125rem;   /* 13px */
  --fs-base: 0.875rem;  /* 14px */
  --fs-md: 1rem;        /* 16px */
  --fs-lg: 1.25rem;     /* 20px */
  --fs-display: 4.5rem; /* 72px */

  /* Spacing Scale */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;

  /* Border Radii */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 24px;
  --radius-card: 40px;
  --radius-pill: 9999px;

  /* Elevation (Shadows) */
  --shadow-low: 0px 8px 24px rgba(0, 0, 0, 0.04);
  --shadow-high: 0px 48px 96px -16px rgba(0, 0, 0, 0.06), 0px 16px 32px -8px rgba(0, 0, 0, 0.03);

  /* Animation Transitions */
  --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-normal: 300ms cubic-bezier(0.4, 0, 0.2, 1);
}
```
