---
name: web-craft
description: >-
  Style-agnostic web design, UI/UX craft, copy editing, visual asset quality,
  and headless-browser verification workflow. Use this skill whenever building,
  redesigning, or polishing any website, landing page, product showcase, web
  app, dashboard, portfolio, or frontend interface to avoid generic AI templates
  and visually verify rendered output before shipping.
---

# Web Craft

Build websites and web interfaces with intentional design, disciplined copy,
sharp visual assets, and verified rendering — in any visual style, product
category, or language.

## 1. Execution Workflow

Work through these four stages in order. Do not jump straight to layout code.

### 1.1 Earn Every Element (Intent First)
- Name the page's exact job (inform, convert, demonstrate, or operate a tool)
  and list the minimum sections and interactive controls needed to fulfill it.
- Strip cross-genre clutter: no decorative non-functional controls or fake app
  chrome on an informational page; no marketing fluff delaying a functional
  tool.
- Omit eyebrow tags, decorative divider rules, extra sections, and footers
  unless they carry real content, navigation, or legal utility.

### 1.2 Commit to One Genuine Visual Direction & Craft Floors
- Before writing layout CSS, lock explicit design tokens tailored to the
  subject (dark, light, high-contrast, vibrant, minimal, technical, editorial):
  - **Palette & contrast:** define clear surface elevation steps and 1 dominant
    primary accent (semantic status colors only when functional). Enforce
    **≥4.5:1** contrast for body text and **≥3:1** for large text, icons, and
    interactive borders.
  - **Focal hierarchy:** establish one unmistakable primary focal element per
    viewport instead of equal-weight grids of identical boxes.
  - **Typography craft:** establish clear display-vs-body scale contrast,
    `1.45–1.65` body line-height, `font-variant-numeric: tabular-nums` for
    aligned numbers/prices/tables, and verify loaded web fonts cover the target
    language's diacritics.
  - **Interactive states:** style real `:hover`, `:focus-visible`, `:active`,
    and disabled/empty states on every control.
- Reject **both** AI clichés:
  - **Default AI SaaS slop:** generic indigo/violet gradients, uniform 3-column
    white bento cards, floating pill badges over every heading, stock sparkles
    and checkmark lists.
  - **Performative anti-slop cosplay:** forced beige/paper backgrounds,
    editorial serifs, `01 / SECTION` numbering, or faux stamps applied
    regardless of what the product actually is.

### 1.3 Craft and Inspect Visual Assets (When Used)
- When the design uses illustrations, custom graphics, or photography, create,
  trace, or source them *before* locking section geometry so containers fit
  real aspect ratios rather than squashing art into preset boxes.
- **Lock one visual voice across scales:** never mix generic stock UI icon-pack
  glyphs in the same visual role alongside custom illustrations or bespoke
  product artwork.
- **Respect the medium:** do not bolt clashing digital overlays (thick sticker
  outlines, mismatched drop shadows, artificial color washes) onto organic or
  textured art, and eliminate unblended background seams.
- **Zoom-inspect before wiring in:** inspect every generated or edited asset at
  full resolution before placing it in HTML. Reject anatomical or physical
  impossibilities, garbled embedded text, muddy edges, and stray artifacts.
- **Guarantee Retina density:** deliver clean Bézier `.svg` vectors (smooth
  contours, no jagged auto-trace artifacts or embedded low-res bitmaps) or
  raster images at **≥2×** their largest rendered CSS dimensions for all
  generated or authored assets.

### 1.4 Run a Ruthless Copy-Cut Pass
- Ground every claim strictly in user-supplied facts. Never invent metrics,
  durations, customer counts, pricing, or acronyms.
- Ban sales-pitch formulas (`"X instead of Y"`, `"Reimagine..."`, `"Built for
  the future of..."`) and poetic slogans; write direct, plain human copy in the
  user's language.
- Cut ~50% of first-draft UI and marketing copy: delete throat-clearing intros,
  restatements between headings and body text, and eyebrow tags echoing the
  heading below (preserve user-supplied factual text intact when requested).
- **Show, don't tell inside UI elements:** inside live components or product
  previews, render realistic user-facing data and states — never stuff
  meta-copy explaining how the product works into UI slots, and never leave
  lorem or artificial placeholder filler where real content belongs.
- **Balance line measures:** constrain prose paragraphs to roughly `45–65ch`
  and apply `text-wrap: balance` on headings and short leads to avoid sprawling
  lines and 1–2 word desktop orphans.

## 2. Anti-Slop Red-Flag Gate (Binary Pass/Fail)

Audit the rendered build against every item below. **Any single failure blocks
shipping** until fixed.

| # | Red Flag (Fail Condition) | Required Fix |
|---|---|---|
| 1 | **Duplicate title on screen 1:** Sticky header/nav brand repeats the hero `<h1>` while `<h1>` is visible at `y = 0`. | Defer header brand until scrolled past `<h1>`, or keep nav title and hero `<h1>` distinct. |
| 2 | **Formulaic or fabricated copy:** `"X instead of Y"` headline, poetic slogan, or any user-unsupplied stat/duration/acronym. | Rewrite in direct, factual prose using only supplied specifics. |
| 3 | **Self-narrating or dummy UI:** UI component/preview stuffs explanatory meta-copy into interface slots or shows lorem/placeholder filler. | Render realistic user-facing data and states; move product explanations outside UI slots. |
| 4 | **Mismatched visual craft:** Stock UI icons placed beside bespoke illustrations in the same role, or clashing digital effects bolted onto organic art. | Unify artwork under one visual voice and respect the native medium. |
| 5 | **Sub-Retina or flawed assets:** Authored/generated non-SVG `<img>` below `2×` native pixel density, visible compression/background seams, or anatomical/physical errors and stray artifacts. | Regenerate at `≥2×`, clean seams, or convert to clean Bézier `.svg`; re-inspect zoomed. |
| 6 | **Broken mobile first fold (`390×844`):** Horizontal overflow/clipping, primary headline or core action pushed below the fold, touch targets `<44×44px`, or a visual awkwardly severed at the fold edge (e.g., next section's graphic peeking without its heading). | Adjust mobile spacing, tap targets, and media sizing so the fold frames cleanly. |
| 7 | **Redundant structural chrome:** Nested card-in-card boxes, double borders, decorative full-bleed dividers, redundant eyebrow tags, fake controls, or empty footers where whitespace works better (functional hairline separators/table borders in dense data UIs are fine). | Remove redundant chrome and establish hierarchy with spacing and typography. |
| 8 | **Contrast, typography, or state failures:** Body text `<4.5:1` or large text/UI `<3:1` contrast, prose `>70ch`, 1–2 word orphans on key headings/leads, missing `tabular-nums` on aligned numbers, unloaded fallback fonts, or missing `:hover`/`:focus-visible` states. | Fix tokens, font loading, line measures, numeric alignment, and interactive states. |
| 9 | **Runtime or broken media errors:** Any console/page error, HTTP `>=400` asset failure, broken `<img>`, or overlapping/clipped elements. | Resolve errors, asset paths, and responsive layout collisions before shipping. |

## 3. Mandatory Headless-Browser Verification Loop

Never ship or present visual work blind. Before your final reply:

1. Serve the site locally (avoid `file://` path/CORS differences) and capture
   **4 views** via Playwright or headless Chrome:
   - **Desktop first fold:** `1440×900` at `2×` DPR (`y = 0`).
   - **Full desktop page:** `1440px` wide, full scroll height.
   - **Mobile first fold:** `390×844` at `2×` DPR (`y = 0`).
   - **2× asset sharpness & DOM/runtime audit:** automated hard-gate script
     (non-zero exit on overflow, runtime/HTTP errors, broken images, or failed
     fonts) plus visual inspection of custom artwork at native or `2×` zoom.
2. **Independent Critic Pass (no self-review on full builds):** For any full
   page build or major redesign, delegate the final visual audit to a **fresh,
   read-only verifier subagent** (or dedicated `critic` in a swarm of
   subagents) that captures and inspects all 4 views against the 9-item
   Red-Flag Gate and reports concrete failures back to the builder. Never act
   as your own sole final judge on full builds (self-verification via headless
   screenshot is fine for small targeted edits such as 1-line CSS tweaks).
3. Fix every failing item, re-capture, and re-verify until all hard gates and
   critic checks pass (on unbundled static HTML/CSS sites, bump `?v=N` query
   params on changed files so browsers never pair fresh HTML with cached
   CSS/images).

### Scaling Up (Optional Swarm)
- Do **not** spin up a swarm of subagents for small edits or single-pass tweaks.
- For ground-up multi-asset builds, split by non-overlapping file ownership:
  visual assets (`illustrator`), frontend (`builder`), and independent visual
  auditor (`critic`).

See [references/verification.md](./references/verification.md) for runnable
Playwright and headless-Chrome capture commands, the hard-gating DOM/Retina
audit script, and vector/raster asset checks.
