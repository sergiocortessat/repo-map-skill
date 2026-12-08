# Constitution

The rules of repo-map that do not change. A change that breaks one of them is wrong, however useful it looks. To change a rule, change this file first, on purpose, with the owner's agreement.

## 1. Who it is for

The reader is a **junior developer who built the repo with AI help** and wants to understand it. Every choice serves that reader:
- plain words;
- one fact per bullet;
- real values instead of vague descriptions;
- an explanation for every term they may not know;
- exercises so they learn by doing.

Accuracy beats coverage: a smaller map that is right is better than a big one with invented facts.

## 2. Honesty

1. **Every claim points to real code:** a `file:line` ref that `render.py` verifies. A ref that does not exist stops the render. Never weaken a ref to make it pass.
2. **Read before you write.** Only describe what was read in this run. Anything inferred (intent, a library's internals, runtime behaviour) is marked `guess`.
3. **Say what was mapped:** the commit, the branch, and whether the working tree had uncommitted changes.
4. **No secrets or personal data** in a map, in queries to outside tools, or in this repo's docs. If code leaks a secret, say so without the value.
5. **Leads are not proof.** Anything matched by name or shape (callers, routes, auth checks, expected files) is checked in the code before it becomes a statement or a finding.

## 3. Hands off the user's repo

The skill reads; it does not change the repository it maps. It writes only inside `.repo-map/`.
- Findings are reported, never fixed.
- Adding `.repo-map/` to `.gitignore` needs the user's yes.

## 4. Technology-agnostic

The skill must work on any language or stack without knowing it in advance:
- Facts are found by shape: manifests, scripts, imports, routes, file conventions.
- Knowledge about a specific framework is **data** (`assets/conventions.json`), not a code path.
- Built-in readers make common languages better; they are never required for a language to be mapped.

## 5. Optional tools stay optional, and nothing is installed

- Python 3.11+ is the only requirement.
- Universal Ctags and a documentation tool (e.g. Context7) improve the map. When they are missing, the skill continues and says in one line what that costs.
- Nothing is ever installed by the skill or its scripts.
- Scripts use the standard library only and make no network calls.

## 6. Flows are the heart of the map

Most of the effort goes into 1–3 traced flows. Each stop has these parts:
- what happens;
- the functions to read;
- in and out;
- what happens if something goes wrong;
- a worked example when the step computes something.

## 7. One self-contained page

The output is a single local HTML file. It needs no server, no build step and no network, and it opens in any browser.

## 8. Portable skill

The skill works from wherever it is installed:
- Claude Code, Cursor, Codex, a project folder or a global folder.
- It never assumes one tool's path.
