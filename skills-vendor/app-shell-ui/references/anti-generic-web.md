# Website Mode - Anti-Generic Visual Discipline

Local reference absorbed from Google Gemini's `gemini-frontend-design` skill
(google-gemini/demolab, Apache-2.0, snapshot 2026-12-02). Read this file for new or
redesign-authorized **Website Mode** pages after `web-frontend.md`; it sharpens the visual
defaults there with concrete anti-"AI look" rules. It does not apply to App Mode, and it never
overrides an incumbent brand, design system, or explicit user style request. Existing-interface
局部修复 keeps the original design.

## 1. Color: explore beyond the two reflex palettes

Models reflexively reach for warm beige/cream + rust/terracotta (triggered by words like
"artisanal", "craft", "food", "warm", or a vintage decade) or dark slate + neon purple glow.
Unless the brief specifically calls for one of these, explore a wider spectrum: bold chromatic
color-blocking; deep roast, forest, ink, or marine darks; cool architectural stone or silver;
sunlit pastels; crisp gallery light. Derive palette, contrast, and layout rhythm from the
subject's real materials, environment, and audience rather than category reflexes.

## 2. Typography: strict body discipline, hero freedom

- At most 2 font families. Do not add a 3rd monospace face for prices, timers, or counts — use
  `font-variant-numeric: tabular-nums` on the body font instead (code/docs/terminal tools exempt).
- Choose typefaces that fit the subject's character; do not default every creative or consumer
  brief to display-serif + generic-sans. Geometric, neo-grotesk, or expressive sans display faces
  can be the stronger primary choice.
- Lock at most 3 font sizes across the page body (e.g. `--text-heading`, `--text-body`,
  `--text-sm`). Differentiate subheadings, buttons, and labels via weight, family, and color —
  not intermediate 20–24px steps. A 4th compact step is allowed only for an explicitly requested
  dense dashboard or multi-column data table. The above-the-fold hero `<h1>` and the navbar
  wordmark do not count against the limit; give them bold architectural scale.
- Never place text below 13px (`0.8125rem`) above the fold.
- All body paragraphs and body lists render at one consistent scale: no oversized `.lead`
  paragraph above smaller ones, no caption-sized bullet lists. Body prose stays ≤ 65ch; tighten
  display tracking to −0.02em…−0.05em. UI labels and table headers use sentence case, not
  tracked-out ALL CAPS micro-labels.

## 3. Opening screen: match the format, bold hero when earned

- Content-first formats — news fronts, blogs, dashboards, analytics consoles, docs, search or
  directory indexes, utility tools, minimalist resumes — open directly into live content,
  masthead + story grid, workspace, or document sheet. Never push real articles, controls, or
  data below a 100vh marketing banner.
- When a hero is earned (brands, products, storefronts, events, portfolios, long-form stories),
  abandon the 50/50 split template (left H1 + paragraph + button + link + rule + stat columns
  beside a right media box). Let the headline and lead visual command the full width, center, or
  depth of the viewport.
- Hero copy stays razor-sharp: oversized display type (`clamp(3.5rem, 7.5vw, 8rem)`, line-height
  0.9–1.0 when word count allows) or full-bleed imagery does the heavy lifting; at most 1–2 short
  supporting lines (≤ 25 words) and one clear primary action. No 3–4 item KPI/spec footer strip
  or divider row at the hero bottom.
- Sample spatial directions (adapt, combine, or invent — never assign mechanically by business
  type): centered monumental headline over a wide interactive stage; full-bleed photographic or
  living-canvas takeover from `top: 0` behind a borderless header; layered depth with display
  lettering behind a cutout subject; wall-to-wall poster typography with chromatic color-blocking.
- Kinetic hero typography (staggered entrances, `<svg><textPath>` ribbons, variable-weight
  response) must render visibly and legibly at rest — never stuck at `opacity: 0` — and honor
  `prefers-reduced-motion`.
- Desktop navigation stays on a single compact line with the brand wordmark noticeably stronger
  than menu links. Hero surfaces bleed to `y = 0` behind a borderless header; a fixed header gains
  clean surface separation once scrolled.
- Sustain the same ambition below the fold to the footer; do not drop into generic three-column
  card rows after screen one.

## 4. Decorative patterns to avoid

- No pre-heading eyebrows/kickers, no decorative non-interactive chips/badges/category tags of
  any shape above headings, over images, or inside cards. Sections start directly with the
  `<h1>`/`<h2>`; metadata uses plain typographic hierarchy. Bordered/capsule shapes are reserved
  for interactive controls or genuine semantic status cells in data tables.
- No button walls: at most one primary CTA per content section; do not auto-pair a ghost button
  or underlined link unless the workflow genuinely needs two distinct actions. Mode/size/filter/
  settings choices use segmented toggles, tabs, radios, switches, or `<select>` — not clusters of
  bordered buttons.
- No nested card cages: group content with whitespace, 1px dividers, or surface tint instead of
  bordered cards inside cards.
- No decorative numbering (`01`, `02`, `[ 01 / 04 ]`, Roman numerals) unless steps are a genuine
  sequence; no synthetic "LIVE" dots, "SCROLL" cues, or rotated edge text.
- Copy: lead headings with user benefits, not raw specs ("Lightweight shell", not "2.6 kg Cabin
  Mass"); cut filler ("seamless", "elevate", "reimagined"), stacked adjectives, and fourth-wall
  design commentary. Keep headlines whole without `<br><em>` italic splits. Avoid em-dashes and
  spaced en-dashes in generated copy; preserve user-supplied text verbatim.

## 5. Imagery and motion calibration

- One unique visual per item where imagery earns its place; skip decorative photos inside dense
  workspaces. Match generated aspect ratio to the CSS container; keep lighting and palette
  consistent across the set. Compose clean negative space so overlaid type hits WCAG AA contrast
  without muddy full-screen scrims. Never guess external image URLs or hardcode machine-local
  paths; without an approved image tool, craft inline SVG/CSS visuals or use supplied assets.
  Image generation is a paid call: zero budget by default, explicit user approval required.
- Interactive transitions stay brisk (140–240ms, ease-out such as
  `cubic-bezier(0.22, 1, 0.36, 1)`); animate `transform`/`opacity`/`clip-path`, never
  `transition: all` or `ease-in`; no idle bobbing loops. Utility tools, news feeds, recipes, data
  views, and sidebar menus keep scrolling native and immediate.

## 6. Pre-delivery audit additions

On top of `web-frontend.md` §8 gates, audit before finishing:

- [ ] Opening format fit: content formats open into live content with zero marketing banner;
      hero-led pages use a bold non-split composition bleeding to `y = 0`, ≤ 25 words of support
      copy, one primary action, no bottom KPI strip.
- [ ] Typography: ≤ 2 families (tabular-nums instead of a 3rd mono), ≤ 3 body size steps (hero
      and wordmark exempt), consistent body/list scale, sentence-case labels, zero < 13px text
      above the fold.
- [ ] Zero decorative clutter: no eyebrow kickers, decorative chips/badges, numbered heading
      prefixes, fake LIVE/SCROLL cues, button walls, or card-in-card boxes.
- [ ] Copy & transition hygiene: benefit-led headings, whole headlines, zero em-dashes in
      generated copy, explicit transition properties, reduced-motion honored.
- [ ] Rendered inspection covers the opening viewport AND scrolled below-the-fold sections at
      true desktop height plus a 390×844 mobile view; verify single-line nav, scrolled header
      separation, sustained hierarchy to the footer, zero horizontal overflow or clipped
      display words. Fix in one focused pass.