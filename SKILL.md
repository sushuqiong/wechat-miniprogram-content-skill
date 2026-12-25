---
name: wechat-miniprogram-content-app
description: End-to-end playbook for content-focused WeChat Mini Programs under an individual (personal) account — code cards, knowledge cards, question banks, daily-card apps, other offline-first read-only programs. Covers content data pipelines and subpackage size budgets, automated quality gates (mocked-wx behavioral assertions), adversarial compliance review for personal accounts (category red lines, induced sharing, privacy, image copyright), CSS-variable theming, interaction robustness (copy-code fallback, swipe, scroll-view, native-JS/iOS pitfalls), repositioning a reference library into a task/problem-oriented learning app (activation moment, derived task index, step-level contextual cards, resumable completion loop), content rigor and the visual system (type scale, executable evidence, simple-to-complex ladder, restrained motion, dual-view library, step-level first screen), engagement and restrained gamification (derived question bank, streaks, onboarding, XP/badges under a nearly-full main package), deriving a sibling app for a new language/topic (365 real code runs, code-generated figures, image tiers, gate adaptation, AppID blocker), platform hard limits, and the ICP filing + release workflow (DevTools CLI / Nightly wechatide / miniprogram-ci) with version-bump discipline and upload-environment hardening. Use when building, reviewing, debugging, re-theming, repositioning or publishing such a mini program, or when asked about personal-account limits, ICP rejection (备案驳回), theming, copy/clipboard or swipe bugs, quality gates, weak retention/appeal, or CLI upload failures.
---

# Content-Focused WeChat Mini Programs (Personal Account) — Field Playbook

Distilled from a real shipped project: a 365-card bioinformatics code-card mini program with 10 categories, a daily-card feature, two subpackages, 9 themes, 16 automated gates, published under a personal account. This Skill is the reusable abstraction of that process.

## Core judgment: confirm the shape first

The first decision for a content mini program is **offline-first**: ship all content inside the package, zero `wx.request`, zero `web-view`. This single choice eliminates most of the compliance surface (domain whitelists, content-security APIs, network-related privacy declarations). The price is a hard 2 MB main-package budget that must be managed deliberately. Introduce networking only when content truly must update dynamically — and accept the full compliance obligations that come with it.

The second decision is **account boundaries**: personal accounts cannot select regulated categories (medical, finance, credentialed education), cannot use WeChat Pay, and cannot host user-generated content. Design around these on day one instead of deleting features later.

The third judgment is about **appeal**: a thick content layer (365 cards, paths, lessons, themes, tokens, motion) is not a retention mechanism. Diagnose the loop — action, variable reward, investment — before adding another content feature. See [references/engagement-and-retention.md](references/engagement-and-retention.md).

## Workflow (stages, in order; 5B–5D are on-demand extensions)

### Stage 1 — Content pipeline
Topic matrix (total × categories × difficulty) → production schedule (date mapping for daily cards) → two-layer data (index always in main package / full text in subpackages, loaded on demand) → illustrations produced by the content code itself (never scraped web images) → size ledger refreshed on every build. See [references/methodology.md](references/methodology.md).

### Stage 2 — Quality gates
One standalone script per gate; **rerun all gates before every delivery — never trust historical results**. Minimum gate set: data integrity → index/full-text consistency → size ledger → release static checks → mocked-wx behavioral assertions. Add the theme-token gate when a theming system exists. Criteria and rationale: [references/quality-gates.md](references/quality-gates.md).

### Stage 3 — Adversarial compliance review
What quality gates cannot catch is exactly what gets personal accounts rejected. Work through the checklist in [references/compliance.md](references/compliance.md): category red lines, induced sharing, sensitive APIs, content-sensitive wording, contact-info funnels, image copyright. Use `scripts/compliance_scan.py` for the first pass, then manually judge the context of every hit.

### Stage 4 — Theming and UX
Theming via CSS custom properties: global tokens on `page`, one `.theme-<id>` block per theme that only overrides variables, zero page-code changes when switching. Any theme with a background image must define a veil (dimming) variable. Use `scripts/check_theme.py` to prevent "half-applied themes". Design details: [references/theme-system.md](references/theme-system.md).

### Stage 5 — Interaction robustness and platform limits
Static gates pass while the app feels broken if interaction is wrong. Put `wx.setClipboardData` in one shared helper with a three-layer fallback (direct write → privacy-authorize retry → selectable-text overlay), because `rich-text` code blocks cannot be long-press-selected; never let authorization failure be a dead end. Debounce swipes (~260 ms) and block only the current gesture on code-area touch (boolean flag, not a 900 ms timestamp). Give vertical `scroll-view` a definite, content-adaptive height (never a constant half-screen box). Handle native-JS traps: iOS date parsing, 10-level page stack, `wx:key`, `setData` data paths. Run `scripts/check_interaction.py`. Details: [references/interaction-robustness.md](references/interaction-robustness.md), [references/platform-and-release.md](references/platform-and-release.md).

### Stage 5B — Repositioning from reference library to task-oriented learning

If the product promise changes from "browse content" to "solve a problem today", change the first screen and the progress model together — a task banner on top of a reference manual fails. Define the activation moment (finish one real step and understand its result), derive a compact main-package task index from the existing subpackage workflow/lesson data (`tasks` + `map`), and demote the daily item to a clearly labelled reference layer. Use `map` bidirectionally: card → "where this is used", and current `(task, step)` → "cards for this step" at zero extra package cost. Persist `learn_current`, `learn_progress`, `learn_done` locally with integer clamping and non-regressing `Math.max` writes; give the last step a real completion state and let the path list show resumable `done` / `x/n 步` badges. Adversarially check every UI label against the scope of the data it binds — static gates stay green even when "answer this step" actually displays step 1's question or "summoned by the task" describes a fixed daily rotation. Full method, five real shipping defects, and a seven-point review checklist: [references/task-oriented-learning.md](references/task-oriented-learning.md).

### Stage 5C — Content rigor and the visual system

Vague complaints ("fonts are small", "demonstrations are not rigorous", "no simple-to-complex logic", "too few effects") map to verifiable engineering work: one type-scale token set whose JS line metrics and height estimators move together; dependency/seed fixes so every card runs on a clean machine; evidence labelled by provenance and backfilled from real output; an explicit `LEVEL_ORDER` instead of data-order luck; transform/opacity-only motion with `.reduce-motion` coverage; a directory/list dual view computed from the current filter result with no new data file. Most importantly, **check the scope of every dynamic field against the state it is displayed in** — a path-level question cannot label a step-level screen, which is why "Next" appeared to do nothing. Six real defects and the review checklist: [references/content-rigor-and-visual-system.md](references/content-rigor-and-visual-system.md).

### Stage 5D — Engagement and restrained gamification

When the content layer is thick but the app feels unattractive, close the Hook loop offline: derive a question bank from real card fields (with real distractors and a per-question audit), add a forgiving streak with make-up cards and stage badges, and a three-question onboarding that recommends starter cards by the user's stage. With only kilobytes of main-package headroom, all new pages and data go in `pkgC` and the main package gets a route plus a chip; update `NEW_PAGES`/`NEW_DIRS`, page-count assertions and the font scale. Do not add leaderboards or push delivery when the compliance gate forbids `wx.request`. Details and four real defects: [references/engagement-and-retention.md](references/engagement-and-retention.md).

### Stage 6 — ICP filing and release
ICP filing remarks have a fixed craft (foreign terms must be explained, avoid a "service provider" tone, defuse trigger words). Rejection causes and a ready-to-adapt template: [references/compliance.md](references/compliance.md). On the WeChat side: pick the "Tools" category, declare privacy items exactly matching the APIs used, register custom analytics events, and show the ICP number once issued. Upload via the stable DevTools CLI (`cli.bat upload`), Nightly `wechatide`, or `miniprogram-ci`; bump the version in all three places. Remember: upload only creates a development version — submission and publish are manual console steps. Release paths and the verified CLI commands: [references/platform-and-release.md](references/platform-and-release.md).

### Stage 7 — Deriving a sibling app (new language or topic)

Reuse architecture, replace content. Execute all 365 card snippets and backfill real stdout/timing; generate figures by running the card's own code (`code-figure`) or by plotting its real result variable (`result-plot`), with a manifest recording provenance; pick two image resolutions by a package-size trial; adapt gate judgments to the new project instead of weakening them. **Do not upload until a new AppID is written into `project.config.json`** — otherwise you overwrite the source app's development version. Full method and release-day checklist: [references/deriving-a-sibling-app.md](references/deriving-a-sibling-app.md).

## Scripts

| Script | Purpose | Usage |
| --- | --- | --- |
| `scripts/check_theme.py` | Theme-token gate: theme table ↔ WXSS blocks one-to-one, all required variables present, image themes have veils, images exist and are <100 KB, no stale selectors, no legacy brand colors | `python scripts/check_theme.py <miniprogram source dir>` |
| `scripts/compliance_scan.py` | Compliance first pass: network/external links, sensitive APIs, induced sharing, ad-law superlatives, medical-sensitive wording, contact funnels, monetization wording | `python scripts/compliance_scan.py <miniprogram source dir> [content data dirs...]` |
| `scripts/check_interaction.py` | Interaction gate: clipboard fallback present, a copy entry exists somewhere in the project (read-only detail pages are legitimate), `wx:key` on lists, no iOS-unsafe date literal; REVIEW for scroll height / swipe debounce / timestamp blackout | `python scripts/check_interaction.py <miniprogram source dir>` |

All three scripts are **screening gates, not verdicts**: they list hits for human context judgment ("唯一" inside a "unique/dedup" code example is not an ad-law violation; a REVIEW scroll-height item may be an intentional non-scrolling block). Do not treat them as auto-approve/auto-reject.

## Quick pitfall index (full list in references/quality-gates.md and interaction-robustness.md)

1. Copy code fails: `rich-text` cannot be long-press-selected, and privacy-authorize failure with no fallback = 100% failure → three-layer fallback with selectable-text overlay
2. Swipe swallowed after scrolling code → 900 ms timestamp blackout; use a boolean flag cleared at gesture end + ~260 ms debounce
3. Vertical `scroll-view` with only `max-height` does not scroll → write a definite JS-computed height (short code fits, long code scrolls inside); never a constant half-screen box
4. Hardcoded brand colors scattered across page styles → half-blue/half-purple after re-theming; replace globally and gate the old values
5. Detail-page template drifting from subpackage copies → single source of truth + scripted distribution
6. AI-generated images keep the vendor watermark → crop before compressing; manually verify every image (no text/faces/brands)
7. Clearing data without resetting persisted state (theme, nav bar, tabBar) → state jumps on next entry
8. List page recomputing unconditionally in `onShow` → returning from detail collapses pagination, feels like a jump to top
9. iOS `new Date('YYYY-MM-DD')` = NaN, page stack > 10 fails silently → parse with `new Date(y,m-1,d)`, use redirectTo/switchTab
10. "Tap to view full image" that only navigates to detail → copy does not match behavior; use `previewImage` or fix the copy
11. Writing filing remarks like product copy → unexplained foreign terms and un-defused trigger words; rejection guaranteed
12. Highlighted code rendered with `rich-text` collapses `\n` into one space → code becomes a single line, has no real height and `scroll-y` cannot scroll; render line by line with one `<text>` per line (see interaction-robustness.md §9). Static gates stay green — only the rendered content is broken.
13. Repositioned UI labels outlive their data scope → "answer this step" shows step 1's question on every step, "summoned by the task" describes a fixed 365-day rotation; verify label scope and conditional-chip coverage across all items and steps (task-oriented-learning.md §5).
14. Newly added primary button uses hardcoded white text while light-primary themes need dark foreground → unreadable in those skins; add per-theme overrides using *that app's* theme IDs. Sibling apps often have different theme families, so copying selectors creates stale selectors and fails `check_theme.py`.
15. Step-bar back-jump then "complete" overwrites higher stored progress with a lower value → clamp writes with `Math.max`; last step must have a completion state instead of a dead-end toast.
16. Duplicating step-level prose into the main package to decorate the first screen blows the 2 MB budget → derive contextual cards from the existing card→step index instead of copying text from subpackage data.
17. Enlarging fonts without moving JS line metrics and page height estimators → long code / lesson code clipped even though gates pass; keep one type scale and assert every literal belongs to it (content-rigor-and-visual-system.md §1, §7).
18. Regenerating an index from source JSON that does not store `image` → hundreds of figure cards go blank online; assert every referenced file exists and compare fields to the builder's rule.
19. A "Next" button that only increments a counter while the displayed question is a **path-level** field → the UI never changes; derive step-level `title|question` data and re-render fully (§6 of that chapter).
20. Difficulty levels ordered by data appearance instead of an explicit `LEVEL_ORDER`, or a level filter left active after a tag tap → fragile ladder and apparently wrong search results.
21. Copying theme-contrast overrides between sibling apps with different theme families → stale selectors fail `check_theme.py`; theme lines are app-local, other sections stay byte-identical.
22. Adding a `preloadRule` without summing main package + all preloaded subpackages → `code 10 / 80058 ... exceed max limit 2MB`, long upload stalls and transient `code 19`; compute the sum first (platform-and-release.md §7).
23. Retrying a hung upload on a machine with <0.5 GB free memory and leftover DevTools renderers → repeated OOM kills; kill all IDE processes to 0, restore `Default/.ide-status` to `On`, clear `EADDRINUSE 27006`, then upload once.
24. A retained level of "thick content" but no variable reward or investment → weak retention; derive quiz/streak/onboard from real data in a subpackage instead of adding another content module (engagement-and-retention.md).
25. Uploading a derived sibling whose `project.config.json` still holds the source AppID → overwrites the source app's development version; block the upload until the new AppID is set (deriving-a-sibling-app.md §6).
