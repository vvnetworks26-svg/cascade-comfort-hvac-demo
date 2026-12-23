---
name: Cascade Comfort HVAC — Ink Basin
description: Calm, light suminagashi marbling in indigo ink on paper-white, beside plain and confident words.
colors:
  paper: "#f6f7f9"
  wash: "#eef1f4"
  mist: "#dde2e8"
  feather: "#aeb6c2"
  dilute: "#56637a"
  current: "#1e2d4a"
  depth: "#0a1a33"
  ink-faint: "#d3d9e1"
  ink-pale: "#c0c8d4"
  ink-soft: "#a7b1c1"
  ink-mid: "#8591a6"
typography:
  display:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "clamp(42px, 5.6vw, 80px)"
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "clamp(30px, 3.4vw, 46px)"
    fontWeight: 300
    lineHeight: 1.22
    letterSpacing: "-0.015em"
  quote-featured:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "clamp(26px, 2.7vw, 36px)"
    fontWeight: 300
    lineHeight: 1.5
  title:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "21px"
    fontWeight: 500
    lineHeight: 1.4
  lead:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "19px"
    fontWeight: 400
    lineHeight: 1.7
  body:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.6
  button:
    fontFamily: "Zen Kaku Gothic New, sans-serif"
    fontSize: "16px"
    fontWeight: 500
    lineHeight: 1
rounded:
  none: "0px"
  control: "4px"
  basin: "50%"
spacing:
  gutter: "clamp(22px, 5vw, 72px)"
  section: "clamp(72px, 9vw, 128px)"
  block: "56px"
  row: "30px"
  rail: "240px"
components:
  button-primary:
    backgroundColor: "{colors.depth}"
    textColor: "{colors.paper}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.current}"
  button-line:
    backgroundColor: "rgba(246, 247, 249, 0.8)"
    textColor: "{colors.depth}"
    typography: "{typography.button}"
    rounded: "{rounded.control}"
    padding: "0 26px"
    height: "52px"
  button-line-hover:
    backgroundColor: "{colors.mist}"
  button-tool:
    backgroundColor: "transparent"
    textColor: "{colors.depth}"
    typography: "{typography.label}"
    rounded: "{rounded.control}"
    padding: "0 12px"
  button-tool-hover:
    backgroundColor: "{colors.mist}"
  field:
    backgroundColor: "transparent"
    textColor: "{colors.depth}"
    typography: "{typography.body}"
    rounded: "{rounded.none}"
    padding: "11px 0"
---

# Design System: Cascade Comfort HVAC — Ink Basin

## Overview

**Creative North Star: "Ink Basin"**

Comfort is air moving quietly. The page is a basin of still water where indigo currents settle beside plain, confident words. The system is light and calm: paper-white ground, one family of indigo-grey inks, a single typeface set large and light, and hairlines where a heavier design would use boxes.

The imagery is suminagashi marbling, computed in the browser. Each new drop pushes earlier ink outward without losing area, and combs and swirls turn the rings. The ink is drawn by code as flat fills with a faint wet edge; it is not a painted raster wash, and that ceiling is accepted.

Structure stays still so the water can move. A fixed left margin holds brand, navigation and phone, content is ruled into rows, and controls are small and square-ish. The world rejects the navy hero and the card grid.

**Key Characteristics:**
- Paper-white ground with indigo ink; no second hue.
- Zen Kaku Gothic New only, at 300, 400 and 500.
- A still left margin, hairline rules and open space; no cards.
- Gently eased controls (4px); circles only for basins of ink.
- Marbling is the one moving, expressive element.

## Colors

A single indigo ink at different dilutions on cool paper.

### Primary
- **Indigo Depth** (depth): headings, primary button fill, field text, names, and the darkest drop of ink.
- **Ink Current** (current): body text, links, focus outline, selection ground, and primary button hover.

### Neutral
- **Paper White** (paper): the page ground, the still margin, text on indigo, and the clear water drops between ink rings.
- **Wash** (wash): the tonal band for reviews and the footer.
- **Mist** (mist): light hairlines between rows, list items and regions; hover fill of outlined controls.
- **Feathered Grey** (feather): the firmer rule that opens a list or quote, tool-button borders, scrollbar thumb.
- **Dilute Ink** (dilute): secondary text, labels, captions, placeholders.

### Ink tints
- **Faint, Pale, Soft and Mid Ink** (ink-faint, ink-pale, ink-soft, ink-mid): marbling only. Older ink has spread and paled; the newest drop is darkest.

### Named Rules
**The One Ink Rule.** Every color is the same indigo diluted or concentrated. No warm accent, status color or second hue appears; emphasis comes from concentration and space.

**The Tints Stay Wet Rule.** The ink tints belong to the marbling. Text never uses them.

## Typography

**Display Font:** Zen Kaku Gothic New (with sans-serif)
**Body Font:** Zen Kaku Gothic New (with sans-serif)

**Character:** One quiet Japanese gothic, self-hosted. Large sizes are thin and slightly tightened; small sizes stay open and readable.

### Hierarchy
- **Display** (300, clamp 42px to 80px, 1.1): the hero tagline.
- **Headline** (300, clamp 30px to 46px, 1.22): section headings, held to 20ch.
- **Featured quote** (300, clamp 26px to 36px, 1.5): the one large testimonial. The quote-form heading is also light, at 28px.
- **Title** (500, 21px, 1.4): service names.
- **Lead** (400, 19px, 1.7): the hero paragraph, held to 44ch.
- **Body** (400, 17px, 1.7): running copy, 48ch to 58ch in columns.
- **Label** (400, 14px, 1.6): field labels, captions, attributions, tool controls. Legal text drops to 13px.
- **Button** (500, 16px): actions.

Headings are balanced and set in Indigo Depth; all text is sentence case.

### Named Rules
**The Large Is Light Rule.** Display and headline sizes are weight 300. Weight 500 is reserved for names, titles, buttons and the phone number. There is no bold.

## Layout

A fixed still margin (240px) with a single mist rule on its right holds the brand, navigation, phone and 24/7 note; content flows beside it. Sections share a fluid gutter and generous vertical padding (section), with 56px between a heading and its content. There is no centered max-width container: measure is set per text block in ch.

The hero fills the viewport (min 680px): words sit left over open paper, the basin covers the section behind them and is masked to fade in from the left, ink controls and one sentence of record sit along the bottom. Services are full-width ruled rows of swatch, name and description. Reviews use an asymmetric two-column grid (1.35fr and 1fr) with the featured quote spanning two rows. Contact splits into two equal columns.

- **Below 1100px:** rows stack description under the name beside an 88px swatch; contact and reviews become one column.
- **Below 900px:** the margin becomes a sticky top bar with a call button and horizontal nav; the basin becomes its own 380px band under the copy, faded top and bottom.
- **Below 560px:** form pairs and hero buttons go full width; swatches shrink to 64px.

## Elevation & Depth

The system is flat. There are no drop shadows. Depth comes from the layering of ink, from the Wash band against Paper, and from hairline rules. The one `box-shadow` in the build is a 1px line that thickens a focused field's underline.

### Named Rules
**The Still Surface Rule.** Nothing lifts. Hover changes a fill or adds an underline, never a shadow or a translation.

## Shapes

Two forms: square-ish controls with gently eased corners (4px), and circles for ink (round service swatches with a mist ring, the ringed brand mark). Fields have square corners and only a bottom rule. Borders are 1px; the organic irregularity of the marbling is the only free-form shape.

## Components

Controls are quiet and plain; the water is the signature.

### Buttons
- **Shape:** gently eased corners (4px), at least 52px tall, 26px side padding.
- **Primary:** Indigo Depth fill and border, paper text; hover moves to Ink Current.
- **Line:** translucent paper fill with an Indigo Depth border, so it stays legible over ink; hover fills Mist.
- **Tool:** small outlined button with a Feathered Grey border for basin actions; hover fills Mist.
- **Focus:** 2px Ink Current outline offset 3px. Fill transitions take 0.25s and are removed under reduced motion.

### Inputs / Fields
- **Style:** transparent, no box, a single dilute-ink underline; dilute label above, paired fields side by side.
- **Focus:** underline turns Indigo Depth and doubles via a 1px line, in addition to the focus outline.

### Navigation
- **Style:** 16px links stacked in the still margin, each divided by a mist hairline; hover underlines and darkens. On narrow screens they sit in a row without rules.

### Ruled Lists
Services, contact details, quotes and credentials are separated by hairlines and space, never boxed. A feather rule opens a group and mist rules divide its members.

### Icons
Thin line icons (20px, 1.4 stroke, rounded caps) in the current text color, used beside contact details and the phone number. Review stars are small filled shapes (14px) in the text color, with a text alternative.

### The Basin (signature)
A canvas of mathematical marbling. On load a settled pattern is already present, then drops land one at a time and a slow comb and swirl turn them. A tap adds a ringed drop, a drag stirs, and two buttons offer the same without pointing at the water or starting from scratch. Vertical touch scrolling is preserved. Reduced motion shows the finished pattern at once.

### Ink Swatches
Each service has its own small round marbling (112px) built from the same rings, then given one distinct movement: combed, drawn upward, evenly combed, or twin swirls. They are static and decorative.

## Do's and Don'ts

### Do:
- **Do** keep the ground Paper White and take every color from the indigo dilutions.
- **Do** set large type at weight 300 and keep it sentence case.
- **Do** separate content with 1px mist and feather rules and open space.
- **Do** keep text on open paper, with ink masked or placed away from it.
- **Do** make new imagery with the same drop, comb and swirl operations.
- **Do** give every moving or pointer-driven effect a reduced-motion result and a button or static equivalent.

### Don't:
- **Don't** build a navy hero with a card grid.
- **Don't** box content in cards or add drop shadows.
- **Don't** introduce a second hue or a second typeface.
- **Don't** round controls into pills; circles are for ink.
- **Don't** run marbling behind body copy or add a second animated element competing with the basin.
