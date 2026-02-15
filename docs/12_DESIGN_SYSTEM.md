# Section 12 — Design System

> **Document:** 12_DESIGN_SYSTEM.md  
> **Last Updated:** February 15, 2026  
> **Status:** `[UPDATED FOR WEB SUPPORT]`  
> **Parent:** [Master Blueprint](./00_MASTER_BLUEPRINT.md)

---

## 12.1 Design Philosophy

### Core Principles `[UPDATED FOR WEB SUPPORT]`

| Principle               | Mobile Application                                                                                                   | Web Application                                                                                         |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Farmer-First**        | Every design decision passes the test: "Would Abu Ahmad in Al-Minya understand this instantly?"                      | Same test applies. Web dashboard must be even simpler since farmers may be less familiar with web apps. |
| **Thumb-Friendly**      | All primary actions reachable with one thumb (bottom half of screen). Farmers often hold phones with one dirty hand. | Desktop: click-friendly with adequate spacing. Tablet: same thumb-friendly principles as mobile.        |
| **High Contrast**       | Outdoor readability under bright sunlight is mandatory. WCAG AAA contrast ratios.                                    | Indoor use assumed, but WCAG AA minimum. AAA for critical data displays.                                |
| **Minimal Text**        | Prefer icons + images over text. Support low-literacy users.                                                         | More text acceptable on web due to screen space. Use progressive disclosure for complex data.           |
| **RTL Native**          | Arabic right-to-left layout is the default, not an afterthought.                                                     | CSS `direction: rtl` as base. Logical properties (`margin-inline-start`) instead of `margin-left`.      |
| **Offline Transparent** | Users always know their connectivity state and what actions are available offline.                                   | Web assumes online, but show clear indicators if connection is lost during session.                     |
| **Trust Through AI**    | AI results display confidence levels transparently. Never present uncertain results as definitive.                   | Same principle. On web, more room for detailed explanations and visualizations of AI confidence.        |
| **Platform Adaptive**   | Native mobile patterns: bottom navigation, swipe gestures, pull-to-refresh.                                          | Web patterns: sidebar navigation, breadcrumbs, hover states, keyboard shortcuts for admin panel.        |

---

## 12.2 Color Palette

### Primary Colors

| Name         | Hex       | HSL          | Usage                                           |
| ------------ | --------- | ------------ | ----------------------------------------------- |
| **Forest**   | `#1B5E20` | 122° 55% 24% | Primary brand color. Headers, primary buttons.  |
| **Leaf**     | `#2E7D32` | 125° 46% 33% | Secondary brand color. Active states, links.    |
| **Growth**   | `#43A047` | 123° 43% 45% | Accent. Success states, progress indicators.    |
| **Sprout**   | `#66BB6A` | 123° 40% 57% | Light accent. Tags, badges, subtle backgrounds. |
| **Seedling** | `#A5D6A7` | 122° 38% 74% | Very light. Card backgrounds, hover states.     |
| **Pasture**  | `#E8F5E9` | 120° 60% 94% | Background tint. Page backgrounds, containers.  |

### Secondary Colors

| Name              | Hex       | Usage                                          |
| ----------------- | --------- | ---------------------------------------------- |
| **Earth**         | `#4E342E` | Text on light backgrounds. Warm, organic feel. |
| **Clay**          | `#6D4C41` | Secondary text. Subtle headings.               |
| **Sand**          | `#D7CCC8` | Dividers, borders, disabled states.            |
| **Harvest Gold**  | `#F9A825` | Warning states, price increase indicators.     |
| **Sunset Orange** | `#E65100` | Error states, critical alerts, price drop.     |

### Semantic Colors

| Name        | Hex       | Usage                                       |
| ----------- | --------- | ------------------------------------------- |
| **Success** | `#2E7D32` | Positive results, healthy plants, price up. |
| **Warning** | `#F9A825` | Moderate severity, attention needed.        |
| **Error**   | `#C62828` | Severe disease, system errors, failures.    |
| **Info**    | `#1565C0` | Neutral information, tips, guidance.        |
| **Offline** | `#757575` | Offline state indicator, disabled actions.  |

### Dark Mode Colors

| Name             | Hex       | Usage                                |
| ---------------- | --------- | ------------------------------------ |
| **Background**   | `#121212` | Main background                      |
| **Surface**      | `#1E1E1E` | Card backgrounds, elevated surfaces  |
| **Surface High** | `#2C2C2C` | Dialogs, bottom sheets               |
| **On Surface**   | `#E0E0E0` | Primary text on dark                 |
| **Primary Dark** | `#81C784` | Primary color adjusted for dark mode |

### Color Usage Guidelines

```
┌────────────────────────────────────────────────────────────┐
│  App Bar: Forest (#1B5E20)                                 │
│  Text: White (#FFFFFF)                                     │
├────────────────────────────────────────────────────────────┤
│                                                            │
│  Background: Pasture (#E8F5E9) or White (#FFFFFF)          │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Card: White (#FFFFFF)                                │  │
│  │  Border: Sand (#D7CCC8)                               │  │
│  │  Title: Earth (#4E342E)                               │  │
│  │  Subtitle: Clay (#6D4C41)                             │  │
│  │  ┌──────────────────┐                                 │  │
│  │  │ Badge: Sprout    │                                 │  │
│  │  │ (#66BB6A)        │                                 │  │
│  │  └──────────────────┘                                 │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  Primary Button: Forest (#1B5E20)                     │  │
│  │  Text: White                                          │  │
│  │  Ripple: Growth (#43A047)                             │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                            │
│  BottomNav: White (#FFFFFF)                                │
│  Active Icon: Forest (#1B5E20)                             │
│  Inactive Icon: Clay (#6D4C41)                             │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

---

## 12.3 Typography

### Font Family

| Font      | Usage                    | Why                                                                                                                                     |
| --------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Cairo** | Primary (Arabic + Latin) | Best Arabic font for mobile: clear, modern, excellent readability at small sizes. Supports all Arabic diacritics. Free on Google Fonts. |

### Type Scale

| Style          | Size | Weight         | Line Height | Usage                         |
| -------------- | ---- | -------------- | ----------- | ----------------------------- |
| **Display**    | 32sp | Bold (700)     | 40sp        | Feature titles, hero text     |
| **Heading 1**  | 24sp | Bold (700)     | 32sp        | Screen titles                 |
| **Heading 2**  | 20sp | SemiBold (600) | 28sp        | Section headers               |
| **Heading 3**  | 18sp | SemiBold (600) | 24sp        | Card titles                   |
| **Body Large** | 16sp | Regular (400)  | 24sp        | Primary body text             |
| **Body**       | 14sp | Regular (400)  | 20sp        | Secondary body text           |
| **Caption**    | 12sp | Regular (400)  | 16sp        | Labels, timestamps, meta      |
| **Overline**   | 10sp | SemiBold (600) | 14sp        | Category labels, small badges |

### Arabic Typography Rules

1. **Minimum size**: Never smaller than 14sp for body text (Arabic glyphs are more complex than Latin)
2. **Line height**: Arabic text needs 1.5× line height minimum for readability
3. **Text alignment**: Right-aligned by default (RTL context)
4. **Kashida**: Avoid justification that stretches Arabic glyphs unnaturally
5. **Numbers**: Use Eastern Arabic numerals (٠١٢٣٤٥٦٧٨٩) in Arabic mode, Western (0123456789) in English mode
6. **Mixed content**: When Arabic text contains English words (disease names), use `TextDirection.rtl` with embedded LTR spans

### Web Typography Adjustments `[UPDATED FOR WEB SUPPORT]`

| Property              | Mobile            | Web                                                    |
| --------------------- | ----------------- | ------------------------------------------------------ |
| **Font loading**      | Bundled in app    | Google Fonts CDN with `font-display: swap`             |
| **System fallback**   | Device default    | `Cairo, 'Segoe UI', 'Arabic Typesetting', sans-serif`  |
| **Body size minimum** | 14sp              | 16px (browser default, better for desktop readability) |
| **Heading scale**     | Compact (mobile)  | Larger scale (more screen space)                       |
| **Line length**       | Full screen width | Max 75 characters per line for readability             |
| **Responsive sizing** | Fixed sp values   | CSS `clamp()` for fluid typography                     |

**Web Font Loading Strategy:**

```css
/* Preload Cairo font for fastest rendering */
@font-face {
  font-family: "Cairo";
  font-display: swap; /* Show fallback immediately, swap when loaded */
  src: url("/fonts/cairo-var.woff2") format("woff2");
  unicode-range: U+0600-06FF, U+0020-007F; /* Arabic + Latin */
}
```

---

## 12.4 Iconography

### Icon System

| Property           | Value                                                  |
| ------------------ | ------------------------------------------------------ |
| **Icon library**   | Material Icons (outlined variant) — built into Flutter |
| **Custom icons**   | Agricultural domain icons (leaf, pest, speaker, etc.)  |
| **Size (nav)**     | 24dp                                                   |
| **Size (action)**  | 20dp                                                   |
| **Size (feature)** | 48dp (home screen feature cards)                       |
| **Color**          | Follows semantic color system                          |
| **Touch target**   | Minimum 48×48dp (WCAG guideline)                       |

### Feature Icons

| Feature           | Icon Concept                          |
| ----------------- | ------------------------------------- |
| Disease Diagnosis | 🍃 Leaf with magnifying glass         |
| Pest Detection    | 🔊 Sound waves + tree silhouette      |
| Price Prediction  | 📈 Upward trend chart                 |
| Voice Assistant   | 🎤 Microphone with Arabic text bubble |
| Farm Calendar     | 📅 Calendar with plant sprout         |
| Knowledge Base    | 📖 Book with leaf                     |
| History           | 🕐 Clock with checkmark               |
| Profile           | 👤 Farmer silhouette with hat         |

---

## 12.5 Component System

### Card Component (Primary)

```
┌────────────────────────────────────────────────────┐
│                                                    │ ← 16dp padding
│  ┌──────────────────────────────────────────────┐  │
│  │ [Icon 24dp] Title Text (Heading 3)          │  │ ← Row: icon + title
│  └──────────────────────────────────────────────┘  │
│                                                    │
│  Subtitle or description text (Body, Clay color)   │ ← Body text
│                                                    │
│  ┌──────────┐  ┌──────────┐                        │
│  │ Tag      │  │ Status   │                        │ ← Badges/tags row
│  │ (Sprout) │  │ (Gold)   │                        │
│  └──────────┘  └──────────┘                        │
│                                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │        Primary Action Button                 │  │ ← Full-width button
│  │        (Forest Background, White Text)       │  │
│  └──────────────────────────────────────────────┘  │
│                                                    │
└────────────────────────────────────────────────────┘

Properties:
  - Border radius: 16dp
  - Elevation: 2dp (light mode), 0dp (dark mode with border)
  - Background: White (light), Surface (dark)
  - Padding: 16dp all sides
  - Margin: 8dp horizontal, 6dp vertical
```

### Result Card (Disease Diagnosis)

```
┌────────────────────────────────────────────────────┐
│                                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │                                              │  │
│  │          [Disease Image Preview]             │  │ ← 200dp height
│  │          (Captured Photo)                    │  │
│  │                                              │  │
│  └──────────────────────────────────────────────┘  │
│                                                    │
│  ── Disease Name (Arabic) ──  Heading 2            │
│     Disease Name (English)    Body, Clay           │
│                                                    │
│  ┌────────────┐  ┌──────────────────────────────┐  │
│  │ CONFIDENCE │  │ ████████████████░░░░ 87%     │  │ ← Progress bar
│  └────────────┘  └──────────────────────────────┘  │
│                                                    │
│  ┌────────────┐                                    │
│  │  SEVERITY  │  ● ● ● ○ ○  Moderate              │ ← Severity dots
│  └────────────┘                                    │
│                                                    │
│  ┌──────────────────────────────────────────────┐  │
│  │ 🩺  View Treatment Plan                      │  │ ← Action button
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │ 📤  Share Result                              │  │ ← Secondary action
│  └──────────────────────────────────────────────┘  │
│                                                    │
└────────────────────────────────────────────────────┘
```

### Bottom Navigation Bar

```
┌────────────────────────────────────────────────────────────┐
│                                                            │
│   🏠        🍃        🔊        📈        👤              │
│  Home    Diagnose   Pests    Prices   Profile              │
│  الرئيسية  تشخيص     آفات     أسعار    حسابي              │
│                                                            │
│  Active: Forest Green icon + label                         │
│  Inactive: Clay icon, no label                             │
│                                                            │
└────────────────────────────────────────────────────────────┘

Properties:
  - Height: 64dp (taller for thumb access)
  - Background: White (light), #1E1E1E (dark)
  - Top border: 1dp, Sand (#D7CCC8)
  - Label style: Caption (12sp)
  - Active icon: Filled variant
  - Inactive icon: Outlined variant
```

---

## 12.6 Spacing & Layout

### Spacing Scale

| Token       | Value | Usage                                       |
| ----------- | ----- | ------------------------------------------- |
| `space-xs`  | 4dp   | Between icon and text in a row              |
| `space-sm`  | 8dp   | Between stacked elements in a card          |
| `space-md`  | 16dp  | Card padding, section spacing               |
| `space-lg`  | 24dp  | Between major sections                      |
| `space-xl`  | 32dp  | Top/bottom page padding                     |
| `space-xxl` | 48dp  | Large gaps (between feature groups on home) |

### Grid System

| Property          | Value                                   |
| ----------------- | --------------------------------------- |
| **Screen margin** | 16dp horizontal                         |
| **Card margin**   | 8dp horizontal, 6dp vertical            |
| **Max content**   | No max width (mobile-only, full screen) |
| **Column count**  | 1 column (phone), 2 columns (tablet)    |

### Safe Areas

- **Top**: Status bar height + 8dp
- **Bottom**: Navigation bar height + 16dp (avoid gesture conflicts)
- **FAB clearance**: 16dp above bottom nav

### Responsive Breakpoints `[UPDATED FOR WEB SUPPORT]`

| Breakpoint        | Width Range     | Layout                             | Navigation                     |
| ----------------- | --------------- | ---------------------------------- | ------------------------------ |
| **Mobile (xs)**   | < 576px         | Single column, full-width cards    | Bottom navigation bar          |
| **Mobile (sm)**   | 576px – 767px   | Single column, padded              | Bottom navigation bar          |
| **Tablet (md)**   | 768px – 991px   | 2-column grid                      | Sidebar (collapsed by default) |
| **Desktop (lg)**  | 992px – 1199px  | 2–3 column grid, sidebar visible   | Sidebar (expanded)             |
| **Large (xl)**    | 1200px – 1399px | 3-column grid, max-width container | Sidebar (expanded)             |
| **X-Large (xxl)** | ≥ 1400px        | 3-column grid, centered content    | Sidebar (expanded)             |

**Web Grid System:**

```
┌────────────────────────────────────────────────────────────┐
│ Desktop Layout (>= 992px):                                │
│                                                            │
│ ┌──────────┐ ┌───────────────────────────────────────────┐ │
│ │ Sidebar  │ │                                           │ │
│ │ (240px)  │ │  Main Content Area                        │ │
│ │          │ │  Max width: 1200px                        │ │
│ │ • Home   │ │  Padding: 24px                            │ │
│ │ • Disease│ │                                           │ │
│ │ • Pests  │ │  ┌────────────┐ ┌────────────┐ ┌────────────┐ │ │
│ │ • Prices │ │  │ Card 1     │ │ Card 2     │ │ Card 3     │ │ │
│ │ • History│ │  └────────────┘ └────────────┘ └────────────┘ │ │
│ │ • Profile│ │                                           │ │
│ └──────────┘ └───────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────┘
```

**Web Spacing Scale:**

| Token        | Mobile | Web  | Usage (Web)                      |
| ------------ | ------ | ---- | -------------------------------- |
| `space-xs`   | 4dp    | 4px  | Inline spacing, icon gaps        |
| `space-sm`   | 8dp    | 8px  | Card internal spacing            |
| `space-md`   | 16dp   | 16px | Card padding, gutter width       |
| `space-lg`   | 24dp   | 24px | Section spacing, sidebar padding |
| `space-xl`   | 32dp   | 32px | Page top/bottom padding          |
| `space-xxl`  | 48dp   | 48px | Major section gaps, hero areas   |
| `space-xxxl` | —      | 64px | Web-only: between page sections  |

---

## 12.7 Motion & Animation

### Transition Principles

1. **Natural**: Use spring-based animations (not linear) — feels organic, like a plant growing
2. **Meaningful**: Animation serves purpose (show hierarchy, indicate state change, guide attention)
3. **Brief**: No animation > 400ms. Most should be 200–300ms
4. **Accessible**: Respect `reduceMotion` system setting

### Standard Animations

| Animation         | Duration | Curve                | Usage                      |
| ----------------- | -------- | -------------------- | -------------------------- |
| Page transition   | 300ms    | easeInOutCubic       | Screen navigation          |
| Card appear       | 250ms    | easeOut              | List items, search results |
| Button press      | 100ms    | easeIn               | Tap feedback               |
| Result reveal     | 400ms    | spring (damping 0.7) | Disease result card entry  |
| Progress fill     | 1000ms   | easeInOut            | Confidence bar animation   |
| Offline indicator | 500ms    | easeInOut            | Banner slide in/out        |
| Camera shutter    | 150ms    | linear               | Flash effect on capture    |
| Waveform          | 16ms     | linear               | Real-time audio waveform   |

### Micro-Interactions

| Interaction                 | Effect                                          |
| --------------------------- | ----------------------------------------------- |
| Diagnosis scanning          | Pulsing green overlay on image while processing |
| Recording active            | Animated sound wave + pulsing red dot           |
| Sync in progress            | Rotating sync icon in status bar                |
| Price increase              | Upward arrow with green flash                   |
| Price decrease              | Downward arrow with orange flash                |
| Achievement unlocked        | Confetti burst (first diagnosis, etc.)          |
| Offline → Online transition | Green toast slides down from top                |

---

## 12.8 Accessibility `[UPDATED FOR WEB SUPPORT]`

| Guideline           | Mobile Implementation                                                  | Web Implementation                                                 |
| ------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Color contrast**  | WCAG AAA: ≥ 7:1 for text, ≥ 4.5:1 for large text                       | WCAG AA minimum: ≥ 4.5:1 for text. AAA for critical data.          |
| **Touch targets**   | Minimum 48×48dp for all interactive elements                           | Minimum 44×44px clickable area. Hover states for all clickables.   |
| **Screen reader**   | Full `Semantics` widget coverage in Flutter                            | Full ARIA attributes, semantic HTML5 elements, `role` attributes.  |
| **Font scaling**    | Supports system font size up to 2× default                             | Supports browser zoom up to 200%. Fluid typography with `clamp()`. |
| **Reduced motion**  | All animations skippable via system setting                            | `prefers-reduced-motion` media query respected.                    |
| **Color blindness** | Never use color alone to convey information (always include icon/text) | Same. Charts use patterns + colors. Tooltips for data points.      |
| **Voice control**   | All features accessible via voice commands                             | All features accessible via keyboard. Full tab navigation.         |
| **Keyboard nav**    | N/A (mobile)                                                           | Full keyboard navigation. Focus indicators on all elements.        |
| **Skip links**      | N/A (mobile)                                                           | "Skip to content" link at top of every page.                       |

---

## 12.9 Illustration Style

### Character Style

- **Style**: Flat illustration with warm, earthy tones
- **Subject**: Egyptian farmer (male + female representation)
- **Context**: Field, farm, market scenes
- **Mood**: Optimistic, empowering, modern

### Empty State Illustrations

Every empty state (no history, no results, offline) has a custom illustration:

- **No diagnoses yet**: Farmer looking at phone curiously
- **Offline mode**: Farmer in field with "no signal" clouds, but phone still working
- **Recording pest**: Farmer pressing phone to tree trunk
- **Good news**: Healthy plant with sunshine

### Onboarding Illustrations

3-screen onboarding flow:

1. **"Your Farm's Doctor"** — Phone scanning a leaf, result appearing
2. **"Listen to Your Trees"** — Phone pressed to tree, sound waves visible
3. **"Know Your Market"** — Price chart on phone, farmer smiling at market

---

## 12.10 Brand Identity

### Logo Concept

```
    ╭──────────╮
   │  ☽ 🌱 ☾  │    ← Crescent moon (Islamic/Arabic heritage)
   │  HASAD   │       + plant sprout (agriculture)
   │   360    │       + "360" suggesting completeness
    ╰──────────╯
```

- **Style**: Clean, geometric, modern Arabic calligraphy for "حصاد"
- **Colors**: Forest green gradient (Forest → Growth)
- **Variants**: Full logo, icon mark only, monochrome, dark mode

### Brand Voice

| Trait           | How It Shows                                                                        |
| --------------- | ----------------------------------------------------------------------------------- |
| **Trustworthy** | Confidence percentages shown. "We think this is X, 87% sure." Never "This IS X."    |
| **Warm**        | Egyptian Arabic greetings. "أهلا يا معلم! يلا نشوف الزرع"                           |
| **Simple**      | Short sentences. No jargon. Agricultural terms, not ML terms.                       |
| **Actionable**  | Every screen ends with a clear next step. "What should I do?" always has an answer. |

---

## 12.11 Web-Specific Component Library `[UPDATED FOR WEB SUPPORT]`

### Sidebar Navigation (Web Dashboard)

```
┌────────────────────────┐
│ 🌾  حصاد 360              │  ← Logo + brand name
│                        │
│━━━━━━━━━━━━━━━━━━━━━━━━│
│ ◉ 🏠  الرئيسية          │  ← Active item (Forest bg)
│ ○ 🌿  تشخيص الأمراض     │
│ ○ 📈  الأسعار           │
│ ○ 🕰  السجل            │
│ ○ 👤  حسابي           │
│                        │
│━━━━━━━━━━━━━━━━━━━━━━━━│
│ ○ ⚙️  الإعدادات         │
│ ○ 🚪  تسجيل الخروج      │
└────────────────────────┘

Properties:
  - Width: 240px (expanded), 64px (collapsed)
  - Background: White (light), #1E1E1E (dark)
  - Active item: Forest (#1B5E20) background, white text
  - Inactive item: transparent background, Earth (#4E342E) text
  - Hover: Seedling (#A5D6A7) background
  - Collapse trigger: hamburger icon or window resize < 992px
  - Transition: 200ms easeInOutCubic
```

### Data Table (Web Dashboard / Admin)

```
┌────────────────────────────────────────────────────────────┐
│ 🔍 بحث...          | Filter ▾ | Export CSV  │
├───────────────┬──────────┬───────────┬────────┬─────────────┤
│ التاريخ         │ المحصول   │ المرض      │ الثقة   │ الحالة        │
├───────────────┼──────────┼───────────┼────────┼─────────────┤
│ 2026-02-15    │ طماطم    │ لفحة متأخرة │  87%   │ ● معالج       │
│ 2026-02-14    │ باذنجان  │ ذبول      │  72%   │ ○ قيد المراجعة │
│ 2026-02-13    │ فلفل     │ سليم       │  95%   │ ● مكتمل       │
└───────────────┴──────────┴───────────┴────────┴─────────────┘
 ◀ 1  2  3  ... 10 ▶                                       عرض 10 ▾

Properties:
  - Border: 1px solid Sand (#D7CCC8)
  - Header: Pasture (#E8F5E9) background, Earth (#4E342E) text
  - Row hover: Pasture (#E8F5E9)
  - Alternating rows: White / #FAFAFA
  - Sortable columns: click header to sort
  - Pagination: 10/25/50 per page
  - RTL aligned: text right-aligned, numbers left-aligned
```

### Web Stats Card (Dashboard / Admin)

```
┌─────────────────────┐
│  🌿  التشخيصات       │  ← Icon + label
│                     │
│  1,247               │  ← Large number (Display size)
│  ▲ 12% عن الأسبوع   │  ← Trend indicator
│  الماضي              │
└─────────────────────┘

Properties:
  - Width: flexible (25% on desktop, 50% on tablet, 100% on mobile)
  - Border radius: 12px
  - Padding: 20px
  - Shadow: 0 2px 8px rgba(0,0,0,0.06)
  - Trend up: Growth (#43A047)
  - Trend down: Sunset Orange (#E65100)
```

### Web Chart Container

```
┌──────────────────────────────────────────────┐
│  أسعار الطماطم — 7 أيام               [Week ▾] │
│                                              │
│    ↑                                          │
│    │    ._───._                               │
│    │   /       \       .___.                  │
│    │  /         \     /     \___              │
│    │ /           \._ /                        │
│    │/                                         │
│    └───────────────────────────────────→     │
│    سبت  احد  اثنين ثلاثاء اربعاء  خميس جمعة     │
│                                              │
│  ● السعر الفعلي  ○ السعر المتوقع  █ نطاق الثقة │
└──────────────────────────────────────────────┘

Properties:
  - Chart library: Chart.js or Recharts (React-compatible)
  - Tooltips on hover with exact values
  - Responsive: adjusts to container width
  - Colors: Forest (actual), Sprout (predicted), Seedling (confidence band)
  - Interactive: click point for detailed breakdown
```

---

## 12.12 Admin Panel Design System `[UPDATED FOR WEB SUPPORT]`

### Admin Color Overrides

The admin panel uses a slightly modified color scheme to visually distinguish it from the farmer-facing web dashboard:

| Name                 | Hex       | Usage                                   |
| -------------------- | --------- | --------------------------------------- |
| **Admin Primary**    | `#1565C0` | Admin panel primary (blue, not green)   |
| **Admin Accent**     | `#1E88E5` | Active states, links in admin           |
| **Admin Background** | `#F5F7FA` | Light gray background (professional)    |
| **Admin Surface**    | `#FFFFFF` | Cards and elevated surfaces             |
| **Admin Danger**     | `#D32F2F` | Destructive actions (delete user, etc.) |

### Admin Layout

```
┌────────────────────────────────────────────────────────────┐
│  🔒 Hasad 360 Admin         [🔔] [👤 Admin Name]  │  ← Top bar
├────────────┬───────────────────────────────────────────────┤
│  📊 Overview│                                               │
│  👥 Users   │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐           │
│  🧠 AI Stats│  │ Users│ │  API │ │  AI  │ │Errors│           │
│  📊 Analytics│  │ 1.2K │ │ 99.8%│ │ 85%  │ │  3   │           │
│  📝 Content │  └──────┘ └──────┘ └──────┘ └──────┘           │
│  ⚙️ Settings │                                               │
│            │  ┌──────────────────────────────────────────┐  │
│            │  │  Recent Activity / Charts              │  │
│            │  │  (Real-time updating)                  │  │
│            │  └──────────────────────────────────────────┘  │
└────────────┴───────────────────────────────────────────────┘

Properties:
  - Color scheme: Blue-based (distinct from farmer green)
  - Layout: Fixed sidebar + scrollable main content
  - Compact information density (admins expect dense layouts)
  - Real-time indicators for system health
  - Destructive actions require confirmation modal
```

---

## 12.13 Cross-Platform Design Consistency `[UPDATED FOR WEB SUPPORT]`

### Shared Design Tokens

The following design tokens are shared between mobile and web to ensure visual consistency:

| Token Category    | Shared?                    | Notes                                          |
| ----------------- | -------------------------- | ---------------------------------------------- |
| Color palette     | ✅ Fully shared            | Same hex values across all platforms           |
| Typography (font) | ✅ Shared (Cairo)          | Loading strategy differs (bundled vs CDN)      |
| Type scale        | ⚠️ Adjusted per platform   | Web uses larger base size, fluid scaling       |
| Spacing tokens    | ✅ Shared base values      | Web adds larger tokens for desktop spacing     |
| Border radius     | ✅ Shared                  | Same values: 16px cards, 8px buttons, 4px tags |
| Shadows           | ⚠️ Adjusted per platform   | Mobile uses elevation, web uses box-shadow     |
| Icons             | ✅ Shared icon set         | Material Icons on both. SVG on web for crisp.  |
| Brand identity    | ✅ Fully shared            | Same logo, colors, brand voice                 |
| Animation curves  | ✅ Shared timing functions | Same easing, durations differ slightly         |

### Platform-Specific Patterns

| Pattern      | Mobile                      | Web Dashboard             | Admin Panel                 |
| ------------ | --------------------------- | ------------------------- | --------------------------- |
| Navigation   | Bottom tab bar              | Sidebar + breadcrumbs     | Sidebar + top bar           |
| Data display | Cards (vertical scroll)     | Tables + cards (mixed)    | Dense tables + stat cards   |
| Actions      | FABs + bottom sheets        | Buttons + dropdowns       | Toolbar buttons + modals    |
| Forms        | Full-screen, one field/step | Multi-field, side-by-side | Dense forms, inline editing |
| Feedback     | Snackbars + dialogs         | Toast notifications       | Toast + status badges       |
| Loading      | Centered spinner            | Skeleton screens          | Progress bars + spinners    |
| Empty states | Illustrations + CTA         | Illustrations + guidance  | Minimal text + action link  |

---

_← Back to: [Master Blueprint](./00_MASTER_BLUEPRINT.md)_
