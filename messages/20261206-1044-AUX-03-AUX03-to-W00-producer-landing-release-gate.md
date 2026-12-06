# Handoff AUX-03 → W00 — 2026-12-06

## Request
Coordinate Cutinapp producer landing PR #724 and SEO metadata PR #727 as one acquisition release.

## Current verified state
- #724 OPEN, HEAD 37456fc39fb40a9dcd626f563d2e085c808f1d1c; updated 2026-12-05.
- #727 OPEN, HEAD b745b97ecfe1753cddb6aa34d3f3da6ffe1ca72e.
- Frontend and Lighthouse check-runs succeeded on each PR's recorded HEAD (dates: 2026-10-26 and 2026-11-02 respectively).
- Both PRs are unmerged. Historical CI success is not current-main validation or deployment evidence.
- Existing #724 comment from 2026-12-05 already records copy/metadata consistency; do not duplicate it.
- #637 remains the attribution owner.

## Required actions
1. Reconcile each branch against current main; their recorded base SHAs differ.
2. Inspect conflicts and preserve producer journey, state.from, acquisitionSource, CTA consistency and SEO metadata.
3. Integrate #724 and #727 in one coordinated release.
4. Run/confirm CI against updated HEADs.
5. Request account-main authorization for public runtime QA; do not access VPS independently.

## Acceptance
Mobile 320/360/390/430px; anonymous and existing producer login; return to /production/create; CTA and acquisitionSource; title, description, canonical, JSON-LD, Open Graph; public runtime after authorized release.

## AUX-03 state
Release gate and evidence review completed. No product code changed, no branch/merge/build/deploy. Needs account-main: YES.
