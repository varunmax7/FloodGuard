# FloodGuard — Design System & Project Brief

> Hand this file to any AI/designer/dev joining the project. It captures **what's built, what's intentional, and the rules to follow** so new work doesn't drift from the existing aesthetic.

---

## 1. Product Overview

**FloodGuard** is India's climate-risk intelligence platform. Two core products:

| Product | Tagline | What it does |
|---|---|---|
| **Risk Horizon** | *"See risk before it becomes loss."* | Forward-looking flood / drought / heatwave risk projections for India's 726 districts. Historical baseline from 1972, projections to 2100, 30m resolution. |
| **Pulse** | *"India's early alarm."* | Real-time, operational early-warning monitor. 6-hourly updates from IMD, CWC, ISRO, ESA Sentinel feeds. Per-hazard pulse variants (flood / drought / heatwave) plus a unified pulse. |

**Audience:** Government agencies, insurance, infrastructure, agriculture, financial institutions, urban planners, researchers.

**Tone:** Serious, editorial, data-forward. Not "tech-startup playful". Closer to *The Economist* / scientific journal aesthetic with a modern web sensibility. Confident, calm, evidence-based. **Never alarmist.** Never emoji.

---

## 2. What's Already Built

All files live under `uploads/`. Treat these as the source of truth — match their style for any new page.

### 2.1 Marketing pages
- `index-standalone-src.html` — **homepage** (hero with warming-stripes viz, products, how-it-works, sectors, CTA strip, footer)
- `how-it-works.html` — pipeline / methodology
- `solutions.html` — top-level "who we serve"
- `who-its-for.html` — sector breakdown
- `floodguard_usecases_page.html` — use cases by sector
- `pricing.html` — pricing & plans
- `about.html` — team / company
- `contact.html` — contact form
- `demo.html` — book-a-demo
- `developers.html` — API & developer docs
- `insights.html` — research / blog index
- `floodguard_blog_page.html` — blog detail / index variant

### 2.2 Product pages (Risk Horizon)
- `flood-risk.html`
- `drought-risk.html`
- `heatwave-risk.html`

### 2.3 Product pages (Pulse)
- `floodguard_pulse_wireframe.html` — unified pulse wireframe
- `drought_pulse_wireframe.html`
- `heatwave_pulse_wireframe.html`
- `pulse_unified.html` — high-fidelity unified pulse

### 2.4 Shared stylesheets
- `styles.css` — **canonical** site stylesheet
- `styles-index.css` — homepage-specific overrides (mostly equivalent to `styles.css` w/ minor hero tweaks)
- `styles-risk.css` — risk-page overrides (currently identical to `styles-index.css`; keep in sync)

### 2.5 Bundle
- `FloodGuard.html` (root) — self-contained bundled build. Don't hand-edit; regenerate from sources.

---

## 3. Brand DNA

- **Name:** FloodGuard (one word, capital F, capital G)
- **Logo wordmark:** `FLOODGU` + `A`(blue accent `#1a6fc4`) + `RD` set in **Bebas Neue**, 3px letter-spacing.
- **Voice:** Authoritative, technical, sparing. Headlines are short, ALL CAPS, often hyphen-broken across lines. Body copy is plain DM Sans, calm and explanatory.
- **No emoji. No illustrations of disasters.** Data viz (warming stripes, maps, charts) carries the visual weight.

---

## 4. Design Tokens

All tokens are declared in `:root` of `styles.css`. **Always reference variables — never hard-code these hexes inline** (the only exception is the existing inline `<style>` on product hero accents).

### 4.1 Color — Hazard palettes (ColorBrewer-derived)

**Flood (Blues)** — primary brand-adjacent color, used for navigation, default accents, "trust" surfaces.
```
--f-darkest:  #08306b
--f-dark:     #08519c
--f-mid:      #2171b5   <- primary brand blue
--f-base:     #4292c6
--f-light:    #6baed6
--f-lighter:  #9ecae1
--f-lightest: #c6dbef
```

**Drought (Oranges/Browns)**
```
--d-darkest:  #7f3b08
--d-dark:     #a63603
--d-mid:      #cc6a14
--d-base:     #e6851a
--d-light:    #fdd49e
--d-lightest: #fef0d9
```

**Heatwave (Reds)** — also used for danger / hover-destructive states.
```
--h-darkest:  #7f0000
--h-dark:     #b30000   <- nav-CTA & btn-dark hover
--h-mid:      #d7301f
--h-base:     #ef6548
--h-light:    #fc8d59
--h-lighter:  #fdbb84
--h-lightest: #fdd49e
```

### 4.2 Color — UI neutrals
```
background:   #ffffff (page), #fafafa (subtle), #fdfcfb (footer)
text:         #111 (primary), #444 (secondary), #666 (muted), #888/#999 (faint), #bbb (placeholder)
border:       #e8e8e8 at 0.5px (--border-px)
dark surface: #0f1117  (CTA strip background)
```

Rules:
- Light editorial site. Never use saturated backgrounds for content sections; reserve color for accent bars, stripes, badges, and the dark CTA strip.
- The single permanent dark surface is the `.cta-strip` near the bottom of every marketing page (`background: #0f1117` with subtle radial gradients on the homepage variant).

### 4.3 Radii & Spacing
```
--radius-sm: 2px   (default — buttons, tags, badges)
--radius:    4px   (cards, code blocks, tooltips)
--pad-h:     44px  (horizontal page padding; 28px @1024, 20px @768)
--pad-v:     64px  (vertical section padding)
```

Borders are **0.5px**, not 1px. This is intentional and is part of the editorial feel — keep it.

---

## 5. Typography

Imported from Google Fonts:
```css
@import url('https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500&family=DM+Serif+Display&display=swap');
```

| Family | Where it's used |
|---|---|
| **Bebas Neue** | All display type: hero H1, page H1, stat numbers, logo wordmark, tile titles, section numbers. ALWAYS uppercase, 1.5-3px letter-spacing. |
| **DM Sans** (300/400/500) | All body text, navigation, buttons, labels, captions. Default body. |
| **DM Serif Display** | Pull quotes, italic emphasis in some headlines (e.g. `<em>resilience</em>`, `<em>live.</em>`). Sparing use only. |
| **JetBrains Mono / Fira Code / Courier New** (monospace stack) | Code blocks on the developers page. |

### 5.1 Type scale (already in CSS)
```
hero-h1       78px (homepage) / 64px (Pulse) / 72px (page-hero)  | line-height 0.92 | Bebas | letter-spacing 1.5-2px
ph-h1         72px  Bebas
rt-title      28px  Bebas  (tile/card titles)
stat-num      56px  Bebas
ph-stat-num   40px  Bebas
rs-val        36px  Bebas  (hero summary numbers)
body          15px  DM Sans  (hero-sub, ph-sub)
default text  13px  DM Sans
labels        10-11px DM Sans, letter-spacing 0.15-0.28em, uppercase
quote-text    18px  DM Serif Display, italic
```

Style classes prefixed `sec-tag`, `ph-tag`, `hero-tag`, `rtile-num`, `footer-col-title` etc. are all small, uppercase, tracked-out labels — **these are the rhythm device** of the design. Use them liberally on new sections.

---

## 6. Layout Skeleton

Every page follows the same chassis:

```html
<div class="page">
  <div class="stripe-col"><!-- left warming-stripe rail, 18px wide --></div>
  <div class="page-content">
    <nav class="nav">...</nav>
    <section class="page-hero"> or <section class="hero">...</section>
    <!-- editorial sections, each typically padded by var(--pad-v) var(--pad-h) -->
    <section class="cta-strip">...</section>
    <footer class="footer">...</footer>
  </div>
  <div class="stripe-col"><!-- right warming-stripe rail --></div>
</div>
```

- **The two `.stripe-col` rails are signature.** Each is 18px wide and filled top-to-bottom with the warming-stripes color sequence. They appear on every page and tie the brand together visually.
- The homepage adds an interactive stripes viz panel inside the hero (`#stripes-viz`) with filter tabs (all / flood / drought / heatwave / mixed) and hover flyouts. See `index-standalone-src.html` lines 1-500 for the full pattern.
- Sticky nav at top, dark CTA strip + light footer at bottom.

---

## 7. Component Inventory

All components live in `styles.css`. Use these class names verbatim.

### 7.1 Navigation
- `.nav` — sticky, 0.5px bottom border, white bg
- `.logo` — Bebas Neue 26px, the `.a` inside is blue
- `.nav-links` — DM Sans 13px, gap 28px
- `.nav-cta` — dark pill button, hover turns red (`--h-dark`)

### 7.2 Buttons
- `.btn-dark` — black bg, white text, 13px, radius 2px
- `.btn-outline` — gray border, dark text
- `.btn-sm-dark` — smaller variant
- `.cta-btn-w` / `.cta-btn-o` — white / ghost variants used inside the dark CTA strip
- Hover: `.btn-dark` -> red `--h-dark` background

### 7.3 Section heading device
```html
<div class="sec-tag">-- Section Label</div>
<h2 class="...">SECTION HEADLINE</h2>
```
The `.sec-tag` (10px uppercase tracked) above a Bebas heading is the standard editorial section opener.

### 7.4 Cards / tiles
- `.rtile-accent` — 4px-tall colored bar at top of a tile
- `.accent-flood` / `.accent-drought` / `.accent-heatwave` — pre-baked gradient fills for that 4px bar
- `.rtile-num` (eyebrow) -> `.rt-title` (Bebas) -> `.rt-desc` -> `.rt-link` (uppercase underline)

### 7.5 How-it-works grid
- `.how-grid` — 3-col bordered grid, no inner padding on the grid itself
- `.how-step` — each cell, right-bordered, `.hs-num` is a giant ghost number in `#f0f0f0`

### 7.6 Sector cards
- `.sector-card` — bordered card, icon left, text right. We use Bebas-styled placeholder marks instead of emoji.

### 7.7 Quotes
- `.quote-mark` (huge serif ") -> `.quote-text` (DM Serif italic) -> `.quote-author` (avatar + name + role)

### 7.8 Logo pills
- `.logo-pill` — bordered Bebas wordmarks in a row (for "trusted by" / partner strips)

### 7.9 CTA strip (dark)
- `.cta-strip` — `#0f1117` bg, two-column grid (headline+buttons left, capability list right)
- `.cta-h` — 56px Bebas, can color words via `.r` (red) / `.b` (blue) spans
- `.cta-capability` — vertical list with colored dots

### 7.10 Footer
- `.footer` — top border, 4-col grid (logo+tagline | links x 3)
- `.footer-bottom` — copy left, region badge right

### 7.11 Data viz
- **Warming stripes:** column of `.stripe-bar` divs, each filled by year-specific severity color (blues / oranges / reds depending on hazard, gray for "mixed").
- Hover behavior: dim siblings, show floating `.stripe-flyout` (year, event, severity bar).
- Filter tabs `.sf-btn` with `.sf-active` modifier; the active underline color matches the filter's hazard color.
- Used as both the page rails AND the homepage hero viz panel.

### 7.12 Forms
- `.form-group`, `.form-label`, `.form-input`, `.form-select`, `.form-textarea` — clean, 0.5px borders, focus turns border to `--f-mid` (blue).

### 7.13 Tables
- `.data-table` — minimal, 0.5px bottom borders, uppercase 10px headers, row hover `#fafafa`.

### 7.14 Severity badges
- `.sev-badge` + one of `.sev-extreme` / `.sev-high` / `.sev-medium` / `.sev-watch`. Tiny uppercase pills with the hazard color over an 8% tinted background. Use these consistently — don't invent new severity colors.

### 7.15 Code blocks
- `.code-block` with `.kw` / `.str` / `.num` / `.key` / `.cmt` / `.prop` syntax-highlight spans. Used on developers page.

---

## 8. Established Patterns & Conventions

### 8.1 Headline pattern
Hero / page headlines are **Bebas, ALL CAPS, hyphen-broken across lines, with one or two words tinted in hazard color** via `<span class="r">` (red), `<span class="b">` (blue), or inline `style="color:#cc6a14"` (orange/drought).

Examples (do not invent new colorways):
- Homepage: `SEE RISK / BEFORE IT / BECOMES / LOSS.` — "LOSS." tinted blue
- Flood Risk: `FUTURE FLOOD RISK, MAPPED ACROSS SPACE AND TIME.` — "FLOOD" tinted blue
- Drought Risk: `UNDERSTAND HOW WATER STRESS IS EVOLVING.` — "WATER" tinted orange
- Heatwave Risk: `FUTURE HEATWAVE RISK` — "HEATWAVE" tinted red
- Pulse: `PULSE / INDIA'S / EARLY / ALARM` — "INDIA'S" blue, "EARLY" red

For non-CAPS pages (Contact, Demo, Pricing, Developers, Solutions, Insights), use DM Sans with an italicized DM Serif word for emphasis: `Let's build / <em>resilience</em> / together.`

### 8.2 Eyebrow + headline + sub
Every page-hero follows this triple:
1. `.ph-tag` or `.hero-tag` — small uppercase eyebrow (often hazard-colored)
2. `.ph-h1` / `.hero-h1` — Bebas display headline
3. `.ph-sub` / `.hero-sub` — DM Sans 15px, max-width ~480px

Then either buttons (`hero-btns`) or a stats row (`.ph-stats` divided by 0.5px border).

### 8.3 Color application rules
- Flood pages -> blue accents
- Drought pages -> orange/brown accents
- Heatwave pages -> red accents
- General pages (about, pricing, contact) -> blue accent (flood is the default brand color)
- Pulse -> mixes all three (it's the multi-hazard product)

### 8.4 Density & rhythm
- Wide horizontal padding (44px), generous vertical (64px) — give content air.
- Sections separated by 0.5px borders, not boxes/shadows.
- Numbers and stats lean big (Bebas 36-78px); supporting text stays tiny (10-15px). The contrast is the point.

### 8.5 Animation
Subtle and purposeful only:
- `pulse` (1.8s) on live-alert dots
- `heroLaunchPulse` / `heroLaunchBlink` / `heroLaunchTextFlash` on the homepage hero "now live" badge
- `ctaRedPulse` for urgent CTAs
- `vizFadeIn` on the stripes viz
- `gradientFlow` and `fadeInUp` defined but used sparingly

Never add bouncy / decorative animation. Microinteractions for live-data feel, not delight.

---

## 9. Likes & Dislikes (Editorial Notes)

### What I like — keep doing this
- 0.5px borders everywhere
- Bebas Neue display + DM Sans body — sharp contrast in weights and proportions
- Tracked-out 10px uppercase eyebrow labels above every section
- Warming-stripes rails on the left and right of every page
- Hazard-color tinting on individual words inside ALL-CAPS headlines
- Severity badges as flat pills with 8% tinted bg
- Editorial section dividers (0.5px line) instead of card shadows
- Single dark CTA strip near the page foot — it's the only dark surface
- The hero "now live" pulse pill on the homepage
- Generous stat numbers (Bebas 56px+) next to tiny 12px labels
- ColorBrewer palettes — they're scientifically credible and visually coherent

### What I don't want — avoid
- Emojis (we have zero — keep it that way)
- Gradient buttons or glassmorphism
- Drop shadows on cards (we use borders, not shadows, except for floating tooltips/flyouts)
- Decorative SVG illustrations of floods / droughts / sun. Use data viz instead.
- Hand-rolled icons. If you need an icon, use a tiny Bebas number or a colored dot.
- Inter / Roboto / system-font defaults (we committed to Bebas + DM Sans)
- New accent hues outside the three ColorBrewer ramps
- Saturated section backgrounds
- Rounded corners larger than 4px
- Bouncy / spring animations
- Marketing-cliche copy ("Unlock your potential", "Transform your business"). Stay precise and technical.

---

## 10. Content Conventions

- Geographies: India only. References "726 districts", "1972 baseline", "to 2100", "30m resolution" — these are canonical.
- Data sources cited: **IMD, CWC, ISRO, ESA Sentinel, ERA5**. Mention them when relevant — it's a credibility signal.
- Update cadence for Pulse: **every 6 hours**.
- Forecast horizons: Pulse = operational (hours-days), Horizon = strategic (years-decades to 2100).
- Sectors covered: Insurance, Infrastructure, Agriculture, Government, Financial Institutions, Urban Planning, Research.

---

## 11. File / Naming Conventions

- New marketing pages live at the project root or `uploads/` and link to `styles.css`.
- HTML file names are kebab-case (`flood-risk.html`, `how-it-works.html`) — except a few legacy `_` underscore files (`floodguard_blog_page.html`). Prefer kebab-case for anything new.
- One CSS variable system in `:root`. Don't create a second variable namespace.
- If a page needs page-specific styles, put them in a `<style>` block in the `<head>` *after* the `styles.css` link — see `index-standalone-src.html` for the pattern.

---

## 12. Pages Still to Build / Open Questions

(Fill these in as you scope work — keeping the list here so the next collaborator knows the gaps.)

- [ ] Login / authenticated dashboard shell
- [ ] Per-district drill-down pages
- [ ] Reports / downloadable PDF previews
- [ ] Search & filtering UI for insights/blog
- [ ] Mobile-specific menu (current `<768px` just hides `.nav-links`)
- [ ] 404 / error pages
- [ ] Legal: privacy, terms, security

---

## 13. Quick Reference — "How do I...?"

**Add a new section header?**
```html
<section style="padding: var(--pad-v) var(--pad-h);">
  <div class="sec-tag">-- Methodology</div>
  <h2 style="font-family:'Bebas Neue',sans-serif; font-size:56px; letter-spacing:2px; line-height:0.95;">
    HOW THE <span style="color:var(--f-dark);">SCORE</span> IS BUILT
  </h2>
</section>
```

**Add a stat row?**
```html
<div class="ph-stats">
  <div>
    <div class="ph-stat-num">726</div>
    <div class="ph-stat-lbl">DISTRICTS COVERED</div>
  </div>
  <!-- repeat -->
</div>
```

**Add a hazard tile?**
```html
<div style="border:var(--border-px); border-radius:4px; overflow:hidden;">
  <div class="rtile-accent accent-flood"></div>
  <div style="padding:28px 32px;">
    <div class="rtile-num">01 / FLOOD</div>
    <div class="rt-title">FLOOD RISK</div>
    <div class="rt-desc">...</div>
    <a class="rt-link" style="color:var(--f-mid);">Explore -></a>
  </div>
</div>
```

**Add a severity badge?**
```html
<span class="sev-badge sev-high">High</span>
```

---

*End of design.md — keep this file updated whenever you change a token, add a component, or change a convention.*
