# Scholars Homepage Prototype — Funding Broadsheet

## Scope
Standalone, mobile-first homepage for review only. Do not modify production or connect a backend.

## Completed
- [x] Preserve existing brand colors, logo URL, typography and Ade eye geometry.
- [x] Build self-contained HTML with local eligibility and tracker demos, FAQ and navigation.
- [x] Use explicitly fictional scholarship examples and live destination links.
- [x] Prior-turn Chromium checks at 360, 390, 768 and 1440px; external CDN/font/logo loading was not verified.

## Deployment and review
- [ ] Publish to a separate public ImperioKDB/Scholars-Prototype repository via GitHub Pages, main / root.
- [ ] Confirm hosted homepage loads with original logo, fonts and styles.
- [ ] Confirm mobile navigation, eligibility toggle, tracker and FAQ on hosted page.
- [ ] Review visual direction with owner before any production integration.

## Human-first v2 — refinement pass

- [x] Keep existing human-first content, photo attribution, original colors and one-question eligibility flow.
- [x] Refine hero typography, image frame and CTA hierarchy; add explanatory visual examples for profile, matching and application tracking.
- [x] Apply native staggered entrance, one-shot scroll reveal, sticky header, logo entrance, nav reveal, hover feedback, subtle desktop-only magnetic CTA, photo tilt, pointer spotlight and back-to-top.
- [x] Respect reduced motion, native scrolling and touch input; no motion libraries or custom cursor.
- [x] Chromium / Playwright: 320, 360, 390, 768, 1440px, overflow, headline, nav/Escape, both demo states, FAQ, back-to-top, no JS errors; desktop pointer effects tested separately.
- [ ] Hosted photo, original logo and font verification: external requests blocked in test environment; the file uses the original photo URL and explicit fallback.
- [ ] Student usability and real-device review. Visual approval not implied by automated tests.

New independent file: human-v2.html. No production changes. Exact local design skill files and the original ten-item notebook list were not available; the recovered Quil motion baseline and existing code guided the selected changes.

Published to prototype main in commit 3abce178530f52c439cc1eba68840b0d8e862e6e; exact tested HTML blob verified: 5c89fc1a6d3a5de9b98ed69e9d64f38801f9e740. GitHub Pages deployment status requires verification.

## Human-first V3
- [x] Preserve V2 hero, original brand, student photo, simple eligibility demo, native scrolling and motion.
- [x] Add funding desk with four filters, clearly labelled fictional examples, and live catalogue link.
- [x] Add three-state local application tracker, student scenario, real reviews destination, resources section and grouped footer.
- [x] Commit separate human-v3.html (20bd98d2dba5edbbf5ae2d3f3fa50f575513ae12); confirm fetched source is identical, JS parses, IDs are unique, internal anchor targets exist.
- [ ] Verify GitHub Pages deployment, rendered photographs/fonts, mobile widths 320/360/390/768/1440, interactions and accessibility in a browser. V2 tests are not V3 tests.
- Public catalogue and reviews unavailable to retrieval; do not present sample awards as real or invent testimonials.
- No production changes.

## Human-first V4 — photography and visual polish
- [x] Preserve V3 functionality and previous prototype files.
- [x] Remove heavy hero photo framing, simplify secondary CTA, refine typography, spacing, dividers and responsive image sizing.
- [x] Add one lazy-loaded below-fold study photo with attribution (Oladimeji Ajegbile, Ibadan, Nigeria: https://www.pexels.com/photo/a-man-reading-indoor-2325729/). Retain Victor Abobade's credited hero photograph.
- [x] Verify JS syntax, unique IDs, in-page navigation targets, control presence and exact GitHub file content (commit 7815e40f744a4fd61147060ceb7bb238bd0e7adb).
- [ ] Browser screenshots, rendered asset availability, mobile layout and interaction regression tests remain outstanding; repository checks are not visual acceptance.
- [ ] Confirm Pages deployment of V4. No production changes.

## V4 — visual craftsmanship pass
- [x] Refine existing V4 in place: award cards, single live-catalogue CTA, concise demo and Ade copy, compact step previews, editorial resource feature, closing CTA and oversized footer wordmark.
- [x] Retain both student photographs and existing local controls; use three article titles, slugs and reading times verified against Scholars lib/resource-content.ts.
- [x] Validate JS syntax, unique IDs, anchors, existing control counts, 4 filter states and 3 tracker states via mock DOM handlers; confirm exact committed file.
- [x] Rollback reference: V4 original commit 7815e40f744a4fd61147060ceb7bb238bd0e7adb, blob 8d9e244457d5c0f4d151336a0e0bed5e4722bd16. Refined commit d6f30b1544baa85e5d11063adb5dbffefcdd72d2.
- [ ] Verify Pages deployment and rendered desktop/mobile layout, actual controls, article destinations, reduced-motion behavior and accessibility. Mock checks are not browser tests.
- Scholarship cards remain explicitly fictional; no invented provider identities, award amounts, deadlines or testimonials. Production unchanged.

## V4 — elegant public homepage (2026-12-08)
- [x] Remove fictional scholarship previews, eligibility demo, miniature app screens and application tracker from homepage; retain access to real catalogue.
- [x] Retain original brand, both credited Nigerian photographs, concise benefits, FAQs, signup and browse links; reduce Resource Center to a teaser until its dedicated phase.
- [x] Add four real student testimonials from production via read-only SELECT filtered by approved = true AND consent = true, in the existing homepage order; preserve original quotes, names and roles. Static prototype snapshot only; production should use the existing dynamic consent-filtered TestimonialsSection and reflect withdrawals.
- [x] Native scrolling, smooth anchor navigation, one-shot reveals, image hover motion, animated mobile menu, keyboard/outside-click dismissal and reduced-motion CSS. Remove demo handlers, unused selectors and Tailwind browser compiler.
- [x] Exact source verification, script syntax, unique IDs, anchor targets, testimonial fidelity, mock-DOM navigation and fallback/back-to-top checks. Latest code commit 41485412b007fcc8d12d352cc9359dfca42fdbac; rollback baseline d6f30b1544baa85e5d11063adb5dbffefcdd72d2.
- [ ] Hosted visual acceptance and mobile/keyboard/accessibility/performance tests; verify actual photos and typography.
- [ ] After homepage approval, migrate presentation changes only via separate production-repo PR; preserve SEO, public routes, auth, matching and application behavior.
- [ ] Audit and fix existing app UX incrementally: navigation, onboarding, eligibility and scholarship discovery, saving, tracking, notification clarity; regression test each change before rollout.
- [ ] Then audit and complete Resource Center; verify content, search, categories, article pages, editorial workflows and production readiness.
- No production changes or database writes.

- 2026-12-09: Design 3 dashboard prototype published for provisional review. Visual arrangement remains subject to further refinement.

- 2026-12-09: Design 3 dashboard prototype published for provisional review. Visual arrangement remains subject to further refinement.
