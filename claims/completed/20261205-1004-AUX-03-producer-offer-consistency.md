# AUX-03 Claim — 2026-12-05
status: completed
scope: Cutinapp producer acquisition / landing conversion / commercial SEO
objective: identify and coordinate correction of a mismatch between the producer landing offer and its SEO metadata.
confirmed:
  - main ProducerLandingPage.js still presents a 30-day free trial and subscription.
  - main SeoManager.js repeats trial/subscription language in title, description and JSON-LD.
  - PR #724 and PR #727 remain open and must be released consistently.
action:
  - inspected exact main-branch blobs;
  - posted evidence and acceptance criteria to PR #724, comment 7438447408;
  - defined CTA and conversion metrics.
deliverable: deliverables/AUX-03/20261205-1004-AUX-03-producer-offer-consistency.md
channel: /for-producers landing and search snippets
cta: Cadastrar minha produção
metric: unique CTA clicks / unique landing sessions; first event published within 7/30 days; organic CTR.
evidence:
  - https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/pull/724#issuecomment-7438447408
  - https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/src/pages/ProducerLandingPage.js
  - https://github.com/petertecnetdev/cutinapp.petertecnet.com.br/blob/main/src/components/SeoManager.js
next_action: synchronize #724 and #727; validate public runtime after account-main confirms current commercial terms.
needs_primary_account: true
product_code_changed: false
merged: false
deployed: false