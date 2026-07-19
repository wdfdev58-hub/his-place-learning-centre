# His Place Learning Centre — build notes

## Phase 1 (v1 generator)
Built with `generate.py --palette forest`, theme "seedling growth discipleship morning light".
Note: the base `_template` is conceptually a "sacred fire" design (ember canvas, "ignite" intro,
"fuel the fire" copy, 🔥 eyebrow icon) — the generator only remaps colour hex values per palette,
not the copy/motif. So v1 shipped with fire language sitting on top of green hex values. Fixed in
Phase 2 below; future churches on non-fire themes will hit the same mismatch.

## Phase 2 (refine — 2026-07-19)
Source: real Lovable site at hisplacelearningcentre.lovable.app (screenshots supplied by operator,
saved that day in /home/wdf-websites/screenshot/).

**Content carried across (real, confirmed by screenshots):**
- Tagline "Planting Saints to make Heaven.", sub-headline, vision, mission paragraphs — verbatim.
- Structure rebuilt around the church's own three pillars — Pledge / Grow / Edify — as a dedicated
  mission section (id `#mission`), not just a gallery caption.
- Service times: Sunday 09:00, Wednesday Bible Study 18:30 (both literally shown in the old site's
  footer). Dropped the invented third "Friday night" service from the v1 template — unconfirmed.
- No address, phone, or email anywhere on the old site — none invented here either. The "Get
  directions" CTA and map both stay at city level (Thohoyandou), no street address.
- Dropped the auto-generated "© year" footer line per operator instruction.

**Logo:** no separate logo file existed in the shared drop; cropped and trimmed directly from the
hero image in the screenshot (a 3D-rendered plaque: house + cross + people + open book, "His place
Learning Centre" wordmark). Saved as `assets/img/logo.jpg`, used in nav, footer, and as the intro
loader.

**Design direction — de-fired the template:**
- Renamed/recoloured the ember/particle canvas to a warm gold/mint "light motes" field (still the
  same upward-drift mechanic, just reframed as dust in morning light rather than sparks).
- Removed all fire copy: "ignite" intro → logo-reveal intro; 🔥 eyebrow icon → 🌱; "Fuel the fire" →
  "Sow into the harvest"; "Bring everything" bonfire CTA → "Come and take root."
- Removed the generic invented "Ministries" grid (Prayer & Intercession / Worship & Praise / Youth
  on Fire / Community Outreach) — unsourced and redundant with the new Pledge/Grow/Edify section.
- Fixed a latent bug: `.card-num` / `.svc-time` referenced `Anton`, a font never loaded on the page
  (only Fraunces + Inter are linked) — switched both to Fraunces.
- Re-fetched `visit.jpg` (old one had a Christmas pine-garland/fairy-lights look) with a sunrise
  seedling-field photo — fits "morning light" and reuses cleanly at low opacity behind the CTA.
- Kept: dark forest-green ink/ash background + gold/emerald accent (validated as a legitimate
  "earth green + harvest gold" pairing via ui-ux-pro-max's colour database), Fraunces/Inter type
  pairing, Ephesians 4:12 pinned-scripture section.

Verified by rendering the built HTML in headless Chrome (local static server + print-to-pdf storyboard)
before pushing — hero, pillars, gallery, times, CTA and footer all confirmed against the screenshots.
