# Testing

There is no automated test suite yet (see `ROADMAP.md`). A change is checked by running the skill's scripts on real repositories and comparing the results with the ones below.

The reference repos are private, so they are described by shape. To test yourself, pick repos of the same shape: one of each row is enough.

## The reference repos

| Shape | What it exercises |
|---|---|
| **A. Python CLI**, ports-and-adapters layers, ~70 Python files, `pyproject.toml` + `uv.lock`, LangGraph pipeline, tests | Python AST reader, entry points from `[project.scripts]` and `__main__`, composition root, registration calls (argparse sub-commands, graph nodes), `uv.lock` versions, update mode across commits |
| **B. Monorepo blueprint**: Express 5 + Prisma backend, untouched Next.js frontend, pnpm workspace with 3 areas | Areas, router mounts with full `/api/...` paths, barrel files, tsconfig aliases, Prisma schema, imports of a gitignored generated client, an app with no auth at all |
| **C. Next.js 15 + Supabase app**, ~270 TypeScript files, 14 SQL migrations, server actions, no middleware | Server actions, auth guards behind 1–3 levels of calls, file-based routes, SQL schema with RLS and policies, expected-but-missing middleware, `pnpm-lock.yaml` versions |

## Expected results (survey)

Run `survey.py <repo>` on each one, then `--query checks` and `--query schema` where relevant.

**A. Python CLI**
- Entry points: the CLI module (from the `pyproject.toml` script) and `__main__.py`.
- Wiring candidates: the bootstrap/composition module first.
- Registration calls listed (sub-commands, graph `add_node`/`add_edge`).
- `installed (uv.lock)` shows bare names with versions (`pytest 9.2.0`, not `pytest>=9.2.0 9.2.0`).
- No routes, no auth notes.

**B. Monorepo blueprint**
- 3 areas: the root, `backend`, `web`.
- 17 code routes with full paths (`/api/websites/:id/markets`…), all `auth: none found`. That is correct: the app has no authentication.
- The "may be no composition root" note names only the Next.js area, not the Express one.
- Prisma models appear in the schema; unresolved imports note the generated Prisma client.

**C. Next.js + Supabase app**
- 25 server actions. All but one are `guarded` (`requireUser`, some found 3 calls deep). Exactly 2 endpoints show `none found`: one search action (a real missing check) and the OAuth callback route (public on purpose).
- Expected but missing: `middleware.ts (proxy.ts from Next.js 16)`, because of `@supabase/ssr` + `next`.
- Schema: 13 tables: 12 created in migrations, all with RLS on and 1 policy each; plus `users`, marked `defined_elsewhere` (Supabase's `auth.users`, only referenced by a trigger).
- A table whose unnamed unique constraint is dropped by a later migration no longer lists it.
- `installed (pnpm-lock.yaml)`: `next 15.5.x`, not the manifest's `^15.2.2`.

## Explain my changes: scenarios

Build each state with real git commands in a throwaway repo (a small Python package under `src/<pkg>/` with `__init__.py` and a test, a Next.js-style `src/app/.../actions.ts` with `"use server"`, a `package.json`, and an SQL migration; commit it on `main`, then `git switch -c staging`). Never test on a real repo directly: copy it first. Run `changes.py <repo>` and check the first line, the blocks, the base picked and the leads.

| # | State | Expected |
|---|---|---|
| 1 | On `staging`: one empty `chore: open #N` commit, plus uncommitted edits (a changed function, a new action without a guard, a new migration creating a table without RLS, a new dependency in `package.json`) | `Compared staging against main (...): no real commits (1 empty commit skipped), 4 files not committed yet`; leads: auth (action is *new*), rls, callers, dependency |
| 2 | On `staging`: one real commit that touches a file, then an uncommitted edit to the same file plus a new file | `1 real commit (1 file; 1 empty commit skipped), plus 2 files not committed yet`; the shared file is `both` and lists which functions were edited again; an `overlap` lead |
| 3 | A branch cut from `staging` with a commit and an uncommitted edit | Base = `staging` (candidates list `main (2), staging (1)`); `--base main` switches it |
| 4 | `--only-uncommitted` | `Compared your uncommitted changes on <branch> against its last commit` |
| 5 | On `main` with an edit | Only uncommitted compared, with a note |
| 6 | `staging` equal to `main`, clean | `Nothing to compare ...`, exit code 4 |
| 7 | Detached HEAD with an edit | A base is still picked; label `HEAD (detached at <sha>)` |
| 8 | A renamed file and a deleted test file | Status `renamed` with the old path; `deleted` with `removed` function names; a `test-deleted` lead |
| 9 | `--base nope` | Message and exit code 2 |
| 10 | A repo with no tests and no auth anywhere (the monorepo-blueprint shape) with uncommitted work | One `untested` lead and one `auth` lead, not one per file or route |
| 11 | A known commit range of the Python CLI shape (`--base <older commit>`) | The new command's functions listed as added, the new dependency flagged, `used_by` of changed files filled in |

Then write a `change.json` for one scenario and run `render.py <repo> --change`: it must fail on a ref past the end of a file, on an item with no ref (unless `removed: true`), on a bad `block`, and warn about a changed file no item mentions.

## Expected results (render)

- `render.py` on an existing map: `ok: N refs checked`, 0 errors. Warnings about thin stops should be few (a full map averages about 4 bullets and 2 functions per stop).
- A ref written as a bare file name fails with a "did you mean <full path>?" hint when exactly one file has that name.
- An `other_flows` entry without `title` or `ref` fails.

## Map quality (by reading)

When a change affects how maps are written, build a full map of one repo and read it as the junior reader:
- Could you explain each flow stop back without opening the code?
- Is every term plain or in the glossary?
- Is every finding confirmed in the code (not just copied from `--query checks`)?
- Do the refs you click land on the right lines?

## Checks after editing

```bash
python3 -c "import ast,sys; [ast.parse(open(f).read()) for f in sys.argv[1:]]" repo-map/scripts/*.py
python3 -c "import json; json.load(open('repo-map/assets/conventions.json'))"
sed -n '/<script>/,$p' repo-map/assets/template.html | sed '1d;/<\/script>/,$d' > /tmp/t.js && node --check /tmp/t.js
```
