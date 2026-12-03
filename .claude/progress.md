# Progress

## Phase 1 — Foundation (v1 general page)
- [x] Fetch GitHub pinned projects (2026-07-02)
- [x] Improved plan split into `.claude/` docs
- [x] `index.html` — all five sections scaffolded with content
- [x] `css/style.css` — theme tokens, layout, responsive, animations
- [x] `js/main.js` — particles, typing effect, reveals, project tabs, nav state
- [x] Smoke-test in browser

## Phase 2 — Owner iteration
- [x] Real about-me text (new-grad SWE/ML framing, from resume)
- [x] Real timeline: 4 roles (Dynamix AI & Compliance intern, RA×2, CodeGen intern) + BSc + A-Levels
- [x] Real project descriptions (Blume, Jersey, Flight Delay, Amazons)
- [x] LinkedIn wired, resume PDF download added, phone in contact
- [x] Added recruiter stat strip; projects filter by area (AI&ML/Data/Software)
- [ ] Feedback pass on look & feel (awaiting owner)

## Phase 3 — Deploy & polish
- [x] Deployed to GitHub Pages — live at https://aakash-tir.github.io/ (2026-07-02)
- [x] OG/meta tags added
- [x] Mobile/responsive fixes (nav marquee, timeline collapse, project filter/pagination across breakpoints)
- [ ] Consider Higgsfield-generated hero/project imagery
- [ ] Favicon
- [ ] Lighthouse audit

## Phase 4 — Codebase restructure
- [x] Split `js/main.js` into native ES modules (entry point + one module per feature; data in `js/data/projects.js`) (2026-07-07)
- [x] Split `css/style.css` into 10 per-concern files linked in cascade order (2026-07-07)
- [x] Verified in-browser (no console errors, all features working) and live after deploy

## Deployment
- Repo: https://github.com/aakash-tir/aakash-tir.github.io (**public**)
- Live: https://aakash-tir.github.io/ — GitHub Pages, source `main` branch `/` root. `.nojekyll` publishes all files as-is.
- `main` is branch-protected: PR + green CI (`checks` job) required before merge. View locally on port 8765.

## Log
- 2026-07-02: v1 built (all Phase 1 items). Placeholders marked `<!-- TEMP -->` in HTML.
- 2026-07-02: Pushed to private GitHub repo. Pages deploy deferred per owner (Free plan can't serve private Pages).
- 2026-07-02: Made repo public, renamed to `aakash-tir.github.io`, deployed live at https://aakash-tir.github.io/ (verified all assets 200).
- 2026-07-02: Added CI gate (`.github/workflows/ci.yml`) + merge policy (`.claude/rules/merge-to-main.md`). Checks: JS syntax, publish readiness (asset integrity + no TEMP), html-validate, stylelint. Branch protection requires them before merging to main.
- 2026-07-02: Phase 2 content pass — filled all sections from resume, new-grad SWE/ML positioning, added stats/résumé/LinkedIn/phone, project category filter. All TEMP markers removed.
- 2026-07-06: Mobile fixes — nav marquee, collapsible experience/education cards, project filter + pagination fixes across desktop/half-screen/mobile. Reworded About intro.
- 2026-07-07: Restructured CSS (1 file → 10) and JS (1 file → ES modules) with no build step. Verified live. Removed stale `plan.md`; refreshed all `.claude/` docs + README to match.
- 2026-07-31: Added Newsletter Capture project card + Google Cloud / REST APIs skill chips (PR #6, live).
- 2026-07-31: Built Certifications section (04, between Projects and Contact): data-driven cards from `js/data/certifications.js`, pinned vs "Show all" grouped by topic, PL-300 shown as in-progress. Contact renumbered to 05. Owner to supply completed DataCamp certs.
- 2026-08-16: Glimpse weather app card refreshed — public repo link (https://github.com/aakash-tir/glimpse, MIT) replaces the "Private" badge; description updated to M0–M11 shipped as an NSIS installer, severe-weather alerts (Environment Canada), onboarding tutorial, and 1,031 automated tests. Status flipped in-progress → completed (all milestones closed, installer shipping, source public).
- 2026-08-16: Reworked project cards so they can no longer grow unbounded. Collapsed cards show only a new one-line `short` hook (clamped to 2 lines, uniform card heights); clicking a card morphs it to the centre of the viewport over a backdrop to reveal the full `desc`, and clicking again / backdrop / Escape returns it to its slot. New module `js/project-expand.js`; hooks added for all 8 projects.
- 2026-08-16: Fixed paging past the Projects section — a shorter page let scroll anchoring push the reader into Certifications. Grid now sets `overflow-anchor: none` and `js/projects.js` re-frames the filter row under the nav after a page change when needed.
- 2026-10-09: CI made lean on Actions minutes (the account ran out): `checks` runs on PRs only (no `push: main` re-run) and only when a site file it reads changes; docs-only PRs start none and get the required `checks` by `gh workflow run ci.yml --ref <branch>`. Documented in `.claude/rules/merge-to-main.md`.
- 2026-10-09: Dropped `checks` as a required status on `main` (a PR is still required, 0 approvals), so docs-only PRs merge without dispatching CI by hand.
- 2026-10-29: Newsletter Capture card now links the public, self-hostable repo (https://github.com/aakash-tir/newsletter-audio-digest) in place of the "Private" badge; dropped the subscriber-service line from its description. The production repo (with the subscriber sign-up) stays private and isn't linked.
- 2026-11-06: Sign App card now links the public repo (https://github.com/aakash-tir/sign-app-public, MIT, a redacted mirror that keeps the full history) in place of the "Private" note. Also corrected its stack: the app uses a JSON-weights MLP + ONNX Runtime Web, never TensorFlow.js.
- 2026-11-17: Location updated from Kelowna, BC to Toronto, ON (About intro, quick-facts card, Contact).
- 2026-11-17: Projects refreshed toward apps used daily: removed the Sinhala Learning App (stale); added Nova, Skillbook, Movie Tracker and Double A PDFs. All four are private repos and their cards carry no links (no repo URL, no live-app URL).
- 2026-12-03: Added AI & Compliance Intern at Dynamix Media Consultants, LLC (Jan 2026 — Present, remote) as the first Experience timeline entry.
