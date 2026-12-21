# JOURNAL: Comment Lens

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-23: printed check/compare exit summaries and bumped to 0.1.2 #decision #scanner

recording a terminal demo exposed an annoying gap: when writing reports to a file, `check` and `compare` printed nothing so the demo needed `echo $?` to show pass vs fail. both now print a one-line summary + exit code to stderr (`0.1.2` released to PyPI).

## 2026-11-20: rendered 3D demo poster and animated homepage blame entrance #decision #design

after rejecting two generic poster drafts, rendered `public/demo-poster.jpg` in Blender (`design/poster/type-poster.py`) showing `pwndbg` lines 87-94 with the 2018 comment highlighted in amber and slipped out of line, plus CSS keyframe animations revealing lines one at a time on the landing page and a 1-min xterm/xdotool/ffmpeg demo on `pallets/flask`.

## 2026-11-16: cut 85% of scanner false positives and released 0.1.1 #decision #scanner

scanning 10 popular repos (25,053 comments) with 0.1.0 spat out 6,107 findings, mostly noise :/ `nearby_code_changed` (65% of findings) fired on formatting commits, banners, and refactors, and Prettier/Black commits blew away `git blame` dates (`aged_task`).

made blame ignore whitespace and `.git-blame-ignore-revs`, required `nearby_code_changed` to touch a word or number the comment actually mentions (skipping banners/directives/3-word labels), restricted `restates_symbol` to comments right above declarations, and counted prose-only words for `excessive_verbosity`. dropped findings on those 10 repos from 6,107 down to 937 (and `pwndbg` from 1,951 to 764) without losing known positives.

## 2026-11-15: rebuilt the home page around one real comment's drift #decision #design

the old report-style landing page felt generated next to tools like Ruff and Vale. rebuilt `/` around one real comment (`pwndbg/color/syntax_highlight.py:88`): written in 2018, orphaned by a 2022 commit removing the Pygments check, and flagged at 2026 head (`scripts/landing-drift.py` builds the UTC `git blame` timeline).

moved the auth-gated app to `/workspace` (strangers had been hitting a raw 403 on `/`), drew a Glaxnimate `//` mark (putting favicons on a light plate so black strokes don't vanish on dark browser tabs), and fixed baseline matching where finding IDs included repo names so both clones need matching remote URLs.

## 2026-10-29: added Gemini key rotation and structured 429 diagnostics #decision #gemini

routes cycle `GEMINI_API_KEY_1`..`4` on HTTP 429 via `x-comment-lens-gemini-key-index` with SDK retries cut to 1 per key. stopped the v4 fleet pass after 2,490/10,726 comments hit 502s (and 42/50 stored rewrites only tweaked punctuation/box-drawing dividers!).

v5 stored 2,365 assessments with 4 rewrites across 8 repos before 429s hit again; because Hobby Vercel dropped older logs and the Interactions SDK secretly retries 429s up to 5x, added redacted 429 error-body extraction and kept a 3-failure circuit breaker.

## 2026-10-28: fixed React Hooks render-time state resets from ESLint #ci #decision

enabling Next.js ESLint rules turned up 13 errors where the review workspace reset state inside `useEffect` (cascading renders). moved state resets into render when the controlling key changes and moved the poller scan list into a ref.

## 2026-10-27: preserved human comment voice and tightened upload bounds #decision #gemini

added a 6-comment QForge fixture pilot (`store: false`, zero DB writes) and switched prompts to preserve each author's capitalization, contractions, and plain tone (dropping the blanket lowercase-opening rule and rejecting server-suggested emoji where removal changes meaning).

also capped Tree-sitter git context to nearby lines so full file maps don't bloat uploads, and fixed collision counting to normalize bodies after catching two silent duplicate IDs.

## 2026-10-26: added bearer-token hosted API and filtered Gemini queues #decision #feature

added SHA-256 bearer auth for CLI/scripts on hosted JSON endpoints plus separate GitHub App installations for org reads vs workflow dispatch, and added queue filtering for suggested edits and human-review flags (alongside opt-in 5-comment Gemini batching).

## 2026-10-18: rebuilt the provisional dashboard as an evidence-first workspace #decision #design

replaced the temporary cream dashboard with neutral gray-white surfaces and an evidence-first queue (rule contributions, JSON export, local history summary), retiring the old Playwright dashboard tests until new flows settle.

## 2026-10-17: rolled out Phases 1-5 (local CLI, CI baselines, history, single-finding AI, VS Code) #decision #scanner

built out the local/CI stack:
- Phase 1: `comment-lens` local CLI (`.comment-lens.toml`, Tree-sitter/Pygments, JSON/Markdown/SARIF).
- Phase 2: repo-owned JSON baselines (`new` vs `existing` findings on PR diffs).
- Phase 3: offline maintenance signals (`git blame` on exact comment lines, task age, nearby code changes).
- Phase 4: single-finding opt-in Gemini advice (keep/rewrite/remove/investigate without saving or touching scores).
- Phase 5: VS Code extension running `--path` locally for live editor diagnostics.

## 2026-10-13: hardened signed scan ingestion, Drizzle migrations, and fail-closed dispatch #security #deployment

standardized worker timestamps to Unix seconds, wrapped signed chunk writes in Postgres transactions, added a daily Vercel Cron for retention cleanup, moved Drizzle migrations into prod Vercel builds only, and made scan dispatch fail closed when workflow config is missing.

## 2026-09-03: split Comment Lens out of code-wes-projects #decision #architecture

extracted Comment Lens into `Builder106/comment-lens` via `git subtree split`, set `main` as the single production branch (dropping `staging`), and set up the Drizzle/Neon baseline with Tree-sitter + Pygments and GitHub App installation boundaries.
