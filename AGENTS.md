# AGENTS.md

You are working **on** the repo-map skill, not using it. Read this file first, then [`docs/CONSTITUTION.md`](docs/CONSTITUTION.md). Read [`docs/DECISIONS.md`](docs/DECISIONS.md) before you change how something works, so you don't undo a choice that was made on purpose.

## What this is

`repo-map/` is an agent skill (a `SKILL.md` plus scripts) that turns any repository into a study page for a junior developer. The agent runs a survey script that collects facts, reads the real code, writes `map.json`, and a render script validates every `file:line` ref and builds `index.html`.

The skill must stay **technology-agnostic**: it finds facts by shape (manifests, scripts, imports, routes, file conventions), and knowledge about specific frameworks lives in data (`assets/conventions.json`), not in code paths.

## How it runs (the pipeline)

```
SKILL.md (agent instructions)
  │
  ├─ 1. survey.py <repo>        → <repo>/.repo-map/survey.json  (facts; queried in slices with --query)
  │     ├─ lang_python.py       Python: AST → defs, imports, calls, protocols, registrations
  │     ├─ lang_js.py           JS/TS: text reader, tsconfig paths, barrels, "use client"/"use server"
  │     ├─ lang_ctags.py        Universal Ctags (optional) for every other language, and to enrich JS/TS
  │     ├─ lang_sql.py          SQL migrations + Prisma → tables, columns, unique, RLS, policies, grants
  │     ├─ lockfiles.py         installed versions from lockfiles
  │     ├─ checks.py            auth guard per route/action, expected-but-missing files
  │     └─ assets/conventions.json   framework file conventions, guard names, expectations (data)
  │
  ├─ 2. the agent reads code and writes <repo>/.repo-map/map.json
  │     (schema: references/map-schema.md · style: references/writing-guide.md · hints: references/ecosystems.md)
  │
  └─ 3. render.py <repo>        validates map.json + every ref → <repo>/.repo-map/index.html
        └─ assets/template.html (the page; data is injected as JSON)

"Explain my changes" mode (a change in progress; needs no map):
  1. changes.py <repo>          → <repo>/.repo-map/change-survey.json
        base = --base | closest of main/master/staging/develop | uncommitted only;
        runs survey.survey() on the working tree and adds: touched definitions (git hunks → defs),
        impact (used_by, callers, routes/actions + auth, tables, dependencies, tests) and leads
  2. the agent reads the diff + code and writes <repo>/.repo-map/change.json (references/change-schema.md)
  3. render.py <repo> --change  validates change.json + refs → <repo>/.repo-map/change.html
        (same template.html; M.kind === "change" switches the sections)
```

## Commands

Python 3.11+ is required (standard library only). With `uv`:

```bash
uv run --no-project --python 3.12 python repo-map/scripts/survey.py <repo>
uv run --no-project --python 3.12 python repo-map/scripts/survey.py <repo> --query checks
uv run --no-project --python 3.12 python repo-map/scripts/render.py <repo>
uv run --no-project --python 3.12 python repo-map/scripts/changes.py <repo> [--base REF | --only-uncommitted | --pr N | --since-pr N]
uv run --no-project --python 3.12 python repo-map/scripts/changes.py <repo> --query summary|files|defs <path>|impact|leads|pr
uv run --no-project --python 3.12 python repo-map/scripts/render.py <repo> --change
```

`--query` takes: `keys`, `file <path>`, `imports <path>`, `callers <name>`, `routes`, `entries`, `centrality`, `areas`, `conventions`, `schema [table]`, `checks`.

Check the page's JavaScript after editing the template:

```bash
sed -n '/<script>/,$p' repo-map/assets/template.html | sed '1d;/<\/script>/,$d' > /tmp/t.js && node --check /tmp/t.js
```

## How to extend it

Prefer data over code. In order of preference:

| You want to… | Do this |
|---|---|
| Recognise a framework's special files (routes, layouts, migrations, config…) | Add an entry to `conventions` in `assets/conventions.json`: `tech`, `role`, `pattern` (regex on the repo-relative path), optional `contains` (regex the file text must match), `note` (one line a junior can read). Roles are listed in its `_about`. |
| Recognise a new auth check (a guard function, decorator or middleware) | Add a regex to `auth_guards` (whole-name match, case-insensitive). |
| Flag a file a dependency normally needs | Add to `expectations`: `when` (all packages) or `when_any`, `expect` (path regex), `expect_label`, `why`, and `source` (where the reason comes from: a doc you checked, not a guess). |
| Read a new lockfile format | Add a branch in `scripts/lockfiles.py` and the file name to `LOCKS`. |
| Support a language better than ctags does | Add `scripts/lang_<x>.py` returning the same record shape as `lang_js.read` (`defs` with `name, kind, line, end, signature, exported`; `imports` with `spec, names, resolves_to/external`), and call it from `survey()`. |
| Add a check that produces a lead for a change | Add it in `changes.py` where `leads` are built (kind, ref on an existing line, a question, not a verdict); mention the kind in `references/change-schema.md`; make sure a repo with nothing relevant gets no lead (collapse noisy ones into one). |
| Add a section to the page | Add the field to `references/map-schema.md`, validate it in `render.py` (`structural`), render it in `template.html` (hidden when empty), and tell the agent when to fill it in `SKILL.md`. |
| Change how maps are written | Edit `references/writing-guide.md` (style, model stop) or `SKILL.md` (steps). Keep `SKILL.md` short: details go in `references/`. |

Everything the survey finds by name or shape (callers, routes, auth checks, expectations) is a **lead, not proof**. Say so in its output, and make the agent confirm it in the code before writing it into a map.

## Rules for changes

- Standard library only in `scripts/`. No network calls from scripts, with one exception: `changes.py --pr` runs `gh pr view` (read-only, the user's own login). See `docs/DECISIONS.md`.
- Never let a script or the skill install tools, or change the repo being mapped (except writing `.repo-map/`).
- Paths in `SKILL.md` use `<skill-dir>`; never hard-code `~/.claude/skills`.
- No secrets or personal data in maps, docs or examples. This repo is public: describe test repos generically.
- Keep the user-facing docs in plain English for a junior reader.
- Do not commit or push until the owner has reviewed the diff and says so.

## Definition of done

1. The survey runs on the test repos in [`docs/TESTING.md`](docs/TESTING.md) with no new errors, and the expected results still hold (or the change explains why they moved).
2. `render.py` renders an existing map with 0 errors.
3. `python3 -c "import ast,sys; [ast.parse(open(f).read()) for f in sys.argv[1:]]" repo-map/scripts/*.py` passes, and so does the `node --check` above when the template changed.
3b. If you touched `changes.py`, run the change scenarios in `docs/TESTING.md` (build the throwaway repos with real git commands) and check the first line, the blocks and the base picked.
4. A `CHANGELOG.md` entry says what changed and why; `docs/DECISIONS.md` gets an entry for any new trade-off; `docs/ROADMAP.md` loses what was done and gains what was found.
5. If you changed what the agent should do, `SKILL.md` and the references say it.
