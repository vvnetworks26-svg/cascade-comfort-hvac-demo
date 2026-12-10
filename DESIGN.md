---
name: Cascade Comfort HVAC — The Gauge Bridge
description: A vintage precision-instrument panel where every trust claim is a physical gauge reading, not a stated number.
world: "signals-instruments-vu-meter-bridge"
colors:
  bg-ground: "#0d1013"
  bg-panel: "#15191d"
  bg-card: "#1c2126"
  bezel: "#3a4046"
  bezel-lo: "#272d33"
  dial-face: "#f1ead6"
  dial-ink: "#1d1a12"
  dial-muted: "#6d6450"
  ink-primary: "#f3f1ea"
  ink-secondary: "#c7ccd1"
  ink-tertiary: "#8d949b"
  accent-brass: "#c9973f"
  accent-brass-hi: "#e3b765"
  accent-brass-deep: "#8a641f"
typography:
  display:
    fontFamily: "Archivo, sans-serif"
    fontSize: "36px"
    fontWeight: 800
    lineHeight: 1.18
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Archivo, sans-serif"
    fontSize: "30px"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Archivo, sans-serif"
    fontSize: "16px"
    fontWeight: 800
    lineHeight: 1.3
  body:
    fontFamily: "Archivo, sans-serif"
    fontSize: "15.5px"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Archivo, sans-serif"
    fontSize: "11px"
    fontWeight: 700
    letterSpacing: "0.07em"
rounded:
  pill: "20px"
  lg: "10px"
  md: "8px"
  sm: "6px"
  xs: "4px"
  switch: "3px"
spacing:
  xs: "12px"
  sm: "20px"
  md: "32px"
  lg: "50px"
  section: "84px"
components:
  button-primary:
    backgroundColor: "{colors.accent-brass}"
    textColor: "#1a1200"
    rounded: "{rounded.switch}"
    padding: "10px 18px"
  button-primary-hover:
    backgroundColor: "{colors.accent-brass-hi}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.switch}"
    padding: "10px 18px"
  card-gauge:
    backgroundColor: "{colors.bg-card}"
    rounded: "{rounded.lg}"
    padding: "18px 14px 16px"
  card-nameplate:
    backgroundColor: "{colors.dial-face}"
    textColor: "{colors.dial-ink}"
    rounded: "{rounded.md}"
    padding: "24px"
  field-input:
    backgroundColor: "{colors.bg-ground}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.xs}"
    padding: "10px 12px"
---

# Design System: Cascade Comfort HVAC — The Gauge Bridge

## Overview

**Creative North Star: "The Gauge Bridge"**

A vintage precision-instrument panel: dark ink-navy ground, brushed-steel bezels, cream/ivory glass gauge faces, and one warm brass accent spent sparingly. The system's governing idea, carried through from the direction contract into the shipped code without compromise, is that proof is mechanical rather than asserted — the four hero stats are calibrated instruments with ticks, a "proven zone" arc, and a needle that sweeps into its resting value on load, not stat cards with a big number over a caption. Everything else on the page (plates, buttons, badges, nameplate review cards, the contact "console") borrows its material logic from the same panel: layered dark gradients and hairline bezel borders standing in for brushed steel, with brass reserved for the handful of places that should feel "live" (needle tips, the CTA switch, the open-24/7 LED, icon accents).

The executed palette diverges from PRODUCT.md's stated "navy / blue / orange" brand commitment — the direction roll's user steer ("make it more professional and elegant") pulled the world from rustic workshop materials toward this refined brass/steel/glass register, and the shipped build is the source of truth this document records. Orange survives only as its antique-gold/brass cousin.

**Key Characteristics:**
- Instrument-panel surfaces: dark gradient fills + 1px bezel borders, never flat single-color cards.
- Proof is mechanical: gauges with ticks, arcs, and animated needles, not numeral-plus-label stat blocks.
- One typeface (Archivo, 400–800) carries every role; no second display face, no monospace.
- Brass is rare by design — it marks the handful of elements meant to read as "powered" or "proven."
- Authored single-stroke outline SVG icons throughout; never emoji, never a filled glyph.

## Colors

A near-black instrument-panel ground, a cream dial-face surface reused as a card material, and one warm brass accent spent only where something should read as live or proven.

### Primary
- **Brass** (`#c9973f`): the system's one accent — needle tips/hub, the "OPEN 24/7" LED, CTA button fill, icon color on cards, label/tag highlights, focus borders on inputs.
- **Brass Hi** (`#e3b765`): hover state for brass buttons, LED highlight, focus-visible outline color.
- **Brass Deep** (`#8a641f`): borders on brass elements, pill-tag borders, text-selection background.

### Secondary
- **Dial Face / cream** (`#f1ead6`, radial-gradient toward `#dccfa6`): the "glass" gauge-face material, reused wholesale as the review-card ("nameplate") surface — the one light surface in an otherwise dark system.
- **Dial Ink** (`#1d1a12`): text and needle color on the cream dial surface.
- **Dial Muted** (`#6d6450`): secondary text on cream (tick marks, review location line).

### Neutral
- **Ground** (`#0d1013`): page background, topbar, recessed input-field background.
- **Panel** (`#15191d`): header/section alternating background, hero radial-gradient end stop.
- **Card** (`#1c2126`): service-card and panel-gradient near stop.
- **Bezel** (`#3a4046`): the standard 1px border on every panel-style card, gauge, and console.
- **Bezel Lo** (`#272d33`): section dividers, lighter borders (topbar, trust strip, footer).
- **Ink Primary** (`#f3f1ea`): headings and highest-emphasis text.
- **Ink Secondary** (`#c7ccd1`): default body copy.
- **Ink Tertiary** (`#8d949b`): labels, meta text, muted copy (hours, footer links).

### Named Rules
**The Rare Brass Rule.** Brass never fills a surface — it marks a tip, a hub, a single LED, a button fill, or a label accent. The moment it would read as a flood of color instead of a point of light, it's wrong for this system.

## Typography

**Display Font:** Archivo (self-hosted, weights 400–800; sans-serif fallback)
**Body Font:** Archivo — same family, different weight/size step
**Label/Mono Font:** none — the system deliberately has no second face

**Character:** One typeface carrying the full range from engraved-plate headline weight down to uppercase instrument labels, through weight and size alone.

### Hierarchy
- **Display** (800, 36px / 1.18, mobile 28px): the engraved hero headline plate only.
- **Headline** (800, 28–30px): section headings (`.services h2`, `.reviews h2`, `.contact h2`).
- **Title** (800, 16–17px): card/section sub-headings (service titles, console title).
- **Body** (400, 15.5–16px / 1.55–1.65): lead paragraphs and running copy.
- **Label** (700, 11–11.5px, letter-spacing .06–.07em, uppercase): gauge labels, form field labels, pill tags, topbar pill, footer headings.

### Named Rules
**The One-Face Rule.** Archivo is the only typeface anywhere on the page. A second display face or a monospace "technical" accent is not part of this system, even for gauge values or data-like content — weight and scale do that job instead.

## Layout

A centered `1140px` max-width container (`padding: 0 24px`) with generous section rhythm (`section { padding: 84px 0 }`). The hero composition is two-pole at first viewport: a brand plate (bottom-left) and an engraved headline plate (top-right) share a baseline via `.plate-row { display:flex; justify-content:space-between; align-items:flex-end }`; the brand plate (`.plate-brand`) is hidden below 640px because the sticky nav already carries the brand there, and `.plate-row` collapses to block layout at that width.

Grids used: four-column gauge row (`repeat(4,1fr)`, 22px gap) collapsing to 2-column at 640px; two-column service grid (20px gap) collapsing to 1-column at 760px; three-column review grid (20px gap) collapsing to 1-column at 900px; two-column contact grid (50px gap) collapsing to 1-column at 860px; four-column footer grid (32px gap) collapsing to 2-column at 760px.

Breakpoints actually used: `640px`, `760px`, `860px`, `900px`.

## Elevation & Depth

A hybrid system. Most depth comes from material layering, not shadows: panel surfaces are a diagonal dark gradient (`linear-gradient(160deg, var(--bg-2), var(--bg-1))`) plus a 1px `--bezel` border, simulating a brushed-steel panel rather than a flat card lifted by a shadow. True shadows exist in two distinct roles: soft ambient elevation for raised elements (plates, cards, buttons), and inset shadows for anything meant to read as recessed into the panel (the contact form's debossed fields).

### Shadow Vocabulary
- **Switch elevation** (`box-shadow: 0 3px 8px rgba(0,0,0,.35)`): the only shadow on any CTA/button (`.switch`) — soft and neutral, never a hard offset.
- **Plate elevation** (`inset 0 1px 0 rgba(255,255,255,.04), 0 2px 6px rgba(0,0,0,.3)` / `0 2px 10px rgba(0,0,0,.3)` on the headline plate): a faint top highlight plus ambient drop, used on the two hero plates.
- **Nameplate elevation** (`box-shadow: 0 10px 24px rgba(0,0,0,.35)`): the deeper lift under the cream review cards, which sit directly on the dark ground.
- **LED glow** (`box-shadow: 0 1px 2px rgba(0,0,0,.45)` over a radial-gradient fill): the "OPEN 24/7" indicator light.
- **Debossed field** (`box-shadow: inset 0 2px 4px rgba(0,0,0,.35)`): console inputs/selects/textareas, recessed into the near-black field background.

### Named Rules
**The Soft-Switch Rule.** Every button shadow in this system is soft and neutral (`0 3px 8px rgba(0,0,0,.35)`). A flat, hard-offset "costume" shadow has no place here — it belongs to a different (neobrutalist) world, not this one.

## Shapes

Small, consistent radii throughout — nothing sharp, nothing heavily rounded. Standard panel cards (gauges, service cards, console) use `10px`; hero plates use `6px`; review nameplates use `8px`; form fields use `4px`; buttons use the dedicated `--radius: 3px` token; badges, the topbar pill, and tag chips use a full `20px` pill. A 1px `--bezel` border is the recurring edge treatment on every panel-gradient surface; the cream dial/nameplate surfaces are borderless, relying on their shadow and color shift to read as a distinct material instead.

## Components

### Buttons ("Switches")
- **Shape:** `3px` radius (`--radius`), never a pill, never square.
- **Primary:** brass fill (`#c9973f`), near-black text (`#1a1200`), 1px `--accent-deep` border, `10px 18px` padding, soft elevation shadow. Hover brightens the fill to `--accent-hi`.
- **Ghost:** transparent fill, `--ink-0` text, 1px `--bezel` border, no shadow; hover shifts border/text to brass.
- Both variants share the same shape, padding, and type — only fill/border/shadow differ.

### Cards / Containers
- **Instrument card (gauge):** `10px` radius, `--bg-2`→`--bg-1` diagonal gradient, 1px `--bezel` border, centered content, no shadow (the gradient+bezel is the depth cue).
- **Hero plates (brand / headline):** same gradient+bezel recipe as the gauge card, plus a soft ambient shadow and inner top highlight. **Known craft gap, not a rule:** both hero plates currently reuse identical chrome to the gauge cards, which flattens the intended distinction between "who we are" and "the proof readings" — a follow-up pass should differentiate them, not copy this as the system's one card template.
- **Nameplate (review card):** cream dial-face surface, no border, `8px` radius, deeper ambient shadow — the system's one light-surface card.
- **Console (contact form):** `10px` radius, `--bg-2` fill, 1px `--bezel` border, same family as the gauge card but used as a form container.

### Inputs / Fields
- **Style:** near-black (`--bg-0`) fill, 1px `--bezel` border, `4px` radius, inset debossed shadow (`inset 0 2px 4px rgba(0,0,0,.35)`) — reads as a dial recessed into the console rather than a floating field.
- **Focus:** border shifts to brass (`--accent`); no glow or ring.

### Navigation
- Sticky header (`position: sticky; top:0`) on `--bg-1`, 1px `--bezel-lo` bottom border. Nav links are `14px`/600, hover shifts to `--accent-hi`. Nav collapses to brand + CTA only below `760px` (no hamburger/drawer exists in the shipped build).

### Gauge Instrument (signature component)
The system's signature device: an SVG dial with a bezel ring, a radial-gradient cream face, 9 tick marks, a brass "proven zone" arc, a needle that rotates from a fixed start angle to its data angle on load with `transition: transform 1.1s cubic-bezier(.19,1.08,.38,1)` (a restrained ballistic overshoot), a brass radial-gradient hub, and the stat's value engraved directly on the glass face as SVG text. `prefers-reduced-motion: reduce` disables the transition and snaps straight to the resting angle. This is the system's core proof device — not a generic stat-card pattern, and no other component should imitate the big-number-plus-caption shape it deliberately replaces.

## Do's and Don'ts

### Do:
- **Do** keep Archivo as the only typeface everywhere, distinguishing roles purely by weight (400–800) and size.
- **Do** keep brass (`#c9973f` / `#e3b765` / `#8a641f`) rare — needle/hub, the LED, button fills, icon accents, label highlights only (see The Rare Brass Rule).
- **Do** render panel depth with the gradient + 1px bezel recipe, reserving real shadows for soft elevation (`0 3px 8px rgba(0,0,0,.35)` and similar) or inset deboss (`inset 0 2px 4px rgba(0,0,0,.35)`).
- **Do** use the cream dial-face color as the system's one light-surface material wherever a card needs to read as "glass" or as a nameplate, not just on gauge faces.
- **Do** author icons as single-stroke outline SVGs at `stroke-width: 1.6`, matching the existing icon set; never emoji, never a filled/glyph icon.

### Don't:
- **Don't** add a second display face or a monospace "technical" accent for data-like content (gauge values, stats) — Archivo's weight/size range already covers that register.
- **Don't** give a button or CTA a flat, hard-offset shadow — the soft neutral elevation (`0 3px 8px rgba(0,0,0,.35)`) on `.switch` is the only button shadow this system has ever shipped.
- **Don't** copy the hero plates' card chrome as the template for a new "identity" surface without deliberately differentiating it from the gauge-instrument card — this build shipped them identical, which is a noted gap, not an endorsed pattern.
- **Don't** treat the CSS-gradient steel/brass/glass materials as the intended final finish for a future surface. They're a disclosed ceiling for this build (no image generation was available this session) — a later pass should replace them with rendered material textures, not propagate the gradient approximation as house style.
- **Don't** reintroduce the "navy/blue/orange" palette PRODUCT.md names as a brand commitment — the shipped, approved world is this ink-navy/brushed-steel/brass system; the build is the source of truth going forward.
