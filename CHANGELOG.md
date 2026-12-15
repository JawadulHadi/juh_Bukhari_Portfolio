# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- `/talentnix`: the Talentnix case study (multi-tenant design, AI features with rule-based fallbacks, email and inbox, Microsoft 365 interviews, career sites, and the earlier iAgility and AgileBrains work), linked from the Talentnix ATS card and the nav.
- Glass is now the default theme for new visitors, with two more glass variants: Frost (light) and Nebula (violet and teal). Glass variants share one animated backdrop whose colours come from the theme's `--g-*` tokens.
- Glass theme: frosted, translucent panels with a light sheen over an animated backdrop (drifting aurora, service nodes and traffic flowing along their edges). Motion stops under `prefers-reduced-motion`.
- `#stack`: a "GitHub activity" block with the 3D contribution calendar generated daily by the profile repo; it follows the theme and hides itself until the image exists.
- Pre-rendered HTML (`scripts/prerender.js`, `npm run prerender`): the nav, experience, work, stack, projects and every credential are written into the served HTML, so crawlers, link previews and ATS parsers see real roles, dates and credentials. CI checks it is up to date.
- Home: a "Designing for AI Failure" case1 callout straight after the headline metrics.
- `/credentials` and `#stack` show "75 verified credentials" with the issuer breakdown.

- `/credentials`: a separate, filterable certifications page (`credentials.html`). Certification data moved to `certs.js`, shared with the main page, which now shows only the certifications on the résumé.
- "Ask Jawad": more general quick-prompt chips (who, services, achievements, relocation, timezone, AI workflow, leadership, education, résumé) with a _More / Fewer_ toggle, and matching offline answers.
- Project documentation: README, LICENSE (MIT), NOTICE, CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG.
- Wiki under `docs/wiki/`.
- GitHub issue/PR templates, CODEOWNERS, Dependabot and a CI smoke-test workflow.
- `.gitignore`, `.env.example`, `.editorconfig`, `.nvmrc`.

### Changed

- Credentials and both "Designing for AI failure" pages now use the black-and-red design of the home page, with the theme picker removed there. The animated diagrams use a black background and say "Lead Backend Developer". Cognitive Class has its own colour in the credentials chart.

- One title everywhere: "Lead Backend Developer", matching the résumé (home page, `/classic`, case studies, "Ask Jawad"). iAgility and AgileBrains cards say "Backend Software Engineer".
- Case studies are one series: Talentnix (1) → Designing for AI failure, part 1 (2) → part 2 (3), with a step bar on each page. "Case study" in every nav and `/case-study` now go to `/talentnix`.
- `/credentials` waffle: issuers ordered largest first in both the squares and the legend, column count picked from the total so the grid fills evenly, a distinct colour for every issuer, tap or click to pin an issuer, a shorter entry animation that respects reduced motion, and issuer names on hover.
- `server.js`: every HTML page is read once at startup instead of on each request.
- Home page: new black-on-red design with the new portrait, consultant timeline, four product cards, case study and résumé links, and a credentials section whose totals come from `certs.js`. The previous home page, with "Ask Jawad" and the diagrams, moves to `/classic`.
- Credentials: 44 more verified credentials added from the full list (Microsoft Learning modules, newer Claude Academy courses and one Credly badge), for 118 in all. Totals on the home page, `/credentials` and "Ask Jawad" now say 118.

- Experience now shows the part-time consulting role at MicroAgility (Aug 2026 – Present) and ends the full-time Lead Backend Developer role in Aug 2026, in the experience section, both career diagrams, the Ask Jawad facts and `resume.pdf`. The internal ATS line now names it as the Talentnix ATS backend. Selected work describes the Talentnix ATS in full, the HRMS work added since Aug 2026, and the hand-written iAgility and AgileBrains backends. The APAC Management System card now matches its LinkedIn project entry, and nine IBM SkillsBuild badges show their real 2024 issue dates (they read 2026).
- Credentials now come from the 10 Oct 2026 register: 75 unique (was 53), adding 20 Google Cloud Skills Boost badges and the full IBM and Microsoft Learning sets.
- Metric copy matches the résumé exactly: "from 12s to under 2s (83%)", "cut AI integration complexity by 60%", "zero AI failures during live LLM outages", "no cross-tenant data exposure incidents to date". "99.9% uptime" is shown only with the Backend Software Engineer role; the home metric tile now shows the 60% gateway result instead.
- Headline reads "Backend Lead / Architect"; role dates use en dashes ("Mar 2022 – Jan 2024"); British spelling (programme, modelled, centre).
- Removed figures that aren't on the résumé from Selected work (tenancy levels, role and permission counts).
- `resume.pdf` replaced with the 10 Oct 2026 revision.
- Case study metrics match the résumé: "60% cut in AI integration complexity" over OpenAI, Gemini and Anthropic replaces "~60% less AI code surface" across five providers; the unconfirmed "5 production AI workflows" and "0 new infrastructure" tiles are removed.

### Fixed

- Pre-rendered copy is removed only once React has actually rendered into `#dc-root`. A failed render now falls back to it after five seconds instead of leaving a blank page, and a runtime that mounts late replaces it instead of showing both.
- Pre-rendered credentials without a verification URL show their ID (Django: `ID ESD-037/10/2025`).
- Pre-rendered home page has `#experience`, `#work`, `#stack`, `#projects` and `#contact` anchors, and a contact line with the Gravatar link, so the fallback nav links land somewhere.

- Main page order: intro, experience, selected work, stack & credentials, projects & open source, case study, services & contact. The case study is a teaser at the end, linking to `/case1`.
- Selected work now covers the projects named on the résumé (Talentnix, internal ATS, APAC Management System, iAgility, AgileBrains, serverless gateway). iAgility and AgileBrains are described from the résumé, and AgileBrains is a single product.
- Experience text, roles and dates now match the résumé: 8+ years, Backend Lead Engineer, Market Icon from Aug 2018, and "zero AI failures during live LLM outages".
- Stack groups mirror the résumé's skills section.
- The project now lives at the repository root instead of `juh-portfolio/`.
- `node_modules/` is no longer tracked in git.
- Short URLs: the portfolio is served at `/` (was `/Portfolio.dc.html`) and the case study at `/case1` (was `/Case Study.dc.html`). The old URLs 301-redirect, and `/resume` goes to `resume.pdf`.
- Pages now have their own `<title>`, meta description and favicon.

### Fixed

- "Ask Jawad": the greeting bubble no longer shows a blank first line and a large indent (the template's whitespace was preserved by `pre-wrap`), and the quick-prompt row wraps instead of clipping chips.
- "Ask Jawad": `componentDidUpdate` read a second argument the dc-runtime never passes, which threw on every update and broke auto-scroll.
- Removed duplicate and unverifiable project cards: the Chrome extension pack appeared twice (now only the linked _Extension suite_), the "Idempotent queue spine" had no repository or evidence, and the "Enterprise agile collaboration suite" card contradicted the résumé's iAgility description.
- `vercel.json`: removed `outputDirectory: "public"` (the folder doesn't exist) and the `/resume` redirect to a missing `/source/` path, and restored `microphone=(self)` so voice input works.
- Accessibility and styling cleanup: legacy inline styles were reduced and moved toward the external design-system stylesheet for maintainability, and `aria-pressed` values are now emitted as valid boolean strings (`true`/`false`) instead of template placeholders.
- Theme naming and navigation were simplified to the current Glass / Frost / Mono set, with the matching agent commands and quick-switch logic updated to reflect the new palette and theme labels.

## [2.0.0] - 2026-09-26

### Added

- `Portfolio.dc.html`: the main page (work, projects, experience, credentials, services & contact).
- `Case Study.dc.html`: _Designing for AI Failure_, with figures and a failure simulator.
- `Agent.dc.html`: the floating "Ask Jawad" agent, with voice input, read-aloud and site navigation.
- `theme.js`: Horizon / Paper / Mono themes, persisted and synced across tabs.
- `api/_agent.js`: Claude-backed agent endpoint with validation, a per-IP rate limit and prompt caching.

### Changed

- `Permissions-Policy` now sends `microphone=(self)` so voice input works on the live site.
- The contact channel is consolidated to gravatar.com/juhbukhari.

### Removed

- The legacy `projects.html`, `certifications.html`, `agent.html` and `case1.html` pages.

[Unreleased]: https://github.com/JawadulHadi/juh_Bukhari_Portfolio/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/JawadulHadi/juh_Bukhari_Portfolio/releases/tag/v2.0.0
