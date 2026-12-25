# Engagement, Retention, and Restrained Gamification

Thick content is not a retention mechanism. In the field project, two sibling apps already had 365 cards, 14 paths, 14 lessons, 4 modules, 9 themes, design tokens, a task-first screen, motion, analytics and sharing — and the user still reported weak appeal. This chapter records the diagnosis, the design that was shipped, and the engineering constraints that shaped it.

## Contents

1. Diagnose the loop, not the content
2. Evidence used for the design
3. Three subpackage pages that close the loop
4. Derive the question bank from real content
5. Shipping new features with kilobytes of main-package headroom
6. Four real defects
7. What was deliberately not built
8. Review checklist

## 1. Diagnose the loop, not the content

Map the app against the Hook model (trigger → action → variable reward → investment):

- **Action** existed: daily card, task steps, search, favorites, quiz-less practice.
- **Variable reward** was missing: every day looked the same, nothing was unlocked, no streak could be lost.
- **Investment** was missing: local storage held only `learn_current`, `learn_progress`, `learn_done`, `favorites`, `stats`, `lib_level`; there was no profile, no accumulated XP, no badge, no personal starting point.

The conclusion: do not add another content feature. Add a **reason to come back** and a **state the user builds up**, all offline, all inside the existing compliance boundary (zero `wx.request`, zero `web-view`, no UGC, no payments).

Public practice consulted: the Hook model; Duolingo-style streaks (low threshold — one lesson a day; loss aversion; forgiving break handling); the endowed-progress effect (starting with partial progress raised completion from 19% to 34%); checkpoint-driven learning with immediate explanation (`liyupi/yu-ai-learn`); calendar/make-up-card patterns (`JoneXuu/JCalendar`, `imnottaken/onstreak`); subscription messages as the only proactive reach on this platform (`miniprogram-demo` `requestSubscribeMessage` example). Component libraries such as vant-weapp / tdesign-miniprogram were **not** adopted because of the 2 MB package constraint.

## 2. Evidence used for the design

| Signal | Design consequence |
| --- | --- |
| Streaks work through loss aversion but break easily | Start from yesterday when today is not yet checked in; keep the threshold at one action; give a small number of make-up cards |
| Endowed progress effect | New users get a visible partial progress state (3 starter cards, 2 make-up cards) instead of an empty screen |
| Achievements should mark stage goals | 8 understated badges at meaningful milestones, not a badge per tap |
| Rewards must be variable but honest | Quiz draws from a real derived question bank; XP and level are deterministic and inspectable |
| Only proactive channel is subscription messages | Deferred: requires a server and a different compliance posture |

## 3. Three subpackage pages that close the loop

All three live in `pkgC` (the content subpackage). The main package only gets minimal glue.

**`quiz` — 10 questions per round.** Progress bar, immediate grading with an explanation for each answer (+10 XP per correct, +20 for a perfect round), a results screen with elapsed time, best streak, best score, cumulative XP and level. Storage: `quiz_xp`, `quiz_best`, `quiz_level`. The "variable reward" is the draw of real questions plus the perfect-round bonus.

**`streak` — the return reason.** Consecutive-day calculation that starts from yesterday when today is unchecked (forgiving), a 30-day calendar in pure CSS, 2–3 make-up cards with a make-up action, 8 restrained badges, six growth figures, and an entry into the quiz. Storage keys are clamped against NaN / fractional / out-of-range values. The "investment" is the accumulated calendar and badges.

**`onboard` — commitment device and cold start.** Three questions (stage / goal / daily minutes), one question per screen with a thin progress bar, then a recommendation of 3 starter cards chosen from the index by the user's stage (zone of proximal development), stored as `profile`. This is the endowed-progress effect: the user begins with a plan and three cards, not an empty library.

Main-package glue: `dayKey/markDay/streakOf/syncStreak` in `daily.js`, a streak strip reusing the existing `.ladder-mini` class, and two small `.g-tip` entries (onboarding / quiz). Reuse existing classes instead of introducing new style blocks when headroom is measured in kilobytes.

## 4. Derive the question bank from real content

Never hand-write a question bank for a content app — it drifts from the content. Generate it from the real card fields:

- `brief → title` (given the description, pick the card title),
- `title → category` (given the title, pick its real category),
- first two lines of `code → real output / usage scenario`.

Ship 120 questions (40 per type), 4 options each, with **distractors drawn from real same-category cards, real categories, and real outputs**. The generated file is marked `// AUTO-GENERATED` and lives in `pkgC/data/quiz.js` (33 KB / 41.7 KB for the two siblings).

Gate it with a question-by-question audit that re-reads both card datasets and asserts: the key is the real field value, all distractors exist in the real data, no duplicate options, and the correct index is uniformly distributed enough not to be guessable. In this project the audit reported `bad 0` for both 120-question banks. Behavioral simulation then covered all-correct, all-wrong and replay-a-round paths.

## 5. Shipping new features with kilobytes of main-package headroom

The R sibling had ~3.6 KB of main-package headroom left; `pkgC` had ~1.79 MB. Therefore:

- All three four-file page sets, the question bank and their WXSS went into `pkgC`; `app.json` grew from 8 to 11 registered pages.
- The main package received only a compact set of functions and two entry chips, produced by generator scripts so both siblings stay symmetric.
- `check_modules.py`'s `NEW_PAGES` / `NEW_DIRS` lists were extended so the new pages are covered by the existing "four-file set / theme triple / event handlers / wx:key" assertions.
- A font-normalization script brought new-page font sizes into the existing allowed scale, and both the script and its generator templates were updated.
- `final_check.py` page-count assertions were updated (16 pages total, 11 in `pkgC`).
- Final sizes: Julia main 1665.3 / pkgA 956.6 / pkgB 931.2 / pkgC 322.5 KB; R main 2046.0 / pkgA 1887.7 / pkgB 1880.2 / pkgC 325.7 KB — all four packages under 2 MB.

Rule: when the main package is nearly full, **the feature belongs in a subpackage and the main package gets only a route and a chip**. Never solve this by deleting images or by adding a network call.

## 6. Four real defects

| # | Defect | Fix |
| --- | --- | --- |
| 1 | An idempotency check in the generator was inverted: after inserting `this.syncStreak()` it skipped the method block. | Generator corrected; a patch script re-added the methods; the release gate "event handlers present" and the behavioral simulation caught it (`this.syncStreak is not a function`). |
| 2 | First visit to `streak` read an empty storage value as `Number('') === 0`, so the user had zero make-up cards. | Default to 2 when the key is absent (endowed progress), while still clamping malformed values. |
| 3 | A stale unused variable (`CARDS_R`) survived in a generator template. | Removed; keep generators as clean as their output. |
| 4 | New pages used font sizes outside the allowed scale. | Normalize to the existing d24-style scale in both page files and generator templates. |

Behavioral coverage added: 38 simulated cases per sibling (daily check-in and three entries, onboard three questions and recommended cards, quiz all-correct/all-wrong/replay/XP-level, streak calendar/make-up/8-day streak/badges), plus the 120-question audit and a 12-case step-content simulation.

## 7. What was deliberately not built

- **Leaderboards and real push delivery**: both require a server; the compliance gate forbids `wx.request` in this app family.
- **Subscription messages**: the only proactive reach, but it needs a server-side send and a different review posture. Left as an explicit, documented option.
- **Heavy component libraries**: package budget.
- **Badge per action / constant confetti**: achievements should mark stage goals; motion stays restrained (see `content-rigor-and-visual-system.md` §4).

## 8. Review checklist

1. Name the missing part of the loop (action / variable reward / investment) before proposing features.
2. Every reward is derived from real content and auditable; distractors exist in the real data.
3. Streak math is forgiving on the first unchecked day; make-up cards default to a nonzero value; all storage reads are clamped.
4. New pages are in a subpackage; main-package delta is a route plus a chip; page-count and `NEW_PAGES` / `NEW_DIRS` gates are updated.
5. Font sizes, theme triple, event handlers and `wx:key` of new pages satisfy the existing gates.
6. Simulate first-visit (empty storage), all-correct, all-wrong, replay, make-up and 8-day streak cases on both siblings.
7. Confirm no `wx.request`, no `web-view`, no new bitmaps, and all packages < 2048 KB.
