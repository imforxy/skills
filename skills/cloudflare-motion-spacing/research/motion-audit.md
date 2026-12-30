# Live Motion, Easing & Micro-Interaction Audit — `cloudflare.com`

> **Audit Date:** 2026-12-22  
> **Pages Audited Live:** `https://www.cloudflare.com/` (primary), `https://www.cloudflare.com/plans/`, `https://www.cloudflare.com/solutions/`, `https://www.cloudflare.com/products/`  
> **Viewports Tested:** Desktop (`1440×900`), Tablet (`1024×768`), Mobile (`390×844` @ 2x DPR)  
> **Methodology:** Real Google Chrome (`--headless=new`) driven via Chrome DevTools Protocol (CDP): full author stylesheet extraction via `CSS.getStyleSheetText` (24 stylesheets, 110 `@keyframes`, 14 `@media (prefers-reduced-motion)` blocks), live `getComputedStyle` census across the rendered DOM, runtime instrumentation of `Element.prototype.animate` (WAAPI) and `window.IntersectionObserver`, `document.getAnimations()` profiling, live hover/press/click/scroll interactions, and live `Emulation.setEmulatedMedia` (`prefers-reduced-motion: reduce`) verification.  
> **Provenance Labeling:** Every metric below is explicitly tagged as **[Extracted CSS]**, **[Extracted WAAPI]**, **[Extracted JS]**, **[Observed Live]**, or **[Derived Pattern]**. Zero curves or timings are fabricated.

---

## 1. Architecture & Animation Engine Inventory

Cloudflare's current marketing site (`Cloudflare: Build for the agent era`) runs on **Astro** with hydrated React islands (`<astro-island>`), **Tailwind CSS v4**, and Cloudflare's **Kumo** design token layer. Rather than relying on a single heavy animation runtime, it layers five purpose-built engines:

| Layer / Engine | Live Evidence | Role on `cloudflare.com` |
|---|---|---|
| **CSS Transitions & `@keyframes`** | 24 stylesheets, 110 `@keyframes`, 230+ live transitioning DOM nodes **[Extracted CSS]** | Primary UI feedback (buttons, nav, borders, arrows, icon swaps, pill clip-path, ambient CSS dot/waveform loops). |
| **Motion (`motion/react`) + WAAPI** | `_astro/motion.DQ4LMkoi.js`, `use-motion-value`, `use-transform`, `use-reduced-motion`, live `Element.prototype.animate()` calls **[Extracted JS / WAAPI]** | Stateful presence transitions (mega-menu open/crossfade, tab content crossfade, customer story staggered entrance, rotating text blur-swap, `requestAnimationFrame` infinite ticker with wheel momentum). |
| **CSS Scroll-Driven Animations** | `animation-timeline: --footer-progress; animation-range: entry 92% entry 100%` **[Extracted CSS]** | Zero-JS scroll-linked footer wordmark & theme-bar slide (`footerCfWordmarkSlide`). |
| **NumberFlow (`<number-flow-react>`)** | Web component `<number-flow-react>` issuing WAAPI `900ms linear(...)` calls **[Extracted WAAPI]** | Critically damped odometer digit rolls on live metrics. |
| **WebGL / Canvas 2D** | `_astro/_use-webgl-support._QQf5KV5.js`, `Region: Earth` `<canvas>` with `canvas-fade-in` **[Observed Live]** | Interactive global network map and subtle atmospheric shaders. |

**Confirmed Absent Libraries [Observed Live]:** GSAP (`window.gsap`), Lottie, Rive, Three.js, AOS, Swiper, Slick, Splide, Embla are **not** loaded.

---

## 2. The Signature Easing Grammar (Why Cloudflare Feels Uniquely Smooth)

### 2.1 The Global `.ease-out` Override — Cloudflare's Core Secret

The single most important empirical finding of this audit is a one-line CSS override in Cloudflare's production stylesheet **[Extracted CSS]**:

```css
.ease-out {
  transition-timing-function: cubic-bezier(.19, 1, .22, 1) !important;
}
```

Standard Tailwind CSS uses `cubic-bezier(0, 0, 0.2, 1)` and standard CSS `ease-out` uses `cubic-bezier(0, 0, 0.58, 1)`. Cloudflare replaces `.ease-out` globally with **Exponential Out (`cubic-bezier(0.19, 1, 0.22, 1)`)**, which delivers ~75% of the visual change in the first 25% of the duration and then glides asymptotically into rest. In our live DOM census, **144 of 233** transitioning elements on the homepage compute to `cubic-bezier(0.19, 1, 0.22, 1)` **[Observed Live]**.

### 2.2 Complete Measured Easing Spectrum

| Token Name | Exact Curve | Provenance | Live Usage & Frequency |
|---|---|---|---|
| **Expo Out (Primary UI)** | `cubic-bezier(0.19, 1, 0.22, 1)` | **[Extracted CSS]** | **144 live elements.** Color, border, opacity, nav highlight pill, link-arrow reveal, tab label colors, 2s ambient SVG fades. |
| **Standard Swift (Tailwind Default)** | `cubic-bezier(0.4, 0, 0.2, 1)` | **[Extracted CSS]** | **44 live elements.** `--default-transition-timing-function`, accordion chevron `rotate-180`, `/plans/` filter tabs, `band-dot-pulse`. |
| **Sheet / Spatial Glide** | `cubic-bezier(0.32, 0.72, 0, 1)` | **[Extracted CSS / Observed Live]** | **16 stylesheet rules.** Gliding pill tab `clip-path` (`350ms`), Vaul mobile drawers/sheets (`500ms`), exiting popover transforms (`200ms`). |
| **Decelerate Out** | `cubic-bezier(0, 0, 0.2, 1)` | **[Extracted CSS]** | **17 live elements.** Root `--ease-out`, solution card color/border transitions (`200ms`). |
| **Tactile Quad Out** | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` | **[Extracted CSS]** | **6 live elements (all primary CTAs).** Button `scale`/`translate` (`160ms`), locale button (`160ms`), button `::after` release flash (`600ms`), `success-ring-burst` (`650ms`). |
| **Tactile Quad In** | `cubic-bezier(0.55, 0.085, 0.68, 0.53)` | **[Extracted CSS]** | Primary/secondary CTA `::before` hover scrim opacity (`160ms`). |
| **Quint Out** | `cubic-bezier(0.22, 1, 0.36, 1)` | **[Extracted CSS]** | **6 stylesheet rules.** Multi-property structural transitions (`300ms`, `500ms`, `900ms`). |
| **Steep Expo** | `cubic-bezier(0.16, 1, 0.3, 1)` | **[Extracted CSS]** | **4 stylesheet rules.** Snappy panel/modal utility curve. |
| **Spring Back Out (Celebratory Only)** | `cubic-bezier(0.34, 1.56, 0.64, 1)` | **[Extracted CSS]** | **8 stylesheet rules.** Strictly limited to `.animate-toast-bump` (`400ms`), `.animate-clipboard-toast-bump` (`350ms`), `.animate-success-check-pop` (`550ms`). Never on layout/nav. |
| **NumberFlow Odometer Spring** | 90-point `linear(0, .005, .019, ..., .9989, 1)` | **[Extracted WAAPI]** | `<number-flow-react>` digit rolls (`900ms`, `composite: accumulate`, zero overshoot). |

### 2.3 Complete Measured Duration Scale

Live computed `transition-duration` census across the homepage DOM **[Observed Live]**: `0.2s` (146 elements), `2s` (26 elements), `0.2s, 0.2s, 0.2s` (18 elements), `0.1s` (14 elements), `0.3s` (8 elements), `0.4s` (7 elements), `0.16s` (6 elements), `0.15s` (3 elements), `0.06s` (2 elements), `0.5s` (1), `0.9s` (1).

| Tier | Duration | Provenance | Concrete Measured Examples |
|---|---|---|---|
| **Instant / Micro** | `100ms` (`0.1s`) | **[Extracted CSS / WAAPI]** | `--default-transition-duration: .1s`; `/plans/` filter pills & `"Expand all"` hover; mega-menu shell opacity (`100ms`). |
| **Snap Reveal** | `120ms` (`0.12s`) | **[Observed Live]** | Sticky scrolled-header `"Start building"` CTA reveal (`transform, opacity 0.12s ease-out`). |
| **Fast Crossfade** | `150ms` (`0.15s`) | **[Extracted WAAPI / CSS]** | Mega-menu content crossfade (`150ms`); scrolled nav links fade-out (`150ms`); `--search-snippet-transition-fast: 150ms`. |
| **Tactile Press** | `160ms` (`0.16s`) | **[Extracted CSS]** | CTA `scale`/`translate` & `::before` hover scrim (`160ms`); locale button hover (`160ms`). |
| **Panel / Dialog Swap** | `180ms` (`0.18s`) | **[Extracted WAAPI]** | Tab panel crossfade (`180ms ease-out`); mobile nav dialog entrance (`180ms ease-out`). |
| **Standard UI (Core Beat)** | `200ms` (`0.2s`) | **[Extracted CSS]** | **Dominant beat (146+ elements).** Links, borders, `_link-arrow`, `.t-icon-swap`, accordion chevron rotation, CSS grid accordion (`0.2s`), mega-menu scrim (`200ms`). |
| **State Shift** | `300ms` (`0.3s`) | **[Extracted CSS]** | Nav highlight pill opacity (`300ms`); pill tab label color transition (`300ms`); `--search-snippet-transition-slow: 300ms`. |
| **Spatial Glide** | `350ms` (`0.35s`) | **[Observed Live]** | Gliding active tab pill `clip-path` + tablist `width` (`350ms cubic-bezier(0.32, 0.72, 0, 1)`). |
| **Choreographed Content** | `400ms` (`0.4s`) | **[Extracted WAAPI]** | Customer story staggered entrance (`400ms` w/ `33ms` stagger); rotating headline blur-swap (`400ms`). |
| **Drawer / Hero Media** | `500ms` (`0.5s`) | **[Extracted CSS]** | Hero `<video>` fade-in (`500ms`); Vaul sheet/drawer slide (`500ms cubic-bezier(0.32, 0.72, 0, 1)`). |
| **Press Release Trail** | `600ms` (`+100ms` delay) | **[Extracted CSS]** | Button `::after` active border flash dissipation (`after:delay-[0.1s] after:duration-[0.6s]`). |
| **Heavy / Ambient** | `900ms–2000ms` | **[Extracted WAAPI / CSS]** | NumberFlow roll (`900ms`), WebGL `canvas-fade-in` (`1000ms` + `200ms` delay), decorative SVG glow fades (`2000ms`). |

---

## 3. Section-by-Section & Interactive Component Choreography

### 3.1 Hero / Above-the-Fold Entrance Choreography
- **Immediate LCP First-Paint [Observed Live]:** Snapshots at `DOMContentLoaded` (`t=707ms`), `+150ms`, `+450ms`, `+1000ms`, and `+2200ms` prove that the hero `<h1>`, subtitle `<p>`, and primary CTA `"Start building for free"` mount immediately at `opacity: 1; transform: none` — **zero opacity-0 hide-and-reveal delay on hero copy**.
- **Ambient Media Layering [Extracted CSS / Observed Live]:**
  - Hero `<video>` starts at `opacity: 0` centered with `transform: translate3d(-50%, 0, 0)` and transitions `opacity 0.5s cubic-bezier(0.19, 1, 0.22, 1)` once ready.
  - Background decorative dot/grid `<svg>` overlays fade gently via `opacity 2s cubic-bezier(0.19, 1, 0.22, 1)` (8 divider instances add `delay: 0.1s`).
- **Scroll-Triggered Sticky Header Morph [Observed Live]:**
  - Scrolling past `y ≈ 500px` fades out center desktop nav links (`opacity 0.15s ease-out`).
  - Scrolling past `y ≈ 1000px` slides/fades in the floating top-right `"Start building"` pill (`transform 0.12s ease-out, opacity 0.12s ease-out`) while keeping the brand cloud mark anchored top-left.

### 3.2 Scroll-Triggered Reveals & CSS Scroll-Driven Motion
- **Exact `IntersectionObserver` Thresholds [Observed Live]:** Hooking `window.IntersectionObserver` captured all **17 observer instances** on the homepage:
  - **In-viewport playback & animation triggers:** `threshold: 0`, `rootMargin: "0px"` (used on `Region: Earth`, `Pay only when your code runs`, `Network & CDN` tabs, `Launching agents...`, `waveform`, and `corner-lines-container`).
  - **Astro island pre-hydration observers:** `threshold: 0` with `rootMargin: "100px"`, `"200px"`, `"250px"`, and `"400px"`.
- **Once vs. Replay Policy [Observed Live]:** Scrolling from `y=0` to `y=7012` and back to `y=0` showed **0 reverted elements** — Cloudflare reveals run **once** (never re-hiding read content on upward scroll). Ambient loops (`_infinite-slider`, canvas, waveform) instead use `IntersectionObserver` to **pause off-screen** for CPU/GPU efficiency.
- **Restraint on Scroll Reveals [Derived Pattern]:** Unlike heavy marketing pages that fade-slide every paragraph by `40–60px`, Cloudflare keeps body sections immediately legible (`opacity: 1`) and restricts vertical reveal distance in its CSS keyframes (`fade-in-up`, `registrar-morph-in`, `loading-message-in`) to a crisp **`6px–8px`** (`translateY(6px)` or `translateY(8px) -> 0`).
- **Native CSS Scroll-Driven Footer Animation [Extracted CSS / Observed Live]:**
  ```css
  @keyframes footerCfWordmarkSlide {
    0% { transform: translate(0); }
    to { transform: translate(56px); }
  }
  .footer-cf-wordmark, .footer-theme {
    animation: footerCfWordmarkSlide linear both;
    animation-timeline: --footer-progress;
    animation-range: entry 92% entry 100%;
    will-change: transform;
  }
  ```
  As the footer enters the final 8% of its scroll range (`entry 92% -> 100%`), the wordmark and theme toggle glide horizontally `+56px` on the compositor thread with zero JS scroll listeners.

### 3.3 Navigation & Mega-Menu (`Products`, `Solutions`, `Resources`)
- **Trigger Behavior [Observed Live]:** Desktop mega-menu opens on `pointerenter`/`mouseenter` over `Products`, `Solutions`, or `Resources`; clicking the `<a>` navigates directly to `/products/`, `/solutions/`, or `/resource-hub/`.
- **Measured Open Choreography [Extracted WAAPI / Observed Live]:**
  1. **Floating Nav Highlight Pill:** Glides behind the active trigger (`opacity 0.3s cubic-bezier(0.19, 1, 0.22, 1)` + horizontal position).
  2. **Inactive Sibling Links Dim:** Sibling nav items (`Solutions`, `Resources`, `Pricing`) transition `filter` over `0.2s cubic-bezier(0.19, 1, 0.22, 1)`.
  3. **Chevron Icon:** Opacity transitions `0.2s cubic-bezier(0.19, 1, 0.22, 1)` (`opacity-100`).
  4. **Page Backdrop Scrim:** WAAPI `opacity: 0 -> 1`, **`200ms ease-out`**.
  5. **Mega-Menu Shell (`origin-top`):** WAAPI `opacity: 0 -> 1`, **`100ms ease-out`**.
  6. **6-Column Content Grid:** WAAPI `opacity: 0 -> 1`, **`150ms ease-out`**.
- **Cross-Panel Switch (`Products` → `Solutions`) [Extracted WAAPI]:** Outgoing content fades `opacity: 1 -> 0` in **`150ms ease-out`** simultaneously with incoming content `opacity: 0 -> 1` in **`150ms ease-out`** — no container bounce or vertical reflow.

### 3.4 Interactive Buttons, Cards, Links & `_link-arrow`
Cloudflare's button micro-interaction system is extraordinarily tactile and zero-reflow **[Extracted CSS / Observed Live]**:

1. **Physical Press (`scale` + `translateY`):**
   - `transition: scale 0.16s cubic-bezier(0.25, 0.46, 0.45, 0.94), translate 0.16s cubic-bezier(0.25, 0.46, 0.45, 0.94)`
   - `:active`: `scale: 0.98` (pills/CTAs) or `0.99` (wide cards) + `translateY(1px)`.
2. **Zero-Layout Hover Scrim (`::before`):**
   - `before:transition-opacity before:duration-[0.16s] before:ease-[cubic-bezier(0.55,0.085,0.68,0.53)]`
   - Hover / `:focus-visible`: `opacity: 0 -> 0.26` on high-contrast primary CTAs (`Start building for free`, `View docs`) and `0 -> 0.08` on subtle bordered pills (`Login`, `Contact sales`).
   - Primary hero CTA also swaps `background` to transparent dark glass while preserving its `1px` crisp perimeter border.
3. **Tactile Press-Release Trail (`::after`):**
   - On `:active`: `active:after:opacity-100 active:after:transition-none` (instant crisp `1px` inner border flash).
   - On release: fades back to `0` via `after:delay-[0.1s] after:duration-[0.6s] after:ease-[cubic-bezier(0.25,0.46,0.45,0.94)]` — a subtle kinetic "afterglow" confirming the click.
4. **Focus Transitions:** `focus-visible:ring-[3px] focus-visible:ring-ring/50` paired with matching `focus-visible:before:opacity-[0.08 | 0.26]`.
5. **Signature `_link-arrow` (`/_astro/_link-arrow.CXUv677_.js`) [Extracted JS]:**
   - Text underline (`span::after`, `2px` height): extends from `w-full` to **`w-[calc(100%+1.25rem)]`** (`+20px`) over `200ms cubic-bezier(0.19, 1, 0.22, 1)`.
   - Arrow icon (`14px`): rests at **`-translate-x-3 opacity-0`** (`-12px`) and glides into **`translate-x-0 opacity-100`** over `200ms cubic-bezier(0.19, 1, 0.22, 1)`.
   - Secondary icon/arrow nudge utilities in stylesheets: `+2px` (`translate-x-0.5`), `+4px` (`translate-x-1`), diagonal `+4px, -4px` (`translate-x-1 -translate-y-1`), and subtle `scale-[1.02]` on preview media.

### 3.5 Tabs, Customer Switcher, Accordions & Marquees

#### A. Gliding Pill Tabs (`Network & CDN` / `SASE / Zero Trust` / `Compute & Storage`) **[Observed Live / Extracted WAAPI]**
- **Indicator Mechanics:** Rather than moving a background `<div>` behind text (which causes mid-glide contrast clash), Cloudflare overlays a duplicated `aria-hidden` active-styled layer (`pointer-events-none absolute inset-0 z-20`) and animates **`clip-path`** on the GPU:
  ```css
  clip-path: inset(0px calc(100% - 348px) 0px 172px round 9999px);
  transition: clip-path 350ms cubic-bezier(0.32, 0.72, 0, 1);
  ```
- **Container Width Adaptation:** Tablist container smoothly adjusts `width` in sync (`350ms cubic-bezier(0.32, 0.72, 0, 1)`).
- **Tab Label Color:** `transition-colors 300ms cubic-bezier(0.19, 1, 0.22, 1)`.
- **Panel Crossfade:** Both outgoing and incoming panels occupy the exact same CSS Grid cell (`col-start-1 row-start-1`) and crossfade via WAAPI `opacity` in **`180ms ease-out`** — zero vertical height jump.

#### B. Customer Story Switcher (`Shopify` / `Intercom` / `DoorDash` / `Discord` ...) **[Extracted WAAPI / Observed Live]**
- **Logo Tab Bar:** `border-b-2` active indicator + icon color transition over `200ms cubic-bezier(0.19, 1, 0.22, 1)`.
- **Choreographed Quote Entrance (33ms Stagger):**
  - Panel container: `opacity: 0 -> 1`, `200ms ease-out`, delay `0ms`
  - Brand visual/logo: `opacity: 0 -> 1`, `400ms ease-out`, delay **`50ms`**
  - Quote copy: `opacity: 0 -> 1`, `400ms ease-out`, delay **`83ms`** (`+33ms`)
  - Attribution line: `opacity: 0 -> 1`, `400ms ease-out`, delay **`116ms`** (`+33ms`)

#### C. Accordions & Collapsibles (`/plans/` & Kumo Stylesheets) **[Observed Live / Extracted CSS]**
- **Live `/plans/` Feature Comparison Accordions:** Trigger button toggles `aria-expanded`; chevron icon rotates `0deg -> 180deg` via `transition-transform 200ms cubic-bezier(0.4, 0, 0.2, 1)`. Panel mounts cleanly on open (avoiding costly `height: auto` reflow loops).
- **Reusable CSS Grid Accordion Pattern [Extracted CSS]:** Stylesheets also ship the modern zero-JS-measurement CSS Grid pattern: `.grid-rows-[0fr]` → `.grid-rows-[1fr]` with `transition: grid-template-rows 0.2s ease, opacity 0.15s ease` (and Base UI `height: var(--collapsible-panel-height)`).

#### D. Logo Marquees & Infinite Tickers **[Extracted JS / Extracted CSS / Observed Live]**
Cloudflare uses **two distinct marquee engines**:
1. **Interactive rAF Momentum Marquee (`/_astro/_infinite-slider.Ccg8W9AS.js`) [Extracted JS]:**
   - Uses Motion `useMotionValue` + `requestAnimationFrame` driving GPU `transform: translateX(...)` over two duplicated flex tracks (`aria-hidden="true"` on clone).
   - Default `speed = 100 px/s`; measured live on the bottom orange CTA ticker (`Deploy to 330+ cities instantly...`) at **`48.8–51.6 px/s`**.
   - **Horizontal Trackpad/Wheel Momentum:** Couples `wheel` `deltaX * -1.4` (clamped `±2200 px/s`) with exponential velocity decay `Math.exp(-3.2 * dt)` and `dt <= 0.05s` clamp.
   - **Pause-on-Hover:** Supported via optional `speedOnHover` prop (`onHoverStart`/`onHoverEnd`); **not enabled** on the homepage bottom ticker (measured `51.6 px/s` while hovered). Pauses automatically when off-screen via `active` (`IntersectionObserver`).
2. **Ambient CSS Infinite-Scroll Strips [Extracted CSS / Observed Live]:**
   - `@keyframes infinite-scroll { 0% { transform: translate(0) } to { transform: translate(-50%) } }`, `linear infinite`.
   - Base utility `.animate-infinite-scroll` is `20s`; homepage workflow pill strips run ultra-slow at **`40s`** and **`80s`** (~`7.5 px/s` measured) so ambient motion never competes with reading.

### 3.6 Ambient, Diagram & Micro-State Motion
- **Rotating Headline Blur-Swap [Extracted WAAPI]:** `filter: blur(0px) -> blur(4px)`, `400ms cubic-bezier(0.25, 0.1, 0.25, 1)`, overlaid with `rotating-text-noise-drift` (`2000ms linear infinite`, `translate(-50%) -> translate(0)`).
- **Waveform Diagram Scroll [Extracted CSS / WAAPI]:** `waveform-scroll` translates `0 -> -1192px` over **`20000ms linear infinite`** (`59.6 px/s`).
- **Ambient Band Dot Wave [Extracted WAAPI]:** 204 SVG `<circle>` nodes running `band-dot-pulse` (`2200ms cubic-bezier(0.4, 0, 0.2, 1) infinite both`, `opacity 0.28 -> 0.9` + subpixel `<1px` drift) staggered ~`31ms` apart.
- **3×3 Agent Loading Matrix [Extracted WAAPI]:** 9 `3×3px` squares running `background-pulse` (`2000ms infinite`, `opacity 1 -> 0.3`) with concentric radial delays: center `0ms`, cardinal edges `250ms`, corners `500ms`.
- **Theme / Menu Icon Morph (`.t-icon-swap`) [Extracted CSS]:** Two icons stacked in `grid-area: 1/1` cross-morphing `opacity`, `filter: blur(2px -> 0)`, and `transform: scale(0.25 -> 1)` over `200ms ease-in-out`.

### 3.7 Why Cloudflare's Motion Feels Cohesive & GPU-Smooth [Derived Pattern]
1. **Strict Compositor Discipline:** Over 95% of animated states touch only `transform` (`translate`, `scale`, `rotate`), `opacity`, `clip-path`, and color/border paints — avoiding `top`/`left`/`margin`/`height` layout thrash. Targeted `will-change: transform` / `will-change: opacity, filter, transform` is declared only on actively moving layers (18 CSS declarations total, never `*`).
2. **Tight Temporal Compression:** Core interactions cluster tightly in **`150ms–200ms`** with **`cubic-bezier(0.19, 1, 0.22, 1)`** (Expo Out) and **`350ms`** with **`cubic-bezier(0.32, 0.72, 0, 1)`** (Spatial Glide) — fast enough to feel instantaneous, with an asymptotic tail soft enough to feel fluid.
3. **Zero Bouncy Slop:** Overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`) is quarantined exclusively to toast/copy confirmations, never applied to navigation, tabs, cards, or scrolls.
4. **Zero-Reflow Stacking:** Tabs (`col-start-1 row-start-1`), icon swaps (`grid-area: 1/1`), pill tabs (`clip-path` overlay), and CTA hover/active layers (`::before`/`::after` absolute pseudo-elements) never shift neighboring pixels.

---

## 4. Responsive Viewport Delta (Desktop → Tablet → Mobile)

| Viewport | Navigation & Motion Behavior **[Observed Live / Extracted CSS]** |
|---|---|
| **Desktop (`1440×900`)** | Hover-triggered 6-column mega-menu (`100ms` shell / `150ms` crossfade / `200ms` scrim) + gliding pill highlight (`300ms` Expo Out). Sticky floating `"Start building"` pill appears on scroll (`120ms ease-out`). Full 3-tab gliding `clip-path` pill (`350ms`). |
| **Tablet (`1024×768`)** | Desktop nav links (`Products`, `Solutions`, `Resources`) remain visible (3 triggers active, no hamburger collapse yet at `1024px`). Identical hover/focus transitions; sticky header behavior preserved. |
| **Mobile (`390×844`)** | Desktop nav collapses to hamburger button (`Open menu`) with `.t-icon-swap` (`200ms ease-in-out`, `scale(0.25->1)` + `blur(2px->0)`). Full-screen nav dialog enters via WAAPI **`180ms ease-out`**; sheet/drawer components use Vaul `slideFromBottom`/`slideFromRight` over **`500ms cubic-bezier(0.32, 0.72, 0, 1)`**. Hover-only transforms are guarded with `@media (hover: hover)`. |

---

## 5. Accessibility: `prefers-reduced-motion` Audit

- **Stylesheet Coverage [Extracted CSS]:** 14 dedicated `@media (prefers-reduced-motion)` blocks (12 `reduce`, 2 `no-preference`) plus Tailwind `motion-reduce:animate-none` / `motion-reduce:transition-none` utilities and React hook `/_astro/use-reduced-motion.CIlg_-Qh.js`.
- **Live Browser Emulation Test [Observed Live]:** Toggling `prefers-reduced-motion: reduce` via CDP reduced active `document.getAnimations()` from **233 → 14 (94.0% reduction)**:
  - **Properly Disabled:** `band-dot-pulse` (204 → 0), `background-pulse` (9 → 0), `footerCfWordmarkSlide` (2 → 0), `loading-dot-2/3` (2 → 0), `cursor-blink` (1 → 0), `.t-icon-swap` transitions, `::view-transition-*` (`0s`), `.portal-scrim` `backdrop-filter`, and toast/check animations.
  - **Empirical Gap Observed on Live Site:** 6 CSS `infinite-scroll` tracks, 2 `rotating-text-noise-drift`, 1 `waveform-scroll`, 1 `marquee`, and 1 `spin` remained running under `reduce`. **Skill Directive:** Our universal `cloudflare-motion-spacing` skill MUST exceed the live baseline by pausing ALL marquee/ambient loops (`animation: none !important; transition-duration: 0.01ms !important`) under `@media (prefers-reduced-motion: reduce)`.

---

## 6. Captured Live Visual Verification Checkpoints

Seven full-window screenshots were captured from live `https://www.cloudflare.com/` during the Chrome CDP audit session to visually verify each choreography state (raw PNG captures are omitted from this public repository to keep the package lightweight and free of third-party site assets):
1. `cf-hero-initial.png` — Hero initial paint & dot-matrix glow.
2. `cf-megamenu-open.png` — Products 6-column mega-menu open & nav pill highlight.
3. `cf-gliding-tabs.png` — Gliding `clip-path` pill tabs (`SASE / Zero Trust` active).
4. `cf-customer-stories.png` — Customer stories switcher (`Intercom` active) & logo marquee.
5. `cf-marquee-workflows.png` — Workflows bento cards & live agent matrix.
6. `cf-cards-hover.png` — Hovered CTA (`View docs` `::before` scrim), bottom ticker & footer wordmark.
7. `cf-mobile-nav.png` — Mobile (`390×844`) navigation drawer open with `.t-icon-swap` close icon.
