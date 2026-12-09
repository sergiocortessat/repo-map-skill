# Using repo-map

How to run the skill, what to type, and what to do when something looks wrong. For what the skill is and how to install it, see the [README](README.md).

## The short version

Open your agent (Claude Code or Cursor) **inside the repo you want to understand**. There are only two different questions:

- **One specific PR:** `/repo-map explain PR #44`
- **Your work right now** (what you or the agent changed, before or after a PR): `/repo-map explain my changes`

And one more for the whole repo: `/repo-map map this repo`.

### What to type in real life

| What you are doing | Type |
|---|---|
| The agent just edited code and you have not committed | `/repo-map explain my changes` |
| You have an open PR and keep working | `/repo-map explain my changes` (or `explain PR #44` for the PR's exact base) |
| You are about to ask for a review of the PR | `/repo-map explain PR #44` |
| You want to understand a PR that is already merged | `/repo-map explain PR #44` |
| You kept working after a PR was merged | `/repo-map explain my changes` (or `explain my changes since PR #44`) |
| You want to see only what you have not committed yet | `/repo-map explain only what I haven't committed` |
| You want to see everything you are about to push (unpushed commits plus uncommitted edits) | `/repo-map explain my changes since origin/staging` (use your branch name) |
| You want to understand the whole repo | `/repo-map map this repo` |
| You want to refresh an old map after new commits | `/repo-map update the map` |
| You are not sure | `/repo-map` (it asks you one question) |

If you commit and push often, the first of those two rows already covers what you are about to push. The second one has not been tested end to end, and it needs your local `origin/<branch>` to be up to date (`git fetch`).

Then open the page it tells you about (`.repo-map/index.html` or `.repo-map/change.html`) in your browser.

### When it does not fit

- **The base it picked is wrong:** say it in one line: "since `main`" or "since commit abc123".
- **You asked for a PR and your checkout is not that PR** (for example, newer commits are on top of it): it stops and prints the one command to run (see section 3). You run it, then ask again.
- **"Nothing to compare":** give it a base, as above.
- **After a squash merge**, "explain my changes" can show work that is already merged. Use `/repo-map explain my changes since PR #44` instead.

## Do I have to type `/repo-map`?

No. The agent loads the skill by itself when your words match what it does ("explain my changes", "help me understand this repo"). That usually works but is not guaranteed. If the agent answers without using the skill, start your message with `/repo-map`.

You can write in English or Spanish (or another language): the page is written in the language you use.

## 1. Understand the whole repo

```text
/repo-map map this repo
```

What happens: the agent surveys the repo with a script, reads the real code, writes a map, and checks that every `file:line` it mentions exists. It takes a few minutes on a big repo.

You get `.repo-map/index.html`: what each part is for, how one real action travels through the code, a glossary, exercises and a quiz. Anything the agent guessed is marked as a guess.

Later, after new commits:

```text
/repo-map update the map
```

It maps only what changed since the last mapped commit.

## 2. Explain my changes

Use this while you build: after an agent edited code, before you commit, or before you ask for review. It needs no map.

```text
/repo-map explain my changes
```

Other ways to ask:

```text
What did the agent just change? I haven't committed yet.
/repo-map explain only what I haven't committed
/repo-map explain my changes since main
/repo-map explain my changes since commit abc123
```

**What it compares.** Its first line always says: "Compared `staging` against `main`: 5 commits (9 files), plus 3 files not committed yet." The base is the closest of `main`, `master`, `staging` or `develop` that is not the branch you are on. On `main` or `master`, only uncommitted work is compared. If the base is wrong, say so in one line ("since `main`", "since commit abc123", "only what I have not committed").

**What you get:** `.repo-map/change.html` and five lines in chat: what was compared, what the change does, what it touches, the one to three things most worth double-checking, and anything the agent could not confirm.

The page has:
- **Summary:** what changed and why (the "why" is a guess unless a commit message, a PR text or you said it).
- **What changed:** each change in plain words, with links to the lines. Committed and not-committed work are kept apart.
- **How it connects:** who calls the changed code and what it calls.
- **Double-check:** things worth a second look, written as questions, never as verdicts.
- **Tests:** which tests touch the changed files.
- **Ask yourself:** a few questions to test your own understanding.

**Examples by situation**

| Your situation | What you say | What is compared |
|---|---|---|
| On `staging`, new PR, the agent edited code, nothing committed | "explain my changes" | `staging` against `main`; the uncommitted edits (the empty "open" commit is skipped) |
| On `staging`, the PR has commits, plus new uncommitted fixes | "explain my changes" | The commits and the new fixes, in two blocks; says when a fix changes something a commit already changed |
| On a dedicated branch, commits plus uncommitted fixes | "explain my changes" | The branch against the closest base (`staging` or `main`); it says which |
| Only the new fixes | "explain only what I have not committed" | Uncommitted edits against the last commit |
| Back to an old PR | "explain my changes since main" | Everything on the branch as it stands now |
| A PR by number (open, closed or merged) | "explain PR #44" | The PR's own base and commits, read with `gh`; the checkout must be that PR (see section 3) |

**Good to know**
- Empty commits like `chore: open #12` and merge commits are skipped.
- New files that git does not track yet are included.
- If there is nothing to compare (for example `staging` was just merged), it stops and asks you for a base. It never invents one.

## 3. Explain a pull request by number

```text
/repo-map explain PR #44
```

The skill reads the PR with the GitHub CLI (`gh`, read only, with your own login) and uses the PR's own base. It also shows the checks GitHub reports for the PR, and says plainly that the tests were not run for the page.

**Your checkout must be the PR.** The skill explains the code on your disk, so it checks that you are on the PR before it starts. If you are not, it stops and tells you the one command to run:

| Situation | What to do |
|---|---|
| You are on another branch | `gh pr checkout 44`, or `git switch <the PR's branch>` |
| Your branch is behind the PR | `git pull` on that branch |
| The PR is merged and your checkout is the PR's last commit or its merge commit | Nothing: it works as it is |
| The PR is merged and your branch has moved on past it | To explain the PR: choose "a copy" when the agent asks (it makes a temporary clone, then deletes it, and saves `.repo-map/pr-44.html`), or run `git switch --detach <the PR's last commit>` yourself. To explain the work after it: `explain my changes since PR #44` |
| The commits are not in your clone | `git fetch` |
| You have local commits the PR does not have | Nothing: they are included, and the page says so |

The skill never switches branches or fetches for you. Your repo is yours.

Without `gh` or a PR number, an already-merged PR has nothing left to compare (give a base by hand, e.g. the commit before the merge), and after a squash merge the old branch looks different from the base, so give an explicit base.

**Since a PR.** `explain my changes since PR #44` compares your work against the PR's last commit (or its merge commit, if that is what your history holds), so the PR itself is left out. It works after merge commits and after squash merges, and it is the answer to "what have I done since that PR?".

If `gh` is not installed or you are not logged in (`gh auth login`), it says so. It never installs anything. You can still use `since <branch or commit>` without `gh`.

## What it writes, and where

Everything goes into a `.repo-map/` folder inside the repo you ran it in. It does not change your code.

| File | What it is |
|---|---|
| `.repo-map/index.html` | The full map. Open it in a browser. |
| `.repo-map/change.html` | The change or PR page. |
| `.repo-map/map.json`, `change.json` | The page's content, written by the agent. |
| `.repo-map/survey.json`, `change-survey.json` | Scratch facts from the scripts. The change one is deleted after use. |

Pages are plain local files: no server, no network. Consider adding `.repo-map/` to that repo's `.gitignore`; the skill offers to do it and asks first.

## What to expect from the answers

- **Every claim points to a `file:line`**, and the page builder refuses lines that do not exist.
- **Guesses are marked.** If the agent inferred something instead of reading it, you will see it.
- **"Double-check" items are questions.** Names and shapes found by a script are only leads; the agent has to confirm them in the code first.
- **Tests and CI:** the page says a test passed only if GitHub reported it. If nobody ran the tests, it says "not run".
- **What it did not read** is listed under unknowns. Read that part.

## Troubleshooting

| You see | What it means | What to do |
|---|---|---|
| The agent answers without using the skill | It did not match your words | Start with `/repo-map` |
| "needs Python 3.11+" | Your Python is too old | Install [`uv`](https://docs.astral.sh/uv/); the skill runs with Python 3.12 through it |
| "Nothing to compare" | No changes against that base | Give a base: "since main" or "since abc123" |
| "This checkout is not the PR" | You are not on the PR's code | Run the command it names, then ask again |
| "`gh` is not installed" or "could not read PR" | No GitHub CLI, no login, or a wrong number | Install it and run `gh auth login`, or use "since <branch>" |
| The base it picked is wrong | It guessed among main/staging/develop | Say "since `main`" (or a commit) |
| Merged by squash and the diff looks huge | The old branch no longer matches the base | Use `explain my changes since PR #44`, or give a base commit |
| Some definitions are missing in other languages | Python and JS/TS are read natively; the rest needs Universal Ctags | Optional: install Universal Ctags yourself |
| The page looks stale | You opened an old file | Ask again; it always shows the change as it stands now |

## Privacy

The skill runs on your machine. Scripts use only the Python standard library, and nothing is sent anywhere. The one exception is `explain PR #N`, which asks GitHub for that PR through your own `gh` login. The agent is told never to copy secrets into a map.
