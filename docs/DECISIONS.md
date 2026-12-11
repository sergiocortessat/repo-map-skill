# Decisions

Why repo-map is built the way it is. Each entry has the decision, why it was made, and what it costs. Add an entry when you make a new trade-off; if you reverse one, keep the old entry and add the new one below it.

## A skill, not an MCP server or a plugin
- **Why:** The work is reading code and writing prose, which an agent already does. A skill is a folder of instructions and scripts: easy to read, version and copy. Claude Code and Cursor both load the same `SKILL.md` format.
- **Cost:** No custom UI in the agent. A plugin could come later if the skill is shared widely.

## Facts from scripts, understanding from the agent
- **Why:** Scripts are good at exhaustive, exact facts (every definition, import, route, table), and bad at meaning. The agent is the reverse. So `survey.py` collects facts, the agent reads the real code, and `render.py` checks the agent's refs against the files.
- **Cost:** Two steps instead of one, plus a scratch `survey.json`.

## Python standard library only, Python 3.11+
- **Why:** Python is on almost every developer machine, and `uv` can fetch 3.12 on its own. No dependencies means nothing to install and nothing to break. 3.11 brings `tomllib` (for `pyproject.toml`, `Cargo.toml`, lockfiles).
- **Cost:** No real parsers for JS/TS or SQL: those readers are careful text matchers, so they can miss unusual syntax.

## Commands run with `uv run --no-project --python 3.12 python`
- **Why:** A machine's default `python3` may be older than 3.11 (macOS ships 3.9). `--no-project` stops `uv` from touching the mapped repo's environment.
- **Cost:** Long commands. They are written out in full because zsh does not split a command stored in a variable.

## Framework knowledge is data (`conventions.json`)
- **Why:** The skill must work on any stack (see the constitution). Adding a framework should mean adding a line, not a code path. `contains` (a regex on the file text) tells real framework files from same-named ones; for example, a `urls.py` that is not Django.
- **Cost:** Regexes only. Conventions that need real parsing are out of reach.

## Universal Ctags is optional
- **Why:** It covers 100+ languages well, but it is an extra install, and macOS ships a BSD `ctags` that is not compatible. Built-in readers cover Python and JS/TS, so the common case needs nothing. The version string is checked, to tell Universal Ctags from BSD ctags.
- **Cost:** Without it, other languages only get a pattern fallback (`def`/`func`/`class`-style lines).

## A documentation tool is optional, and limited to 12 queries
- **Why:** Library behaviour (middleware order, async errors, what an ORM returns) should come from current docs, not memory. A cap keeps a run fast and focused on the libraries the traced flows use. A lookup that returned nothing does not count. Only library names, versions and questions are sent, never code.
- **Cost:** Some glossary entries are written from code only (`source: code`), and version-sensitive claims are marked `guess`.

## Refs are validated, including inside prose and against names
- **Why:** An invented or drifted line number destroys trust in the whole map. `render.py`:
  - checks that every ref's file and lines exist;
  - checks `path.ext:line` written inside prose;
  - checks that a named thing's ref lands within 4 lines of its name.
- **Cost:** The agent must use full paths and declaration lines. Bare file names fail, with a "did you mean" hint.

## The flow card: 3 columns, layer colours
- **Why:** The first hand-made map was easier to read than a one-line-per-stop layout. Bullets, "functions to read", "in and out" and "if something goes wrong" in fixed places make each stop scannable. Colouring stops by layer shows the run moving through the architecture.
- **Cost:** More to write per stop. `render.py` warns about thin stops, so quality doesn't quietly drop.

## At most 3 traced flows; the rest listed in `other_flows`
- **Why:** Big apps have dozens of actions with the same shape. Three well-chosen traced flows teach the patterns, and the list of the rest becomes self-practice.
- **Cost:** The map is not a complete reference.

## Checks are leads, not proof
- **Why:** Auth guards, expected files and callers are matched by name and shape. A "no guard found" route may be public on purpose (a login callback), and a guard may hide behind a name the matcher doesn't know. The agent confirms each one in the code before writing a finding.
- **Cost:** The agent has to read every flagged endpoint.

## Auth guard search follows calls 3 levels deep
- **Why:** Real apps wrap actions: an action calls an implementation, which calls a session loader, which calls `requireUser`. 2 levels missed real guards in testing; 3 found them all.
- **Cost:** A bit more work per endpoint. A guard deeper than 3 calls shows as `none found`.

## Expected-but-missing rules must cite a source
- **Why:** "This file is missing" is a strong claim. Each rule says where the expectation comes from, e.g. `@supabase/ssr` docs say middleware is mandatory for session refresh, so the reader can check it.
- **Cost:** Few rules (3 today); each one needs research before it is added.

## Installed versions come from the lockfile
- **Why:** A manifest range (`^15.2.2`) can install a much newer version (`15.5.20`). Docs should match what actually runs.
- **Cost:** One reader per lockfile format.

## Maps in `.repo-map/`, gitignored on request; `survey.json` deleted at the end
- **Why:** The map is a personal study tool, not project documentation. The survey file is scratch, often hundreds of KB.
- **Cost:** Maps are not shared through git by default. Publishing one is a separate step.

## Installed by symlink on the owner's machine, copied elsewhere
- **Why:** One source of truth: edits in this repo are live in Claude Code and Cursor at once. Cursor reads `~/.claude/skills/` besides its own folders (checked in Cursor's docs and in its code, version 3.31). Copies are for other machines and single projects.
- **Cost:** A broken link if the repo folder moves.

## `SKILL.md` uses `<skill-dir>`, never a fixed path
- **Why:** The same skill is loaded from different folders by different tools. Claude Code reports the skill's base folder; otherwise the agent checks the known skills folders for `scripts/survey.py`.
- **Cost:** One extra step at the start of a run.

## Public repo, generic test descriptions
- **Why:** The test repos are private, and some test results were security problems in them. The docs describe them by stack and size only.
- **Cost:** Another person cannot rerun the exact same tests. `docs/TESTING.md` explains how to choose equivalent repos.

## "Explain my changes" compares against the closest base, and always says which
- **Why:** The owner works two ways: directly on `staging` (PR `staging` → `main`) and on dedicated branches. One rule serves both: the base is the closest of `main`/`master`/`staging`/`develop` that is not the current branch, where closest means the fewest commits that HEAD has and it lacks. On `staging` that gives `main`; on a branch cut from `staging` it gives `staging`. A wrong guess is the main way to explain the wrong thing, so the first line of the page and of the chat is always "Compared X against Y", and the user corrects it in one line.
- **Cost:** A squash merge makes an old branch look different from its base (explicit `--base` fixes it), and a merged PR has nothing left to compare. On `main`/`master` only uncommitted work is compared, because comparing against another branch there would show unrelated history.

## Empty and merge commits are skipped; nothing to compare means ask
- **Why:** The owner's flow opens work with an empty `chore: open #N` commit; counting it would say "1 commit" for no work. When there is nothing to compare (e.g. `staging` was just merged), the script exits with code 4 and the agent asks for a base. It never invents one.

## Uncommitted work is part of the change, but kept apart
- **Why:** The common moment to ask is right after an agent edited code and before the commit. Committed and uncommitted work get separate blocks, and a file in both is split by hunks, so the reader sees "the commit added 5; the edit not committed yet makes it 10".

## The change mode needs no full map
- **Why:** A full map of a big repo is a long run. The change mode surveys the working tree itself (seconds) and explains only the change and its connections. A full map, when present, could add glossary terms later (roadmap).

## Leads are collapsed when they would be noise
- **Why:** In a repo with no tests, "no test imports X" for every changed file is noise; so is "no auth guard" on every route of an app that has no authentication. These become one lead saying so. A lead list the reader learns to ignore is worse than none.

## Refs in a change page point at the working tree; removed code is described, not referenced
- **Why:** The renderer checks refs against files on disk, and deleted code has no line. Items use `removed: true` and text instead.

## `--pr` is the one network call, and the checkout must be the PR
- **Why:** The scripts compare what is on disk, so for a PR the checkout must be that PR, or the page explains the wrong code and looks fine. The script checks the PR's head commit (or merge commit) against `HEAD` and stops with the command to run, instead of trusting the agent to notice. It never switches branches itself: the repo is not ours to change.
- **Choice:** `gh pr view` is read-only and uses the user's own login, and it runs only with `--pr`; the old rule "no network calls from scripts" now has this one exception. Without `gh`, or without a login, it says so and the user names a base instead. It never installs `gh`.
- **Merged PRs:** the checkout may be the PR's last commit or its merge commit, and the base is the one the PR had (`gh` gives it), so it is the whole PR for merge and squash merges alike with no hand-picked base. The first version accepted only the merge commit, which a `staging`-only workflow never has checked out; it was found on a real PR. A rebase merge uses the same base, but was not tested.
- **Moved on past a merged PR:** the code on disk is no longer the PR's, so it stops and offers `--since-pr N` (the work after the PR) or a checkout of the PR's last commit. An automatic throwaway copy was left out on purpose: it means cloning and writing outside the repo, which is where the scope grows.
- **`--since-pr N`:** the base is the PR's last commit, or its merge commit when the history only holds that (after a squash on `main`). It fixes plain "explain my changes" overstating after a squash merge, where the PR's commits look unmerged.
- **Cost:** To explain a merged PR itself after the branch moved on, the user must check out its last commit (or use a copy). It is one extra step, but it keeps every `file:line` honest.

## A copy of the repo is a temporary clone, never a worktree
- **Why:** When the checkout has moved past a merged PR, the user can ask for a copy at the PR's commit. In a real run the agent used `git worktree add`: it left a registered worktree behind in the user's `.git` and its folder in a temp directory, which breaks the rule that the skill changes nothing in the repo except `.repo-map/`. A clone is independent: nothing is written into the original, and it is deleted after use by its exact path.
- **Choice:** It is a rule in `SKILL.md`, not script code. The agent copies `pr-N.html` and `pr-N.json` back into the repo's `.repo-map/` and never overwrites `change.html`. A clone also sees only committed work, which is what a PR explanation needs.
- **Cost:** The clone must be given the original's GitHub remote, or `gh` cannot find the PR. An automatic copy inside `changes.py` is on the roadmap; a rule is enough until the steps prove stable.

## A change page claims tests only from what was run
- **Why:** In a real run the agent wrote that the PR said its tests pass, taking a rule from `AGENTS.md` as a result. The page now shows GitHub's checks with their source and "the tests were not run for this page", and `SKILL.md` forbids claiming results from checklists, rules or "how to test" text.

## Quiz answers are shuffled by the renderer, not placed by the agent
- **Why:** Across a real map every correct answer sat at option 2 or 3 of 4: the model writing the quiz has a middle-position bias, and the schema example (`"answer": 1`) reinforced it. Instructions to "vary the position" are weak against that bias; a shuffle removes it whatever the writer did.
- **Choice:** The shuffle runs in `render.py`, after validation, seeded by each question's text: the same page on every re-render, and re-rendering fixes maps that already exist. `map.json` keeps the written order; only the page differs.
- **Cost:** The options order on the page no longer matches `map.json`, which can surprise someone reading the raw JSON. The answer index and the options are remapped together, so the page stays correct.

## Layer connections and centrality are computed facts; the template only draws
- **Why:** The feedback asked how the layers connect. The survey already had the file graph and the map already says which layer a file belongs to, so arrows could be computed (distinct files of A using files of B) instead of described. The brief that governs the skill keeps a facts layer (scripts, queryable) apart from the prose layer (`map.json` → render → HTML): a fact living inside the template would be invisible to any other consumer, so the aggregation lives in `scripts/graph.py` and `render.py` only calls it.
- **Choice:** An edge counts distinct source files (a file using three files of B counts once); self-edges and files without a layer are left out. A layer may declare a one-word `kind` (entry | logic | data | infra | test) that only picks the band's icon — the agent never writes arrows. PageRank is Aider's repo-map idea, reimplemented in stdlib; the secret warning is Repomix's security-check idea, as a warning because documentation may legitimately show a key's shape. `layers.mmd` is emitted as text: the page stays self-contained and GitHub renders it when pasted.
- **Cost:** The arrows are resolved imports only: runtime calls (HTTP, events, dependency injection) do not show, and languages read only by ctags may undercount — the page says so under the diagram.
