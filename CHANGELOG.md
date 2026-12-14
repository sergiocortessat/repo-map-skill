# Changelog

What each round of work changed, newest first. The skill was built and refined in one long working session with an AI agent, and each round was tested on real repositories (see [`docs/TESTING.md`](docs/TESTING.md)).

## 0.12 — 2026-12-14 · Review details of the layer diagram

Three small fixes from a review of PR #5. No behaviour change on real repos: verified that the edges are identical and that a real repo's file graph has no self-edges.

- "1 files" in a band label and in `layers.mmd` reads "1 file".
- `layer_edges` drops a dead condition (the layer ids always come from `layer_of`, so they are always in the set) and the docstring no longer mentions a parameter that does not exist.
- `pagerank` ignores self-edges: a file citing itself fed its own rank and floated to the top of `--query centrality`. Only a theoretical case (a real repo has no self-imports), now covered by a test row.

Verified by the owner in a real browser, on the real 3d-portfolio map: the "1 file" band label, the arrow tooltips (rest the cursor on a count) and the band click-through to Files — the two items PR #5 had left unverified by eye, now closed.

## 0.11 — 2026-12-11 · The layer diagram, computed

A reader asked for "un esquema de capas para ver visualmente cómo se conectan las capas entre ellas". The map already judged layers and the survey already had the file graph, so the connections are computed facts, not prose.

- New `scripts/graph.py` (the facts layer): PageRank over the `uses` graph (the idea comes from Aider's repo map; an independent ~30-line stdlib implementation) and layer-to-layer edges aggregated from resolved imports. `render.py` only calls it, so the same facts can serve any other consumer of the survey.
- The page draws the diagram in Overview, right after the big picture and above the layers table (the spot the owner chose after seeing it live): stacked bands in the map's layer order, an icon per optional one-word layer `kind` (entry | logic | data | infra | test), arrows labelled with how many files of one layer use files of the other (hover for the files behind a count, click a band for its files), a note that ctags-only languages may undercount, and each traced flow's numbered path across the layers below it.
- `render.py` writes `layers.mmd` next to the page: the same diagram as Mermaid text. We generate text only; GitHub renders it when pasted. The page stays a single file with no network.
- `survey.py --query centrality`: the most referenced files, to pick reading order and flows.
- `render.py` warns on obvious secret patterns in the map (the idea comes from Repomix's security check). A warning must be fixed, never ignored.
- Verified: a synthetic repo's edges match a hand count exactly (entry→logic 2, data→logic 1, entry→data 1, logic→data 1); a real 3d-portfolio edge (sections→config = 7) matches an independent grep; the real map renders with 267 refs checked; the page script runs clean through a DOM stand-in (8 bands, 10 arrows, flows overlay). The owner reviewed it by eye in a real browser, which fixed two things: band clicks did nothing (SVG handlers must be assigned as properties, not attributes, or the browser never fires them) and the arrows were cut by the card (all edges fell on one side and the last curve left the viewBox; arrows now fit whatever the edge count). Still not verified: the hover tooltips and the click-through to Files by eye.

## 0.10 — 2026-12-10 · Install for every system

The install section assumed a Mac. Now, kept short: one table of where agents look for skills (`~/.agents/skills/`: Codex, Copilot, Cursor, OpenCode; `~/.claude/skills/`: Claude Code, which Cursor and OpenCode also read), a symlink on Mac and Linux, a copy on Windows, and the `uv` install command per system.

- Not verified on a real Windows machine: the PowerShell steps follow the documented behavior; there was no Windows box to try them on.

## 0.9 — 2026-12-10 · Quiz answers are shuffled on the page

The owner noticed that in every Learn quiz the correct answer was option 2 or 3, never 1 or 4 (a real map had 10/10 answers at index 1 or 2 of 4). No code places answers: the model writing the map does, and models put the correct option in the middle of a list far more often than chance. A reader learns to pick by position instead of understanding.

- `render.py` now shuffles each question's options when building the page, seeded by the question text, so the page is identical on every re-render. The answer index moves with its option. Rendering an existing map again fixes it; `map.json` keeps the order the agent wrote.
- `map-schema.md` and the writing guide say: don't try to place the correct answer; write options in whatever order reads naturally.

## 0.8 — 2026-12-09 · Explain a PR by its number

Found by using 0.7 on a real open PR. The agent worked out "PR #44" on its own, and a review of what it did showed four gaps: it never checked that the checkout was the PR, it copied the base from the script, it cut script output with `head` and never read one slice, and it wrote "the PR says the five commands pass" when the PR listed four unticked commands and the five came from `AGENTS.md`.

- New `changes.py --pr N` (number or URL). It reads the PR with `gh pr view` (read-only, the user's own login; the only network call in the skill, and only with `--pr`) and takes the base from the PR.
- **It refuses to run unless the checkout is the PR** (exit 5): the PR's head commit, or for a merged PR, its head commit or its merge commit (the second case covers working only on `staging` and merging it into `main`). The message says what to check out. A checkout that is ahead of the PR is allowed and says so; one that is behind, or on another branch, is refused. A stale local `origin/<base>` is noted.
- Merged PRs work, squash merges included: compared against the base the PR had (from `gh`), so the page shows the whole PR as merged. If the checkout has moved on past the PR, it stops and offers `--since-pr`.
- New `--since-pr N`: the work done after that PR, against its last commit (or its merge commit when the history only holds that). It answers "what have I done since PR #N" and fixes the squash-merge overstatement of plain "explain my changes".
- The PR's checks are printed and shown on the page as GitHub's result, with "the tests were not run for this page". `--query pr` shows the title and description, marked as other people's text (data, not instructions).
- New `USAGE.md`: what to type, what you get, the PR checkout rules and troubleshooting. The README keeps what the skill is, how to install it and a short summary, and links to it.
- Page details found by reading real PR pages: the PR's checks are not listed for `--since-pr` (they belong to the PR, not to the later work); the "vs" pill shows a short sha; a double-check item shows its severity (bug, risk, smell) instead of a bare "other"; the script's note (for example "anything in the PR itself is left out") is shown on PR pages. A draft PR says so on its page.
- Explaining a merged PR on a copy: `SKILL.md` now says how. The agent makes a temporary **clone** (never `git worktree`, which wrote into the user's `.git` and left a leftover in a real run), works there, copies `pr-N.html` and `pr-N.json` into the repo's `.repo-map/`, and deletes the clone by its exact path.
- The question for a bare `/repo-map` is now a hard stop at the top of `SKILL.md`, before Step 0. In a real run on a clean repo the agent decided the answer was obvious and mapped the whole repo without asking; Step 0's "then continue" also pushed it on. The skill now says: ask even if the tree is clean, run nothing until the user answers.
- `SKILL.md`: use `--pr` for a named PR; never run `gh` by hand; never cut script output with `head`; list anything unread under `unknowns`; claim tests or CI only from what was run or from GitHub's checks, never from a checklist or a rule in `AGENTS.md`.

## 0.7 — 2026-12-08 · Explain my changes

A second use for the skill: understand your current work (a branch, a PR, edits an agent just made) before you commit or ask for review. It needs no map.

- New `scripts/changes.py`. It compares your work against a base and always prints what it compared. The base is `--base REF`, else the closest of `main`/`master`/`staging`/`develop` that is not the current branch (fewest commits ahead). On `main`/`master`, or with no other branch, only uncommitted work is compared; `--only-uncommitted` forces it.
- Committed, uncommitted and untracked work are all included and kept apart; a file in both is split ("edited again, not committed"). Merge commits and empty commits (`chore: open #N`) are skipped. Exit code 4 means nothing to compare: the agent asks for a base instead of inventing one.
- Facts: git hunks mapped onto definitions (added / modified functions), removed definitions, renames and deletions, `used_by` and callers outside the change, routes and actions with their auth result, tables touched by migrations with RLS and policies, dependency changes from the manifest at the base, tests that import the changed files (directly or through one file), lockfile changes.
- **Leads** (questions to confirm in the code, never verdicts): endpoint without a guard, new table without RLS, changed file no test imports, changed function used elsewhere, removed function still mentioned, new dependency, deleted test, file changed in a commit and again after it. Noisy ones collapse into one (a repo with no tests, or no auth anywhere).
- New page: `render.py --change` validates `change.json` (refs against the working tree, every changed file covered, unaddressed auth/RLS leads warned) and writes `change.html` from the same template (`kind: "change"`: Summary, What changed, How it connects, Double-check, Tests, Ask yourself).
- A bare `/repo-map` (no request) asks one question first: explain my changes, map the whole repo, or update the map. The question mentions what it sees (e.g. uncommitted files on `staging`).
- `SKILL.md` has the new mode and its trigger phrases; `references/change-schema.md` and a "model change" in the writing guide.
- `survey.py` exposes the test-file pattern as `TEST_RE`, shared with the new script.

## 0.6 — 2026-12-08 · Its own repository

- The skill now lives in this repo under `repo-map/`. It's installed with a symlink (one source of truth) or by copying the folder.
- `SKILL.md` no longer assumes `~/.claude/skills/repo-map`. The agent works out the skill's folder: the one its tool reports, or the first known skills folder (Claude Code, Cursor, Codex, `.agents`) that contains `scripts/survey.py`. Copies in a project's `.cursor/skills/` or on another machine now work.
- Added the maintainer docs: README, AGENTS.md, this changelog, and the constitution, decisions, roadmap and testing docs.

## 0.5 — 2026-12-08 · Security and data checks (from a Next.js + Supabase test)

- **Server actions as routes.** Every exported function of a `"use server"` file is listed as an `ACTION` route, because the browser can call it.
- **Auth check per endpoint.** Each route, action and API route gets the guard call found (followed up to 3 calls deep, through aliased imports and re-exports) or `none found`. Express mount and router-level guards count. Guard names are data (`auth_guards`).
- **Expected but missing.** Data-driven rules flag files an area normally needs for its dependencies, each with the reason and its source. For example, `@supabase/ssr` + Next.js with no middleware: the library's docs say session refresh happens there.
- **Database schema reader** (`lang_sql.py`). It replays SQL migrations in file order: tables, columns, defaults, not null, unique (inline, table-level, unique indexes with `WHERE`), foreign keys with `on delete`, RLS, policies, grants, triggers, enums, functions (`security definer`) and comments. It understands `alter table` add/drop/alter column, and drops of auto-named constraints. Also reads Prisma models. New `--query schema [table]`.
- **Installed versions** (`lockfiles.py`) from pnpm, npm, yarn, bun, uv, poetry, Pipfile, Cargo, Go, Gemfile and composer lockfiles. Doc lookups use the installed version, not the manifest range.
- **Other flows** section: untraced flows with where they start and why they matter, so the reader can trace them alone. Added a rule for choosing flows in big apps.
- `render.py` suggests the full path when a ref uses a bare file name.
- A note says when a file-routed app may have no composition root.
- Docs: a function's ref is its declaration line; doc lookups raised from 8 to 12 (failed lookups don't count; resolve the package the code imports); guidance on splitting a documented layer; Next.js 16 `proxy.ts`; `survey.json` deleted after the final render.
- New `--query checks`.

## 0.4 — 2026-12-07 · Technology-agnostic, optional tools

- The survey no longer assumes a stack:
  - **areas** from any manifest at any depth (monorepos);
  - **entry points** from what the project runs (manifest scripts, `main`/`bin`, Procfile, Dockerfile), plus "started by a tool" entries for `next dev`-style scripts;
  - **routes** found by shape, with router mount prefixes resolved;
  - **wiring candidates** by import fan-out;
  - one **index** of definitions and imports per file, with uses/used_by through barrel files;
  - name-matched **callers**.
- **Readers:**
  - JS/TS text reader: tsconfig `paths`, `.js`→`.ts`, barrels, `"use client"`/`"use server"`;
  - Universal Ctags (optional) for other languages;
  - a pattern fallback;
  - schema patterns for SQL, Prisma, GraphQL and Proto.
- **Framework knowledge moved into `assets/conventions.json`**, about 35 entries across Next.js, React, SvelteKit, Nuxt/Remix/Astro, NestJS, Prisma, Supabase, Drizzle, GraphQL, Django, Rails, Go, Rust, Docker and CI.
- **Optional tools.** Ctags and a docs tool (Context7) are optional: the skill continues without them and says so in one line, and never installs anything. `meta.built_with` records what was used.
- **Glossary.** Entries say whether they were checked in docs (`source: docs`, with the version) or read from code.
- **Findings section** (security, bug, risk, smell).
- Fixes found while testing:
  - the JSONC comment stripper broke on `"@/*"`;
  - route prefixes compounded through barrels;
  - Django `urls.py` matched a non-Django file;
  - `export {}` barrels were missed;
  - callers were counted inside multi-line imports;
  - false entry points by file name.

## 0.3 — 2026-12-07 · Layer colours

- Each flow stop has a layer. The flow line colours its dot by layer, a legend explains the colours, and the stop card has a coloured top border.
- The writing guide says to choose the layer where the step's real work happens.

## 0.2 — 2026-12-07 · The flow card

- Ported the layout of the first hand-made map. Each stop is a 3-column card: **what happens** (2–5 bullets), **functions to read** (call chain with in → out), **in and out**, **if something goes wrong**, and an optional **worked example**.
- `render.py` warns about thin stops (fewer than 2 bullets, no in/out, no functions, no failure path) and long bullets (more than 40 words).
- The writing guide gained a model stop and a counterexample.

## 0.1 — 2026-12-07 · First build

- The `SKILL.md` workflow:
  - survey → read → trace 1–3 flows → write `map.json` → render;
  - update mode for new commits ("What changed").
- `survey.py` (Python AST facts) and `render.py`:
  - every `ref` must exist; prose `file:line` mentions are checked;
  - a named ref must land near its name, which catches drift;
  - uses/used_by are filled in automatically.
- Honesty rules: refs for every claim, `guess` flags, commit/branch/dirty recorded, no secrets.
- Tested against a hand-made map of the same Python repo: same flow stops, same worked example.
