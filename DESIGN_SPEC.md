# Design Spec Blueprint — Glen's Bakehouse (Bannerghatta Road, Bengaluru)

Derived from structural, typographic, chromatic, and motion analysis of **https://delice.ca/** and adapted into warm cream, beige, and chocolate-brown tones for **Glen's Bakehouse** (`23/1, Arekere, Opposite Mahindra Windchimes, Bannerghatta Road, Bengaluru`).

---

## 1. Layout, Grid & Section Cadence
- **Container**: `.o-container` — `max-width: 120rem` (1920px), side gutters `clamp(20px, 20.73px + 3.005vw, 4rem)`.
- **Grid System**: 12-column CSS Grid (`.o-grid.-cols-12`) with explicit column span helpers (`u-gc-1/6`, `u-gc-7/13`, `u-gc-1/11`, `u-gc-3/11`) collapsing to 1 column at `1024px` (`@laptop`) and `768px` (`@tablet`).
- **Header & Navigation Behavior**:
  - **2-Tier Fixed Editorial Header** (`.c-header`):
    - *Top Announcement Banner* (`height: 4rem`, collapses on scroll): Rotating 6-item daily bakehouse specials ticker on the left + store hours badge on the right, separated by `.c-double-rule` (two 1px borders spaced `0.25rem`).
    - *Main Navigation Bar* (`height: clamp(64px, 47.1px + 4.51vw, 7rem)`): 3-zone split symmetry — Left links (`Home`, `Menu`), Center custom wordmark (`Glen's Bakehouse`), Right links (`About Us`, `Gallery`, `Contact Us`).
    - *Scroll State*: Transparent over the hero at scroll `y = 0`; smoothly translates the top banner out (`translate3d(0, calc(var(--header-banner-height) * -1), 0)`) and adopts a warm cream solid canvas (`#F7F0E4`) with `1px` cocoa border on scroll; hides on downward scroll past 240px and reveals immediately on upward scroll.
  - **Floating Bottom Action Bar & Slide-Up Sheet** (`.c-nav`): Centered bottom bar with two rectangular buttons (`Visit Bannerghatta Rd` + `Explore Menu` / `Directions`) opening a dark chocolate slide-up info sheet with live IST open/closed status (`9:00 AM – 12:30 AM`), address, phone, and Google Maps link.
- **Homepage Section Order**:
  1. Hero (`.c-hero`) — Split editorial typography & flowing SVG calligraphy curves + full-bleed bakehouse interior photo with interactive cursor canvas ripple.
  2. Menu Callout & Floating Circular Gallery (`.o-section.-primary-500`) — Centered display heading (*"A Bake for Every Craving"*), 4 circular parallax food photos, organic curved SVG shapes.
  3. Bestsellers Sticky Showcase (`.c-promotions`) — Sticky viewport with expanding circular color backsplashes as user scrolls through 6 signature bakes, plus mobile/tablet carousel controls.
  4. Craft & Rating Statistics (`.c-statistics`) — Staggered organic layout of 2 circular photos and 4 double-ring `.c-stamp` badges (`4.3★`, `15+`, `9AM–12:30`, `100%`).
  5. Bestsellers & Café Highlights Carousel (`.c-events`) — 3-column bordered cards with centered serif titles, category kickers, `416/280` photos, and 2-column hairline pricing footers.
  6. Cozy Spaces & Gallery Spotlight (`.o-section.-secondary-700`) — Asymmetric dark-espresso section with parallax evening ambience photo and curved cream SVG shapes.
  7. Guest Reviews & Signature Pairings Accordion (`.c-job-offers` pattern) — Sticky square bakehouse photo + floating stamp on left; expandable editorial accordion of guest reviews & signature pairings on right.
  8. About Us Heritage Story (`.o-section.-primary-900`) — Horizontal header + wide parallax photo (`1104/700`) overlapped by a circular inset coffee photo (`1:1`).
  9. Visit & Contact Divider (`.o-section.-divider`) — 12-col split with primary/secondary CTA buttons and italic editorial quote.
  10. 2-Column Bold Action Tiles (`.o-grid.-cols-2`) — Full-bleed split tiles (`Browse Full Menu` & `Visit Bannerghatta Rd`) with circular food medallions and curved SVG text rings.
  11. Footer (`.c-footer`) — 7-day interactive hours carousel + 3-column bordered contact meta + 2-column navigation + social icons + stamp emblem.

---

## 2. Typography
- **Display & Headings**: `Cormorant Garamond` (SemiBold 600 / Bold 700, `line-height: 1.0`, `letter-spacing: -0.01em`) — closest free Google Font to `Ivy Mode`.
- **Editorial Italic Subtitles**: `Cormorant Garamond` Italic (Regular 400 / Medium 500, `line-height: 1.25`) — mirrors `Miller Banner Italic`.
- **Body & UI Labels**: `Plus Jakarta Sans` (Regular 400 / Medium 500, `line-height: 1.5`) — warm, humanist geometric sans mirroring `Filson Soft`.
- **Scale**:
  - `-display-medium`: `clamp(40px, 25.9px + 3.76vw, 5rem)` (80px max)
  - `-display-small`: `clamp(40px, 31.5px + 2.25vw, 4rem)` (64px max)
  - `-headline-large`: `clamp(32px, 26.4px + 1.50vw, 3rem)` (48px max)
  - `-headline-small`: `clamp(24px, 21.2px + 0.75vw, 2rem)` (32px max)
  - `-title-small`: `clamp(20px, 18.6px + 0.38vw, 1.5rem)` (24px max italic)
  - `-body-medium`: `16px / 1.5`, `-body-small`: `14px / 1.45`
  - `-label-medium`: `14px` uppercase, `font-weight: 500`, `letter-spacing: 0.06em`
  - `-label-small`: `11px` uppercase, `font-weight: 500`, `letter-spacing: 0.08em`

---

## 3. Color Palette (Warm Cream, Beige & Chocolate-Brown)
- `--neutral-300` (Main Canvas): `#F7F0E4` (Warm Cream)
- `--neutral-100` (Light Surface): `#FFFBF5` (Ivory Cream)
- `--beige-200` (Secondary Surface): `#EFE4D2` (Soft Biscuit Beige)
- `--primary-300` (Soft Accent Surface): `#E8D5BE` (Toasted Almond)
- `--primary-500` (Primary Accent): `#5C3422` (Roasted Cocoa)
- `--primary-900` (Deep Chocolate): `#361E14` (Dark Chocolate)
- `--secondary-500` (Warm Tan): `#8C5A3C` (Caramel Chestnut)
- `--secondary-700` (Deep Roast): `#24140D` (Espresso Bean)
- `--orange-500` (Honey Amber): `#A6754B`
- `--sage-500` (Cardamom Sage): `#5A6648`
- `--mocha-500` (Dusty Mocha): `#4A332D`

---

## 4. Imagery Style
- Soft morning & golden-hour editorial photography in warm cream, linen, walnut wood, and rich cocoa hues.
- Mix of circular (`border-radius: 50%`, `aspect-ratio: 1`) medallions and crisp rectangular (`border-radius: 0`, `416/280`, `1104/700`, `4/3`) frames with zero drop-shadow clutter and subtle `scale(1.04)` hover zoom.

---

## 5. Animations & Interactions
- **Button Curtain Fill**: `clip-path: inset(0)` -> `inset(100% 0 0)` hover reveal in `0.4s cubic-bezier(.23,1,.32,1)`.
- **Nav Link Underline**: `clip-path: inset(0 50%)` -> `inset(0)` in `0.4s cubic-bezier(.215,.61,.355,1)`.
- **Scroll Reveals**: `IntersectionObserver` triggering masked line rise (`transform: translateY(100%)` -> `0`), `fade-up`, and `zoom-out` with `0.1s` stagger.
- **Parallax & Sticky Backsplash**: `requestAnimationFrame` driven vertical parallax (`[data-parallax-speed]`) and circular backdrop scale reveal (`[data-module="promotions"]`).
- **Hero Canvas Bulge**: Subtle warm lens highlight & ripple on mousemove over hero photograph.

---

## 6. Responsive Breakpoints
- `> 1200px`: Full 12-col editorial spread, 3-col cards, sticky vertical scroll promotions, full top banner + floating bottom bar.
- `<= 1024px` (`@laptop`): 1-col splits, hamburger menu drawer, compact sticky header.
- `<= 768px` (`@tablet`): Stacked callout circles, horizontal swipeable bestsellers track with Prev/Next controls, single-col cards, stacked footer meta cells, mobile sticky bar height strictly `<= 15vh`.
