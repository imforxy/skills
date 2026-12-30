# Cloudflare Motion & Spacing System

An empirical, **100% brand-color agnostic** spacing, gap rhythm, optical typography, and compositor-only motion design system—packaged as an installable AI coding agent skill (`SKILL.md`), a zero-dependency drop-in CSS token/utility library, and a runnable interactive showcase.

Distilled directly from live Chrome DevTools Protocol (CDP) and computed-DOM measurements of `cloudflare.com` and subpages (`/developer-platform/`, `/plans/`, `/solutions/`, `/products/`), this system captures *why* Cloudflare's layout feels spacious yet engineered (**generous macro breathing room + surgical micro density**) and *why* its interactions feel fluid without bounce (**global Expo-Out `cubic-bezier(0.19, 1, 0.22, 1)` + `350ms` GPU `clip-path` spatial glides**)—so you can apply that craft to **any brand palette, industry, or frontend stack**.

> [!NOTE]
> **Independent Study & Non-Affiliation Disclaimer:** This repository is an independent open-source design-system study. It is **not** affiliated with, sponsored by, or endorsed by Cloudflare, Inc. It contains zero Cloudflare trademarks, logos, proprietary fonts, or brand-color lock-in (Cloudflare orange `#f6821f` / `#ff6633` is intentionally excluded—you always supply your own brand colors).

---

## Core Spatial & Motion Summary

All values below are empirically measured from live rendered pages and documented in [`SKILL.md`](./SKILL.md), [`references/`](./references/spacing-system.md), and [`research/`](./research/spacing-audit.md).

### Spatial & Layout Grammar

| Dimension | Desktop (`>=1280px`) | Tablet (`1024px`) | Mobile (`390px`) |
| --- | --- | --- | --- |
| **Atomic Unit / Outer Shell / Content Frame** | `4px` / `1480px` / `1200px` | `4px` / `1480px` / `1200px` | `4px` / `100%` / `100%` |
| **Header Height (Expanded -> Scrolled)** | `72px -> 54px` | `72px -> 54px` | `54px` |
| **Section Horizontal Gutter (`.cf-px-section`)** | `32px` | `24px` | `16px` |
| **Standard Section Gap (`.cf-page-stack`)** | `80px` (`5rem`) | `64px` (`4rem`) | `48px` (`3rem`) |
| **Major Chapter Gap (`.cf-chapter-break`)** | `112px` (`7rem`) | `96px` (`6rem`) | `96px` (`6rem`) |
| **Hero Stack (`H1 -> Subtitle -> CTA`)** | `40px` / `56px` | `40px` / `56px` | `40px` / `56px` |
| **Hero Primary CTA Geometry** | `50px` H, `9999px` pill | `50px` H, `9999px` pill | **`66px` H, `12px` radius, `100%` W** |
| **Grid Idiom A (Architectural Hairline)** | `gap: 0`, `1px` borders, `0px` radius, `32px` pad | `gap: 0`, `32px` pad | `1 col`, `24px` pad |
| **Grid Idiom B (12-Col Asymmetric Bento)** | `8px` gap, `8+4` / `4+8`, `373px` row H, `32px` pad, `4px` radius | `8px` gap, `373px` row H | `1 col`, `auto` H, `8px` gap |
| **Display Optical Leading & Tracking** | `H1 56px/0.99`, `H2 48px/1.0`, `-0.025em` | Same | `H1 40px/0.99`, `H2 32px/1.0`, `-0.025em` |

### Motion & Easing Grammar

| Interaction | Properties | Duration | Exact Easing Curve |
| --- | --- | --- | --- |
| **Primary UI (links, borders, nav, fades)** | `color`, `border`, `opacity` | `200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` *(Expo Out)* |
| **Sticky Scrolled CTA Reveal** | `transform`, `opacity` | `120ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Mega-Menu Choreography** | Scrim `200ms` / Shell `100ms` / Panel `150ms` | `100–200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Tactile CTA Press & Hover Scrim** | `scale(0.98) translateY(1px)` / `::before` opacity (`0.26`/`0.08`) | `160ms` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` / `(0.55, 0.085, 0.68, 0.53)` |
| **Active Release Rim Trail** | `::after` border opacity (`+100ms` delay) | `600ms` | `cubic-bezier(0.25, 0.46, 0.45, 0.94)` |
| **Signature `_link-arrow`** | Underline `+20px` + arrow `-12px -> 0` | `200ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Gliding `clip-path` Pill Tab** | `clip-path: inset(... round 9999px)` | `350ms` | `cubic-bezier(0.32, 0.72, 0, 1)` *(Spatial Glide)* |
| **Tab Panel Crossfade / Mobile Dialog** | `opacity` (`grid-area: 1/1` overlap) | `180ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Accordion Expand & Chevron Rotate** | `block-size` / `0fr->1fr` & `rotate(180deg)` | `200ms` | `cubic-bezier(0.4, 0, 0.2, 1)` *(Swift)* |
| **Staggered Story / Restrained Scroll Reveal** | `opacity`, `translateY(6px -> 0)` (`33ms` stagger) | `400ms` | `cubic-bezier(0.19, 1, 0.22, 1)` |
| **Mobile Sheet / Hero Media Fade** | `transform` / `opacity` | `500ms` | `cubic-bezier(0.32, 0.72, 0, 1)` / `(0.19, 1, 0.22, 1)` |
| **Celebratory Spring Pop (Toasts Only)** | Toast bump / copy check pop (`350–550ms`) | `350–550ms` | `cubic-bezier(0.34, 1.56, 0.64, 1)` *(Never on layout/nav)* |

**Accessibility & Performance Guarantees:**
- **Immediate Hero First-Paint:** Above-the-fold `<h1>`, subtitle, and CTA always mount at `opacity: 1` (zero LCP penalty).
- **Compositor-Only Motion:** Animates `transform`, `opacity`, `clip-path`, and color/border paints—zero layout thrashing.
- **Full `prefers-reduced-motion` Compliance:** Closes the live-site reduced-motion gap observed in [`research/motion-audit.md`](./research/motion-audit.md) by stopping *all* infinite marquees, tickers, pulses, and scroll-driven animations under `prefers-reduced-motion: reduce`, while pairing every persistent marquee with a visible `30px` Pause/Play control.

---

## Skill Package Structure

`SKILL.md` sits at the root of this skill folder alongside `references/` and `assets/`, so `skills/cloudflare-motion-spacing/` works directly as an installable skill package for Antigravity, Claude Code, Cursor, Codex, and `npx skills add`.

```text
skills/cloudflare-motion-spacing/
├── SKILL.md                             # Main agent skill instructions & workflow checklist
├── README.md                            # Skill overview, tables, install & usage guide
├── references/
│   ├── spacing-system.md                # Full 4px scale, containers, grids, typography & Tailwind v4 snippet
│   └── motion-system.md                 # Full easing/duration matrices, choreography & reduced-motion policy
├── assets/
│   └── cloudflare-motion-spacing.css    # Zero-dependency, brand-agnostic CSS tokens & utility primitives
├── demo/
│   └── index.html                       # Runnable multi-theme showcase ("Meridian", zero Cloudflare branding)
└── research/
    ├── spacing-audit.md                 # Live Chrome DOM & stylesheet spacing/gap audit report
    ├── spacing-tokens.json              # Machine-readable extracted spacing, grid & typography tokens
    ├── motion-audit.md                  # Live Chrome CDP stylesheets, WAAPI & reduced-motion audit report
    └── motion-tokens.json               # Machine-readable extracted easing, duration & choreography tokens
```

---

## Installation & Usage

### 1. Antigravity

Clone `imforxy/skills` and copy `skills/cloudflare-motion-spacing` into your global or project-local skills directory:

```bash
git clone https://github.com/imforxy/skills.git

# Option A: Global Antigravity skill
cp -r skills/skills/cloudflare-motion-spacing ~/.gemini/config/skills/cloudflare-motion-spacing

# Option B: Project-local workspace skill (run from your project root)
cp -r skills/skills/cloudflare-motion-spacing .agents/skills/cloudflare-motion-spacing
```

> On Windows PowerShell, `~/.gemini/config/skills/cloudflare-motion-spacing` resolves to `$HOME\.gemini\config\skills\cloudflare-motion-spacing`.

Once installed, call `/cloudflare-motion-spacing` directly in chat or ask naturally for Cloudflare-like smoothness, spacious layout rhythm, clean grid/gap proportions, or refined motion craft.

### 2. Claude Code, Cursor, Codex & `skills` CLI

Install directly with the Agent Skills CLI:

```bash
# Agent Skills CLI (works with Claude Code, Cursor, Codex, and compatible agents)
npx skills add imforxy/skills --skill cloudflare-motion-spacing

# Or copy skills/cloudflare-motion-spacing into your agent's skills directory:
# Claude Code (global or project):  ~/.claude/skills/cloudflare-motion-spacing  or  .claude/skills/cloudflare-motion-spacing
# Cursor (project):                 .cursor/skills/cloudflare-motion-spacing
# Codex (project):                  .agents/skills/cloudflare-motion-spacing
```

### 3. Standalone Web Projects (No Agent Required)

#### Plain HTML / CSS

Copy [`assets/cloudflare-motion-spacing.css`](./assets/cloudflare-motion-spacing.css) into your project, link it, and override the neutral `--cf-*` surface, ink, and accent hooks with your own brand palette:

```html
<link rel="stylesheet" href="./cloudflare-motion-spacing.css" />
<style>
  :root {
    --cf-bg: #f8fafc;
    --cf-surface: #ffffff;
    --cf-ink: #0f172a;
    --cf-ink-muted: #475569;
    --cf-border: #e2e8f0;
    --cf-accent: #1d4ed8;
    --cf-accent-hover: #1e40af;
    --cf-accent-ink: #ffffff;
    --cf-hero-bg: #0f172a;
  }
</style>
```

#### Tailwind CSS v4

Copy the `@theme` tokens and `@utility px-section` / `@utility gap-section` block from [`references/spacing-system.md`](./references/spacing-system.md#7-tailwind-css-v4-mapping-snippet), and override `.ease-out` globally to Expo Out:

```css
.ease-out {
  transition-timing-function: cubic-bezier(0.19, 1, 0.22, 1) !important;
}
```

#### React / Next.js / Vue

Import `cloudflare-motion-spacing.css` once at your application root (`app/layout.tsx`, `src/main.ts`, or `App.vue`) so `:root` custom properties stay unscoped, and align any JS animation hooks (`motion/react` `useReducedMotion()`, Vue `<Transition>`, or WAAPI) with `window.matchMedia('(prefers-reduced-motion: reduce)')`.

---

## Interactive Demo

[`demo/index.html`](./demo/index.html) is a self-contained showcase built for a fictional developer infrastructure brand (**Meridian**) with **three non-Cloudflare color themes** (`Slate + Cobalt`, `Paper + Teal`, `Dark + Sky`) proving 100% brand-color agnosticism. It demonstrates every pattern in action:

- Scroll-collapsing `72px -> 54px` header with sticky CTA pill reveal & hover mega-menu
- Immediate-LCP framed hero (`1480px` shell, `40px / 56px` stack) with responsive `50px` pill -> `66px` full-width `12px`-radius mobile CTA slab
- Architectural hairline grids (`gap: 0`, `1px` borders, corner registration squares) and `12-col` asymmetric `8+4 / 4+8` bento grid (`8px` gap, `373px` rows)
- Tactile `.cf-btn` press physics (`160ms`), signature `_link-arrow` (`+20px` underline + arrow glide), `350ms` `clip-path` gliding pill tabs, native `<details>` accordions, pausable infinite marquee, and CSS scroll-driven footer wordmark

### Run Locally

Serve from the **skill folder** (`skills/cloudflare-motion-spacing/`) so `demo/index.html` resolves `../assets/cloudflare-motion-spacing.css`:

```bash
cd skills/cloudflare-motion-spacing

# Python 3
python -m http.server 8080
# Open http://localhost:8080/demo/

# Or Node.js
npx serve .
# Open http://localhost:3000/demo/
```

You can also open `demo/index.html` directly in a browser, or host it in one click with **GitHub Pages** (*Settings -> Pages -> Deploy from a branch -> `main` / `(root)`*, then visit `https://imforxy.github.io/skills/skills/cloudflare-motion-spacing/demo/`).

---

## Empirical Methodology

Every spacing token, container width, cubic-bezier curve, duration, and stagger interval in this repository was measured from live production pages on `2026-12-22` using headless Google Chrome (Playwright + Chrome DevTools Protocol) across `1600px`, `1440px`, `1024px`, and `390px` viewports—capturing `24` author stylesheets, `110` `@keyframes`, `14` `@media (prefers-reduced-motion)` blocks, live `getComputedStyle()`/`getBoundingClientRect()` geometry, WAAPI (`Element.prototype.animate`) traces, and `IntersectionObserver` hooks.

Explore the full raw evidence in [`research/`](./research/spacing-audit.md):
- [`research/spacing-audit.md`](./research/spacing-audit.md) & [`research/spacing-tokens.json`](./research/spacing-tokens.json)
- [`research/motion-audit.md`](./research/motion-audit.md) & [`research/motion-tokens.json`](./research/motion-tokens.json)

---

## License

Released under the [Apache License 2.0](../../LICENSE).
