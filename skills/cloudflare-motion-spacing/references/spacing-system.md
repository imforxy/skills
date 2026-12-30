# Cloudflare Spacing, Gap & Layout Reference System

> **Empirical Provenance:** Every token, container width, gap, padding, border-radius, optical typography metric, and responsive breakpoint delta in this reference is traced directly to live Chrome DOM computed-style and stylesheet measurements of `https://www.cloudflare.com/`, `/developer-platform/`, and `/plans/` across `1600px`, `1440px`, `1024px`, and `390px` viewports (`research/spacing-audit.md` and `research/spacing-tokens.json`).
>
> **Brand-Agnostic Architecture:** This system governs **spatial geometry, rhythm, density contrast, and optical typography**—never brand colors. Apply it to any color palette, light or dark surface, and frontend stack.

---

## 1. The Five Spatial Mechanisms Behind the "Spacious Yet Engineered" Feel

1. **Dual-Tier Container Hierarchy (`1480px` Outer Shell + `1200px` Content Frame):** Header, framed hero/CTA cards, and footer span up to `1480px`, while all mid-page content, comparison panels, pricing matrices, and bento grids lock cleanly into a centered `1200px` architectural frame.
2. **Strict 4px Atomic Scale (`--cf-unit: 0.25rem`):** Every margin, padding, and gap snaps to multiples of `4px` (plus surgical `2px`/`6px`/`10px`/`14px` micro-steps on controls). Zero arbitrary pixel drift.
3. **High-Contrast Macro Air vs. Micro Tightness:** Sections breathe generously (`80px` standard, `112px` between major chapters on desktop), while elements inside cards and control clusters stay tight (`8px` bento gaps, `4px` pill-pair gaps, `0px–8px` title-to-body spacing, `0.99–1.0` display line-height).
4. **Two Complementary Grid Idioms:**
   - **Architectural Hairline Grids (`gap: 0px` + `1px solid` shared borders + `radius: 0px` + corner registration marks)** for unified structural comparisons, value propositions, and pricing matrices.
   - **Tightly Gapped Bento & Card Grids (`gap: 8px` + `radius: 4px–8px`)** for asymmetric `8+4 / 4+8` 12-column feature showcases and standalone pricing cards.
5. **Scroll-Collapsing Header Chrome:** On scroll, the `72px` 3-column desktop header collapses into a `54px` (`1fr auto`) floating strip with only the brand mark and a compact right-aligned CTA pill—reclaiming vertical reading space with zero layout jump.

---

## 2. Base Spacing Scale, Breakpoints & Containers

### 2.1 Atomic Spacing Scale (`1rem = 16px`, `--spacing: 0.25rem`)

| Token (`cloudflare-motion-spacing.css`) | Tailwind v4 Equivalent | `rem` | `px` | Primary Architectural Usage |
| --- | --- | --- | --- | --- |
| `--cf-space-0-5` | `0.5` | `0.125rem` | `2px` | Footer theme-switcher button gap (`--footer-theme-gap`) |
| `--cf-space-1` | `1` | `0.25rem` | `4px` | Pill pair gap, tab-to-tab gap, track padding, title->desc gap, mobile hero outer gutter |
| `--cf-space-1-5` | `1.5` | `0.375rem` | `6px` | Filter chip gap, nav/utility pill vertical padding, icon-to-text gap in compact buttons |
| `--cf-space-2` | `2` | `0.5rem` | `8px` | **Signature bento/card grid gap**, icon->title, title->body, mobile CTA stack gap, desktop hero card gutter, footer link vertical padding |
| `--cf-space-2-5` | `2.5` | `0.625rem` | `10px` | Tab pill vertical padding, circular icon button padding, compact utility link horizontal padding |
| `--cf-space-3` | `3` | `0.75rem` | `12px` | Header 3-col gap, hero CTA vertical padding, nav link horizontal padding, editorial button pair gap, mobile card padding |
| `--cf-space-3-5` | `3.5` | `0.875rem` | `14px` | Segmented tab pill horizontal padding |
| `--cf-space-4` | `4` | `1rem` | `16px` | Mobile `.px-section`, tight section `H2 -> subtitle`, nested micro-card padding, inline micro-tab gap, card CTA horizontal padding |
| `--cf-space-5` | `5` | `1.25rem` | `20px` | Desktop pricing card padding (`/plans/`), mobile hero CTA vertical padding, desktop header left padding, testimonial copy stack gap |
| `--cf-space-6` | `6` | `1.5rem` | `24px` | Tablet `.px-section`, hero CTA horizontal padding, mobile hairline/split card padding, pricing cell internal stack gap, split hero copy gap |
| `--cf-space-8` | `8` | `2rem` | `32px` | **Desktop `.px-section`**, hairline/bento card padding, airy `H2 -> subtitle`, split diagram gap, footer grid column & row gap, major chapter `+32px` increment |
| `--cf-space-10` | `10` | `2.5rem` | `40px` | **Hero `H1 -> subtitle`**, bottom CTA stack gaps, airy header -> module gap, split panel padding, 3-col pricing padding, footer stacked category gap |
| `--cf-space-12` | `12` | `3rem` | `48px` | **Mobile `.gap-section`**, comparison split padding, editorial 3-col row gap, homepage testimonial column gap |
| `--cf-space-14` | `14` | `3.5rem` | `56px` | **Hero `subtitle -> primary CTA`** (`40px + 16px`), mobile hero top offset |
| `--cf-space-16` | `16` | `4rem` | `64px` | **Tablet `.gap-section`**, subpage split hero & editorial 3-col column gap |
| `--cf-space-20` | `20` | `5rem` | `80px` | **Desktop `.gap-section` standard inter-section gap** |
| `--cf-space-24` | `24` | `6rem` | `96px` | **Tablet & Mobile major chapter transition gap** |
| `--cf-space-28` | `28` | `7rem` | `112px` | **Desktop major chapter transition gap** (`80px + 32px`) |

### 2.2 Breakpoints

| Name | Min-Width (`rem` / `px`) | Spatial Behavior Change |
| --- | --- | --- |
| Base (Mobile) | `0px` (`390px` ref) | `54px` header, `16px` gutter, `48px` section gap, `1-col` grids, `66px` full-width `12px`-radius hero CTA slab, `44px` tab dropdown, `2-col` footer subgrids |
| `sm` | `40rem` (`640px`) | Pricing cards step padding `12px -> 20px` |
| `md` | `48rem` (`768px`) | Display typography steps up (`H1 40->56px`, `H2 32->48/56px`), desktop header (`72px`) & horizontal segmented pill tabs activate, split panels expand padding `24px -> 40px` |
| `lg` | `64rem` (`1024px`) | `.px-section: 24px`, `.gap-section: 64px`, `12-col` bento row height locks to `373px`, footer expands to `4` columns |
| `xl` | `80rem` (`1280px`) | `.px-section: 32px`, `.gap-section: 80px`, major chapter gap reaches `112px` |
| `2xl` | `96rem` (`1536px`) | Outer `1480px` shell centers with symmetrical viewport rails |

### 2.3 Container & Optical Measure Hierarchy

| Token | Width (`px` / `rem`) | Role |
| --- | --- | --- |
| `--cf-shell-max` | `1480px` (`92.5rem`) | Header grid, framed hero card, framed bottom CTA card, footer |
| `--cf-split-max` | `1312px` (`82rem`) | Two-column editorial split heroes (`608px + 608px + 64px` gap) |
| `--cf-frame-max` | `1200px` (`75rem`) | Centered architectural hairline frame, value-prop grids, pricing matrices, 12-col bento grid |
| `--cf-heading-max` | `1080px` (`67.5rem`) | Centered display `H1`/`H2` max measure and inline 3-col editorial feature grid |
| `--cf-cta-max` | `896px` (`56rem`, `--container-4xl`) | Bottom CTA copy container |
| `--cf-measure-lead` | `700px` (`43.75rem`) | Lead subtitle max-width (rendered `458px–605px`) |
| `--cf-measure-body` | `672px` (`42rem`, `--container-2xl`) | Marketing `<p>` & CTA body max-width (`600px` on plans subhead) |

### 2.4 Border-Radius Scale

| Token | Value (`rem` / `px`) | Assigned Component Family |
| --- | --- | --- |
| `--cf-radius-none` | `0px` | Architectural hairline grid cells, comparison splits, homepage pricing cells, customer logo tab strips |
| `--cf-radius-xs` | `0.125rem` (`2px`) | Micro indicators, corner markers |
| `--cf-radius-sm` | `0.25rem` (`4px`) | **12-col bento cards**, nested dashed quota micro-cards, inline micro-tabs |
| `--cf-radius-md` | `0.375rem` (`6px`) | Primary nav links (`36px` H), compact nav utility links |
| `--cf-radius-lg` | `0.5rem` (`8px`) | Standalone `/plans/` pricing cards |
| `--cf-radius-xl` | `0.75rem` (`12px`) | **Mobile (`390px`) full-width Hero/CTA button slab**, mega-menu shells |
| `--cf-radius-2xl` | `1rem` (`16px`) | **Framed Hero card**, **Framed Bottom CTA band**, twin promo CTA cards |
| `--cf-radius-3xl` | `1.5rem` (`24px`) | Large floating overlays / sheets |
| `--cf-radius-pill` | `9999px` | Desktop primary/secondary/utility/card CTA buttons, segmented tab track & pills, filter chips, media pause controls |

---

## 3. Page Shell, Section Rhythm & Intra-Section Stacks

### 3.1 Master Page Stack Architecture

Never stuff arbitrary `padding-block: 96px` into every individual section. Wrap all page sections inside a single vertical flex stack (`.cf-page-stack`, matching live `.gap-section.flex.flex-col`) where sections keep `padding-block: 0px` and the parent container enforces a uniform mathematical cadence:

```css
.cf-page-stack {
  display: flex;
  flex-direction: column;
  gap: var(--cf-section-gap); /* 48px -> 64px @1024px -> 80px @1280px */
}
/* Major thematic chapter shift: adds +32px on desktop/tablet (112px / 96px), +48px on mobile (96px) */
.cf-chapter-break {
  margin-block-start: calc(var(--cf-chapter-gap) - var(--cf-section-gap));
}
```

### 3.2 Intra-Section Vertical Stack Blueprints

| Context | Step 1 -> Step 2 | Step 2 -> Step 3 | Step 3 -> Step 4 |
| --- | --- | --- | --- |
| **Framed Hero** | `H1` -> Subtitle: **`40px`** | Subtitle -> Primary CTA: **`56px`** (`40px + 16px`) | — *(identical across Desktop/Tablet/Mobile)* |
| **Bottom Framed CTA** | `H2` -> Subtitle: **`40px`** | Subtitle -> CTA Group: **`40px`** | Adjacent buttons: **`4px`** desktop / **`8px`** mobile |
| **Tight Feature Header** | `H2` -> Subtitle: **`16px`** | Header -> Visual: **`0px`** | Visual -> Hairline Grid: **`0px`** |
| **Airy Editorial Header** | `H2` -> Subtitle: **`32px`** | Header -> Module: **`40px`** | — |
| **Pricing / Plans Hero** | `H1` -> Subtitle: **`16px`** | Subtitle -> Pill Tab Bar: **`40px`** | Tab Bar -> Pricing Grid: **`112px`** (live `113.7px`) |
| **Split Product Hero** | Copy Stack (`Eyebrow/H1/Lead/CTA`): **`24px`** | Copy Col <-> Media Col: **`64px`** (`row-gap: 40px`) | Dual CTA buttons: **`12px`** |

---

## 4. Grid & Component Spacing Blueprints

### 4.1 Pattern A: Architectural Hairline Grids (`gap: 0px`, `1px solid`, `radius: 0px`)

| Component | Cols (D / T / M) | Gap | Cell Padding (D / M) | Internal Vertical Gaps |
| --- | --- | --- | --- | --- |
| **3-Col Value Props** (`1200px`) | `3 / 3 / 1` | `0px` | `32px` / `24px` | Icon -> Title: **`8px`**; Title -> Body: **`0px`** *(optical `~4px` via `1.2` LH)* |
| **2-Col Comparison Split** (`1200px`) | `2 / 2 / 1` | `0px` | `48px` / `48px` | Min-height `500px` desktop -> `800px` mobile |
| **4-Col Pricing Matrix** (`1200px`) | `4 / 4 / 1` | `0px` | `32px` / `24px` | Flex column stack `gap: 24px` |
| **3-Col / 2-Col Matrix** (`1200px`) | `3` or `2` -> `1` | `0px` | `40px` / `24px` | Stack `gap: 24px` (3-col) / `32px` (2-col); Title -> Body: `4px` |
| **2-Col Use-Case / Analyst** (`1200px`) | `2 / 2 / 1` | `0px` | `32px–40px` / `24px` | Icon -> Title: **`12px`**; Title -> Body: **`8px`**; Body -> Link: **`19.2px`**; odd last item `grid-column: 1 / -1` |

### 4.2 Pattern B: Tightly Gapped Bento & Card Grids (`gap: 8px`)

| Component | Cols (D / T / M) | Gap | Card Padding (D / M) | Radius & Border | Internal Geometry |
| --- | --- | --- | --- | --- | --- |
| **12-Col Asymmetric Bento** (`1200px`) | `12 / 12 / 1` | `8px / 8px` | `32px` | `4px` (`--cf-radius-sm`), `1px solid` | Alternating `span 8 + span 4` and `span 4 + span 8`; fixed `373px` row height `>=1024px` (`auto` mobile); Icon -> Title: `8px`; Title -> Body: `8px` |
| **4-Col Standalone Cards** (`1200px`) | `4 / 4 / 1` | `8px / 8px` | `20px` / `12px` | `8px` (`--cf-radius-lg`), `1px solid` | Inner grid `gap: 16px` desktop / `12px` mobile; Title -> Desc: `4px`; outer frame pad `12px` |
| **Nested Quota Micro-Cards** | `2 / 2 / 2` | `8px / 8px` | `16px` | `4px`, `1px dashed` | Metric -> Label: `4px` |

### 4.3 Pattern C: Spacious Editorial & Split Grids

- **Split Feature + Diagram Panel:** `2 -> 1` cols, `gap: 32px`, container padding `40px` desktop -> `24px` mobile, copy right gutter `24px`, `title -> body: 8px`.
- **Inline 3-Col Feature List (`1080px`):** `3 -> 1` cols, **`column-gap: 64px`**, **`row-gap: 48px`**, `icon -> title: 16px`, `title -> body: 8px`.
- **Testimonial Split:** `2 -> 1` cols, **`column-gap: 48px`** (compact) / **`64px`** (editorial) -> **`16px`** mobile, `row-gap: 24px–32px`, copy stack `gap: 20px`.
- **Twin Promo CTA Cards:** `2 -> 1` cols, `gap: 16px`, padding `48px 24px`, `radius: 16px`, internal `gap: 24px`.

### 4.4 UI Primitives: Buttons, Segmented Tabs & Footer

| Primitive | Height | Padding (`T R B L`) | Radius | Font (`Size / LH / Wt`) | Icon Gap | Adjacent Gap |
| --- | --- | --- | --- | --- | --- | --- |
| **Hero / CTA Primary Pill (Desktop)** | `50px` | `12px 24px` | `9999px` | `16px / 24px / 500` | `8px` | `4px` (compact) / `12px` (editorial) |
| **Hero / CTA Primary Slab (Mobile)** | `66px` (`100%` W) | `20px 24px` | `12px` | `16px / 24px / 500` | `8px` | `8px` (stacked) |
| **Card CTA Pill** | `42px` | `8px 16px` | `9999px` | `16px / 24px / 500` | `8px` | `12px` |
| **Header Utility Pill** | `38px` | `6px 12px` | `9999px` | `16px / 24px / 500` | `8px` | `4px` |
| **Nav Link Trigger** | `36px` | `6px 12px` | `6px` | `16px / 24px / 500` | `6px` | `0px` box (`24px` optical) |
| **Filter Pill Chip** | `35px` | `6px 12px` | `9999px` | `14px / 21px / 500` | `6px` | `6px` |
| **Inline Media Control (`Pause`)** | `30px` | `6px 10px` | `9999px` | `16px / 24px / 500` | `6px` | — |
| **Segmented Pill Tab Track** | `50px` (tab `40px`) | track `4px` / tab `10px 14px` | `9999px` | `16px / 20px / 500` | — | `4px` (`44px` dropdown pill mobile) |

**Footer Grid:** `max-width: 1480px`, inner top padding `32px`, horizontal padding matches `.px-section` (`32 / 24 / 16px`). `4` equal columns with `32px` column & row gap (`40px` vertical gap between stacked category blocks inside a column). Collapses on mobile (`<1024px`) to `2-column` paired subgrids (`32px` gap). Link items use `16px / 16px` + `padding-block: 8px` = **`32px` click row height** (`0px` box gap / `16px` optical gap). Theme buttons are `32×32px` desktop / `28×28px` mobile with `2px` gap. Legal bottom bar has `16px` top margin & bottom padding, `32px` desktop gap -> `12px` mobile gap (`8px` wrapped row gap).

---

## 5. Typography Metrics Tied to Optical Spacing

Display headlines use ultra-tight leading (`0.99–1.00`) paired with `-0.025em` tracking so multi-line headlines read as clean geometric blocks—preventing phantom line-box half-leading from distorting your `16px`, `32px`, `40px`, and `80px` vertical gaps.

| Role | Desktop (`>=768px`) Size / LH (Ratio) | Mobile (`<768px`) Size / LH (Ratio) | Tracking | Weight | Max Measure |
| --- | --- | --- | --- | --- | --- |
| **H1 Display** | `56px / 55.44px` (`0.99`) | `40px / 39.6px` (`0.99`) | `-0.025em` | `500` (`600` mobile) | `1080px` |
| **H2 Display** | `56px / 56px` (`1.00`) | `32px / 32px` (`1.00`) | `-0.025em` | `500` | `1080px` |
| **H2 Section** | `48px / 48px` (`1.00`) | `32px / 32px` (`1.00`) | `-0.025em` | `500` | `870px` |
| **H3 Quote / Metric** | `32px / 32px` (`1.00`) | `20.8px / 24.96px` (`1.20`) | `-0.025em` | `500` | `746px` / `312px` |
| **H3 Card Title** | `18px / 21.6px` (`1.20`) | `18px / 21.6px` (`1.20`) | `-0.025em` | `500` | Column width |
| **Lead Subtitle** | `19.2px / 23.04px` (`1.20`) | `20.8px / 24.96px` (`1.20`) | `-0.025em` | `400` | `700px` |
| **Marketing `<p>`** | `16px / 19.2px` (`1.20`) | `16px / 19.2px` (`1.20`) | `-0.0025em` | `400` | `672px` |
| **Body Default** | `16px / 24px` (`1.50`) | `16px / 24px` (`1.50`) | `0` | `400` | — |
| **Caption `<small>`** | `14px / 16.1px` (`1.15`) | `14px / 16.1px` (`1.15`) | `-0.01em` | `400–500` | Short labels |
| **Micro UI** | `13px / 15.29px` & `12px / 16px` | Same | `0` | `400–500` | Tabs / badges |

---

## 6. Responsive Collapse Matrix (`1440px -> 1024px -> 390px`)

| Layout Property | Desktop (`>=1280px`) | Tablet (`1024px`) | Mobile (`390px`) |
| --- | --- | --- | --- |
| **Header Height** | `72px` (`54px` scrolled) | `72px` (`54px` scrolled) | `54px` |
| **Header Inline Padding** | `20px L / 12px R` | `20px L / 12px R` | `8px L / 8px R` |
| **Section Gutter (`.cf-px-section`)** | `32px` | `24px` (`-8px`) | `16px` (`-16px`) |
| **Base Section Gap (`.cf-page-stack`)** | `80px` | `64px` (`-16px`) | `48px` (`-32px`) |
| **Major Chapter Gap** | `112px` | `96px` (`-16px`) | `96px` (`-16px`) |
| **Hero Card Outer Gutter** | `8px` | `8px` | `4px` |
| **Hero CTA Button** | `50px` H, `9999px` pill, auto W | `50px` H, pill | **`66px` H, `12px` radius, `100%` W** |
| **Hairline Grid Padding** | `32px` (`40px` 3-col pricing) | `32px` | `24px` (`1 col`) |
| **12-Col Bento Grid** | `12 cols`, `373px` row H, `8px` gap | `12 cols`, `373px` row H | `1 col`, `auto` H, `8px` gap |
| **4-Col Pricing Cards** | `4 cols`, `20px` pad, `16px` inner gap | `4 cols`, `20px` pad | `1 col`, `12px` pad, `12px` inner gap |
| **Segmented Pill Tabs** | `50px` horizontal capsule (`4px` gap) | `50px` horizontal capsule | `44px` dropdown selector pill |
| **Footer Nav Grid** | `4 cols` (`32px` gap, `40px` cat Y) | `4 cols` (`32px` gap) | `2-col` paired subgrids (`32px` gap) |

---

## 7. Tailwind CSS v4 Mapping Snippet

Drop this into any Tailwind v4 project's `@theme` block to adopt the exact Cloudflare spacing & container grammar while keeping your own brand palette:

```css
@theme {
  --spacing: 0.25rem; /* 4px atomic base */
  --radius-xs: 0.125rem;
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;
  --radius-2xl: 1rem;
  --radius-3xl: 1.5rem;
}

@utility px-section {
  padding-inline: calc(var(--spacing) * 4);
  @media (min-width: 64rem) { padding-inline: calc(var(--spacing) * 6); }
  @media (min-width: 80rem) { padding-inline: calc(var(--spacing) * 8); }
}

@utility gap-section {
  gap: calc(var(--spacing) * 12);
  @media (min-width: 64rem) { gap: calc(var(--spacing) * 16); }
  @media (min-width: 80rem) { gap: calc(var(--spacing) * 20); }
}
```
