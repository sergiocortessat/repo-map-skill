# Changelog

What each round of work changed, newest first. The skill was built and refined in one long working session with an AI agent, and each round was tested on real repositories (see [`docs/TESTING.md`](docs/TESTING.md)).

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
