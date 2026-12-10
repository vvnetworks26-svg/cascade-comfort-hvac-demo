# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Plain static HTML/CSS. No framework, no build step, no dependencies beyond the one third-party embed script. Single `index.html`, deployed as-is.

## Users

Primary: LeadFlow sales reps, who pull this page up live (screen-share or projector) and narrate it for a prospect evaluating the LeadFlow chat widget. Secondary: internal engineers/QA doing a solo pass to exercise the widget against a realistic host page. The "visitor" persona the page itself is written for — a homeowner with an HVAC problem — exists only as the fictional audience inside the demo, not as this surface's real user.

## Product Purpose

A believable small-business website for a fictional HVAC company ("Cascade Comfort HVAC") that exists solely to give the real LeadFlow chat widget a convincing home. Its success condition is that a prospect watching a sales demo accepts it as an ordinary customer's site and sees the widget work end-to-end — real conversation, real session, against the live LeadFlow API — not a canned mockup.

## Positioning

Not a product with its own market position — a demo prop. Its one differentiating requirement is the opposite of typical positioning: it must *not* look like it belongs to the vendor (LeadFlow/vvnetworks) at all. It has to read as an independent, ordinary HVAC company's site, so the widget appears "in the wild."

## Operating Context

- Shown live during sales calls (screen-shared or projected), narrated by a rep; also used standalone for manual QA.
- Deployed as its own static site (currently `cascade-comfort-hvac.vercel.app`), source in its own GitHub repo (`vvnetworks26-svg/cascade-comfort-hvac-demo`) — deliberately separate from LeadFlow's own marketing site and not hosted under the vvnetworks.co.in domain.
- The embedded widget makes real network calls to the live LeadFlow API under the `cascade-comfort-hvac` tenant slug — this is a genuine integration test, not a static screenshot.

## Capabilities and Constraints

- Single `index.html`, inline `<style>`, no JS framework, no build pipeline — preserve this.
- Must never be deployed under, or otherwise visibly tied to, the vvnetworks.co.in domain — doing so breaks the "independent customer site" illusion that is this surface's whole point.
- Widget embed is the one piece of real vendor infrastructure on the page: `<script src="https://widget.vvnetworks.co.in/embed.js" data-tenant="cascade-comfort-hvac" data-auto-open="true" async></script>`. It self-sizes via `postMessage` and degrades gracefully on an invalid tenant. Don't replace this mechanism without first confirming the new approach actually reaches the live API end-to-end (a prior iframe-based approach looked fine but silently used a mock backend).
- The "Request a Free Quote" contact form is intentionally decorative — no backend, shows an alert, doesn't submit anywhere. Known, deliberate simplification, not a bug.
- Must stay mobile-responsive; verified clean down to 375px width with no horizontal overflow.

## Brand Commitments

Fixed for this round (confirmed, not open for revision without the user changing their mind):
- Name: "Cascade Comfort HVAC."
- Phone (704) 555-0142, email service@cascadecomforthvac.com.
- Service area: Charlotte, Matthews, Huntersville, NC (Charlotte metro).
- Founded 2009; tagline "Comfort you can count on, every season."

Visual identity (palette, logo mark, type) is not product truth and lives in DESIGN.md instead, which is the source of truth for the current look — it has changed at least once already (most recently to "The Gauge Bridge" instrument-panel world) without any of the facts above changing.

## Evidence on Hand

Everything quantitative or testimonial on the page is fictional, written for this demo — not sourced from a real business:
- 3 testimonials (Maria Jennings – Matthews NC, David Reyes – Huntersville NC, Sarah Kim – Charlotte NC).
- Stats: 15+ yrs in business, 12,400+ jobs completed, 4.9★ average rating, <60 min emergency response, 98% first-visit fix rate, 10-yr warranty, 0% APR financing.

Future work must keep treating these as placeholder realism, not real proof — don't add further "real" claims (certifications, press, case studies) that would need actual sourcing.

## Product Principles

1. Look like an ordinary, credible small HVAC business — never like the vendor's own showcase.
2. The chat widget is the actual thing under test; every other section exists to give it a believable home.
3. Stay plain, dependency-free static HTML/CSS — no build step, ever.
4. Put polish where a presenting rep's cursor and a prospect's eyes actually go (hero, widget interaction) ahead of corners nobody lingers on.
5. Never let page copy claim something the widget's real AI conversation doesn't actually deliver.

## Accessibility & Inclusion

No product-specific requirement established yet.
