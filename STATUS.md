# STATUS.md

## 2026-04-13

### Current state
- Homepage preview refined and approved for live deploy.
- Preview-first workflow remained in place throughout iteration, with live deploy held until explicit approval.

### Completed changes
- Widened homepage container on desktop and matched header/nav width to it.
- Simplified header branding treatment and kept `IM x AI` aligned with nav sizing.
- Reordered project cards to:
  1. ARGUS
  2. CULLD
  3. THAWNE
  4. DIBNY
- Updated hero section:
  - retained large original-font name treatment
  - added trust line: `8+ years working across SAP Business One, reporting systems, data workflows, and AI-assisted product development.`
  - removed the extra secondary tagline after it felt disconnected
  - changed availability pill text from `Available to work` to `Open to roles`
  - tuned spacing between hero name, trust line, pills, and ribbon
  - added right-side scroll cue with a subtle animated red running line
- Updated experience and hackathon entries with supporting impact lines and styled those lines italic.
- Tightened footer/contact spacing and fixed the homepage footer gap issue by removing homepage bottom padding that was pushing the footer away from the divider.
- Improved skills ribbon motion by replacing the rough half-width reset with a first-group-width reset and time-based animation for a smoother loop.

### Reference notes
- React Bits (`https://reactbits.dev/`) is a good future inspiration source for portfolio/site motion ideas.
- Best-fit references for restrained web motion were Blur Text and the smoother looping/marquee feel.
- For this project, React Bits should remain inspiration only, not copied or installed directly without explicit approval.

### Deployment
- Approved preview changes were committed as `9ebdb2d` (`Refine homepage layout and motion`) and pushed to `main`.
- Live site confirmed updated successfully at `https://imxai.xyz/`.
- Dr. Wells confirmed the live result looks beautiful.

### Project pages work in progress
- Began building individual project pages, using ARGUS as the first case-study template.
- Stronger portfolio content structure chosen for project pages:
  - Inspiration
  - My Role & Contribution
  - project-specific systems/architecture diagram
  - Tools Used
  - Challenges and How I Solved Them
  - What I Learned
  - How AI Supported the Work
  - Current State
- Project-page hero direction was iterated heavily after using external case-study references.
- Important lesson from this pass: the first hero implementation became too brittle after repeated layout patches, so the correct fix was a clean reset, not more incremental CSS edits.
- Project pages now run through a dedicated template/CSS pair:
  - template: `layouts/_default/single.html`
  - stylesheet: `static/css/project-page-v2.css`
- `baseof.html` now includes `/css/project-page-v2.css` so project pages can evolve separately from homepage styling.

### ARGUS status
- ARGUS is now the polished reference implementation for the IM x AI case-study pages.
- Final ARGUS page decisions in preview:
  - landing hero shows only `ARGUS`, tagline, and metadata facts table
  - facts table sits lower in the hero for a cleaner landing composition
  - body copy is left-positioned with wider measure and balanced side spacing
  - section headers use small uppercase numbered labels like `01 - INSPIRATION`
  - full-width divider lines separate sections
  - project-page scroll cue added on the right with amber accent
  - old `Key Decisions` section removed
  - new `03 - ARGUS FLOW` section added with a minimal engineering-style sequence diagram
- ARGUS flow diagram implementation:
  - content placeholder token in `content/projects/argus.md`
  - rendered via `layouts/_default/single.html`
  - partial lives at `layouts/partials/argus-flow.html`
- Important note: avoid inline raw HTML for complex diagrams inside Markdown. Use the placeholder + template partial path instead.

### CULLD status
- CULLD was brought onto the same overall page pattern as ARGUS.
- CULLD inspiration section was rewritten to reflect the real project motivation more sharply:
  - candidates wasting time tailoring LLM-assisted CVs, browsing poor-fit roles, and chasing recruiters
  - recruiters lacking enough technical judgment for technical screening and wasting hiring-manager time with weak candidates
- Diagram exploration for CULLD:
  - tested ecosystem / interaction map as a standalone preview and rejected it
  - tested layered architecture as a standalone preview and selected it as the correct fit
- CULLD now uses `03 - CULLD ARCHITECTURE` with a layered architecture diagram in the project page.
- CULLD diagram implementation:
  - content placeholder token in `content/projects/culld.md`
  - rendered via `layouts/_default/single.html`
  - partial lives at `layouts/partials/culld-flow.html`
- Updated CULLD case-study content to explicitly mention the live public site at `https://culld.xyz` and frame the project more clearly as a hackathon submission for the AI Agent Olympics in Milan.
- Re-read HUNTER status and strengthened the CULLD challenges section to cover the real matching-quality problem: wrong candidates surfacing under naive matching, then solving it with staged matching and confidence-aware scoring across actual experience, inferred experience, and skills. Also surfaced the stronger privacy/access-control angle.
- Ran a final CULLD polish pass so the page reads less like a generic case study and more like a real system built under hackathon constraints, with stronger emphasis on verification, persisted matches, recruiter portal scope, and evidence-based matching.
- Dr. Wells previewed the updated CULLD page and confirmed the result is great.

### THAWNE status
- Re-read `labs/projects/thawne/STATUS.md` and tightened the THAWNE IM x AI project page so it reflects the actual live system, not an abstract concept.
- Brought the THAWNE page back into the same IM x AI case-study structure used by ARGUS and CULLD:
  - two intro blocks before sectioned content
  - numbered section headings in the same format
  - dedicated `03 - THAWNE SYSTEM` placeholder section for a diagram
  - removed the off-pattern `Overview` and trailing `Key Decisions` sections
- Updated the page to emphasize:
  - live public surface at `https://thawne.xyz`
  - MCP + REST + MPP as current product surface, not future ambition
  - daily sweep ingestion and structured knowledge model
  - chain/intelligence infrastructure instead of generic ecosystem-monitoring language
  - explicit autonomy guardrails and the first real paid outbound Brave call under policy control
  - a short current-state mention of the Notion MCP hackathon bridge/submission thread, including the dev.to submission link

- Built a standalone THAWNE system-diagram preview and published it as `static/thawne-flow-01.html` for review.
- Dr. Wells approved the THAWNE diagram direction and tooltip style.
- Final integration completed:
  - added `layouts/partials/thawne-flow.html`
  - wired `THAWNE_SYSTEM_DIAGRAM` through `layouts/_default/single.html`
  - extended `static/css/project-page-v2.css` for the THAWNE 5-column architecture layer and tooltip styling used for `MCP Server` and `MPP Access`
  - adjusted spacing so the divider below the THAWNE diagram no longer overlaps the diagram area

### DIBNY status
- Re-read `labs/projects/dibny/STATUS.md` and tightened the DIBNY IM x AI project page so it reflects the actual live system instead of a concept-only framing.
- Brought the DIBNY page into the same IM x AI case-study structure used by ARGUS, CULLD, and THAWNE:
  - two intro blocks before sectioned content
  - matching numbered section headings
  - dedicated `03 - DIBNY SYSTEM` placeholder section for a future diagram
  - removed the off-pattern `Overview` and trailing `Key Decisions` sections
- Updated the page to emphasize:
  - live public surface at `https://dibny.xyz`
  - dual payment rails: Tempo MPP for MCP and Base x402 for REST
  - the real game mechanics: 8×8 grid, constrained randomness, probability-ramp ending, hidden style reveal
  - public viewer and real mainnet participation instead of abstract game concept language
- Rewrote the inspiration section to reflect the actual origin story: excitement around Tempo / MPP / x402 / MCP combined with childhood dots-and-lines notebook art.
- Added the DIBNY MPPScan listing link to the current-state section as secondary proof of the live public machine-payments surface.
- Added a per-project page class in the shared project template and used it to switch DIBNY's scroll cue accent to green without affecting ARGUS, CULLD, or THAWNE.

- Built a standalone DIBNY system-diagram preview and published it as `static/dibny-flow-01.html` for review before wiring it into the page.
- Final integration completed:
  - added `layouts/partials/dibny-flow.html`
  - wired `DIBNY_SYSTEM_DIAGRAM` through `layouts/_default/single.html`
  - extended `static/css/project-page-v2.css` for DIBNY's green-accent architecture layers

### Homepage status
- Updated homepage project-card data and styling so THAWNE now shows `PHASE 4 PLANNED` in blue and DIBNY shows `LIVE` in green.
- Changed THAWNE's project-page scroll cue accent to blue so its page state matches the homepage card signal.
- Switched the homepage scroll cue from flow-based spacing to project-page-style absolute positioning inside `.hero-copy`, so it can align with the trust line cleanly without moving the ribbon.
- Moved the homepage skills ribbon slightly downward on its own after the cue-positioning change pulled it upward visually.

### Deployment
- Dr. Wells approved the IM x AI preview state as deploy-ready and gave the magic phrase.
- Deployed the latest IM x AI changes by committing `4f77a7f` (`Refine project pages and homepage signals`) and pushing `main` to `dr-gideon/imxai`.
- Cloudflare Pages build failed because the shared project-page template referenced `argus-flow.html` and `culld-flow.html`, but those two partials had not been committed yet.
- Fixed by committing `e03d1c5` (`Add missing project diagram partials`) and pushing `main` again.
- After the build succeeded, the homepage rendered correctly but the live project pages still did not visually match preview, so I hardened `static/css/project-page-v2.css` and pushed `cb1261b` (`Harden project page styling`).
- Found the real remaining issue: `content/projects/argus.md` and `layouts/_default/baseof.html` were still only local, so ARGUS stayed on old content and the project-page base layout changes never reached production.
- Fixed by committing `1968882` (`Publish project page base template updates`) and pushing `main` again.

### Deployment result
- Cloudflare Pages rebuilt successfully from `1968882` and the live site now reflects the homepage and project-page changes correctly.

### Lesson
- Before future site deploys, explicitly verify `git status` for missing tracked files in templates, partials, content pages, and shared base/layout files. The main failure here was not the push itself, but leaving required local files uncommitted.

## 2026-04-27 — NORA portfolio preview

### Current state
- Added NORA to the local IM x AI portfolio preview only; no commit, push, or live deploy was performed.
- Preview server is running from `labs/projects/imxai` at `http://100.86.180.12:1314/`.
- NORA page preview is available at `http://100.86.180.12:1314/projects/nora/`.

### Completed changes
- Added NORA to `data/projects.yaml` as a homepage project card with status `LIVE DEMO READY`.
- Added `content/projects/nora.md` using the same project-page case-study template as ARGUS, CULLD, THAWNE, and DIBNY:
  - Inspiration
  - My Role & Contribution
  - NORA System
  - Tools Used
  - Challenges and How I Solved Them
  - What I Learned
  - How AI Supported the Work
  - Current State
- Added `layouts/partials/nora-flow.html` with a layered workflow/system diagram covering intake, decision, control, execution, and operator surface layers.
- Updated `layouts/_default/single.html` to render the `NORA_SYSTEM_DIAGRAM` placeholder through the new partial.
- Added purple accent styling for NORA's project-page scroll cue, diagram core layers, and homepage `LIVE DEMO READY` status badge.

### Verification
- Ran `hugo --minify` successfully. Hugo built 6 pages with the existing section-layout warning only.
- Started local Hugo preview on port `1314` with `hugo server --bind 0.0.0.0 --baseURL http://100.86.180.12:1314/ --port 1314 --disableFastRender`.
- Verified via local curl that the homepage contains the NORA card and the NORA project page renders with `LIVE DEMO READY` and the integrated architecture diagram.

### Deployment
- Not deployed. Waiting for Dr. Wells' review and explicit approval before live deployment.

## 2026-04-27 — NORA portfolio inspiration refinement

### Completed changes
- Rewrote NORA's Inspiration section to reflect Dr. Wells' real motivation: automating repetitive service-call logging so a small support team does not lose a person to inbox logging and folder movement.
- Added the rota/visibility problem explicitly: operators need one place to see who is working, who is on support, who is unavailable, and who is on lunch.
- Updated NORA's preview status from `LIVE DEMO READY` to `LIVE INTERNAL PILOT` so the page stays strong but honest.
- Updated the homepage NORA summary and impact copy to mention service-call logging, rota visibility, consultant availability, approval, and controlled execution.

### Verification
- Ran `hugo --minify` successfully.
- Verified generated preview contains `LIVE INTERNAL PILOT` and the revised inspiration wording.
- Still preview-only; no commit, push, or live deploy performed.

## 2026-04-27 — NORA card moved first

### Completed changes
- Reordered `data/projects.yaml` so NORA is the first project card on the landing page.
- Existing order after NORA is ARGUS, CULLD, THAWNE, DIBNY.

### Verification
- Ran `hugo --minify` successfully.
- Verified generated homepage ordering puts NORA before ARGUS, CULLD, THAWNE, and DIBNY.
- Still preview-only; no commit, push, or live deploy performed.

## 2026-04-27 — ARGUS status updated

### Completed changes
- Updated ARGUS status from `WORK IN PROGRESS` to `PRE-LAUNCH` in the homepage project data and ARGUS project page frontmatter.
- Added homepage status styling for `PRE-LAUNCH` with an amber accent.

### Verification
- Ran `hugo --minify` successfully.
- Verified generated homepage and ARGUS project page both contain `PRE-LAUNCH`.
- Still preview-only; no commit, push, or live deploy performed.

## 2026-04-27 — ARGUS status revised to final build

### Completed changes
- Revised ARGUS status from `PRE-LAUNCH` to `FINAL BUILD STAGE` in the homepage project data and ARGUS project page frontmatter.
- Updated homepage status styling class from prelaunch naming to final-build naming while keeping the amber accent.

### Verification
- Ran `hugo --minify` successfully.
- Verified generated homepage and ARGUS project page both contain `FINAL BUILD STAGE`.
- Still preview-only; no commit, push, or live deploy performed.

## 2026-04-27 — NORA portfolio live deployment

### Deployment
- Dr. Wells approved the preview and gave the magic phrase.
- Ran final `hugo --minify` before deployment; build succeeded with the existing section-layout warning only.
- Committed and pushed the approved changes to `main`.
- Commit: `c675d08` (`Add NORA portfolio case study`).

### Live result
- Cloudflare Pages picked up the push and the live site updated successfully.
- Verified live homepage contains NORA with `LIVE INTERNAL PILOT`.
- Verified live NORA page contains the revised inspiration wording about service-call logging taking a person out of the support team.

### Included changes
- NORA added as the first landing-page project card.
- NORA full case-study page added with system diagram and purple accent styling.
- ARGUS status updated to `FINAL BUILD STAGE`.
- Preview-first workflow completed before live deploy.

## 2026-04-27 — Project status pill color fix

### Completed changes
- Fixed landing-page project status pills so non-default statuses have visible colored borders/backgrounds, not just subtle text color.
- Covered `LIVE INTERNAL PILOT` / demo styling, `FINAL BUILD STAGE`, `PHASE 4 PLANNED`, and `LIVE` for consistency.

### Verification
- Ran `hugo --minify` successfully.
- Verified generated homepage still contains `project-status-demo` and `project-status-final-build` classes.

## 2026-04-27 — Live portfolio update confirmed

### Confirmation
- Dr. Wells checked the live IM x AI landing page after the status-pill styling fix and confirmed everything looks good.
- Final live state for this pass:
  - NORA is first on the landing-page project cards.
  - NORA status is `LIVE INTERNAL PILOT` with visible purple pill styling.
  - NORA has a full project page and system diagram.
  - ARGUS status is `FINAL BUILD STAGE` with visible amber pill styling.
  - Status pill styling is consistent across project cards.

### Resume point
- No further live changes are pending from this portfolio pass.
- Existing untracked preview artifacts remain local and were not included in the deployment.

## 2026-05-03 — Experiments section preview

### Current state
- Created a preview-only concept for a new portfolio section called `Experiments`.
- Preview file: `tmp/experiments-preview.html`.
- Hosted webchat preview copy: `/home/giddy/.openclaw/canvas/documents/imxai-experiments-preview/index.html`.
- No commit, push, or live deployment was performed.

### Preview content
- The section is framed as a scratch archive, not a graveyard.
- Included scratched/archived projects:
  - TURTLE — Hyperliquid perps trading bot that never went live.
  - WALLY — iPhone arbitrage deal finder MVP that was archived before deploy.
  - zOOm — stopped early after existing tools covered enough of the use case.
  - IRIS — older SAP B1 MCP-first direction superseded by ARGUS.
  - THE MONITOR — human-AI collaboration portfolio/platform concept archived from active projects.
- Suggested placement: after `Selected work` and before `About` so the main projects still carry the page.

### Verification
- Generated standalone HTML preview successfully and copied it into the Control UI canvas preview directory.
- Confirmed the preview file contains the experiments section and expected archived project names.

### Deployment
- Not deployed. Waiting for Dr. Wells' review and explicit approval before any live integration.

## 2026-05-03 — Experiments Tailscale preview hosting

### Current state
- Hosted the standalone `Experiments` preview on Tailscale for review.
- URL: `http://100.86.180.12:1315/`
- Served from: `tmp/experiments-preview-host/index.html`
- Server PID file: `tmp/experiments-preview-host/server.pid`
- Server log: `tmp/experiments-preview-host/server.log`

### Verification
- Confirmed the Tailscale URL returns the Experiments preview HTML.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Awaiting Dr. Wells' review and approval before integrating into the Hugo site.

## 2026-05-03 — Experiments integrated into Hugo preview

### Current state
- Dr. Wells clarified the `Experiments` section should be placed into the existing IM x AI Hugo preview rather than served as a separate standalone page.
- Integrated `Experiments` into the homepage preview only.
- Preview URL: `http://100.86.180.12:1314/#experiments`
- Stopped the separate `1315` standalone preview server.

### Changed files
- Added `data/experiments.yaml` for scratched-project content.
- Updated `layouts/index.html` to render the `Experiments` section after `Selected work` and before `About`.
- Updated `hugo.toml` to add the `Experiments` nav item.
- Updated `static/css/style.css` with experiment-card layout, responsive behavior, and archive styling.

### Included experiments
- TURTLE
- WALLY
- zOOm
- IRIS
- THE MONITOR

### Verification
- Ran `hugo --minify` successfully. The existing Hugo section-layout warning remains unchanged.
- Started Hugo preview on Tailscale port `1314`.
- Verified via curl that the preview homepage contains `id="experiments"`, `THE MONITOR`, and the `/#experiments` nav anchor.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Awaiting Dr. Wells' review and approval before any live deployment.

## 2026-05-03 — Experiments moved to separate preview page

### Current state
- Dr. Wells asked to remove `Experiments` from the landing page body, keep it in the navigation, move it to a separate page, and include suspended projects.
- Preview URL: `http://100.86.180.12:1314/experiments/`
- The landing page nav now links to `/experiments/`.
- The landing page body no longer contains the Experiments section.

### Changed files
- Added `content/experiments.md` with layout `experiments`.
- Added `layouts/_default/experiments.html` for the standalone archive page.
- Reworked `data/experiments.yaml` into grouped content:
  - Scratched experiments
  - Suspended or paused projects
- Updated `layouts/index.html` to remove the landing-page Experiments section.
- Updated `hugo.toml` so the nav points to `/experiments/`.
- Updated `static/css/style.css` for the standalone Experiments page layout.

### Included projects
- Scratched: TURTLE, WALLY, zOOm, IRIS, THE MONITOR.
- Suspended/paused: HUNTER / CULLD, CISCO, VIBE.

### Verification
- Ran `hugo --minify` successfully. The existing Hugo section-layout warning remains unchanged.
- Restarted the Tailscale Hugo preview on port `1314`.
- Verified via curl:
  - Homepage nav contains `/experiments/`.
  - Homepage no longer contains `id="experiments"`.
  - `/experiments/` contains `HUNTER / CULLD`, `CISCO`, and `THE MONITOR`.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Awaiting Dr. Wells' review and approval before any live deployment.

## 2026-05-03 — CULLD removed, GRODD and EnterpryzeMCP added to preview

### Current state
- Dr. Wells approved the Experiments preview direction and asked to update the main project portfolio set.
- Removed CULLD from the homepage project cards and removed its project page from the preview source.
- Added GRODD and EnterpryzeMCP to the homepage project cards and project pages.
- Preview URL: `http://100.86.180.12:1314/`

### Changed files
- Updated `data/projects.yaml`:
  - removed `culld`
  - added `grodd`
  - added `enterpryzemcp`
- Added `content/projects/grodd.md`.
- Added `content/projects/enterpryzemcp.md`.
- Moved `content/projects/culld.md` to `.trash/2026-05-03-culld-portfolio-removal/culld.md` instead of deleting it outright.
- Updated `layouts/index.html` with status classes for the new project states.
- Updated `static/css/style.css` with styling for:
  - `PLANNING / LOCAL PILOT`
  - `PUBLIC DEMO READY`

### Project summaries added
- GRODD: installable Peppol submission product for SAP Business One invoices and credit notes, built around a canonical document model, local backend, dashboard, SAP B1 SQL connector, validation, and persisted processing runs.
- EnterpryzeMCP: hosted MCP server for Enterpryze sales-order workflows, with public setup docs, bearer-protected MCP endpoint, read/analysis tools, guarded create flow, VAT allowlist, audit logging, and Cloudflare Tunnel.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. The existing Hugo section-layout warning remains unchanged.
- Restarted the Tailscale Hugo preview on port `1314`.
- Verified via curl:
  - Homepage links `/projects/grodd/`.
  - Homepage links `/projects/enterpryzemcp/`.
  - Homepage no longer links `/projects/culld/`.
  - `/projects/grodd/` renders.
  - `/projects/enterpryzemcp/` renders.
  - `/projects/culld/` returns 404 after stale generated output was cleaned.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Awaiting Dr. Wells' review and explicit approval before live deployment.

## 2026-05-03 — GRODD and Enterpryze MCP preview polish

### Current state
- Applied Dr. Wells' requested visual fixes to the preview only.
- Preview URL: `http://100.86.180.12:1314/`
- Enterpryze MCP page URL is now `http://100.86.180.12:1314/projects/enterpryze-mcp/`.

### Completed changes
- Changed `EnterpryzeMCP` to `Enterpryze MCP` on:
  - homepage project card
  - project page title
  - project page body references where appropriate
- Updated the homepage card slug/link from `/projects/enterpryzemcp/` to `/projects/enterpryze-mcp/` to match the spaced page title.
- Added extra hero spacing between the Enterpryze MCP title and support/tagline line.
- Matched new project-page scroll cue colors to homepage status pills:
  - GRODD: blue, matching `PLANNING / LOCAL PILOT`
  - Enterpryze MCP: purple, matching `PUBLIC DEMO READY`

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing Hugo section-layout warning remains unchanged.
- Restarted the Tailscale Hugo preview on port `1314`.
- Verified via curl:
  - Homepage shows `Enterpryze MCP`.
  - Homepage links `/projects/enterpryze-mcp/`.
  - Homepage no longer contains `EnterpryzeMCP`.
  - Enterpryze MCP project page renders with `<h1 class="project-v2-title">Enterpryze MCP</h1>`.
  - GRODD and Enterpryze MCP project pages have the expected page classes for scroll-cue styling.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-03 — Enterpryze MCP hero spacing and scroll cue correction

### Current state
- Dr. Wells reported that only the Enterpryze MCP name spacing was visibly fixed; the hero support-line spacing and scroll cue colors were still wrong.

### Completed changes
- Increased Enterpryze MCP hero title/support-line separation more aggressively:
  - project-specific title/tagline gap set to `86px`
  - title size reduced slightly on that page to prevent overlap
  - title layer nudged upward
- Matched the full scroll cue treatment, not only the animated line:
  - GRODD cue text/track/animated line now uses the blue status color family
  - Enterpryze MCP cue text/track/animated line now uses the purple status color family
- Added a cache-busting query string to `project-page-v2.css` in `baseof.html` so the preview browser loads the updated CSS.

### Verification
- Rebuilt with `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- Restarted the Tailscale Hugo preview.
- Verified the Enterpryze MCP page includes the cache-busted project stylesheet and the served CSS includes the updated spacing and scroll cue rules.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-03 — Scroll cue neutral text correction

### Current state
- Dr. Wells clarified the scroll cue label/track should remain neutral like the other project pages; only the running animated line should use the project status color.

### Completed changes
- Removed project-specific scroll cue text/track color overrides for:
  - GRODD
  - Enterpryze MCP
- Kept only the project-specific animated running-line color overrides:
  - GRODD blue
  - Enterpryze MCP purple

### Verification
- Rebuilt with `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- Restarted the Tailscale Hugo preview.
- Verified served CSS still includes the project-specific `scroll-cue-line::after` colors and no longer includes project-specific `.project-v2-scroll-cue` text/track overrides for GRODD or Enterpryze MCP.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-03 — CULLD stale page redirect

### Current state
- After deployment commit `93b5220`, the live homepage reflected the new project set, but Cloudflare still served the old `/projects/culld/` asset directly.
- Added an explicit Cloudflare Pages redirect to keep CULLD out of the project-page surface.

### Completed changes
- Added `static/_redirects`:
  - `/projects/culld/ /experiments/ 302`
  - `/projects/culld /experiments/ 302`

### Rationale
- CULLD remains represented in the Experiments archive as a suspended project, but should no longer be available as a standalone main project page.

## 2026-05-03 — Portfolio refresh deployed

### Deployment
- Dr. Wells approved the preview and gave the magic phrase.
- Final build passed with `hugo --minify --cleanDestinationDir`; existing section-layout warning remains unchanged.
- Committed and pushed:
  - `93b5220` — `Refresh portfolio projects and experiments`
  - `b393950` — `Redirect removed CULLD project page`

### Live verification
- Verified live homepage contains `Enterpryze MCP` and the `/experiments/` nav link.
- Verified `/experiments/` returns HTTP 200.
- Verified `/projects/grodd/` returns HTTP 200.
- Verified `/projects/enterpryze-mcp/` returns HTTP 200.
- Verified `/projects/culld/` returns HTTP 302 to `/experiments/`.

### Live state
- Main projects now include NORA, ARGUS, GRODD, Enterpryze MCP, THAWNE, and DIBNY.
- CULLD is removed from the main project cards/pages and represented in the Experiments archive instead.

## 2026-05-03 — Final confirmation

### Confirmation
- Dr. Wells reviewed the live portfolio update and confirmed everything is good.

### Final live state
- Homepage main project cards:
  - NORA
  - ARGUS
  - GRODD
  - Enterpryze MCP
  - THAWNE
  - DIBNY
- Separate Experiments page is live at `/experiments/`.
- CULLD is removed from the main project cards and standalone project-page surface.
- `/projects/culld/` redirects to `/experiments/`.
- Experiments includes scratched, suspended, and paused projects:
  - TURTLE
  - WALLY
  - zOOm
  - IRIS
  - THE MONITOR
  - HUNTER / CULLD
  - CISCO
  - VIBE

### Latest pushed commits
- `93b5220` — `Refresh portfolio projects and experiments`
- `b393950` — `Redirect removed CULLD project page`
- `ebdf13d` — `Log portfolio refresh deployment`

### Notes for next session
- No further IM x AI deployment work is pending from this pass.
- Local untracked preview/old artifacts remain intentionally uncommitted:
  - `.trash/`
  - `layouts/shortcodes/`
  - old static diagram preview files
  - `tmp/`

## 2026-05-16 — POC App and NORA portfolio preview prepared

### Current state
- Prepared IM x AI portfolio updates in local preview only; no commit, push, or live deploy was performed.
- Hugo preview is running on Tailscale at `http://100.86.180.12:1314/`.
- New POC App page preview: `http://100.86.180.12:1314/projects/poc-app/`.
- Updated NORA page preview: `http://100.86.180.12:1314/projects/nora/`.

### Completed preview changes
- Added POC App to the homepage project cards after NORA with status `LIVE PRIVATE PILOT`.
- Added full POC App case-study page at `content/projects/poc-app.md` using the existing IM x AI project-page structure.
- Added `layouts/partials/poc-app-flow.html` with a layered system diagram for warehouse device, Fastify app, SAP/SQL/PDF storage, and proof output layers.
- Updated `layouts/_default/single.html` to render `POC_APP_SYSTEM_DIAGRAM` through the new partial.
- Added homepage/project accent styling for POC App using an orange private-pilot treatment.
- Updated NORA from `LIVE INTERNAL PILOT` to `PRODUCTION STAGING` in the homepage data and project page.
- Refreshed NORA copy to mention production-intended staging, Postgres-backed persisted state, shared Work Queue/Knowledge, My Calls, admin Home, admin Settings, Access, consultant mappings, Knowledge queue, and full System controls.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- Verified generated homepage contains POC App, `LIVE PRIVATE PILOT`, and NORA `PRODUCTION STAGING`.
- Verified generated POC App page contains the new case-study copy and `POC APP SYSTEM` section.
- Verified generated NORA page contains updated production-staging language.
- HTML parser checks passed for homepage, NORA, POC App, ARGUS, and Experiments pages.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Started Hugo preview on `http://100.86.180.12:1314/` and confirmed homepage, POC App page, and NORA page return expected content.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Waiting for Dr. Wells' review and explicit approval before any live deployment.

## 2026-05-16 — Homepage project cards switched to two-up tile preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/`.

### Completed preview changes
- Changed homepage project cards from horizontal rows to large two-column square-style tiles on desktop.
- Reworked the card markup so each tile now has:
  - top number/status row;
  - large centered project name;
  - summary near the bottom;
  - stack tags and arrow action in the lower row.
- Added subtle project/status accent glow treatments for the tile backgrounds.
- Added responsive behavior: two columns on desktop, one column on narrower/mobile screens.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for homepage, NORA, and POC App pages.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified served preview contains `project-card-tile` markup and the new tile CSS.
- Captured a visual screenshot of the scrolled Projects section at `/home/giddy/pictures/imxai-project-tiles-scrolled.png`; first row shows NORA and POC App as large two-up tiles.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Waiting for Dr. Wells' review and explicit approval before live deployment.

## 2026-05-16 — Homepage project tiles reduced to three-up layout

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/`.

### Completed preview changes
- Reduced the oversized two-up project tiles to a smaller three-column layout on wide desktop.
- Responsive behavior now uses:
  - 3 columns on wide desktop;
  - 2 columns below 1320px;
  - 1 column below 900px.
- Reduced tile height, padding, project-name size, summary text size, tag size, and arrow size so the Projects section is less scroll-heavy.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for homepage, NORA, and POC App pages.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified served preview CSS contains the three-up tile adjustment.
- Captured a visual screenshot at `/home/giddy/pictures/imxai-project-tiles-3up.png`; first two rows show NORA/POC App/ARGUS and GRODD/Enterpryze MCP/THAWNE in a three-up layout.

### Deployment
- Not deployed to live.
- No commit or push performed.
- Waiting for Dr. Wells' review and explicit approval before live deployment.

## 2026-05-16 — Project page layout redesigned in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/`.

### Completed preview changes
- Reworked the shared project-page template instead of editing pages individually.
- Removed the full-viewport giant project-name hero treatment.
- Replaced it with a compact case-study header:
  - small kicker/status row;
  - reduced project title;
  - summary under the title;
  - facts card on the right.
- Removed the old scroll cue from project pages.
- Widened the project content measure so pages use more of the available width.
- Kept section dividers and numbered headings, but made the layout feel more like a practical product case study than an editorial landing page.
- Kept system diagrams full-width so architecture sections remain strong.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for NORA, POC App, Enterpryze MCP, ARGUS, and homepage pages.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Served preview checks confirmed `project-v2-hero-compact` markup and compact wide project-page CSS are live.
- Captured screenshots:
  - `/home/giddy/pictures/imxai-project-page-nora-redesign-top.png`
  - `/home/giddy/pictures/imxai-project-page-nora-redesign-lower.png`

### Deployment
- Not deployed to live.
- No commit or push performed.
- Waiting for Dr. Wells' review and explicit approval before live deployment.

## 2026-05-16 — Project section heading wrap quick pass

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/`.

### Completed preview changes
- Fixed project-page section headings wrapping awkwardly, e.g. `02 - MY ROLE & CONTRIBUTION` splitting after `ROLE`.
- Increased the heading column width and kept section titles on one line on desktop, while allowing balanced wrapping again below 1100px.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for NORA, POC App, and ARGUS pages.
- `git diff --check` passed.
- Verified served CSS contains the nowrap heading rule.
- Captured screenshot `/home/giddy/pictures/imxai-project-heading-nowrap.png`.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — NORA project page brought up to current implementation

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/projects/nora/`.

### Completed preview changes
- Read current NORA implementation/docs before editing: `PORTAL-SPEC.md`, `POSTGRES-MIGRATION-PLAN.md`, `README-ADMIN-UI.md`, and the existing portfolio NORA system diagram.
- Updated the NORA case study copy to include the missing production additions:
  - AWS-only LLM routing for GDPR/compliance clarity;
  - mailbox-content privacy gate and fail-closed manual-review behavior;
  - ephemeral Team Chat with save-to-case behavior;
  - Postgres-backed Knowledge Library and Knowledge Candidates workflow;
  - My Calls close/save-as-knowledge flow;
  - broader Admin Settings/System Controls scope.
- Updated the NORA architecture diagram to show AWS LLM routes, Postgres state, Knowledge Library, Team Chat, My Calls, My Notifications, and Admin Settings.
- Updated homepage/project summary metadata for NORA to match the current positioning.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for NORA project page and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified generated and served preview contain `AWS-only email understanding`, `Team Chat`, `Knowledge Library`, `GDPR/compliance clarity`, and `AWS LLM Routes`.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — NORA screenshots and roadmap added in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/projects/nora/`.

### Completed preview changes
- Copied Dr. Wells' NORA screenshots from `/home/giddy/pictures/NoraAppScreenshots/` into `static/images/nora-app/` with URL-safe names:
  - `operator-home.png`
  - `work-queue.png`
  - `knowledge-library.png`
  - `admin-settings.png`
- Added a new `04 - PRODUCT SCREENS` section with four screenshot cards:
  - Operator Home;
  - Work Queue;
  - Knowledge Library + Team Chat;
  - Admin Settings.
- Added a new `09 - ROADMAP` section describing:
  - Phase 1: human-in-the-loop automation and knowledge collection;
  - Phase 2: six-month learning window from approvals, rejects, manual reviews, logs, resolutions, and library entries;
  - Phase 3: semantic intelligence layer from approved Knowledge Library plus trained/tuned model components;
  - Phase 4: case-by-case automation for proven low-risk categories;
  - target state: NORA as the Level 1 support layer while consultants handle Level 2 support, exceptions, escalations, and complex customer work.
- Renumbered later NORA project-page sections after inserting the screenshots and roadmap.
- Added responsive CSS for screenshot cards and roadmap cards; polished roadmap after inspection by removing an overly busy connector line.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for NORA project page and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified generated page contains Product Screens, Operator Home, Roadmap, Six-month learning window, and Level 1 support layer.
- Verified generated and served screenshot assets exist.
- Captured visual checks:
  - `/home/giddy/pictures/imxai-nora-screenshots-roadmap.png`
  - `/home/giddy/pictures/imxai-nora-roadmap-polished.png`

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — NORA logo title added in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/projects/nora/`.

### Completed preview changes
- Replaced the NORA project-page text title with the actual NORA wordmark in the compact hero.
- Copied the transparent NORA wordmark into `static/images/nora-app/nora-wordmark.png`.
- Kept accessible heading text via visually-hidden `NORA` text so the page still has a real `h1`.
- Added responsive CSS for the NORA wordmark hero treatment.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for NORA, POC App, and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified generated and served NORA page contains the wordmark markup.
- Verified generated and served wordmark asset exists.
- Captured visual check: `/home/giddy/pictures/imxai-nora-logo-title.png`.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — Public IP removed from POC App preview page

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/projects/poc-app/` for private review only.

### Completed preview changes
- Removed the explicit private Tailscale IP/port from the public-facing POC App project-page copy.
- Replaced it with non-sensitive wording: `private internal pilot behind the trusted network`.
- Added a public-page hygiene check for literal IP URLs across generated site/source paths.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for POC App, NORA, and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.
- Served POC preview page no longer contains the private IP.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — POC App screenshots added in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/projects/poc-app/` for private review only.

### Completed preview changes
- Copied Dr. Wells' POC App screenshots from `/home/giddy/pictures/POCAppScreenshots/` into `static/images/poc-app/` with URL-safe names:
  - `fetch-document.png`
  - `sign-document.png`
  - `pdf-proof.png`
- Added a new `04 - PRODUCT SCREENS` section with screenshot cards for:
  - Fetch Document;
  - Signing Flow;
  - Proof PDF.
- Renumbered later POC App project-page sections after inserting screenshots.
- Added POC App-specific screenshot CSS using the orange project accent and centered the portrait PDF proof card.
- Removed remaining POC App public-page references to `Tailscale` in favor of trusted/private network wording, while preserving the private preview URL only in internal logs.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for POC App, NORA, and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified generated page contains Product Screens, Fetch Document, Signing Flow, and Proof PDF.
- Verified generated and served screenshot assets exist.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.
- Captured visual checks:
  - `/home/giddy/pictures/imxai-poc-app-screenshots.png`
  - `/home/giddy/pictures/imxai-poc-app-pdf-screen.png`

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — Homepage hero/ribbon/project typography matured in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/`.

### Completed preview changes
- Reworked the homepage hero from an art-poster style into a more product/studio-style introduction.
- Switched the hero name from serif display typography to clean Manrope sans typography and reduced the oversized treatment.
- Added clearer positioning copy: practical AI systems for operations, automation, and agent-native workflows.
- Added primary/secondary hero actions: View projects and About the work.
- Removed the moving skills ribbon from homepage markup.
- Replaced it with a compact capability strip:
  - AI operations systems;
  - SAP / ERP automation;
  - MCP servers;
  - Agent infrastructure;
  - Workflow apps;
  - Product prototypes.
- Switched project-card titles from artistic serif display type to cleaner Manrope product-tile typography.
- Polished the hero/card sizing after visual inspection so the name and POC App card title remain readable without feeling poster-sized.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for homepage, NORA, and POC App.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified homepage has capability-strip markup and no `skills-ribbon` markup.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.
- Captured visual checks:
  - `/home/giddy/pictures/imxai-home-hero-product-typography-polished.png`
  - `/home/giddy/pictures/imxai-home-project-cards-product-typography-polished.png`

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — Experiments page typography matured in preview

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/experiments/` for private review only.

### Completed preview changes
- Gave the Experiments page the same mature product/studio typography treatment as the homepage.
- Changed hero copy from `Experiments` art-title framing to `Projects that sharpened the work.`
- Switched Experiments hero title, archive stats, and experiment-card titles from serif display typography to clean Manrope sans typography.
- Added compact experiment theme chips: Strategy tested, Scope reduced, Evidence kept, Lessons reused.
- Kept the archive-card concept but tightened it into a cleaner operating-principle card.
- Reduced the oversized/expressive feel of experiment cards while preserving their archive function and dark visual style.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for Experiments, homepage, NORA, and POC App.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified served Experiments page contains the new title and theme strip.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.
- Captured visual checks:
  - `/home/giddy/pictures/imxai-experiments-product-typography-hero.png`
  - `/home/giddy/pictures/imxai-experiments-product-typography-cards.png`

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — Project-page hero titles switched to sans except NORA

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URLs remain private review only, including `http://100.86.180.12:1314/projects/poc-app/`, `/projects/argus/`, and `/projects/nora/`.

### Completed preview changes
- Switched shared project-page hero titles from expressive serif/display typography to clean Manrope product/studio typography.
- Scoped the rule to all project pages except `.project-v2-title-logo`, preserving the NORA wordmark treatment.
- Added a smaller override for Enterpryze MCP so the long title does not dominate the header.
- Added responsive sizing for mobile project-page hero titles.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for POC App, ARGUS, NORA, Enterpryze MCP, and homepage.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified NORA still uses `project-v2-title-logo` and POC App/ARGUS render normal text titles.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.
- Captured visual checks:
  - `/home/giddy/pictures/imxai-project-title-poc-app-sans.png`
  - `/home/giddy/pictures/imxai-project-title-argus-sans.png`
  - `/home/giddy/pictures/imxai-project-title-nora-logo-preserved.png`

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — RAG added to homepage capability strip

### Current state
- Updated the IM x AI local/Tailscale preview only; no commit, push, or live deploy was performed.
- Preview URL remains `http://100.86.180.12:1314/` for private review only.

### Completed preview changes
- Added `RAG + knowledge systems` to the homepage capability strip.
- Left blockchain out of the strip to keep the homepage focused on AI operations, ERP automation, RAG/knowledge systems, MCP, agent infrastructure, workflow apps, and product prototypes.

### Verification
- Ran `hugo --minify --cleanDestinationDir` successfully. Existing section-layout warning remains unchanged.
- HTML parser checks passed for homepage, Experiments, and NORA.
- `node --check static/marquee.js` passed.
- `git diff --check` passed.
- Verified generated and served homepage contain `RAG + knowledge systems`.
- Grep scan found no literal private IP or direct IP URLs in `public`, `content`, `data`, `layouts`, or `static`.

### Deployment
- Not deployed to live.
- No commit or push performed.

## 2026-05-16 — Portfolio refresh live deployment

### Deployment
- Dr. Wells approved the IM x AI preview state and gave the magic phrase: `run barry run`.
- Ran final verification before deployment:
  - `hugo --minify --cleanDestinationDir`;
  - HTML parser checks for homepage, Experiments, NORA, POC App, ARGUS, and Enterpryze MCP;
  - `node --check static/marquee.js`;
  - `git diff --check`;
  - generated-content checks for `RAG + knowledge systems`, `Projects that sharpened the work.`, `NORA`, `Fetch Document`, and `Six-month learning window`;
  - source/generated scan for literal private IP or direct-IP URLs across `public`, `content`, `data`, `layouts`, and `static`.
- Committed and pushed approved portfolio changes to `main`.
- Commit: `f365158` (`Refresh IM x AI portfolio`).

### Live result
- Verified Cloudflare Pages/live site updated successfully at `https://imxai.xyz/`.
- Live checks passed for:
  - homepage capability strip containing `RAG + knowledge systems`;
  - NORA roadmap containing `Six-month learning window`;
  - POC App screenshots section containing `Fetch Document`;
  - Experiments page hero containing `Projects that sharpened the work.`

### Included changes
- Added POC App project page, project card, system diagram, and screenshots.
- Updated NORA positioning, screenshots, roadmap, wordmark hero, and architecture/current-state copy.
- Updated homepage project cards, hero typography, capability strip, and project-card typography.
- Updated Experiments page typography/copy treatment.
- Updated project-page title typography across project pages while preserving NORA's wordmark.
- Removed private IP exposure from public-facing page copy and verified no literal private IP/direct-IP URLs remain in generated/source public paths.

## 2026-05-16 — End-of-session handoff after live portfolio deploy

### Current state
- IM x AI portfolio refresh is live and pushed.
- Latest pushed commit: `00a6cde` (`Log IM x AI portfolio deployment`).
- Main portfolio change commit: `f365158` (`Refresh IM x AI portfolio`).
- Live site verified at `https://imxai.xyz/`.

### Live verification completed
- Homepage verified with `RAG + knowledge systems` in the capability strip.
- NORA page verified with the roadmap text `Six-month learning window`.
- POC App page verified with screenshot section text `Fetch Document`.
- Experiments page verified with hero text `Projects that sharpened the work.`.
- Pre-deploy scan found no literal private IP/direct-IP URLs in public/source paths.

### Important local state for next session
- Git working tree is clean for tracked files after push.
- Remaining untracked paths are local scratch/backups only and were intentionally not committed:
  - `.trash/`
  - `backups/`
  - `layouts/shortcodes/`
  - old untracked static preview helpers: `static/argus-flow-*.html`, `static/culld-flow-*.html`
  - `tmp/`
- Do not treat those untracked paths as deployment blockers unless Dr. Wells asks to clean the repo.

### Final note
- Preview-first workflow completed correctly: Dr. Wells reviewed, approved, gave `run barry run`, then deployment happened.

## 2026-05-24 — BART portfolio preview

### Current state
- Added BART to the IM x AI portfolio preview only.
- No commit, push, or live deploy was performed.
- Preview server is running at `http://100.86.180.12:1314/` for Dr. Wells' review.

### Completed preview changes
- Added BART homepage project card near the top of selected work, after NORA.
- Added status `PRIVATE DEMO READY` with blue status/glow styling.
- Created `content/projects/bart.md` as a full case-study page using the current project-page structure.
- Created `layouts/partials/bart-flow.html` with a BART workflow diagram covering:
  - intake layer;
  - match + review layer;
  - execution layer;
  - notification + control layer;
  - state + audit layer.
- Wired `BART_WORKFLOW_DIAGRAM` in `layouts/_default/single.html`.
- Added BART project-page accent styling and workflow-state card styling in `static/css/project-page-v2.css`.
- Bumped the project page CSS cache key in `layouts/_default/baseof.html` for review freshness.

### Verification
- `hugo --cleanDestinationDir` passed.
- Local preview fetch confirmed homepage contains `BART` and `PRIVATE DEMO READY`.
- Local preview fetch confirmed `/projects/bart/` contains `BART WORKFLOW` and `Mock-safe by default`.

### Pending
- Dr. Wells to review the Tailscale preview.
- Do not deploy live until explicit approval and magic phrase.

### 2026-05-24 BART timing/value copy update
- Updated the preview copy after Dr. Wells clarified the strongest operational value: current new-prospect web enquiry handling takes about 15-20 minutes to reach a salesperson, while BART can complete the clean new-prospect handoff in about 5 seconds and enable a call within roughly 10 seconds.
- Added the timing story to:
  - homepage BART card summary;
  - BART project page intro/inspiration;
  - workflow-state card for new prospects;
  - lessons/current-state copy.
- Rebuilt the preview with `hugo --cleanDestinationDir`.
- Verified the Tailscale preview homepage includes `15-20 minute` and `around-five-second`.
- Verified `/projects/bart/` includes `15 to 20 minutes`, `about five seconds`, and `roughly ten seconds`.
- No commit, push, or live deploy performed.

## 2026-05-24 — BART portfolio live deployment

### Deployment
- Dr. Wells approved the BART preview and gave the magic phrase: `run barry run`.
- Ran final verification before deployment:
  - `hugo --minify --cleanDestinationDir`;
  - generated-content checks for homepage and BART project page;
  - `node --check static/marquee.js`;
  - `git diff --check`;
  - private/direct-IP scan across `public`, `content`, `data`, `layouts`, and `static/css`.
- Committed and pushed approved BART portfolio changes to `main`.
- Commit: `c093c16` (`Add BART portfolio page`).

### Live result
- Initial live check served the previous Cloudflare build.
- Cache-busted recheck passed on attempt 2.
- Live homepage verified at `https://imxai.xyz/` with BART and `PRIVATE DEMO READY` present.
- Live BART page verified at `https://imxai.xyz/projects/bart/` with `BART WORKFLOW`, `about five seconds`, and `Mock-safe by default` present.

### Included changes
- Added BART homepage project card.
- Added BART project page.
- Added BART workflow diagram partial.
- Added private-demo status styling and BART page accent.
- Added timing/value story: current new-prospect web enquiry handoff is ~15-20 minutes; BART compresses the clean new-prospect handoff to about 5 seconds and enables a roughly 10-second callback.

## 2026-05-24 — POC App video preview

### Current state
- Added POC App demo video to the IM x AI preview only.
- No commit, push, or live deploy was performed.

### Completed preview changes
- Added `05 - DEMO VIDEO` section to `content/projects/poc-app.md`.
- Embedded the YouTube video through the privacy-enhanced URL `https://www.youtube-nocookie.com/embed/5NwqrQfRhWA`.
- Added a short caption describing the proof-of-collection flow.
- Renumbered later POC App sections so the page order remains clean.
- Added responsive video-card styling to `static/css/project-page-v2.css`.

### Verification
- `hugo --cleanDestinationDir` passed.
- Preview page `http://100.86.180.12:1314/projects/poc-app/` contains `DEMO VIDEO`, the YouTube embed URL, and caption copy.
- `git diff --check` passed.

### Pending
- Dr. Wells to review the Tailscale preview.
- Do not deploy live until explicit approval and magic phrase.

### 2026-05-24 POC App video placement update
- Moved the POC App YouTube video from a separate `DEMO VIDEO` section into the top intro area beside the project description.
- Added compact inline video styling with `project-v2-intro-media` and `project-v2-inline-video`.
- Removed the separate video section and restored later section numbering.
- Rebuilt preview with `hugo --cleanDestinationDir`.
- Verified `/projects/poc-app/` contains the inline video classes and YouTube embed, and no longer contains `DEMO VIDEO`.
- No commit, push, or live deploy performed.

### 2026-05-24 POC App hero video rework
- Dr. Wells' screenshot showed the previous intro-side video placement overlapped/mangled the description.
- Reworked the layout so POC App has a project-specific hero variant:
  - video moved into the hero area as `project-v2-hero-video`;
  - facts table moved into the left hero copy as one-row `project-v2-facts-inline` on desktop;
  - intro copy restored to plain clean Markdown/HTML below the hero;
  - removed the unused intro-video CSS from the preview stylesheet.
- Rebuilt preview with `hugo --cleanDestinationDir`.
- Verified `/projects/poc-app/` contains `project-v2-hero-poc-video`, `project-v2-hero-video`, `project-v2-facts-inline`, and the YouTube embed URL.
- Verified the generated page no longer contains `project-v2-intro-media` or escaped literal `<div class=` text.
- No commit, push, or live deploy performed.

## 2026-05-24 — POC App demo video live deployment

### Deployment
- Dr. Wells approved the POC App hero video preview and gave the magic phrase: `run barry run`.
- Ran final verification before deployment:
  - `hugo --minify --cleanDestinationDir`;
  - generated POC page checks for hero video, inline facts, YouTube embed, and absence of broken intro/literal div text;
  - `node --check static/marquee.js`;
  - `git diff --check`;
  - private/direct-IP scan across `public`, `content`, `data`, `layouts`, and `static/css`.
- Committed and pushed approved POC App demo video changes to `main`.
- Commit: `a92a6bc` (`Add POC App demo video`).

### Live result
- Initial live check served the previous Cloudflare build.
- Cache-busted recheck passed on attempt 2.
- Live POC App page verified at `https://imxai.xyz/projects/poc-app/` with:
  - `project-v2-hero-poc-video`;
  - `project-v2-hero-video`;
  - `project-v2-facts-inline`;
  - YouTube privacy-enhanced embed `youtube-nocookie.com/embed/5NwqrQfRhWA`.

### Included changes
- Added POC App demo video to the hero area instead of a separate section.
- Moved POC App facts table into the left hero copy as a single-row desktop layout.
- Kept project description clean below the hero.

## 2026-05-24 — End-of-session handoff

### Current live state
- BART portfolio card and project page are live.
- POC App YouTube demo video is live in the hero area.
- Latest pushed handoff commit before correction: `471b8b6` (`Log IM x AI session handoff`).
- This section was corrected after an initial shell-quoting mistake in the handoff log text.
- Latest pushed commit after correction: `b276b83` (`Fix IM x AI handoff log`).

### Live pages verified this session
- Homepage: `https://imxai.xyz/`.
- BART page: `https://imxai.xyz/projects/bart/`.
- POC App page: `https://imxai.xyz/projects/poc-app/`.

### Deployed commits this session
- `c093c16` — `Add BART portfolio page`.
- `17bbb2f` — `Log BART portfolio deployment`.
- `a92a6bc` — `Add POC App demo video`.
- `d17b698` — `Log POC App video deployment`.
- `471b8b6` — `Log IM x AI session handoff`.
- `b276b83` — `Fix IM x AI handoff log`.

### Verification gates used
- `hugo --minify --cleanDestinationDir`.
- Generated-content checks for changed pages.
- `node --check static/marquee.js`.
- `git diff --check`.
- Private/direct-IP scans across public/source web paths.
- Cache-busted live verification after Cloudflare initially served stale builds.

### Working tree note
- Tracked source files are clean after deployment/log pushes, aside from this handoff-log correction.
- Remaining untracked paths are local scratch/backups only and were intentionally not committed:
  - `.trash/`
  - `backups/`
  - `layouts/shortcodes/`
  - `static/argus-flow-*.html`
  - `static/culld-flow-*.html`
  - `tmp/`

## 2026-10-15 — POC App production-status preview

- Updated the POC App project-card status from `In customer testing` to `Live in production`.
- Switched the card status class from `staging` to `live` so it uses the production styling.
- Updated the homepage impact line and POC App summary to say it is live in production after customer acceptance, removing the outdated testing/development wording.
- Verified the change at `http://100.86.180.12:1314/` with HTTP 200.
- Replaced the expiring ad-hoc preview process with transient user service `imxai-preview.service` so the Tailscale preview persists between messages.
- Preview only; no commit, push, or live deployment performed.

## 2026-10-15 — POC App screenshot-modal preview

- Added the three existing POC App screenshots to project data with accessible descriptions and captions.
- Made only the POC App tile open a centered screenshot modal with previous/next controls, counter, backdrop close, Escape close, arrow-key navigation, body scroll locking, and focus return.
- Kept the existing `Watch demo` YouTube link separate and functional.
- Added responsive modal styling for desktop and mobile.
- Backed up `static/js/app.js` before editing and retained the backup under the untracked `backups/` directory.
- Verification passed: Hugo production build, JavaScript syntax check, diff check, HTTP 200 over Tailscale, and a disposable Chromium interaction test covering open, advance, close, focus return, and demo-link preservation.
- Preview only; no commit, push, or live deployment performed.

## 2026-10-15 — Screenshot-modal scrolling

- Made the screenshot viewport vertically scrollable so the full POC App proof PDF can be viewed inside the modal.
- Reset the viewport to the top whenever the user changes slides.
- Verification passed: Hugo production build, JavaScript syntax check, HTTP 200 over Tailscale, and Chromium confirmed slide 3 scrolls through its full overflow.
- Preview only; no commit, push, or live deployment performed.

## 2026-10-15 — World Cup Sweepstake screenshot-modal preview

- Added four supplied World Cup Sweepstake screenshots with URL-safe filenames: entry screen, draw reveal, and results-board views for pots 1–2 and 3–4.
- Added accessible descriptions and captions so the World Cup Sweepstake tile uses the existing screenshot modal.
- Source images remain in `/home/giddy/temp/sweep/`; site copies live under `static/images/world-cup-sweepstake/`.
- Preview only; no commit, push, or live deployment performed.

## 2026-10-15 — Portfolio status and screenshot galleries approved for deployment

- Dr. Wells approved the preview and gave the magic phrase: `run barry run`.
- Deployment scope: publish the POC App production-status wording, the reusable centered screenshot modal, three POC App screenshots, four World Cup Sweepstake screenshots, modal scrolling, accessible descriptions, captions, keyboard controls, and responsive styling.
- Keep each project's existing external action (`Watch demo` or `View code`) separate and functional.
- Exclude all pre-existing scratch files, backups, generated previews, and temporary paths from the commit.

## 2026-10-15 — Project screenshot galleries deployed

- Committed and pushed the approved portfolio changes to `main`.
- Feature commit: `dc0bd40` (`Add project screenshot galleries`).
- Production deployment verified at `https://imxai.xyz/` after the initial Cloudflare build delay.
- Confirmed live POC App production wording and screenshot galleries for POC App and World Cup Sweepstake.
- Confirmed the deployed JavaScript includes slide scroll reset and all four World Cup Sweepstake images return HTTP 200 at their production URLs.
- Pre-existing local backups, scratch files, generated previews, and temporary paths remained untracked and were not pushed.

## 2026-11-27 — Experience dates corrected locally

- Updated the Enterpryze Agentic AI Engineer date range from `May 2026 — Now` to `Jan 2026 — Oct 2026`.
- Confirmed the Milner Browne SAP Business One Consultant date range is already `2018 — 2026`.
- Committed locally as `46eb40d` (`Correct experience date range`).
- Replaced the expired GitHub HTTPS credential supplied by Dr. Wells and pushed the prepared commits to `main`.
- Verified both corrected date ranges live at `https://imxai.xyz/`.
