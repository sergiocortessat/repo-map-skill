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
