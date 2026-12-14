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
| 12 | `--pr N` with a fake `gh` (a script on `PATH` that prints the JSON `gh pr view` would), checkout = the PR's head | `PR #N (open): Compared ...`; the PR title and checks are printed; exit 0 |
| 13 | Same, with an uncommitted edit, and with one extra local commit | Edit shown as "not committed yet"; the extra commit is included with a note that it is not on the PR yet |
| 14 | Same, but the checkout is behind the PR, or on another branch | Exit 5, nothing written, a message with the command to run |
| 15 | `gh` fails (unknown number), `gh` missing from `PATH`, `--pr` with `--base` | Exit 2 with a plain message each; `gh` is never installed |
| 16 | A merged PR, checkout = its merge commit (real clone, real `gh`) | `PR #N (merged): Compared the merge commit ... against `main` before the merge`; the same files the PR lists; wrong checkout gives exit 5 |
| 16 | A merged PR (a merge-commit repo and a squash repo built with git, a fake `gh`): checkout = the PR's last commit, and checkout = its merge commit | Both work; `PR #N (merged): Compared ... against `main` before the merge`; the squash one lists the PR's files |
| 17 | Same merged PR, a commit added after it, `--pr N`; and a branch unrelated to the PR | Exit 5; the first message offers `--since-pr N`, the second asks for the PR's commit |
| 18 | Same, `--since-pr N` (merge-commit repo on `staging`; squash repo on `main`) | `Since PR #N (merged): Compared ... against PR #N's last commit` (merge commit on `main` after a squash); only the later commit; with `--pr` too: exit 2 |
| 19 | Clones of two real repos: one at the PR's last commit (the `staging` flow), one on `main` 8 commits past the PR | The first works; the second exits 5, then `--since-pr` lists the 7 later real commits |
| 20 | The copy procedure from `SKILL.md`, by hand: a temporary clone of a real repo, remote set to the original's, detached at a merged PR's last commit, `--pr N` run there | Same commits and files as the PR; the original repo has no new worktree or branch (`git worktree list` shows only itself); the clone is deleted by its exact path |
| 21 | Type only `/repo-map` in a clean repo, then in a repo with uncommitted files, then in one that already has a map | It asks one question with the right choices (3 only when `map.json` exists), mentions the uncommitted files, and runs nothing until you answer; with a named request ("explain PR #44") it does not ask |

Then write a `change.json` for one scenario and run `render.py <repo> --change`: it must fail on a ref past the end of a file, on an item with no ref (unless `removed: true`), on a bad `block`, and warn about a changed file no item mentions.

## Expected results (render)

- `render.py` on an existing map: `ok: N refs checked`, 0 errors. Warnings about thin stops should be few (a full map averages about 4 bullets and 2 functions per stop).
- A ref written as a bare file name fails with a "did you mean <full path>?" hint when exactly one file has that name.
- An `other_flows` entry without `title` or `ref` fails.
- Quiz answers are shuffled on the page: render a real map whose answers all sit at option 2 or 3, and the page spreads them across positions (0 and 3 appear); rendering again produces the identical page; the answer still marks the same option text; `map.json` is unchanged.
- The layer diagram: a synthetic repo with known cross-layer imports renders edges that match a hand count exactly (edge count = distinct source files); one edge of a real map matches an independent grep; the page shows one band per layer, arrows with counts, the flows' numbered paths, and `layers.mmd` is written with the same counts. Without `survey.json`, or without layers, there is no diagram and no error. Band clicks must be assigned as properties, not `setAttribute` (a browser never fires an attribute handler; a DOM stand-in that calls each handler catches it), and the widest arrow must stay inside the SVG viewBox (check the path x range).
- `--query centrality` on the synthetic repo: the pure model ranks first and the entry points last; on a repo with no readable imports it reports the error slice. A file that uses only itself must not appear at the top (self-edges are ignored).
- A map containing `ghp_…` renders with a warning that names it; the clean map warns nothing (warnings, never errors: documentation may show a key's shape).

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
