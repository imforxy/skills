---
name: cloudflare-motion-spacing
description: >-
  Universal spacing, gap rhythm, and smooth motion design system distilled empirically from live
  cloudflare.com measurements. Applies Cloudflare's dual-container geometry (1480px shell + 1200px
  hairline frame), 4px atomic spacing scale, macro-air vs. micro-density rhythm, architectural
  hairline and 8px asymmetric bento grids, global Expo-Out easing (cubic-bezier(0.19, 1, 0.22, 1)),
  350ms clip-path spatial glide, tactile 160ms button press physics, and zero-reflow micro-interactions
  to ANY website, brand color palette, industry, or frontend stack (plain CSS, Tailwind, React/Next.js,
  Vue). Use whenever the user asks for Cloudflare-like smoothness, spacious layout rhythm, clean
  grid/gap proportions, refined easing curves, or modern SaaS/developer-tool motion craft without
  locking into Cloudflare branding.
---

# Cloudflare Motion & Spacing System

Engineer any website—regardless of industry, brand palette, or frontend framework—with the unmistakable spatial calm and fluid responsiveness of **cloudflare.com**: **generous macro breathing room paired with surgical micro density**, driven by **Expo-Out (`cubic-bezier(0.19, 1, 0.22, 1)`)** and **Spatial-Glide (`cubic-bezier(0.32, 0.72, 0, 1)`)** GPU-composited motion.

> **Strict Brand-Color Agnosticism:** Never apply Cloudflare orange (`#f6821f` / `#ff6633`) or Cloudflare branding unless the user explicitly asks for it. Keep the target project's own brand colors, typography family, and voice while importing only the **spatial geometry, gap rhythm, optical leading, and motion physics**.

---

## Core Philosophy

1. **Macro Air + Micro Tightness:** Sections breathe generously (`80px` standard, `112px` between major chapters on desktop), while related elements inside cards and controls stay razor-tight (`8px` bento gaps, `4px` adjacent pill gaps, `0px–8px` title-to-body spacing, `0.99–1.0` display line-height).
2. **Dual-Tier Container Hierarchy:** Full-bleed chrome (header, framed hero/CTA cards, footer) spans up to **`1480px`**, while mid-page content, comparison splits, pricing matrices, and asymmetric bento grids lock inside a centered **`1200px`** architectural frame.
3. **Override `.ease-out` Globally to Expo Out:** Replacing default CSS/Tailwind easing with **`cubic-bezier(0.19, 1, 0.22, 1)`** resolves ~75% of a transition in the first 25% of its duration and glides asymptotically into rest—the single biggest reason interactions feel effortlessly smooth.
4. **Tight Temporal Compression, Zero Bouncy Slop:** Core UI beats live at **`150ms–200ms`**, spatial glides (`clip-path` tabs) at **`350ms`**, and drawers/hero media at **`500ms`**. Spring overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`) is quarantined strictly to toast/copy confirmations—never nav, cards, or tabs.
5. **Immediate First-Paint + Compositor-Only Motion:** Never hide above-the-fold hero copy at `opacity: 0`. Animate only `transform` (`translate`, `scale`, `rotate`), `opacity`, `clip-path`, and color/border paints. Every infinite loop gets a visible Pause control and stops completely under `prefers-reduced-motion: reduce`.

---

## Reference & Asset Map (Load On Demand)

| When you need… | Read or import… |
| --- | --- |
| Complete 4px spacing scale, dual-container specs, grid/card blueprints, optical type metrics, responsive collapse matrix, Tailwind v4 `@theme` mapping | [references/spacing-system.md](./references/spacing-system.md) |
| Complete easing & duration matrices, hero/sticky header, mega-menu, tactile CTA, `_link-arrow`, `clip-path` pill tabs, accordion, marquee, and `prefers-reduced-motion` specs | [references/motion-system.md](./references/motion-system.md) |
| Drop-in, zero-dependency, brand-agnostic CSS custom properties and layout/motion utility primitives | [assets/cloudflare-motion-spacing.css](./assets/cloudflare-motion-spacing.css) |
| Full runnable showcase demonstrating every spacing & motion pattern on a neutral non-Cloudflare brand | [demo/index.html](./demo/index.html) |

---

## Quick-Reference Spatial Grammar

| Dimension | Desktop (`>=1280px`) | Tablet (`1024px`) | Mobile (`390px`) |
| --- | --- | --- | --- |
| **Base Unit / Outer Shell / Frame** | `4px` / `1480px` / `1200px` | `4px` / `1480px` / `1200px` | `4px` / `100%` / `100%` |
| **Header Height (Expanded -> Scrolled)** | `72px -> 54px` | `72px -> 54px` | `54px` |
| **Section Horizontal Gutter (`.cf-px-section`)** | `32px` | `24px` | `16px` |
| **Standard Section Gap (`.cf-page-stack`)** | `80px` (`5rem`) | `64px` (`4rem`) | `48px` (`3rem`) |
| **Major Chapter Gap (`.cf-chapter-break`)** | `112px` (`7rem`) | `96px` (`6rem`) | `96px` (`6rem`) |
| **Hero Stack (`H1 -> Sub -> CTA`)** | `40px / 56px` | `40px / 56px` | `40px / 56px` |
| **Hero Primary CTA Geometry** | `50px` H, `9999px` pill | `50px` H, `9999px` pill | **`66px` H, `12px` radius, `100%` W** |
| **Grid Idiom A (Hairline Architectural)** | `gap: 0`, `1px` borders, `0px` radius, `32px` pad | `gap: 0`, `32px` pad | `1 col`, `24px` pad |
| **Grid Idiom B (12-Col Bento)** | `8px` gap, `8+4 / 4+8`, `373px` row H, `32px` pad, `4px` radius | `8px` gap, `373px` row H | `1 col`, `auto` H, `8px` gap |
| **Display Optical Leading / Tracking** | `H1 56px/0.99`, `H2 48px/1.0`, `-0.025em` | Same | `H1 40px/0.99`, `H2 32px/1.0` |

---

## Quick-Reference Motion Grammar

| Interaction | Properties | Duration | Exact Easing Curve |
| --- | --- | --- | --- |
| **Primary UI (links, borders, nav, fades)** | `color`, `border`, `opacity` | `200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` *(Expo Out)* |
| **Sticky Scrolled CTA Reveal** | `transform`, `opacity` | `120ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Mega-Menu Choreography** | Scrim `200ms` / Shell `100ms` / Panel `150ms` | `100–200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Tactile CTA Press + Hover Scrim** | `scale(0.98) translateY(1px)` / `::before` opacity (`0.26`/`0.08`) | `160ms` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` / `(0.55, 0.085, 0.68, 0.53)` |
| **Active Press Release Rim Trail** | `::after` border opacity (`+100ms` delay) | `600ms` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| **Signature `_link-arrow`** | Underline `+20px` + arrow `-12px -> 0` | `200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Gliding `clip-path` Pill Tab** | `clip-path: inset(... round 9999px)` | `350ms` | `cubic-bezier(0.32, 0.72, 0, 1)` *(Spatial Glide)* |
| **Tab Panel Crossfade / Mobile Dialog** | `opacity` (`grid-area: 1/1` overlap) | `180ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Accordion Expand & Chevron Rotate** | `block-size` / `0fr->1fr` & `rotate(180deg)` | `200ms` | `cubic-bezier(0.4, 0, 0.2, 1)` *(Swift)* |
| **Staggered Story / Restrained Scroll Reveal** | `opacity`, `translateY(6px -> 0)` (`33ms` stagger) | `400ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Mobile Sheet / Hero Media Fade** | `transform` / `opacity` | `500ms` | `cubic-bezier(0.32, 0.72, 0, 1)` / `(0.19, 1, 0.22, 1)` |

---

## Step-by-Step Application Workflow (Any Website & Stack)

### Step 1: Preserve the Client's Brand Palette & Wire Up the Tokens

Map the target site's own colors onto the neutral `--cf-*` surface/ink/accent hooks before touching layout:

- **Plain HTML / CSS:** Link or copy [assets/cloudflare-motion-spacing.css](./assets/cloudflare-motion-spacing.css), then override `--cf-bg`, `--cf-surface`, `--cf-ink`, `--cf-ink-muted`, `--cf-border`, `--cf-accent`, `--cf-accent-ink`, and `--cf-hero-bg` in your site stylesheet.
- **Tailwind CSS v4:** Copy the `@theme` and `@utility px-section` / `@utility gap-section` block from [references/spacing-system.md](./references/spacing-system.md#7-tailwind-css-v4-mapping-snippet), and override `.ease-out` to `cubic-bezier(0.19, 1, 0.22, 1)` in your global CSS.
- **React / Next.js / Vue:** Import `cloudflare-motion-spacing.css` once in your root layout (`app/layout.tsx`, `main.ts`, or `App.vue`). Keep `:root` tokens unscoped. Use `useReducedMotion()` / `matchMedia('(prefers-reduced-motion: reduce)')` in JS motion hooks (`motion/react`, Vue `<Transition>`, WAAPI) so JS animations mirror the CSS policy.

### Step 2: Enforce the Master Vertical Stack & Dual-Container Shell

1. Wrap `<main>` sections in `.cf-page-stack` (`display: flex; flex-direction: column; gap: 48px -> 64px -> 80px`) and keep `padding-block: 0` on individual sections. Add `.cf-chapter-break` (`+32px` desktop/tablet, `+48px` mobile) only between major thematic transitions.
2. Put header (`72px -> 54px` scrolled), framed hero (`16px` radius, `8px`->`4px` outer gutter), bottom CTA frame, and footer inside `.cf-shell` (`max-width: 1480px`).
3. Lock all mid-page grids, comparison splits, pricing matrices, and bento layouts inside `.cf-frame` (`max-width: 1200px`) with `.cf-px-section` horizontal gutters (`16 / 24 / 32px`).
4. Set display headings to tight optical leading (`0.99–1.00`) and `-0.025em` tracking so `16px`, `32px`, `40px`, and `80px` vertical gaps read visually exact.

### Step 3: Pick the Right Grid Idiom Per Section

- **Unified Value Props, Comparisons, or Pricing Matrices:** Use **Pattern A — Architectural Hairline Grid** (`.cf-hairline-grid`: `gap: 0`, `1px solid` shared borders, `border-radius: 0px`, optional `.cf-reg-corners` hollow registration squares, `32px -> 24px` padding).
- **Asymmetric Feature Showcases:** Use **Pattern B — 12-Col Bento Grid** (`.cf-bento-grid`: `gap: 8px`, alternating `.cf-span-8` + `.cf-span-4` and `.cf-span-4` + `.cf-span-8`, `373px` desktop row height -> `auto` mobile, `32px` padding, `4px` radius).
- **Standalone Pricing Cards:** `4 cols -> 1 col`, `gap: 8px`, `8px` radius, `20px -> 12px` padding, `16px -> 12px` inner vertical gap.

### Step 4: Layer Compositor-Only Motion Primitives

1. **Hero:** Render `<h1>`, subtitle, and CTA immediately at `opacity: 1` (zero LCP delay). Fade only ambient visuals (`500ms`–`2000ms` Expo Out). Morph the hero CTA from a `50px` pill on desktop to a `66px` full-width `12px`-radius slab on mobile.
2. **Header & Mega-Menu:** Collapse header `72px -> 54px` on scroll (`150ms` nav fade + `120ms` sticky CTA pill reveal). Open mega-menu with layered `200ms` scrim, `100ms` shell, and `150ms` panel crossfade. Swap mobile menu icons with `.cf-icon-swap` (`200ms`, `scale(0.25->1)` + `blur(2px->0)`).
3. **Interactive Controls:** Apply `.cf-btn` (`160ms` `scale(0.98) translateY(1px)` press, `::before` hover scrim `0.26`/`0.08`, `::after` `600ms` release trail) and `.cf-link-arrow` (`+20px` underline + `-12px->0` arrow slide in `200ms`).
4. **Tabs, Accordions & Marquees:** Use `.cf-tabs-overlay` GPU `clip-path` gliding pill (`350ms` Spatial Glide) + `grid-area: 1/1` `180ms` panel crossfade (collapsing to a `44px` dropdown pill below `768px`). Use native `<details>` + `::details-content` (`200ms` Swift) for accordions. Pair any persistent marquee (`40s–80s` ambient or `~50px/s` ticker) with a visible `30px` Pause/Play button and `IntersectionObserver` off-screen pausing.
5. **Scroll Reveals:** Keep scroll travel restrained to `6px–8px` (`400ms` Expo Out), triggered **once** via `IntersectionObserver({ threshold: 0 })` and opted-in inside `@media (prefers-reduced-motion: no-preference)`.

---

## Anti-Patterns (Never Ship These)

- **Forcing Cloudflare Orange:** Never hardcode `#f6821f` or Cloudflare copy/logos onto a client site.
- **Bouncy Layout Springs:** Never apply `cubic-bezier(0.34, 1.56, 0.64, 1)` or overshoot springs to navigation menus, cards, tabs, or scroll reveals.
- **Sluggish Over-Choreographed Scroll Reveals:** Never fade-slide every paragraph `40px–60px` over `800ms–1200ms`, never hide hero `<h1>`/CTAs behind `opacity: 0` on first paint, and never re-hide content when scrolling back up.
- **Layout-Thrashing Animations:** Never transition `top`, `left`, `width` (for sliding pills), `margin`, or `height: auto` via JS loops; animate `transform`, `opacity`, `clip-path`, or native `::details-content` / CSS Grid `0fr->1fr`.
- **Uniform Mushy Padding:** Never slap `gap: 32px` everywhere inside cards while shrinking section gaps to `40px`—destroying the contrast between `80px–112px` macro air and `4px–8px` micro tightness ruins the architectural feel.
- **Unpausable Infinite Marquees:** Never leave CSS `infinite-scroll` or ticker animations running under `prefers-reduced-motion: reduce` or without a visible Pause/Play button.

---

## Verification Checklist

Verify every implementation across **Desktop (`1440×900`)**, **Tablet (`1024×900`)**, and **Mobile (`390×844`)** before shipping:

- [ ] **Zero Horizontal Overflow:** `document.documentElement.scrollWidth <= window.innerWidth` at `1440px`, `1024px`, and `390px`.
- [ ] **Exact Spatial Cadence:** `.cf-px-section` computes to `32px / 24px / 16px`, `.cf-page-stack` gap computes to `80px / 64px / 48px`, and hero CTA shifts from `50px` pill (desktop) to `66px` full-width `12px`-radius slab (mobile).
- [ ] **Brand-Color Agnostic:** Zero unintended Cloudflare orange hex values or branding; all colors come from the project's theme variables.
- [ ] **Immediate Hero First-Paint:** Above-the-fold `<h1>`, lead copy, and primary CTA render at `opacity: 1` immediately with zero JS wait.
- [ ] **Smooth Compositor Motion:** `.cf-tabs-overlay` glides smoothly via `clip-path` (`350ms`), `.cf-btn` presses (`160ms`), `.cf-link-arrow` extends underline `+20px` + slides arrow (`200ms`), and header collapses cleanly (`72px -> 54px`) on scroll.
- [ ] **Reduced Motion & Accessibility:** With `prefers-reduced-motion: reduce` emulated, **zero** infinite marquees, pulses, or scroll-driven transforms animate, **zero** `.cf-reveal` elements remain stuck at `opacity: 0`, every marquee has a keyboard-accessible Pause/Play button, and all focus rings remain clearly visible.
