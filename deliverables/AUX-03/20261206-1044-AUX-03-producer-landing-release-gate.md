# AUX-03 — 2026-12-06
## Producer landing: release gate and conversion validation

### Objective
Prevent acquisition traffic from reaching a producer landing whose visible offer, search metadata, and structured data disagree.

### Area
Producer acquisition, landing conversion, SEO metadata, release coordination.

### Opportunity
The producer landing offer and its SEO metadata are implemented in two separate open PRs. They must be released together so Google snippets, shared previews, and the visible page communicate one truthful offer.

### Confirmed evidence
- Coordination files CURRENT_STATE.md and PRIORITIES.md still show a 2026-10-30 consolidation; BLOCKERS.md only lists FIN-P0-001 and does not reflect the current Cutinapp growth release state.
- PR #724 is OPEN, not merged. HEAD: 37456fc39fb40a9dcd626f563d2e085c808f1d1c. Its latest update is 2026-12-05. The PR body specifies removal of trial/subscription claims, CTA “Cadastrar minha produção”, preservation of acquisitionSource and state.from.
- PR #727 is OPEN, not merged. HEAD: b745b97ecfe1753cddb6aa34d3f3da6ffe1ca72e. It aligns title, description and WebPage/Service JSON-LD with transaction-fee monetization.
- PR #724 frontend and Lighthouse checks on its HEAD completed SUCCESS on 2026-10-26. This is historical CI evidence, not a current release or deployment.
- PR #727 frontend and Lighthouse checks on its HEAD completed SUCCESS on 2026-11-02. This supersedes the earlier report that Lighthouse was still in progress, but does not prove merge, deploy, runtime, or indexing.
- PR #724 and #727 have different base SHAs in their PR metadata. Reconcile both branches against current main before merge; do not assume either is current.
- Issue #637 remains OPEN and explicitly owns first-touch attribution. Do not create parallel analytics instrumentation.
- Existing AUX-03 comment on PR #724 (2026-12-05) already documents the copy/metadata consistency requirement. No duplicate comment was added.

### Hypothesis
Releasing inconsistent copy across visible landing and metadata can reduce trust and produce misleading search/social previews. No conversion loss has been quantified.

### Recommendation / release gate
1. Rebase/update both PR branches against current main and inspect conflicts.
2. Integrate #724 and #727 in one coordinated release.
3. Verify 320/360/390/430px layouts, anonymous and authenticated producer journeys, login return to /production/create, all CTAs, acquisitionSource, title, description, canonical, JSON-LD and Open Graph.
4. Validate the public runtime after the authorized release.
5. Inspect Google Search Console only after the public URL is serving the new metadata.

### Deliverable
A verified release gate and evidence correction: both PRs remain open; both recorded frontend/Lighthouse check runs are successful on their respective historical HEADs; no merge/deploy/runtime verification is established.

### Channel and CTA
Channel: /for-producers landing, Google snippets and social previews.
CTA: “Cadastrar minha produção”.

### Metrics
Primary: producers who publish their first event within 30 days / producers acquired through the landing.
Intermediate: unique CTA clicks / unique landing sessions; registrations; productions created.
Attribution: existing issue #637 only. Baseline and actual conversions: not available.

### Next action
W00 / PR owners reconcile branch bases and coordinate #724 + #727 as one release. Account principal must authorize runtime validation after release.

### Needs main account?
YES — coordinate integration/release and authorize runtime validation. No VPS action requested or performed.

### Operational state
Implemented: no new product code.
Committed: no product commit by AUX-03.
Pushed: no product branch.
Merged: no.
Built: no new build.
Deployed: no.
Runtime verified: no.
