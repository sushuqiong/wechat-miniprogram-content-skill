# Task-Oriented Repositioning of a Content Mini Program

A 365-card reference library and a task-oriented learning app are not the same product even when they ship the exact same content. When the positioning changes from "browse a card a day" to "solve a problem today", the first screen, the card's role, the progress model, and the review checklist all have to change with it. Otherwise you get a reference manual with a task banner pasted on top.

This chapter distills a real repositioning of two sibling mini programs (Julia 1.6.0 → 1.8.0, R 2.8.0 → 2.10.0), including the adversarial review that followed and the five real defects it exposed.

## 1. Activation moment first

Define the one action that delivers the product's core value, then work backwards. For a code-card app repositioned as task-oriented learning, that action is **"finish one real analysis step and know what the result means"** — not "read today's card".

Practical consequences:

- The first screen leads with a task: problem title, domain, `STEP n/N`, one thought-provoking question, an action button to enter the step, and a bounded conclusion ("结论边界") that the user can choose to reveal.
- The 365-card daily item is demoted to a **reference layer** ("今日参考卡 · 按日轮转"). Its deterministic 365-day sequence, favorites, and share path remain intact — do not break existing habits while changing the entry point.
- Keep the reference card's evidence strip (real output / usage scenario) visible so the app still feels concrete rather than a list of links.

Public patterns that informed this: `emircanacardev/claude-design-skills` (`onboarding-flow`: define activation, progressive disclosure, one contextual tip at a time, 3–5 item resumable checklist, celebrate first completion), `maddhruv/absolute` (`onboarding.md`: progressive disclosure and checklist auto-completion), `Huangbingshuai/ai_learn` and `liyupi/yu-ai-learn` (task/checkpoint-driven learning with immediate feedback and review).

## 2. Build a small derived task index, not a copy of the content

Derive a compact main-package index from the existing subpackage workflow/lesson data:

```js
// utils/learning.js — build artifact, never hand-edited
module.exports = {
  tasks: [{ id, t, d, n, s, q, a, k }],   // 14 tasks ↔ 14 workflows ↔ 14 lessons
  map:   [[cardId, flowIndex, stepIndex]] // card → where it is used
}
```

Rules that kept the index maintainable:

- Generate it with a script from the subpackage source of truth and assert field-by-field equality in the gate (`b3_adversarial.py`-style data comparison).
- `map` serves **two** directions: given a displayed card, show "用在哪 / where this is used"; given the current task and step, show "这一步的参考卡 / cards for this step". Both come from the same array, so step-level contextual cards cost **zero additional main-package bytes**.
- Deduplicating `map` globally by `cardId` is fine for reverse lookup but leaves some steps without cards. That is acceptable: hide the chip row when empty rather than padding with unrelated cards.
- Do **not** copy per-step prose (questions, titles) into the main package to decorate the first screen. A 2 MB main package does not survive 125 steps of duplicated Chinese text; the step's own question already lives in the subpackage flow page.

## 3. Adversarial review: five real defects found after shipping

Static gates were green for all of these. Each one was found by reading what the UI actually *claims* versus what the code actually *does*.

| # | Defect | Why gates missed it | Fix |
| --- | --- | --- | --- |
| 1 | `这一步要回答` ("answer this step") was bound to `task.s`, which the generator sets from `flow.steps[0].question`. From step 2 onward the label lied. | Field existed and was non-empty; no semantic binding check. | Relabel to `这条路径先回答` ("this path starts by answering"); the step-specific question is shown on the flow page. |
| 2 | `今日参考卡 · 由任务召唤` ("summoned by the task") claimed a relationship that did not exist: the daily card follows a fixed 365-day rotation, and only 149/365 (Julia) or 178/365 (R) cards had a "用在哪" chip. | Copy change was not tested against actual mapping coverage. | Relabel to `按日轮转`, and add a real task-bound `这一步的参考卡` chip row derived from `learning.map` for the current `(flowIndex, stepIndex)`. |
| 3 | New `.task-btn-main` used hardcoded `color: #FFFFFF`, while the global `.btn-primary` had theme-specific dark-text overrides for light-primary skins. White on `#6FE0B4` (aurora) or `#D98B93` (hanfu) was unreadable. | Theme gate checks token completeness; it does not compute contrast for newly introduced buttons. | Add per-theme dark foreground overrides for every light-primary theme in each app's own theme family. **Theme IDs differ across sibling apps** — Julia uses `aurora/hanfu`, R uses `starry/wzry/neon`; copying selectors across apps creates stale selectors and fails `check_theme.py`. |
| 4 | `flow.js` wrote `seen[f.id] = next + 1` unconditionally. Tapping the step bar back to an earlier step and completing it regressed stored progress; the last step's CTA still read "完成这一步，下一步 ›" and dead-ended in a toast. | Behavior simulation only walked forward. | Clamp with `Math.max(prev, next + 1)`; on the last step write `learn_done[f.id] = 1`, show "这条路径已完成，换个问题继续", and render "完成这条路径 ✓". |
| 5 | The 14-path list still counted "opened" flows, giving no sense of resumable progress under the new positioning. | Existing ring gate only checked rendering. | Annotate each flow with `done` and `stepNow` from `learn_progress` / `learn_done`; show `已完成 ✓` or `x/n 步` badges and a `已完成 X / 14 条` subtitle; skip completed paths when switching tasks, with full-cycle fallback when all are done. |

## 4. Local progress model (offline, no account)

Three keys, all namespaced and all guarded against non-object / NaN / fractional / out-of-range values:

- `learn_current` — integer index into `learning.tasks`, clamped to `0..n-1`.
- `learn_progress` — `{ [flowId]: int }`, 1-based current step, clamped to `1..task.n`, written with `Math.max` so it never regresses.
- `learn_done` — `{ [flowId]: 1 }`, set only when the user finishes the **last** step from a task-originated flow (`?flow=<id>&step=<n>`). Flows opened directly from the path list do not write task progress.

Every tap handler uses `ux.lock` (~260 ms). `taskState()` re-reads storage on `onShow`, so returning from the flow page immediately reflects the new step or completion badge.

## 5. Review checklist for any repositioning

Run this before uploading a repositioned build:

1. **Label ↔ data binding**: for every dynamic label ("这一步", "今日", "由…", "已完成"), verify the bound variable actually has that scope at *every* state, not just initial state.
2. **Claim ↔ coverage**: measure how often a conditional chip/badge actually renders across all 365 items and all steps; rename the claim if coverage is partial.
3. **Theme matrix**: check newly added colored buttons against *each* app's own theme IDs; never copy CSS selectors between sibling apps with different theme families.
4. **Backward navigation**: simulate jumping backwards in a step bar, then completing, then returning to the home page. Progress must never decrease.
5. **Completion & resume**: simulate the last step, returning, switching tasks, and completing all paths. Verify no dead-end CTA and no infinite loop.
6. **Package budget**: derive step-level context from existing indexes instead of duplicating prose; assert main package < 2048 KB on every build (the R sibling had < 8 KB headroom at this point).
7. **Adversarial behavioral simulation**: mock `wx` storage and page lifecycle, drive both `daily.js` and `flow.js`, and assert both normal and malformed-storage cases. Static gates alone will not catch any of the five defects above.
