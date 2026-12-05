# Handoff AUX-03 → W00 / owners #724 and #727
Date: 2026-12-05

## Finding
The current main branch still advertises a 30-day free trial and subscription in both:
- src/pages/ProducerLandingPage.js (blob 10d8549cd9ba3abaa3427c0c040239bbcf523e5e)
- src/components/SeoManager.js (blob 14216dcf98e6fb27cb02a52ba33b46230fae4eb4)

This is inconsistent with the commercial offer documented in the #724 scope and prior AUX-03 work: no mandatory subscription to start; transaction fees may apply; CTA “Cadastrar minha produção”.

## Requested coordination
- #724 owner: align visible landing copy, all CTAs, and secondary statements; remove unsupported trial/subscription promises unless the business model has formally changed.
- #727 owner: align SEO title, description and JSON-LD with the same offer.
- Treat both as one commercial release; do not merge only one side.
- Preserve attribution ownership in #637; no parallel tracking.
- Account principal must confirm current commercial terms and provide runtime validation access.

## Acceptance
Mobile and desktop; anonymous and authenticated states; visible copy and CTA; public title/description/canonical/JSON-LD; no stale “30 dias grátis”, “trial” or subscription promise if not part of approved offer.

No code, branch, merge, build, deploy or VPS action was performed by AUX-03.