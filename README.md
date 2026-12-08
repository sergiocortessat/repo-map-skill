# repo-map

An agent skill that builds a **study map** of a code repository: one local HTML page that teaches a junior developer how the code works. It covers what each file and function does, how they connect, and how one real action moves through the code, stop by stop.

It is for people who build with AI help and want to stop treating their own repos as magic.

## What you get

Ask the agent to "map this repo" and it writes `.repo-map/index.html` inside that repo. It is a single self-contained page that needs no network. It has these sections:

| Section | What it shows |
|---|---|
| Overview | What the app does, how to run it, the big picture, the layers |
| Flows | 1–3 real actions traced call by call, one card per stop. Each card has what happens, the functions to read, in/out, what happens if something goes wrong, and a worked example. Dots are coloured by layer. Untraced flows are listed for you to trace yourself. |
| Files | The files that matter, grouped by layer, with their key functions (in → out) and who uses whom |
| Contracts | Interfaces and who implements them |
| Glossary | Every library and concept, with *why this repo uses it*, marked as checked in docs or read from code |
| Findings | Bugs, risks and smells noticed while reading (reported, never fixed) |
| Learn | Reading order, exercises and a quiz |
| What changed | In update mode: what new commits added, and why |

Every claim points to a real `file:line`, and the renderer refuses refs that don't exist. Anything inferred instead of read is marked as a guess.

## Requirements

- **Required:** Python 3.11+ (standard library only), or [`uv`](https://docs.astral.sh/uv/), which can fetch Python 3.12 on its own.
- **Optional:** [Universal Ctags](https://ctags.io/) gives better definitions for languages without a built-in reader (built in: Python, JavaScript/TypeScript, SQL, Prisma).
- **Optional:** a documentation tool such as the Context7 MCP, so library facts come from current docs.

The skill never installs anything. If an optional tool is missing, it continues and says what it could not do.

## Install

The skill is the [`repo-map/`](repo-map/) folder. Nothing else in this repo needs to be installed.

**On your own machine (recommended): a symlink.** One real copy (this repo), and a shortcut where the agent looks for skills:

```bash
ln -s /path/to/repo-map-skill/repo-map ~/.claude/skills/repo-map
```

- Claude Code reads `~/.claude/skills/`.
- Cursor reads its own folders (`~/.cursor/skills/`, `~/.agents/skills/`) and also `~/.claude/skills/`, so the same link serves both. If your Cursor does not show the skill, add a second link: `ln -s /path/to/repo-map-skill/repo-map ~/.cursor/skills/repo-map`.
- Changes you make in this repo are live at once. To uninstall, delete the link (`rm ~/.claude/skills/repo-map`); the repo is untouched.

Step by step on a Mac or Linux machine, in Terminal:

```bash
git clone https://github.com/sergiocortessat/repo-map-skill.git ~/Documents/repo-map-skill
```

```bash
mkdir -p ~/.claude/skills
```

```bash
ln -s ~/Documents/repo-map-skill/repo-map ~/.claude/skills/repo-map
```

Check it. A symlink shows an arrow to its target:

```bash
ls -l ~/.claude/skills/
```

```
repo-map -> /Users/you/Documents/repo-map-skill/repo-map
```

- `ln -s <real folder> <link>`: the first path is the real folder, the second is where the shortcut goes. Nothing may exist at the second path yet, or `ln` fails or puts the link inside that folder.
- Remove the link with `rm ~/.claude/skills/repo-map`, without a trailing `/` (`rm -r` with a slash could go through the link and delete the real files).
- Use `ln -s`, not Finder's "Make Alias". An alias only works in Finder, and agents and Terminal cannot follow it.

**Anywhere else (another machine, a single project, sharing): copy the folder.** For example, copy it to `~/.claude/skills/repo-map/`, `.cursor/skills/repo-map/` inside a project, or `.agents/skills/repo-map/`. The skill works out which folder it was loaded from, so any of these places works.

## Use

In the agent chat, inside the repo you want to understand:

- "Map this repo" / "Help me understand this codebase" → full map
- "Update the repo map" (when `.repo-map/` already exists) → maps only what changed since the last mapped commit

Then open `.repo-map/index.html` in a browser. Consider adding `.repo-map/` to that repo's `.gitignore`; the skill asks before doing it.

## This repository

```
repo-map/              the skill (the only part to install)
  SKILL.md             instructions the agent follows
  scripts/             survey.py (facts), render.py (validate + build the page), readers and checks
  assets/              template.html (the page), conventions.json (framework knowledge as data)
  references/          map schema, writing guide, ecosystem notes (read by the agent on demand)
AGENTS.md              how to work on the skill (start here if you are an agent)
CHANGELOG.md           what each round improved
docs/CONSTITUTION.md   the rules that do not change
docs/DECISIONS.md      why things are the way they are
docs/ROADMAP.md        what is open and what is next
docs/TESTING.md        how to check a change, and what good results look like
```

## License

[MIT](LICENSE)
