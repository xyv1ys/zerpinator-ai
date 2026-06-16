# Design Systems Analysis: Notion vs. Glassmorphic Dashboard

This document details the analysis of the design systems present in the provided screenshots. The screenshots contain two distinct design languages:

1. **System A (Notion Minimalist Productivity System)**: Appears in Screenshots 1, 2, 4, and 5 (Notion Calendar, Acme AI Launch Tracker, Blog Calendar, and Projects & Tasks).
2. **System B (Warm Glassmorphism Dashboard UI)**: Appears in Screenshot 3 (the modern, high-fidelity analytics dashboard with warm tones).

---

````carousel
# System A: Notion Minimalist Productivity System
```json
{
  "system": "Notion UI / Notion Calendar",
  "style": "Minimalist, Document-first, Structural, Grid-based",
  "base_radius": "3px - 5px",
  "base_grid": "4px / 8px"
}
```
### Key Aspects
A highly functional, information-dense utility interface designed to prioritize content readability and structure over heavy branding. It relies on a rigorous grid, thin borders, document-standard typography, and pastel color-coding.
<!-- slide -->
# System B: Warm Glassmorphic Dashboard UI
```json
{
  "system": "Modern Consumer Tech Analytics",
  "style": "Organic, Glassmorphism, Rounded, Warm-toned",
  "base_radius": "12px - 24px",
  "base_grid": "8px / 16px"
}
```
### Key Aspects
A modern consumer dashboard focusing on visual comfort, aesthetics, and high-level summaries. It uses a warm cream/peach background gradient, semi-transparent frosted cards, generous padding, and heavy rounding.
````

---

## SECTION 1: System A (Notion Minimalist Productivity System)

This design system is built for document layouts, project tracking tables, and high-density information displays.

### 1. Color Palette (Light Mode)

| Color Name | Hex Code | Tailwind Equivalent | Usage & Context |
| :--- | :--- | :--- | :--- |
| **Workspace BG** | `#FFFFFF` | `white` | Database view canvases, calendar grids, main page containers. |
| **Sidebar BG** | `#FBFBFA` | `slate-50` (warm) | Main workspace navigation bar, Calendar left-hand control panel. |
| **Primary Text** | `#37352F` | `neutral-800` | Headings, database row titles, active labels. |
| **Secondary Text** | `#787774` | `neutral-500` | Muted column headers, sidebar links, descriptions. |
| **Tertiary Text** | `#9B9A97` | `neutral-400` | Table empty states, calendar grids, secondary shortcuts. |
| **Border / Grid Line** | `#EDEDEC` | `neutral-200` (light) | Grid lines, cell dividers, button borders (`rgba(55, 53, 47, 0.09)`). |
| **Interactive Hover**| `rgba(55, 53, 47, 0.06)` | N/A | Row hover, sidebar list selection backdrop. |
| **Primary Button Blue**| `#2383E2` | `blue-600` | "New" database actions, primary highlights. |
| **Calendar Today Badge**| `#EA4335` | `red-500` | Highlight for the current date block and current timeline marker. |

#### Semantic Color-Coding (Pastel Badges & Tags)
Notion relies on a standardized, low-saturation pastel palette for labels, categories, database tags, and calendar entries:

| Color Group | Badge BG | Text Color | Usage Example |
| :--- | :--- | :--- | :--- |
| **Gray** | `#F1F1EF` | `#787774` | "Backlog", "Holidays" |
| **Brown** | `#F4EEEE` | `#976D57` | General category tags |
| **Orange** | `#FDEBEC` | `#D9730D` | "In Progress", "Personal Tasks" |
| **Yellow** | `#FBF3DB` | `#CB9301` | "Medium Priority", "Travel plans" |
| **Green** | `#EDF3EC` | `#0F7B46` | "Launched", "Done", "Data Science Core" |
| **Blue** | `#EAF2FA` | `#2E79B5` | "In Progress", "Operations Research", "Work" |
| **Purple** | `#F5ECFC` | `#9065B0` | "Team Meeting", "Data Science Team" |
| **Pink** | `#FBF2F9` | `#D44A99` | "Marketing campaign", "Kids" |
| **Red** | `#FFE2DD` | `#DF5B5B` | "Blocked", "High Priority" |

---

### 2. Typography

Notion uses standard system font stacks to ensure consistent, native performance across OS platforms.

- **Primary Sans-Serif Font Stack**: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`
- **Monospace Font Stack (Shortcuts, Code)**: `SFMono-Regular, Consolas, "Liberation Mono", Menlo, Courier, monospace`
- **Typography Scale**:

| Scale Name | Font Stack | Size (px) | Weight | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Page Title** | Sans-Serif | `32px` | `700` (Bold) | `1.2` | `-0.02em` |
| **Subpage Header** | Sans-Serif | `24px` | `600` (Semi-bold) | `1.3` | `-0.01em` |
| **Section Header** | Sans-Serif | `14px` | `600` (Semi-bold) | `1.4` | `normal` |
| **Table Header** | Sans-Serif | `12px` | `500` (Medium) | `1.2` | `0.03em` |
| **Table Body Row** | Sans-Serif | `14px` | `400` (Regular) | `1.4` | `normal` |
| **Badge Text** | Sans-Serif | `12px` | `500` (Medium) | `1.0` | `0.02em` |
| **UI Keyboard Shortcut**| Monospace | `11px` | `500` (Medium) | `1.2` | `normal` |

---

### 3. Spacing System

The system uses a highly structured **4px spacing base** to accommodate data-dense layouts.

- **Padding Scales**:
  - `4px`: Badge horizontal padding, row element gaps.
  - `6px` / `8px`: Database cell vertical/horizontal padding.
  - `10px` / `12px`: Sidebar list item padding.
  - `16px`: Sidebar item horizontal indentations.
  - `24px`: Main header block spacing.
  - `32px` - `48px`: Table side margins.
- **Grid Layout**: 
  - Standard spreadsheet table grid: vertical borders at `#EDEDEC`, horizontal borders at `#EDEDEC`.
  - Multi-column app layout: Left navigation column (~20% width), Main layout canvas (~60% width), Right-side details/quick meeting panel (~20% width, optional).

---

### 4. Component Library

#### Database Rows & Cells
- **Header Cell**: Grey text (`#787774`), bold-medium weight, with a leading property-type icon (e.g., Aa text, calendar icon, status icon, multi-select tag). Includes an optional sort/filter control interface.
- **Row Hover**: When hovered, the row gains a subtle background fill `rgba(55, 53, 47, 0.04)` and displays a drag handle (six-dot icon) on the far left.

#### Status & Selection Tags
- **Pill Shape**: `border-radius: 3px` or `4px`.
- **Text Alignment**: Centered inside.
- **Border**: Unbordered, relies strictly on background-to-text contrast ratios.
- **Bullet Indicators**: Multi-status items (e.g., "Drafting", "Done") include a solid color-coded circle matching the text color.

#### Primary Blue Button ("New")
- **Layout**: Combined text button and dropdown arrow divided by a subtle border line.
- **Background**: `#2383E2` (Normal), `#1A6CB9` (Hover).
- **Text**: `#FFFFFF`.
- **Border Radius**: `4px` or `6px`.
- **Shadow**: `0px 1px 2px rgba(15, 15, 15, 0.05)`.

#### Keyboard Shortcuts & Badges
- **Shortcut Wrapper**: A keycap block (`border-radius: 3px`, `border: 1px solid #EDEDEC`, `background: #F1F1EF`, `padding: 1px 4px`, `color: #787774`).

---

### 5. Visual Patterns & Rules

- **Border Radius**: Very conservative. Standard components (buttons, input wraps, status pills, shortcuts) are styled with `3px` or `4px` corner radii.
- **Elevation**: Flat by default. Elements like popovers, dropdown select lists, and context menus use a 1px border combined with a soft, double-layered shadow:
  ```css
  box-shadow: 0px 0px 0px 1px rgba(15, 15, 15, 0.05), 0px 3px 6px rgba(15, 15, 15, 0.1);
  ```
- **Alignment**: Standard horizontal grid alignment where row icons, page names, and badges line up down to the pixel. 

---

## SECTION 2: System B (Warm Glassmorphism Dashboard UI)

This design system is tailored for summary metrics, executive dashboards, and visual analytics screens.

### 1. Color Palette

The interface relies on a warm, organic color scheme paired with transparency overlay logic.

| Color Name | Hex Code | Usage & Context |
| :--- | :--- | :--- |
| **Canvas Mesh Gradient**| `#FAF6F0` to `#FDD3A6` | Background gradient of the canvas (warm radial glow). |
| **Glass Card Fill** | `rgba(255, 255, 255, 0.65)`| Main layout panel base, widgets, communication lists. |
| **Glass Card Border** | `rgba(255, 255, 255, 0.45)`| Border lines bounding all cards and panels. |
| **Deep Espresso** | `#2C221E` | Primary header text, active icons, large numeric values. |
| **Warm Gray** | `#7E756F` | Secondary descriptions, column titles, dates. |
| **Active Nav Highlight**| `#F7EFE6` | Background fill of selected sidebar items. |
| **Positive Trend Green**| `#10B981` | Positive analytics metrics, charts, percentage labels. |
| **Alert/Warning Pink** | `#EF4444` | Negative stats, dashboard badges, high-priority counts. |

---

### 2. Typography

Uses a premium geometric sans-serif to convey a consumer-focused, elegant design.

- **Primary Font Family**: `'Plus Jakarta Sans', 'Outfit', 'Satoshi', sans-serif`
- **Typography Scale**:

| Style Name | Font Size | Weight | Line Height | Letter Spacing | Color |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dashboard Title** | `24px` | `700` (Bold) | `1.3` | `-0.01em` | Deep Espresso |
| **Metric Value** | `32px` | `700` (Bold) | `1.1` | `-0.02em` | Deep Espresso |
| **Active Menu Item** | `14px` | `600` (Semi-bold)| `1.2` | `normal` | Deep Espresso |
| **Card Section Title**| `12px` | `600` (Semi-bold)| `1.4` | `0.05em` (Caps) | Warm Gray |
| **Table Cell Text** | `13px` | `500` (Medium) | `1.5` | `normal` | Deep Espresso |
| **Label Copy** | `11px` | `500` (Medium) | `1.2` | `0.02em` | Warm Gray |

---

### 3. Spacing System

Built on a **8px spacing base**, prioritizing white space to create a spacious, editorial dashboard look.

- **Padding Scales**:
  - `6px` / `8px`: Pill badge padding, cell spacing inside small lists.
  - `16px`: Grid gap between metrics cards, vertical list spacing.
  - `24px` / `32px`: Main panel margins, internal container padding.
- **Layout Grid**: 
  - Standard three-pane layout: Left navigation sidebar (~20%), Central content grid with metric cards, acceptance tables, and charts (~60%), and Right-side calendar/tasks sidebar (~20%).

---

### 4. Component Library

#### Frosted Card Containers
- **Visuals**: Translucent glass background with heavy rounding.
- **Border**: `1px solid rgba(255, 255, 255, 0.45)`.
- **Blur**: `backdrop-filter: blur(24px)`.
- **Border Radius**: `16px` or `20px` (extremely rounded).

#### Sidebar Active Item (Dashboard Pill)
- **Background**: `#F7EFE6` (solid warm cream).
- **Border**: None.
- **Border Radius**: `12px`.
- **Content**: Center vertical flex with a leading icon, section text, and optional chevron.

#### Sparkline & Visual Charts
- **Analytics Indicators**: Clean vector sparkline path in green (`#10B981`) or red (`#EF4444`) with a fading vertical gradient fill beneath the curve, visual numbers, and percentage badge indicators.

---

### 5. Visual Patterns & Rules

- **Border Radius**: Roundness is a key visual signifier:
  - Metric Card: `20px`
  - Sidebar Buttons: `12px`
  - Status Badges: `9999px` (Pills)
  - Color Picker Initials: `50%` (Circles)
- **Elevation**: Floating, soft look. Relies on `backdrop-filter` transparency and extremely diffuse drop shadows:
  ```css
  box-shadow: 0px 20px 40px rgba(44, 34, 30, 0.03);
  ```
- **Transitions**: Heavy use of hover states where cards scale up slightly (`scale(1.015)`) and increase in backdrop opacity.

---

## SECTION 3: CSS Design Tokens (Implementation Values)

```css
:root {
  /* ======================================================== */
  /* SYSTEM A: NOTION DESIGN TOKENS                           */
  /* ======================================================== */
  --notion-color-bg: #ffffff;
  --notion-color-sidebar-bg: #fbfbfa;
  --notion-color-text-primary: #37352f;
  --notion-color-text-secondary: #787774;
  --notion-color-text-tertiary: #9b9a97;
  --notion-color-border: rgba(55, 53, 47, 0.09);
  --notion-color-hover: rgba(55, 53, 47, 0.06);
  --notion-color-action-blue: #2383e2;
  --notion-color-calendar-alert: #ea4335;

  /* Notion Corner Radii */
  --notion-radius-sm: 3px;
  --notion-radius-md: 4px;
  --notion-radius-lg: 6px;

  /* ======================================================== */
  /* SYSTEM B: GLASSMORPHIC DASHBOARD TOKENS                  */
  /* ======================================================== */
  --glass-color-canvas-gradient-start: #faf6f0;
  --glass-color-canvas-gradient-end: #fdd3a6;
  --glass-color-card-fill: rgba(255, 255, 255, 0.65);
  --glass-color-card-border: rgba(255, 255, 255, 0.45);
  --glass-color-text-primary: #2c221e;
  --glass-color-text-secondary: #7e756f;
  --glass-color-active-nav: #f7efe6;
  --glass-color-success: #10b981;
  --glass-color-danger: #ef4444;

  /* Glassmorphism Details */
  --glass-backdrop-blur: blur(24px);
  --glass-radius-sm: 8px;
  --glass-radius-md: 12px;
  --glass-radius-lg: 20px;
  --glass-shadow: 0px 20px 40px rgba(44, 34, 30, 0.03);
}
```
# Design Systems Analysis: Notion vs. Glassmorphic Dashboard

This document details the analysis of the design systems present in the provided screenshots. The screenshots contain two distinct design languages:

1. **System A (Notion Minimalist Productivity System)**: Appears in Screenshots 1, 2, 4, and 5 (Notion Calendar, Acme AI Launch Tracker, Blog Calendar, and Projects & Tasks).
2. **System B (Warm Glassmorphism Dashboard UI)**: Appears in Screenshot 3 (the modern, high-fidelity analytics dashboard with warm tones).

---

````carousel
# System A: Notion Minimalist Productivity System
```json
{
  "system": "Notion UI / Notion Calendar",
  "style": "Minimalist, Document-first, Structural, Grid-based",
  "base_radius": "3px - 5px",
  "base_grid": "4px / 8px"
}
```
### Key Aspects
A highly functional, information-dense utility interface designed to prioritize content readability and structure over heavy branding. It relies on a rigorous grid, thin borders, document-standard typography, and pastel color-coding.
<!-- slide -->
# System B: Warm Glassmorphic Dashboard UI
```json
{
  "system": "Modern Consumer Tech Analytics",
  "style": "Organic, Glassmorphism, Rounded, Warm-toned",
  "base_radius": "12px - 24px",
  "base_grid": "8px / 16px"
}
```
### Key Aspects
A modern consumer dashboard focusing on visual comfort, aesthetics, and high-level summaries. It uses a warm cream/peach background gradient, semi-transparent frosted cards, generous padding, and heavy rounding.
````

---

## SECTION 1: System A (Notion Minimalist Productivity System)

This design system is built for document layouts, project tracking tables, and high-density information displays.

### 1. Color Palette (Light Mode)

| Color Name | Hex Code | Tailwind Equivalent | Usage & Context |
| :--- | :--- | :--- | :--- |
| **Workspace BG** | `#FFFFFF` | `white` | Database view canvases, calendar grids, main page containers. |
| **Sidebar BG** | `#FBFBFA` | `slate-50` (warm) | Main workspace navigation bar, Calendar left-hand control panel. |
| **Primary Text** | `#37352F` | `neutral-800` | Headings, database row titles, active labels. |
| **Secondary Text** | `#787774` | `neutral-500` | Muted column headers, sidebar links, descriptions. |
| **Tertiary Text** | `#9B9A97` | `neutral-400` | Table empty states, calendar grids, secondary shortcuts. |
| **Border / Grid Line** | `#EDEDEC` | `neutral-200` (light) | Grid lines, cell dividers, button borders (`rgba(55, 53, 47, 0.09)`). |
| **Interactive Hover**| `rgba(55, 53, 47, 0.06)` | N/A | Row hover, sidebar list selection backdrop. |
| **Primary Button Blue**| `#2383E2` | `blue-600` | "New" database actions, primary highlights. |
| **Calendar Today Badge**| `#EA4335` | `red-500` | Highlight for the current date block and current timeline marker. |

#### Semantic Color-Coding (Pastel Badges & Tags)
Notion relies on a standardized, low-saturation pastel palette for labels, categories, database tags, and calendar entries:

| Color Group | Badge BG | Text Color | Usage Example |
| :--- | :--- | :--- | :--- |
| **Gray** | `#F1F1EF` | `#787774` | "Backlog", "Holidays" |
| **Brown** | `#F4EEEE` | `#976D57` | General category tags |
| **Orange** | `#FDEBEC` | `#D9730D` | "In Progress", "Personal Tasks" |
| **Yellow** | `#FBF3DB` | `#CB9301` | "Medium Priority", "Travel plans" |
| **Green** | `#EDF3EC` | `#0F7B46` | "Launched", "Done", "Data Science Core" |
| **Blue** | `#EAF2FA` | `#2E79B5` | "In Progress", "Operations Research", "Work" |
| **Purple** | `#F5ECFC` | `#9065B0` | "Team Meeting", "Data Science Team" |
| **Pink** | `#FBF2F9` | `#D44A99` | "Marketing campaign", "Kids" |
| **Red** | `#FFE2DD` | `#DF5B5B` | "Blocked", "High Priority" |

---

### 2. Typography

Notion uses standard system font stacks to ensure consistent, native performance across OS platforms.

- **Primary Sans-Serif Font Stack**: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`
- **Monospace Font Stack (Shortcuts, Code)**: `SFMono-Regular, Consolas, "Liberation Mono", Menlo, Courier, monospace`
- **Typography Scale**:

| Scale Name | Font Stack | Size (px) | Weight | Line Height | Letter Spacing |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Page Title** | Sans-Serif | `32px` | `700` (Bold) | `1.2` | `-0.02em` |
| **Subpage Header** | Sans-Serif | `24px` | `600` (Semi-bold) | `1.3` | `-0.01em` |
| **Section Header** | Sans-Serif | `14px` | `600` (Semi-bold) | `1.4` | `normal` |
| **Table Header** | Sans-Serif | `12px` | `500` (Medium) | `1.2` | `0.03em` |
| **Table Body Row** | Sans-Serif | `14px` | `400` (Regular) | `1.4` | `normal` |
| **Badge Text** | Sans-Serif | `12px` | `500` (Medium) | `1.0` | `0.02em` |
| **UI Keyboard Shortcut**| Monospace | `11px` | `500` (Medium) | `1.2` | `normal` |

---

### 3. Spacing System

The system uses a highly structured **4px spacing base** to accommodate data-dense layouts.

- **Padding Scales**:
  - `4px`: Badge horizontal padding, row element gaps.
  - `6px` / `8px`: Database cell vertical/horizontal padding.
  - `10px` / `12px`: Sidebar list item padding.
  - `16px`: Sidebar item horizontal indentations.
  - `24px`: Main header block spacing.
  - `32px` - `48px`: Table side margins.
- **Grid Layout**: 
  - Standard spreadsheet table grid: vertical borders at `#EDEDEC`, horizontal borders at `#EDEDEC`.
  - Multi-column app layout: Left navigation column (~20% width), Main layout canvas (~60% width), Right-side details/quick meeting panel (~20% width, optional).

---

### 4. Component Library

#### Database Rows & Cells
- **Header Cell**: Grey text (`#787774`), bold-medium weight, with a leading property-type icon (e.g., Aa text, calendar icon, status icon, multi-select tag). Includes an optional sort/filter control interface.
- **Row Hover**: When hovered, the row gains a subtle background fill `rgba(55, 53, 47, 0.04)` and displays a drag handle (six-dot icon) on the far left.

#### Status & Selection Tags
- **Pill Shape**: `border-radius: 3px` or `4px`.
- **Text Alignment**: Centered inside.
- **Border**: Unbordered, relies strictly on background-to-text contrast ratios.
- **Bullet Indicators**: Multi-status items (e.g., "Drafting", "Done") include a solid color-coded circle matching the text color.

#### Primary Blue Button ("New")
- **Layout**: Combined text button and dropdown arrow divided by a subtle border line.
- **Background**: `#2383E2` (Normal), `#1A6CB9` (Hover).
- **Text**: `#FFFFFF`.
- **Border Radius**: `4px` or `6px`.
- **Shadow**: `0px 1px 2px rgba(15, 15, 15, 0.05)`.

#### Keyboard Shortcuts & Badges
- **Shortcut Wrapper**: A keycap block (`border-radius: 3px`, `border: 1px solid #EDEDEC`, `background: #F1F1EF`, `padding: 1px 4px`, `color: #787774`).

---

### 5. Visual Patterns & Rules

- **Border Radius**: Very conservative. Standard components (buttons, input wraps, status pills, shortcuts) are styled with `3px` or `4px` corner radii.
- **Elevation**: Flat by default. Elements like popovers, dropdown select lists, and context menus use a 1px border combined with a soft, double-layered shadow:
  ```css
  box-shadow: 0px 0px 0px 1px rgba(15, 15, 15, 0.05), 0px 3px 6px rgba(15, 15, 15, 0.1);
  ```
- **Alignment**: Standard horizontal grid alignment where row icons, page names, and badges line up down to the pixel. 

---

## SECTION 2: System B (Warm Glassmorphism Dashboard UI)

This design system is tailored for summary metrics, executive dashboards, and visual analytics screens.

### 1. Color Palette

The interface relies on a warm, organic color scheme paired with transparency overlay logic.

| Color Name | Hex Code | Usage & Context |
| :--- | :--- | :--- |
| **Canvas Mesh Gradient**| `#FAF6F0` to `#FDD3A6` | Background gradient of the canvas (warm radial glow). |
| **Glass Card Fill** | `rgba(255, 255, 255, 0.65)`| Main layout panel base, widgets, communication lists. |
| **Glass Card Border** | `rgba(255, 255, 255, 0.45)`| Border lines bounding all cards and panels. |
| **Deep Espresso** | `#2C221E` | Primary header text, active icons, large numeric values. |
| **Warm Gray** | `#7E756F` | Secondary descriptions, column titles, dates. |
| **Active Nav Highlight**| `#F7EFE6` | Background fill of selected sidebar items. |
| **Positive Trend Green**| `#10B981` | Positive analytics metrics, charts, percentage labels. |
| **Alert/Warning Pink** | `#EF4444` | Negative stats, dashboard badges, high-priority counts. |

---

### 2. Typography

Uses a premium geometric sans-serif to convey a consumer-focused, elegant design.

- **Primary Font Family**: `'Plus Jakarta Sans', 'Outfit', 'Satoshi', sans-serif`
- **Typography Scale**:

| Style Name | Font Size | Weight | Line Height | Letter Spacing | Color |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Dashboard Title** | `24px` | `700` (Bold) | `1.3` | `-0.01em` | Deep Espresso |
| **Metric Value** | `32px` | `700` (Bold) | `1.1` | `-0.02em` | Deep Espresso |
| **Active Menu Item** | `14px` | `600` (Semi-bold)| `1.2` | `normal` | Deep Espresso |
| **Card Section Title**| `12px` | `600` (Semi-bold)| `1.4` | `0.05em` (Caps) | Warm Gray |
| **Table Cell Text** | `13px` | `500` (Medium) | `1.5` | `normal` | Deep Espresso |
| **Label Copy** | `11px` | `500` (Medium) | `1.2` | `0.02em` | Warm Gray |

---

### 3. Spacing System

Built on a **8px spacing base**, prioritizing white space to create a spacious, editorial dashboard look.

- **Padding Scales**:
  - `6px` / `8px`: Pill badge padding, cell spacing inside small lists.
  - `16px`: Grid gap between metrics cards, vertical list spacing.
  - `24px` / `32px`: Main panel margins, internal container padding.
- **Layout Grid**: 
  - Standard three-pane layout: Left navigation sidebar (~20%), Central content grid with metric cards, acceptance tables, and charts (~60%), and Right-side calendar/tasks sidebar (~20%).

---

### 4. Component Library

#### Frosted Card Containers
- **Visuals**: Translucent glass background with heavy rounding.
- **Border**: `1px solid rgba(255, 255, 255, 0.45)`.
- **Blur**: `backdrop-filter: blur(24px)`.
- **Border Radius**: `16px` or `20px` (extremely rounded).

#### Sidebar Active Item (Dashboard Pill)
- **Background**: `#F7EFE6` (solid warm cream).
- **Border**: None.
- **Border Radius**: `12px`.
- **Content**: Center vertical flex with a leading icon, section text, and optional chevron.

#### Sparkline & Visual Charts
- **Analytics Indicators**: Clean vector sparkline path in green (`#10B981`) or red (`#EF4444`) with a fading vertical gradient fill beneath the curve, visual numbers, and percentage badge indicators.

---

### 5. Visual Patterns & Rules

- **Border Radius**: Roundness is a key visual signifier:
  - Metric Card: `20px`
  - Sidebar Buttons: `12px`
  - Status Badges: `9999px` (Pills)
  - Color Picker Initials: `50%` (Circles)
- **Elevation**: Floating, soft look. Relies on `backdrop-filter` transparency and extremely diffuse drop shadows:
  ```css
  box-shadow: 0px 20px 40px rgba(44, 34, 30, 0.03);
  ```
- **Transitions**: Heavy use of hover states where cards scale up slightly (`scale(1.015)`) and increase in backdrop opacity.

---

## SECTION 3: CSS Design Tokens (Implementation Values)

```css
:root {
  /* ======================================================== */
  /* SYSTEM A: NOTION DESIGN TOKENS                           */
  /* ======================================================== */
  --notion-color-bg: #ffffff;
  --notion-color-sidebar-bg: #fbfbfa;
  --notion-color-text-primary: #37352f;
  --notion-color-text-secondary: #787774;
  --notion-color-text-tertiary: #9b9a97;
  --notion-color-border: rgba(55, 53, 47, 0.09);
  --notion-color-hover: rgba(55, 53, 47, 0.06);
  --notion-color-action-blue: #2383e2;
  --notion-color-calendar-alert: #ea4335;

  /* Notion Corner Radii */
  --notion-radius-sm: 3px;
  --notion-radius-md: 4px;
  --notion-radius-lg: 6px;

  /* ======================================================== */
  /* SYSTEM B: GLASSMORPHIC DASHBOARD TOKENS                  */
  /* ======================================================== */
  --glass-color-canvas-gradient-start: #faf6f0;
  --glass-color-canvas-gradient-end: #fdd3a6;
  --glass-color-card-fill: rgba(255, 255, 255, 0.65);
  --glass-color-card-border: rgba(255, 255, 255, 0.45);
  --glass-color-text-primary: #2c221e;
  --glass-color-text-secondary: #7e756f;
  --glass-color-active-nav: #f7efe6;
  --glass-color-success: #10b981;
  --glass-color-danger: #ef4444;

  /* Glassmorphism Details */
  --glass-backdrop-blur: blur(24px);
  --glass-radius-sm: 8px;
  --glass-radius-md: 12px;
  --glass-radius-lg: 20px;
  --glass-shadow: 0px 20px 40px rgba(44, 34, 30, 0.03);
}
```
