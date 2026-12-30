# Live Spacing, Gap & Layout Audit — `https://www.cloudflare.com/`

> **Audit Scope & Methodology:** Live rendered DOM inspection conducted on **2026-12-22** via headless Google Chrome (Playwright) using `getComputedStyle()`, `getBoundingClientRect()`, and full `document.styleSheets` extraction across **Desktop (`1440×900`)**, **Wide (`1600×900`)**, **Tablet (`1024×900`)**, and **Mobile (`390×844`)** viewports.
> **Audited URLs (all HTTP 200, 0px horizontal overflow, 20/20 readable stylesheets):**
> 1. `https://www.cloudflare.com/` (Homepage — *"Cloudflare: Build for the agent era"*)
> 2. `https://www.cloudflare.com/developer-platform/` (Product & Editorial Subpage)
> 3. `https://www.cloudflare.com/plans/` (Pricing & Feature Matrix Subpage)
>
> **Transparency & Provenance:** Every numeric value below is **directly extracted** from rendered DOM computed styles or CSS stylesheets unless explicitly tagged **[Inferred Pattern]**. Zero CAPTCHAs or bot challenges appeared. OneTrust consent CSS variables exist in stylesheets (`#onetrust-consent-sdk`), but no visible cookie banner rendered in the test session (`cookieBanner: null`). A screen-reader / hidden announcement string (*"Connect 2026"*) exists in initial DOM text but renders no visible bar above the header.

---

## 1. Architectural Spatial Philosophy **[Inferred Pattern from Empirical Data]**

Cloudflare's live 2026 marketing architecture (built on **Astro + Tailwind CSS v4 + Kumo UI**) achieves its calm, crisp, ultra-engineered feel through **five interlocking spatial mechanisms**:

1. **Dual-Tier Container Hierarchy (`1480px` Outer Shell + `1200px` Hairline Frame):** Full-bleed hero cards, header navigation, bottom CTA frames, and footer sit inside a `1480px` outer shell, while all mid-page content, comparison splits, pricing tables, and bento grids lock cleanly into a centered `1200px` architectural frame flanked by subtle vertical dashed rails and a faint dot-grid canvas.
2. **Strict 4px Atomic Scale (`--spacing: 0.25rem`) with Zero Arbitrary Drift:** Nearly every margin, padding, and gap snaps cleanly to multiples of `4px` (`4, 6, 8, 12, 16, 20, 24, 32, 40, 48, 56, 64, 80, 96, 112px`).
3. **High-Contrast Macro Breathing vs. Micro Tightness:** Sections breathe generously (`80px` standard, `112px` between major chapters on desktop), while related elements inside cards and button clusters stay remarkably tight (`4px–8px` bento gaps, `4px` pill-pair gaps, `0px–8px` title-to-body spacing, `0.99–1.0` display line-height). That contrast—**generous macro air + surgical micro density**—is why the page feels simultaneously spacious and engineered.
4. **Two Complementary Grid Idioms:**
   - **Architectural Hairline Grids (`gap: 0px` + `1px solid` shared borders + `border-radius: 0px` + corner registration squares)** for structured comparisons, 3-column value propositions, and pricing tiers.
   - **Tightly Gapped 8px Bento Grids (`gap: 8px` + `border-radius: 4px–8px`)** for asymmetric `8+4 / 4+8` 12-column showcases and `/plans/` tier cards.
5. **Scroll-Collapsing Header Chrome:** On scroll, the `72px` 3-column navigation bar collapses to a minimal `54px` (`1fr auto`) strip with only the brand mark and a single right-aligned pill CTA—freeing vertical reading space without layout jump.

---

## 2. Base Spacing Scale, CSS Custom Properties & Breakpoints

### Directly Extracted Root CSS Custom Properties (`:root` / Stylesheets)
- **Root Font Size:** `html { font-size: 16px }` (`1rem = 16px`).
- **Base Spacing Unit:** `--spacing: .25rem` (`4px`).
- **Extracted Container Tokens:**
  - `--container-xs: 20rem` (`320px`), `--container-sm: 24rem` (`384px`), `--container-md: 28rem` (`448px`), `--container-lg: 32rem` (`512px`), `--container-xl: 36rem` (`576px`), `--container-2xl: 42rem` (`672px`), `--container-3xl: 48rem` (`768px`), `--container-4xl: 56rem` (`896px`).
- **Extracted Radius Tokens:**
  - `--radius-xs: .125rem` (`2px`), `--radius-sm: .25rem` (`4px`), `--radius-md: .375rem` (`6px`), `--radius-lg: .5rem` (`8px`), `--radius-xl: .75rem` (`12px`), `--radius-2xl: 1rem` (`16px`), `--radius-3xl: 1.5rem` (`24px`), Pill `9999px` (computed `3.35544e+07px`).
- **Extracted Component Layout Vars:**
  - `--registrar-nav-h: 72px`, `--footer-theme-gap: 2px`, `--gap: .75rem` (`12px`), `--scroll-fade-width: 3rem` (`48px`).

### Directly Extracted Semantic Layout Rules (`.px-section` & `.gap-section`)
```css
/* Extracted verbatim from live _astro stylesheet */
.px-section {
  padding-inline: calc(var(--spacing) * 4); /* 16px (0px–1023px) */
}
@media (min-width: 48rem) { /* 768px */
  .px-section { padding-inline: calc(var(--spacing) * 4); } /* 16px */
}
@media (min-width: 64rem) { /* 1024px */
  .px-section { padding-inline: calc(var(--spacing) * 6); } /* 24px */
}
@media (min-width: 80rem) { /* 1280px */
  .px-section { padding-inline: calc(var(--spacing) * 8); } /* 32px */
}

.gap-section {
  gap: calc(var(--spacing) * 12); /* 48px (0px–1023px) */
}
@media (min-width: 64rem) { /* 1024px */
  .gap-section { gap: calc(var(--spacing) * 16); } /* 64px */
}
@media (min-width: 80rem) { /* 1280px */
  .gap-section { gap: calc(var(--spacing) * 20); } /* 80px */
}
```

### Breakpoints Observed in Live `@media` Rules
- **Core Grid Breakpoints:** `sm: 40rem (640px)`, `md: 48rem (768px)`, `lg: 64rem (1024px)`, `xl: 80rem (1280px)`, `2xl: 96rem (1536px)`.
- **Component-Specific Breakpoints:** `560px`, `860px`, `1200px`, `1920px`.

---

## 3. Page Shell: Navbar, Containers & Horizontal Gutters

| Shell Metric | Wide (`1600px`) | Desktop (`1440px`) | Tablet (`1024px`) | Mobile (`390px`) |
| --- | --- | --- | --- | --- |
| **Header Height (Expanded)** | `72px` | `72px` | `72px` | `54px` |
| **Header Height (Scrolled `.nav-collapsed`)** | `54px` | `54px` | `54px` | `54px` |
| **Header Max-Width** | `1480px` (`x: 60px`) | `1480px` (`w: 1440px`) | `1480px` (`w: 1024px`) | `100%` (`w: 390px`) |
| **Header `padding-inline`** | `20px` L / `4px` R | `20px` L / `12px` R | `20px` L / `12px` R | `8px` L / `8px` R |
| **Header Grid Layout** | `3-col` (`gap: 12px`) | `453.4px \| 477.3px \| 453.4px` (`gap: 12px`) | `3-col` (`gap: 12px`) | `flex` (`justify-between`) |
| **Collapsed Header Grid** | `1fr auto` (`px: 8px`) | `1fr auto` (`px: 8px`) | `1fr auto` (`px: 8px`) | `flex` (`px: 8px`) |
| **Hero/CTA Outer Frame Max-Width** | `1480px` | `1480px` (`1424px` rendered) | `1480px` (`1008px` rendered) | `100%` (`382px` card) |
| **Primary Content Frame Max-Width** | `1200px` | `1200px` | `1200px` (`976px–1024px`) | `100%` (`358px–390px`) |
| **Standard Section Horizontal Gutter (`.px-section`)** | `32px` | `32px` | `24px` | `16px` |
| **Hero Framed Card Outer Gutter** | `8px` | `8px` | `8px` | `4px` (`mx-1`) |

### Navigation Item & Utility Cluster Spacing (`1440px`)
- **Primary Nav Links (`Products`, `Solutions`, `Resources`, `Pricing`):**
  - Rendered size: `height: 36px`, `padding: 6px 12px`, `border-radius: 6px`, `font-size: 16px`, `font-weight: 500`.
  - Box-to-box gap: `0px` (hit targets touch seamlessly; visual spacing between adjacent labels is **`24px`** created by `12px + 12px` horizontal padding).
- **Right Utility Cluster (`Globe`, `Under attack?`, `Login`, `Contact sales`, `Search`):**
  - Outer flex container: `gap: 8px`; measured box-to-box gap between `Under attack?` -> `Login` -> `Contact sales` -> `Search`: **`4px`** (`gap-1`).
  - `Under attack?`: `h: 36px`, `padding: 6px 10px`, `border-radius: 6px`, icon-to-text `gap: 6px`.
  - `Login` / `Contact sales` pills: `h: 38px`, `padding: 6px 12px`, `border-radius: 9999px`, `1px solid` hairline border.
  - `Search Cloudflare` circular button: `38×38px`, `padding: 10px`, `border-radius: 9999px`.

---

## 4. Vertical Section Rhythm & Band Cadence

The homepage `<main>` wraps all sections in a single vertical flex stack (`.gap-section.flex.flex-col`). Sections themselves use **`padding-block: 0px`** (except Hero `padding-top: 72px` to clear the fixed header, and Bottom CTA `padding: 8px`). Vertical cadence is controlled almost entirely by the parent flex gap + targeted chapter offsets:

| Transition Type | Desktop (`1440px` / `1600px`) | Tablet (`1024px`) | Mobile (`390px`) | Measured Example |
| --- | --- | --- | --- | --- |
| **Hero Top Offset (Header Clearance)** | `72px` | `72px` | `56px` (`mt-14`) | Header -> Orange Hero Card |
| **Standard Inter-Section Gap (`.gap-section`)** | **`80px`** (`5rem`) | **`64px`** (`4rem`) | **`48px`** (`3rem`) | Hero -> Region: Earth; Heading Band -> Grid Band |
| **Major Chapter Inter-Section Gap** | **`112px`** (`7rem`) | **`96px`** (`6rem`) | **`96px`** (`6rem`) | Fortune 500 -> Why Choose; Comparison -> Pricing; Pricing -> Tailored |
| **Mobile Inter-Section Spacer Bands** | Hidden (`0px`) | Hidden (`0px`) | `88px` height (`+ 46–48px` gaps) | Animated subtle breathing spacers between mobile chapters |
| **Final CTA Band -> Footer** | `0px` (touches footer top border) | `0px` | `46px` + `88px` spacer | Build Without Boundaries -> Footer |

**Exact Desktop (`1440px`) Homepage Vertical Map (`total height: 7012px`):**
1. `[0]` Hero (`y: 0`, `h: 812px`; orange card `h: 720px`, `radius: 16px`) -> **`80px`**
2. `[1]` *Region: Earth* (`y: 892`, `h: 823.4px`) -> **`80px`**
3. `[2]` *Fortune 500* Social Proof (`y: 1795.4`, `h: 829.1px`) -> **`112px`**
4. `[3]` *Why choose Cloudflare* Header Band (`y: 2736.4`, `h: 119.0px`) -> **`80px`**
5. `[4]` Comparison Split Bento (`y: 2935.5`, `h: 500px`) -> **`112px`**
6. `[5]` *Pay only when your code runs* Header Band (`y: 3547.5`, `h: 95.0px`) -> **`80px`**
7. `[6]` Interactive Tabbed Pricing Matrix (`y: 3722.5`, `h: 709.0px`) -> **`112px`**
8. `[7]` *Tailored to your team* Header Band (`y: 4543.5`, `h: 111.0px`) -> **`80px`**
9. `[8]` 12-Col Asymmetric Bento Grid (`y: 4734.6`, `h: 754px`) -> **`80px`**
10. `[9]` *Build without boundaries* Final CTA Card (`y: 5568.6`, `h: 543.5px`) -> **`0px`**
11. `<footer>` (`y: 6112.1`, `h: 900px`).

---

## 5. Intra-Section Vertical Stack Spacing

| Section Context | Step 1 -> Step 2 | Step 2 -> Step 3 | Step 3 -> Step 4 | Notes |
| --- | --- | --- | --- | --- |
| **Homepage Hero** | `H1` -> Subtitle: **`40px`** | Subtitle -> Primary CTA: **`56px`** (`40px gap + 16px mt`) | — | Identical `40px / 56px` cadence across `1440px`, `1024px`, and `390px` |
| **Bottom CTA Band** | `H1` -> Subtitle: **`40px`** | Subtitle -> CTA Row: **`40px`** | Adjacent CTAs: **`4px`** desktop / **`8px`** mobile | Copy container `max-w: 896px`, `<p> max-w: 672px` |
| **Tight Feature Header (*Region: Earth*)** | `H2` -> Subtitle: **`16px`** | Header -> Visual (`420px` globe): **`0px`** | Visual -> 3-col Grid: **`0px`** (overlaps clean visual base) | Tight `16px` title-to-lead binds label to visual |
| **Airy Social Proof Header (*Fortune 500*)** | `H2` -> Subtitle: **`32px`** | Header -> Logo/Quote Module: **`40px`** | — | `32px` extra breath frames editorial stat headline |
| **`/plans/` Hero** | `H1` -> Subtitle: **`16px`** | Subtitle -> Pill Tab Bar: **`40px`** | Tab Bar -> 4-Col Pricing Grid: **`113.7px`** | Architectural top margin frames the pricing matrix |
| **`/developer-platform/` Split Hero** | Eyebrow/H1 -> Lead -> CTA stack: **`24px`** | Copy Col <-> Media Col: **`64px`** (`row-gap: 40px`) | Dual CTA Buttons: **`12px`** | `2-col` (`608px + 608px`) inside `1312px` container |

---

## 6. Grid & Card Anatomy

### Pattern A: Architectural Hairline Grids (`gap: 0px`, `1px solid` borders, `radius: 0px`)
Used whenever cards form a unified structural instrument panel, often punctuated by small hollow square corner registration marks at outer/inner grid intersections:

| Grid Component | Columns (D / T / M) | Gap | Card Padding (D / M) | Radius & Border | Internal Vertical Gaps |
| --- | --- | --- | --- | --- | --- |
| **Region: Earth 3-Col Value Props** (`max-w: 1200px`) | `3 / 3 / 1` (`399.3px` ea @1440) | `0px` | `32px` / `24px` | `0px`, `1px solid` outer + dividers | Icon -> Title: **`8px`**; Title -> Body: **`0px`** (optical `~4px` via line-height) |
| **Comparison Split** (*Fighting infra* vs *Shipping*) | `2 / 2 / 1` (`599px` ea @1440) | `0px` | `48px` / `48px` | `0px`, `1px solid` outer + center divider | Min-height `500px` desktop -> `800px` mobile |
| **Homepage 4-Col Pricing Matrix** (`max-w: 1200px`) | `4 / 4 / 1` (`299.5px` ea @1440) | `0px` | `32px` / `24px` | `0px`, `divide-x` -> `divide-y` | Flex column `gap: 24px` |
| **Homepage 3-Col & 2-Col Pricing** (`max-w: 1200px`) | `3` (`399.3px`) or `2` (`599px`) -> `1` | `0px` | `40px` / `24px` | `0px`, `divide-x` -> `divide-y` | Flex column `gap: 24px` (3-col) / `32px` (2-col); Title -> Body: `4px` |
| **Analyst & Use-Case Grid** (`/developer-platform/`) | `2 / 2 / 1` (`599px` ea; odd last item `1 / -1`) | `0px` | `32px–40px` | `0px`, `1px solid` shared borders | Logo/Icon -> Title: **`12px`**; Title -> Body: **`8px`**; Body -> Link: **`19.2px`** |

### Pattern B: Tightly Gapped Bento & Card Grids (`gap: 8px`)
Used for asymmetric feature showcases, standalone pricing cards, and nested data specs:

| Grid Component | Columns (D / T / M) | Col / Row Gap | Card Padding (D / M) | Radius & Border | Internal Vertical Gaps |
| --- | --- | --- | --- | --- | --- |
| **12-Col Asymmetric Bento** (*Tailored to your team*) | `12 / 12 / 1` (`92.7px` tracks @1440; `74px` @1024) | **`8px / 8px`** | **`32px`** (`p-8`; `0 32px 32px` when top visual bleeds) | **`4px`** (`rounded-sm`), `1px solid` | Fixed `373px` row height desktop (`auto` mobile); alternating `span 8` (`797.3px`) + `span 4` (`394.7px`) and `span 4` + `span 8`; Icon -> Title: **`8px`**; Title -> Body: **`8px`** |
| **`/plans/` 4-Col Pricing Cards** (`1158px` inside `12px`-padded frame) | `4 / 4 / 1` (`283.5px` ea @1440) | **`8px / 8px`** | **`20px`** (`sm:p-5`) / **`12px`** (`p-3`) | **`8px`** (`rounded-lg`), `1px solid` | Inner grid `gap: 16px` desktop / `12px` mobile (`grid-rows-[auto_auto_1fr]`); Title -> Desc: **`4px`** |
| **Nested Quota Micro-Cards** (Compute pricing) | `2 / 2 / 2` (`238px` -> `149px` mobile; full-row `span 2`) | **`8px / 8px`** | **`16px`** | **`4px`**, **`1px dashed`** border | Metric -> Label: **`4px`**; outer wrapper `pad: 12px 16px 16px 16px` |

### Pattern C: Spacious Editorial & Split Grids (`gap: 16px–64px`)
- **Split Feature + Diagram Panel (Homepage Pricing Top):** `2 cols` -> `1 col`, `gap: 32px`, padding `40px` desktop / `24px` mobile (`p-6 md:p-10`), copy right-gutter `24px`, `titleToBody: 8px`.
- **Inline 3-Col Feature List (`/developer-platform/`):** `max-w: 1080px`, `3 cols`, **`column-gap: 64px`**, **`row-gap: 48px`**, `iconToTitle: 16px`, `titleToBody: 8px`.
- **Testimonial Split (Homepage & Subpage):** `2 cols`, **`column-gap: 48px`** (homepage) / **`64px`** (subpage), **`row-gap: 24px–32px`**, collapsing to `16px` on mobile; copy stack `gap: 20px`.
- **Twin Promo CTA Cards (`/developer-platform/`):** `2 cols`, `gap: 16px`, `padding: 48px 24px`, `border-radius: 16px`, internal `gap: 24px`.

---

## 7. UI Primitives: Buttons, Pills, Tab Bars & Footer

### Buttons & Pills
| Primitive | Height | Padding (`T R B L`) | Border Radius | Font (`Size / LH / Weight`) | Internal Icon Gap | Adjacent Gap |
| --- | --- | --- | --- | --- | --- | --- |
| **Hero / CTA Primary Pill (Desktop)** | **`50px`** | `12px 24px 12px 24px` | `9999px` (pill) | `16px / 24px / 500` | `8px` | `4px` (home) / `12px` (subpage) |
| **Hero / CTA Primary Slab (Mobile `390px`)** | **`66px`** (`w: 100%`) | `20px 24px 20px 24px` | **`12px`** (`rounded-xl`) | `16px / 24px / 500` | `8px` | `8px` (vertical stack) |
| **Card CTA Pill (`/plans/`, subpages)** | **`42px`** | `8px 16px 8px 16px` | `9999px` | `16px / 24px / 500` | `2px–8px` | `12px` |
| **Header Utility Pill (`Login`, `Contact sales`)** | **`38px`** | `6px 12px 6px 12px` | `9999px` | `16px / 24px / 500` | `8px` | **`4px`** |
| **Filter Pill Chip (`Compute`, `AI`, etc.)** | **`35px`** | `6px 12px 6px 12px` | `9999px` | `14px / 21px / 500` | `6px` | **`6px`** |
| **Inline Media Control (`Pause`)** | **`30px`** | `6px 10px 6px 10px` | `9999px` | `16px / 24px / 500` | `6px` | — |

### Tab Bars & Segmented Controls
- **Floating Pill Segmented Control** (*Network & CDN | SASE / Zero Trust | Compute & Storage*; *Build | Store | Deliver*):
  - Outer capsule track: `height: 50px`, `padding: 4px`, `border-radius: 9999px`, `1px solid` hairline border.
  - Individual tab pill: `height: 40px`, `padding: 10px 14px` (or `0 14px` centered), `border-radius: 9999px`, `font-size: 16px`, **tab-to-tab gap: `4px`**.
  - **Mobile (`390px`) Collapse:** Replaces multi-tab capsule with a single dropdown selector pill (`height: 44px`, `padding: 6px 20px`, `gap: 12px`, `font-size: 14px`).
- **Inline Micro-Tabs** (Quota switcher: *Workers | Durable Objects | Workers KV*):
  - `gap: 16px`, `padding: 0px`, `height: 15.28px`, `font-size: 13px / 15.29px`, `border-radius: 4px`.
- **Customer Logo Tab Strip (`/developer-platform/`):**
  - `height: 76px`, `padding: 16px 12px`, `border-radius: 0px`.

### Footer Anatomy
- **Shell:** `max-width: 1480px`, outer `padding-inline: 1px`, inner `.px-section` `padding: 32px 32px 0 32px` (Desktop) -> `32px 24px 0 24px` (Tablet) -> `32px 16px 0 16px` (Mobile). Total desktop height `900px` (scroll-linked wordmark reveal).
- **Navigation Grid:** `4 columns` (`254px` ea @1440px, `219.5px` ea @1024px) with **`column-gap: 32px`**, **`row-gap: 32px`**. Each column stacks 2 category blocks vertically with **`gap-y: 40px`** (`lg:gap-y-10`). On Mobile (`390px`), collapses to `1` outer column containing **`2-column` paired sub-grids** (`162px + 162px`, `gap: 32px`).
- **Link Items:** `font-size: 16px`, `line-height: 16px`, `padding-block: 8px` -> **`32px` click/touch row height** (`0px` box gap; `16px` optical gap between adjacent link labels). Category heading -> first link: `0px` box gap (`8px` top link padding provides optical separation).
- **Theme Switcher:** `32×32px` circular buttons (`28×28px` mobile), `gap: 2px` (`--footer-theme-gap: 2px`), positioned `16px` below wordmark at `>=1280px`.
- **Bottom Legal Bar:** `margin-top: 16px`, `padding-bottom: 16px`, desktop flex-row `gap: 32px` -> mobile flex-col `gap: 12px`, legal links wrap with `row-gap: 8px`.

---

## 8. Typography Metrics Tied to Optical Spacing

- **Rendered Primary Font:** `"STK Bureau Sans", sans-serif` (CSS var fallback `--font-sans: "FT Kunst Grotesk", sans-serif`).
- **Monospace Font:** `--font-mono: "Apercu Mono Pro", monospace`.

| Role | CSS Token Reference | Desktop (`>=768px`) Size / LH (Ratio) | Mobile (`<768px`) Size / LH (Ratio) | Letter-Spacing | Weight | Optical Text Measure (`max-width`) |
| --- | --- | --- | --- | --- | --- | --- |
| **H1 Display** | `--type-h1-*` | **`56px / 55.44px`** (`0.99`) | **`40px / 39.6px`** (`0.99`) | `-0.025em` (`-1.4px` / `-1.0px`) | `500` (`600` mobile hero) | `1080px` (`~45–55ch` across 2 lines) |
| **H2 Display** | `--type-h2-*` | **`56px / 56px`** (`1.00`) | **`32px / 32px`** (`1.00`) | `-0.025em` (`-1.4px` / `-0.8px`) | `500` | `1080px` |
| **H2 Section** | `--type-h3-*` | **`48px / 48px`** (`1.00`) | **`32px / 32px`** (`1.00`) | `-0.025em` (`-1.2px` / `-0.8px`) | `500` | `870px` rendered (1–2 lines) |
| **H3 Quote / Large** | `--type-h4-*` | **`32px / 32px`** (`1.00`) | **`20.8px / 24.96px`** (`1.20`) | `-0.025em` (`-0.8px` / `-0.52px`) | `500` | `746px` desktop / `312px` mobile |
| **H3 Card Title** | `--type-h6-*` | **`18px / 21.6px`** (`1.20`) | **`18px / 21.6px`** (`1.20`) | `-0.025em` (`-0.45px`) | `500` | Card column width |
| **H4 Metric / Price** | `--type-h4-*` | **`32px / 32px`** (`1.00`) | **`32px / 32px`** (`1.00`) | `-0.025em` (`-0.8px`) | `500` | Compact numeric width |
| **Lead Subtitle** | `--type-h5-*` | **`19.2px / 23.04px`** (`1.20`) | **`20.8px / 24.96px`** (`1.20`) | `-0.025em` (`-0.48px` / `-0.52px`) | `400` | `672px–700px` (`458px–605px` rendered) |
| **Body Marketing `<p>`** | `--type-p-*` | **`16px / 19.2px`** (`1.20`) | **`16px / 19.2px`** (`1.20`) | `-0.0025em` (`-0.04px`) | `400` | `600px–672px` (or card col) |
| **Body Default** | `body` computed | **`16px / 24px`** (`1.50`) | **`16px / 24px`** (`1.50`) | `normal` (`0em`) | `400` | — |
| **Caption / `<small>`** | `--type-small-*` | **`14px / 16.1px`** (`1.15`) | **`14px / 16.1px`** (`1.15`) | `-0.01em` (`-0.14px`) | `400–500` | Short labels |
| **Micro UI / Badge** | `--text-sm` / `--text-xs` | `13px / 15.29px` & `12px / 16px` | `13px / 15.29px` & `12px / 16px` | `0em` | `400–500` | Inline tabs / badges |

> **Optical Spacing Takeaway:** Display headings use extraordinarily tight leading (`0.99–1.00`) paired with `-0.025em` tracking so multi-line headlines read as compact geometric blocks—making the `40px` gap below H1 and `80px–112px` gaps between sections visually exact without phantom line-box whitespace.

---

## 9. Exact Responsive Collapse Deltas (`1440px -> 1024px -> 390px`)

| Layout Property | Desktop (`1440px`) | Tablet (`1024px`) | Mobile (`390px`) | Delta Behavior |
| --- | --- | --- | --- | --- |
| **Header Height** | `72px` | `72px` (`0`) | `54px` (`-18px`) | Drops nav links to mobile drawer below `md`/`768px` |
| **Header Inline Padding** | `20px / 12px` | `20px / 12px` (`0`) | `8px / 8px` (`-12px / -4px`) | Tightens to flush mobile chrome |
| **Section Horizontal Gutter** | `32px` | `24px` (`-8px`) | `16px` (`-16px`) | Exact `.px-section` step-down (`8 -> 6 -> 4` units) |
| **Base Section Vertical Gap** | `80px` | `64px` (`-16px`) | `48px` (`-32px`) | Exact `.gap-section` step-down (`20 -> 16 -> 12` units) |
| **Major Chapter Gap** | `112px` | `96px` (`-16px`) | `96px` (`-16px`, + `88px` spacers) | Preserves chapter separation on tall mobile scroll |
| **Hero H1 Font Size** | `56px` | `56px` (`0`) | `40px` (`-16px`) | Collapses at `<768px` (`md`); weight bumps `500 -> 600` |
| **Section H2 Font Size** | `48px` / `56px` | `48px` / `56px` (`0`) | `32px` (`-16px / -24px`) | Uniform `2rem` mobile section scale |
| **Hero CTA Button** | `50px` H, pill (`9999px`), auto W | `50px` H, pill | **`66px` H**, **`12px` radius**, `100%` W | Transforms into full-width thumb-friendly slab |
| **Value-Prop Hairline Grid** | `3 cols`, `32px` pad | `3 cols`, `32px` pad | `1 col`, `24px` pad (`-8px`) | Horizontal dividers switch to vertical borders |
| **12-Col Bento Grid** | `12 cols`, `373px` rows, `8px` gap | `12 cols`, `373px` rows | `1 col`, `auto` (`~220px`), `8px` gap | Preserves `8px` gap; drops fixed row height below `lg` |
| **Pricing Cards (`/plans/`)** | `4 cols`, `20px` pad, `16px` inner gap | `4 cols`, `20px` pad | `1 col`, `12px` pad, `12px` inner gap | Keeps `8px` inter-card gap |
| **Split Feature Panel** | `2 cols`, `40px` pad | `2 cols`, `40px` pad | `1 col`, `24px` pad (`-16px`) | Keeps `32px` stack gap |
| **Segmented Pill Tabs** | `50px` H horizontal capsule (`4px` gap) | `50px` H horizontal capsule | `44px` H dropdown pill trigger | Prevents wrapping/truncation on narrow viewports |
| **Footer Nav Grid** | `4 cols` (`254px`, `32px` gap) | `4 cols` (`219.5px`, `32px` gap) | `2-col` paired sub-grids (`162px`, `32px` gap) | Prevents overly tall single-column link stack |

---

## 10. Visual Verification Checkpoints

Eight full-window screenshots were captured directly from live Chrome renders during the audit session to verify computed geometry across viewports (raw PNG captures are omitted from this public repository to keep the package lightweight and free of third-party site assets):
- `cf-home-desktop-hero.png` — Desktop `1440×900` hero shell, 72px header, 16px-radius orange frame, 40px/56px stack.
- `cf-home-desktop-region-grid.png` — Desktop `1440×900` *Region: Earth* section, collapsed 54px sticky header, 3-col hairline grid (`gap: 0`, `32px` pad).
- `cf-home-desktop-bento-grid.png` — Desktop `1440×900` *Tailored to your team* 12-col asymmetric `8+4 / 4+8` bento grid (`gap: 8px`, `373px` rows).
- `cf-home-desktop-mid-grid.png` — Desktop `1440×900` 2-col hairline comparison split with corner registration squares.
- `cf-home-desktop-footer.png` — Desktop `1440×900` 4-column footer grid (`32px` gap, `40px` category vertical rhythm, theme switcher).
- `cf-home-mobile-hero.png` — Mobile `390×844` hero with 54px header and 66px full-width `12px`-radius CTA slab.
- `cf-plans-desktop-hero.png` — Desktop `1440×900` `/plans/` hero, floating segmented pill tab bar, and 4-column pricing grid (`8px` gap).
- `cf-devplatform-desktop-grid.png` — Desktop `1440×900` `/developer-platform/` hairline analyst cards and *Build | Store | Deliver* pill tabs.
