---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface: index.html — Cascade Comfort HVAC demo site

Scope: full single-page redesign (hero through footer). Visitor mode: Persuade.
Audience/job: a sales rep presents this live to a prospect evaluating the LeadFlow
widget; the prospect must believe it's a real, credible local HVAC company within
seconds and notice the chat widget as the fastest path to help. Proof/content: the
fixed PRODUCT.md brand facts (name, phone, service area, founding year, testimonials,
stats) — all preserved verbatim, none invented beyond what already exists.
Constraints: plain static HTML/CSS (+ vanilla JS only for the needle animation), no
framework, no build step; the `embed.js` widget script tag stays untouched.

## Direction contract

THESIS: Every trust claim is a physical gauge reading, not a stated number — the
page refuses the category's generic hero-stat-row-plus-card-grid arrangement by
making proof mechanical: needles sweep and settle into place, proving the claim
instead of asserting it.

OWN-WORLD: A vintage precision-instrument panel — deep ink-navy/near-black ground,
brushed-steel hairline bezels, cream/ivory glass gauge faces, one warm brass/antique-
gold accent (needle tips, indicator light, CTA state) used sparingly, never as a
flood of color. Archivo (self-hosted, weights 400–800) is the only typeface, carrying
both headline and body through weight/scale steps alone — no second display face, no
monospace-as-technical-costume. Icons are authored single-stroke outline SVGs (one
consistent stroke weight), never emoji, never icon-in-a-rounded-tile-above-heading.

STORY: A homeowner in HVAC distress lands, instantly reads four gauges (response
time, rating, years in business, jobs completed) sweeping into their proven values,
believes this is a serious, precise, locally-run operation, and either calls, chats
(the real widget), or requests a quote — proof came first, the ask follows it.

FIRST VIEWPORT: Dark instrument panel fills the frame. Brand plate (authored dial-
glyph mark + wordmark) top-left; headline set as an engraved plate top-right. Four
glass-faced gauges sit in a row mid-panel, needles already swept to their real
values. A single brass "OPEN 24/7" indicator light sits beside a CTA built as a
physical toggle/switch, not a soft rounded button.

FORM: The Gauge Bridge — a VU-meter-bridge foreign-form challenger (catalog:
signals-instruments-vu-meter-bridge), dealt lead of a user-steered bolder-register
re-roll (the original grounded hand — Work Order Ticket, Wall Thermostat, Flat
Dispatch Tiles — was eliminated by that re-roll), fused with HVAC pressure-gauge
instrumentation, chosen over the competitive "Parts Shelf" alternate and the canon
standing exit. User steer applied: "make it more professional and elegant" — pulled
the executed world from rustic workshop/kraft materials toward refined brass/steel/
glass precision-instrument materials. seed:9396ea4fc9ec8052

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish
review, the verdict, DESIGN.md, and every shipping raster carrying its provenance.

## Unresolved decisions

None binding beyond the above; exact services/testimonials/contact translation into
the panel system, and the needle-sweep implementation detail, are mine to execute
within this contract.
