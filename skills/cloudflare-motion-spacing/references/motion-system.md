# Cloudflare Motion, Easing & Micro-Interaction Reference System

> **Empirical Provenance:** Every cubic-bezier curve, millisecond duration, stagger offset, keyframe delta, and component choreography pattern below is traced directly to live Chrome CDP stylesheet (`24` sheets, `110` `@keyframes`, `14` reduced-motion blocks), WAAPI (`Element.prototype.animate`), `IntersectionObserver`, and `document.getAnimations()` extraction on `https://www.cloudflare.com/`, `/plans/`, `/solutions/`, and `/products/` (`research/motion-audit.md` and `research/motion-tokens.json`).
>
> **Modern Web Standards & Accessibility Upgrade:** Patterns align with **Modern Web Guidance** (compositor-only transforms/opacity/clip-path, native `<details>`/`::details-content` or zero-reflow CSS Grid accordions, WCAG 2.2.2 pause controls on persistent marquees, and opting into spatial motion via `@media (prefers-reduced-motion: no-preference)`). Crucially, this skill **closes the live-site reduced-motion gap** observed in the audit by pausing *all* CSS infinite marquees, tickers, waveforms, and ambient pulses under `prefers-reduced-motion: reduce`.

---

## 1. Why Cloudflare's Motion Feels Uniquely Smooth

Four disciplined engineering choices produce its fluid, non-bouncy, ultra-responsive feel:

1. **The Global `.ease-out` Expo-Out Override:** Standard CSS `ease-out` (`0, 0, 0.58, 1`) and Tailwind's default (`0, 0, 0.2, 1`) decelerate too linearly. Cloudflare overrides `.ease-out` globally to **`cubic-bezier(0.19, 1, 0.22, 1)`** (Exponential Out — measured on `144 / 233` live transitioning elements). It resolves ~75% of the visual change in the first 25% of the duration and then glides asymptotically to rest.
2. **Tight Temporal Compression (`150ms–200ms` Core Beat, `350ms` Spatial Glide):** Primary interactive UI responses cluster tightly in `100ms–200ms` so controls feel instantaneous, reserving `350ms` (`cubic-bezier(0.32, 0.72, 0, 1)`) for spatial glides (`clip-path` pill tabs) and `500ms` for drawers/hero media.
3. **Zero Bouncy Slop on Layout:** Spring overshoot (`cubic-bezier(0.34, 1.56, 0.64, 1)`) is strictly quarantined to celebratory toast/copy-check confirmations (`350ms–550ms`)—never applied to navigation, tabs, cards, or scrolls.
4. **Zero-Reflow Compositor Architecture:** Over 95% of animated states touch only `transform` (`translate`, `scale`, `rotate`), `opacity`, `clip-path`, and paint-only colors/borders. Tab panels overlap in `grid-area: 1 / 1`, icon swaps overlap in `grid-area: 1 / 1`, pill tabs animate `clip-path` over an `aria-hidden` clone, and CTA hover/press layers use absolute `::before`/`::after` pseudo-elements.

---

## 2. Complete Measured Easing Matrix

| Token (`cloudflare-motion-spacing.css`) | Exact Curve | Measured Role & Live Usage |
| --- | --- | --- |
| `--cf-ease-out` | **`cubic-bezier(0.19, 1, 0.22, 1)`** | **Signature Primary UI (144 live elements).** Color, border, opacity fades, nav highlight pill, `_link-arrow` reveal, tab label color, `500ms` video & `2000ms` ambient SVG fades. |
| `--cf-ease-swift` | **`cubic-bezier(0.4, 0, 0.2, 1)`** | **Standard Swift (44 live elements).** Default Tailwind transition, accordion chevron `rotate(180deg)`, filter chips, ambient dot pulse. |
| `--cf-ease-glide` | **`cubic-bezier(0.32, 0.72, 0, 1)`** | **Spatial / Sheet Glide (16 rules).** Gliding `clip-path` pill indicator (`350ms`), mobile drawers/sheets (`500ms`), exiting popover transforms (`200ms`). |
| `--cf-ease-tactile-out` | **`cubic-bezier(0.25, 0.46, 0.45, 0.94)`** | **Tactile Quad Out.** Primary/secondary CTA `scale`/`translate` press (`160ms`) and `::after` active border dissipation (`600ms + 100ms` delay). |
| `--cf-ease-tactile-in` | **`cubic-bezier(0.55, 0.085, 0.68, 0.53)`** | **Tactile Quad In.** CTA `::before` hover scrim opacity ramp (`160ms`). |
| `--cf-ease-quint-out` | **`cubic-bezier(0.22, 1, 0.36, 1)`** | **Quint Out.** Longer structural reveals & multi-property layout transitions (`300ms`, `500ms`, `900ms`). |
| `--cf-ease-decel` | **`cubic-bezier(0, 0, 0.2, 1)`** | **Decelerate Out (17 live elements).** Solution card color/border transitions (`200ms`). |
| `--cf-ease-steep` | **`cubic-bezier(0.16, 1, 0.3, 1)`** | **Expo Steep.** Snappy modal/panel entrance deceleration. |
| `--cf-ease-morph` | **`cubic-bezier(0.2, 0.9, 0.3, 1)`** | **Morph Ease.** View-transition and search morph entrances. |
| `--cf-ease-spring-pop` | **`cubic-bezier(0.34, 1.56, 0.64, 1)`** | **Celebratory Only.** Toast bump (`400ms`), clipboard toast (`350ms`), success check pop (`550ms`). **Never on nav, cards, or tabs.** |
| `--cf-ease-spring-subtle` | **`cubic-bezier(0.34, 1.2, 0.64, 1)`** | **Subtle Badge Pop.** Small icon/badge confirmation state changes. |

---

## 3. Complete Measured Duration & Stagger Scale

| Token | Duration | Concrete Empirical Usage |
| --- | --- | --- |
| `--cf-dur-micro` | `100ms` | Default micro hover, filter chips, mega-menu outer shell opacity |
| `--cf-dur-snap` | `120ms` | Sticky scrolled-header CTA pill reveal (`transform, opacity`) |
| `--cf-dur-fast` | `150ms` | Mega-menu content crossfade, scrolled desktop nav links fade-out |
| `--cf-dur-tactile` | `160ms` | Primary/secondary CTA press (`scale`, `translate`) & `::before` hover scrim |
| `--cf-dur-swap` | `180ms` | Tab panel crossfade (`opacity`), mobile nav dialog entrance |
| `--cf-dur-ui` | `200ms` | **Dominant UI beat (146+ elements).** Links, borders, `_link-arrow`, `.t-icon-swap`, accordion chevron `180deg`, CSS Grid accordion, mega-menu backdrop scrim |
| `--cf-dur-medium` | `300ms` | Nav highlight pill opacity, segmented pill tab label color |
| `--cf-dur-glide` | `350ms` | Gliding `clip-path` pill indicator & tablist width adjustment |
| `--cf-dur-choreo` | `400ms` | Staggered customer story elements (`33ms` steps), rotating headline blur-swap (`blur(0->4px)`) |
| `--cf-dur-sheet` | `500ms` | Hero media opacity fade-in, Vaul mobile drawer/sheet slide |
| `--cf-dur-trail` | `600ms` | Button `::after` active border flash dissipation (`+100ms` delay) |
| `--cf-dur-number` | `900ms` | Critically damped odometer metric roll (zero overshoot) |
| `--cf-dur-canvas` | `1000ms` | WebGL / Canvas visual fade-in (`+200ms` delay) |
| `--cf-dur-ambient` | `2000ms` | Decorative SVG dot/grid glow fade-ins (`+100ms` delay on dividers) |

### Measured Stagger Intervals

- **Editorial / Customer Story Reveal (`33ms` cadence):** Container `0ms` (`200ms` dur) -> Logo/Visual `50ms` (`400ms` dur) -> Quote copy `83ms` (`400ms` dur) -> Author attribution `116ms` (`400ms` dur).
- **3×3 Agent Pulse Matrix (`250ms` concentric ripple):** Center dot `0ms`, cardinal edges `250ms`, corners `500ms` (`2000ms` infinite cycle, `opacity: 1 -> 0.3 -> 1`).
- **Ambient Dot Wave:** `~31ms` per column step across `2200ms cubic-bezier(0.4, 0, 0.2, 1)`.

---

## 4. Component Choreography Blueprints

### 4.1 Hero Entrance & Sticky Scroll-Collapsing Header

- **Immediate LCP Paint (Zero Copy Hiding):** Hero `<h1>`, subtitle `<p>`, and primary CTA MUST mount immediately at `opacity: 1; transform: none`. Never hide hero text at `opacity: 0` waiting for JS.
- **Ambient Media Layering:** Fade hero video/visual in via `opacity: 0 -> 1` over `500ms var(--cf-ease-out)` and subtle decorative dot/grid SVG layers over `2000ms var(--cf-ease-out)`.
- **Scroll-Triggered Header Morph:**
  - Past hero threshold (e.g., `y > 400–500px`): fade center nav links out in `150ms var(--cf-ease-out)` and collapse header height `72px -> 54px`.
  - Slide/fade compact right-aligned sticky CTA pill in via `transform, opacity` over `120ms var(--cf-ease-out)`.

### 4.2 Navigation & Mega-Menu

Layered millisecond choreography makes the mega-menu feel razor-sharp with zero bounce:

1. **Gliding Nav Highlight Pill:** Moves behind hovered trigger; opacity transitions `300ms var(--cf-ease-out)`, transform/inset glides in `200ms var(--cf-ease-out)`.
2. **Inactive Sibling Dim:** Non-hovered nav items dim softly (`opacity: 0.55` or subtle `filter`) over `200ms var(--cf-ease-out)`.
3. **Backdrop Scrim:** `opacity: 0 -> 1` in **`200ms var(--cf-ease-out)`**.
4. **Menu Shell (`transform-origin: top`):** `opacity: 0 -> 1` in **`100ms var(--cf-ease-out)`**.
5. **Menu Content Grid:** `opacity: 0 -> 1` in **`150ms var(--cf-ease-out)`**; switching between menus crossfades outgoing (`1 -> 0`) and incoming (`0 -> 1`) simultaneously in **`150ms`** with zero container bounce.
6. **Mobile (`390px`) Drawer:** Trigger toggles hamburger <-> close via `.cf-icon-swap` (`200ms ease-in-out`, `scale(0.25 -> 1)` + `blur(2px -> 0)` inside `grid-area: 1 / 1`). Full-screen nav dialog enters in **`180ms var(--cf-ease-out)`** (or bottom/side sheet over **`500ms var(--cf-ease-glide)`**).

### 4.3 Tactile Buttons, Cards & Signature `_link-arrow`

1. **Physical Press (`scale` + `translate`):**
   - `transition: scale 160ms var(--cf-ease-tactile-out), translate 160ms var(--cf-ease-tactile-out)`
   - `:active`: `scale: 0.98` (pills/CTAs) or `0.99` (wide cards) + `translate: 0 1px`.
2. **Zero-Reflow Hover Scrim (`::before`):**
   - `transition: opacity 160ms var(--cf-ease-tactile-in)`
   - Hover & `:focus-visible`: `opacity: 0 -> 0.26` on high-contrast primary CTAs and `0 -> 0.08` on subtle bordered secondary/utility pills.
3. **Active Release Kinetic Trail (`::after`):**
   - On `:active`: `opacity: 1; transition: none;` (instant crisp `1px` inner rim flash).
   - On release: fades back to `0` with `transition: opacity 600ms var(--cf-ease-tactile-out) 100ms`.
4. **Signature `_link-arrow` Micro-Interaction:**
   - Text span carries an underline pseudo-element (`height: 2px`, `width: 100%`) that extends to **`width: calc(100% + 1.25rem)`** (`+20px`) over `200ms var(--cf-ease-out)` on hover/focus-visible.
   - Trailing arrow (`14px`) starts at `translate: -12px 0; opacity: 0` and glides into `translate: 0 0; opacity: 1` over `200ms var(--cf-ease-out)`.
   - Guard hover-only transforms with `@media (hover: hover)` so touch screens never stick in hover state.

### 4.4 Gliding `clip-path` Pill Tabs (Zero Contrast Clash)

Instead of sliding a colored background pill behind text (which causes ugly mid-flight text contrast clashes), stack an `aria-hidden="true"` duplicate label track (`position: absolute; inset: 4px; pointer-events: none; z-index: 2`) styled in the active fill + active ink, and animate GPU-composited `clip-path`:

```css
.cf-tabs__active-layer {
  position: absolute;
  inset: 4px;
  pointer-events: none;
  z-index: 2;
  background: var(--cf-accent);
  color: var(--cf-accent-ink);
  clip-path: inset(0 var(--cf-clip-right, 66%) 0 var(--cf-clip-left, 0%) round 9999px);
}
@media (prefers-reduced-motion: no-preference) {
  .cf-tabs__active-layer {
    transition: clip-path var(--cf-dur-glide) var(--cf-ease-glide); /* 350ms cubic-bezier(0.32, 0.72, 0, 1) */
  }
}
```

**Panel Crossfade (Zero Height Jump):** Place all tab panels in the same CSS Grid cell (`grid-area: 1 / 1`) and crossfade `opacity` over **`180ms var(--cf-ease-out)`**. Inactive panels toggle `visibility: hidden` / `inert` once faded.

### 4.5 Scroll Reveals & Native CSS Scroll-Driven Motion

- **Restrained One-Shot Scroll Reveals:** Keep critical body sections readable immediately; when using entrance reveals on cards/diagrams/quotes, cap vertical travel to a surgical **`6px–8px`** (`translateY(6px) -> 0`), duration **`400ms var(--cf-ease-out)`**, `IntersectionObserver({ threshold: 0, rootMargin: '0px' })`, and **`unobserve()` after first reveal** (never re-hide read content when scrolling up).
- **Opt-In Motion Safety:** Only set initial hidden state (`opacity: 0; translate: 0 6px`) inside `@media (prefers-reduced-motion: no-preference)` AND when JS marks `html.cf-js-ready`—guaranteeing zero blank content if JS fails or reduced motion is enabled.
- **Native CSS Scroll-Driven Footer Wordmark:**
  ```css
  @media (prefers-reduced-motion: no-preference) {
    @supports ((animation-timeline: view()) and (animation-range: entry)) {
      @keyframes cf-wordmark-slide {
        from { transform: translateX(0); }
        to { transform: translateX(56px); }
      }
      .cf-scroll-wordmark {
        animation: cf-wordmark-slide linear both;
        animation-timeline: view();
        animation-range: entry 92% entry 100%;
      }
    }
  }
  ```

### 4.6 Accordions & Collapsibles

Use **native `<details>` + `<summary>`** (keeping headings *outside* `<summary>` per accessibility guidance) with progressive `::details-content` + `interpolate-size: allow-keywords` + `transition-behavior: allow-discrete` (`200ms` duration, matching Cloudflare's CSS Grid accordion speed), OR the cross-browser CSS Grid `grid-template-rows: 0fr -> 1fr` (`200ms ease, opacity 150ms ease`). Rotate the chevron icon `0deg -> 180deg` in **`200ms var(--cf-ease-swift)`**.

### 4.7 Marquees & Infinite Tickers (With WCAG 2.2.2 Pause Control)

Cloudflare pairs two intentional velocities:
1. **Ambient Logo / Workflow Strips:** Ultra-slow CSS `translateX(0) -> translateX(-50%)`, **`40s`–`80s linear infinite`** (`~7.5 px/s`) so ambient movement never fights reading focus.
2. **Interactive CTA Ticker:** Medium velocity **`~50 px/s`** (`rAF` + `transform: translateX()`, optional horizontal wheel momentum `deltaX * -1.4` clamped to `±2200 px/s` with `Math.exp(-3.2 * dt)` damping and `dt <= 0.05s` clamp, automatically paused off-screen via `IntersectionObserver`).

**Mandatory Accessibility Rules for Any Marquee > 5s:**
- Provide a visible, keyboard-focusable **`Pause` / `Play` pill button** (`30px` H, `6px 10px` pad) adjacent to the marquee (toggle text label cleanly without conflicting `aria-pressed`).
- Mark cloned tracks `aria-hidden="true"` with `inert` so screen readers and Tab order never traverse duplicates.
- **Pause completely under `@media (prefers-reduced-motion: reduce)`** (closing Cloudflare's live-site gap).

---

## 5. Complete `prefers-reduced-motion` Policy

Follow **Modern Web Guidance** rather than blindly applying `animation-duration: 0.01ms !important` to everything (which can cause jarring flashes):

1. **Opt in to spatial motion & persistent loops** inside `@media (prefers-reduced-motion: no-preference)`:
   - Scroll reveals (`translateY(6px)`), `clip-path` pill glides, marquee infinite tracks, 3×3 agent pulses, scroll-driven wordmark slides, icon blur/scale morphs, and arrow slides only animate when motion is permitted.
2. **Explicitly stop all ambient/infinite loops under `@media (prefers-reduced-motion: reduce)`:**
   - Set `animation: none !important;` on `.cf-marquee__track`, `.cf-pulse-matrix__dot`, `.cf-ambient-fade`, and `.cf-scroll-wordmark`.
3. **Preserve instant, calm non-motion state feedback:**
   - Keep `color`, `background-color`, and `border-color` transitions active (or crisp) so buttons, links, tabs, and focus rings remain unmistakably responsive without spatial movement.
4. **Never leave content hidden:**
   - Under `prefers-reduced-motion: reduce`, every `.cf-reveal` element MUST compute to `opacity: 1; transform: none; translate: none`.
