# Deriving a Sibling App (New Language / New Topic) from a Shipped One

Once one content mini program has a working architecture, a second or third app in the same family should reuse the skeleton and replace only the content layer. This chapter is distilled from deriving a 365-card Python sibling from two shipped Julia/R apps, including a full local acceptance pass that stopped one step short of upload because no third AppID existed.

## Contents

1. What to reuse and what to replace
2. Make the content prove itself: execute every card
3. Generate figures from the card's own code
4. Image tiers and a package-size trial
5. Adapt the gates, do not weaken them
6. The AppID blocker
7. Release-day checklist

## 1. What to reuse and what to replace

**Reuse**: the page structure, theme system and design tokens, motion utilities, subpackage layout, `preloadRule`, daily-card logic, task-first screen, library dual-view, quiz/streak/onboard pages, quality-gate scripts and the release checker. Copy the *architecture*, not a reskin (see `theme-system.md` §5 for deliberate differentiation moves).

**Replace**: the content layer — 365 cards, 14 paths, 14 lessons, 4 modules, the card→step map, and the evidence/full-text/figure artifacts. In the real case the content was 50 reference scripts plus 315 knowledge cards (63 families × 5 variants), giving 365 cards with the same structural depth as the R sibling.

Keep the new app's **name, positioning and category** distinct from the siblings. A derived app that reads as a reskin of an existing one is a positioning problem, not a code problem.

## 2. Make the content prove itself: execute every card

Do not hand-write "example output" for 365 teaching cards. Run the code:

```python
exec(compile(card['code'], '<card_%d>' % i, 'exec'),
     {'__name__': '__main__', '__builtins__': __builtins__})
```

Capture real stdout, runtime and version metadata, then backfill `evidence.js` (main package) and `cards-full.js` (subpackages). Assert item-by-item equality between the backfilled data and the runs. In the shipped derivation, 357/365 passed on the first pass and eight failures were real environment/code issues worth fixing rather than suppressing:

| Failure | Cause | Fix |
| --- | --- | --- |
| Two plotting cards | Stale `~/.matplotlib` font cache missing DejaVu Sans | Point `MPLCONFIGDIR` at a clean directory |
| One scaling card | Single-class `y` broke stratified splitting | Split at the median |
| One path card | `[p.name for p in out.parts]` on a `Path` | Use `list(out.parts)` |

Final: **365/365 executed successfully**, with `run_results.json` recording real stdout and elapsed time. Dependency installation may need care on a restricted network: if the package index returns 403, fetch platform-correct wheels directly from a mirror with an empty proxy handler and unpack them into a local directory (check `win_amd64` vs `win32` — installing the wrong ABI makes C extensions fail with a confusing import error).

## 3. Generate figures from the card's own code

A "50 example scripts" reference normally yields ~50 figures, which looks thin against an app with 161 figure cards. Scale up honestly:

- Select 115 knowledge cards across 23 families and render their figures **by running the card's own code**.
- `code-figure` (30): the code itself creates a matplotlib figure; temporarily neutralize `plt.close` during rendering so the figure survives.
- `result-plot` (85): take the real result variable from the executed code's globals and draw an academic-style, low-saturation scatter / histogram / bar / line chart (35 / 30 / 15 / 5), with title and statistic derived from the real data.
- Write `render_manifest.json` recording the source variable, statistic and chart type for every figure, and add a `plot_note` field to the full-text data plus a `foot-plot` caption in the detail page so the provenance is visible and comparable.

Result: **165 figure cards** (50 reference + 30 code-figure + 85 result-plot). Every image is traceable to a real run; no scraped or decorative placeholder images.

## 4. Image tiers and a package-size trial

Ship two resolutions of the same generated image: a small main-package thumbnail (360px, quality 48) and a large subpackage view (920px, quality 56). Before committing to numbers, run a **size trial**: generate all tiers, compute all four package sizes, and only then pick the largest pair that keeps every package under 2048 KB. In this case: 1897.7 / 1927.9 / 1897.9 / 252.6 KB.

Recompressing already-optimized bitmaps at other quality settings yielded zero benefit — verify this before touching images. Do not add new bitmaps to the main package to "improve" a derived app; the tier trial is the whole budget story.

## 5. Adapt the gates, do not weaken them

A gate written for sibling A encodes assumptions that sibling B may legitimately violate. Fix the **judgment**, not the product:

- A tuple/list comparison in a checker assumed one sibling's data shape → make the assertion strictly equivalent for both shapes.
- A clipboard check assumed a copy helper in every page; the derived skeleton uses a shared `utils/ux.js` layer → recognize the shared helper.
- A version check looked for a literal in `daily.js`; the derived app uses `config.VERSION` → accept the constant form.
- New pages must be added to `NEW_PAGES` / `NEW_DIRS` in `check_modules.py` so they inherit the existing four-file-set / theme / event / `wx:key` assertions.
- Fix stray tokens in copied styles (an undefined `var(--dur-fast)` became `--dur-micro`).

The acceptance suite for the derivation: a 60+ item static check (runs / evidence / figure manifest / size / compliance / task-first screen / theme / version), a 17-item adversarial check (theme variable gaps, inner `wx:for` index shadowing, storage integerization, page registration, figure diversity), and 23 mocked-`wx` behavioral cases. All reported BAD 0.

## 6. The AppID blocker

A derived project usually still carries the **source app's AppID** in `project.config.json`. Uploading it would overwrite the source app's development version — a real, non-recoverable-from-CLI mistake.

- Do not upload until a new AppID exists and is written into `project.config.json`.
- An AppID is obtained by registering a new mini program under the console (individual subject: email, ID, phone, administrator WeChat), then reading it from Development Management → Development Settings. Category, privacy guide and ICP filing are separate console tasks.
- `cli islogin` being true is not evidence that the target AppID is correct.
- During the wait, the derived app can be fully built and accepted locally; only the upload step is blocked.

## 7. Release-day checklist

1. Replace `project.config.json` appid with the new AppID; confirm it differs from both siblings.
2. Re-run the full gate suite and the derivation-specific checks after the appid change (some release checkers read `project.config.json`).
3. Confirm category, privacy guide items and ICP number for the new app; do not assume they inherit from siblings.
4. Use an English `-d` remark on Windows; verify the printed AppID and package sizes in the upload log.
5. Clean leftover DevTools processes and restore the IDE service-port status before upload (see `platform-and-release.md` §4).
6. Success is the literal `√ upload` marker; anything stuck after `- Upload` is a hang, not a slow upload.
7. Tell the user explicitly that submission for review and publishing remain manual console steps.
