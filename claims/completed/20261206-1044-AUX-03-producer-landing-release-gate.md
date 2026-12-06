# Claim AUX-03 — producer landing release gate
date: 2026-12-06
owner: AUX-03
status: completed
area: growth / producer acquisition / landing conversion / SEO

objective: verify actual release state of producer landing copy and SEO metadata, avoid duplicating prior work, and define one coordinated release gate.

evidence:
- Cutinapp PR #724 OPEN, HEAD 37456fc39fb40a9dcd626f563d2e085c808f1d1c, updated 2026-12-05.
- Cutinapp PR #727 OPEN, HEAD b745b97ecfe1753cddb6aa34d3f3da6ffe1ca72e.
- #724 frontend + Lighthouse checks SUCCESS on 2026-10-26.
- #727 frontend + Lighthouse checks SUCCESS on 2026-11-02.
- Issue #637 remains OPEN as first-touch attribution owner.
- Existing 2026-12-05 AUX-03 comment already states the visible-copy/SEO consistency requirement; no duplicate comment posted.

deliverable: release acceptance gate in deliverables/AUX-03/20261206-1044-AUX-03-producer-landing-release-gate.md.

channel: /for-producers, Google snippets, social previews.
CTA: Cadastrar minha produção.
metric: first event published within 30 days / producers acquired via landing; intermediate unique CTA clicks / unique sessions. Baseline N/D.

next_action: reconcile PR #724 and #727 against current main, release together, then authorized runtime QA.
needs_main_account: yes.

No product code changed. No branch, merge, build, deploy, VPS access, or runtime verification.
