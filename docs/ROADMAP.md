# Roadmap

What is open, roughly in priority order. When you finish an item, remove it here and add it to `CHANGELOG.md`. When you find a new gap, add it here with what you saw.

## Next

- **Explain my changes: more checks.** A deleted or renamed file that other files still import (the survey does not record missing Python imports); a changed function whose signature changed (compare old and new signature, flag callers); a migration that drops a column the code still reads. Each needs a lead that stays quiet when nothing is wrong.
- **Explain my changes: more from a PR.** Read the linked issue and review comments (`--pr` reads the title, description and checks today); test a rebase merge with several commits (it should work, but was not tested); make the throwaway clone a script step (`--pr N --copy`) instead of a rule the agent follows.
- **Explain my changes: reuse a full map.** When `.repo-map/map.json` exists, reuse its layer names and glossary terms, and link a changed file to the flow it sits in.
- **Look at `change.html` in a real browser.** It was checked with a DOM stand-in in Node (no runtime errors, correct sections and text), not yet by eye.

- **Check the "Other flows" table in a browser.** It was added in 0.5 and passed `node --check`, but nobody has looked at it on screen yet.
- **Check `<skill-dir>` detection in Cursor.** Claude Code reports the skill's base folder; confirm what Cursor tells the agent, and that the fallback list finds the skill.
- **Automated tests for the scripts.** Small fixture repos (Python, Express, Next.js + SQL migrations) under `tests/fixtures/`, plus standard-library `unittest` cases that check the survey's key outputs: entry points, routes with full paths, auth results, schema tables, installed versions. Today testing is manual, on private repos (see `TESTING.md`).

## Checks

- **A guard inside `try` with a catch-all error mapper.** Seen in testing: `requireUser()` (which redirects by throwing) was called inside `try`, and the `catch` turned every `Error` into a message, so the redirect was swallowed. Detect "guard call inside a try whose catch returns `error.message`" and flag it as a lead.
- **Page routes.** Auth is checked for actions, API routes and code-declared routes, not for pages (which are often guarded by a layout or middleware). Consider checking layouts.
- **Guards applied by name patterns the matcher doesn't know.** Let a repo add guard names (e.g. a section in the map, or a `--guards` option) without editing `conventions.json`.
- **More expectations**, each with a cited source. Candidates: Drizzle (`drizzle-kit` without a `drizzle.config`), Next.js i18n libraries without their request config. Do not add one without checking the library's docs.

## Readers

- **SQL:** schema-qualified names are collapsed (`auth.users` and `public.users` become one `users`). Views, function bodies and `do $$` blocks are not read; unknown statements are only counted.
- **Lockfiles:** `bun.lockb` (binary) is not read. For npm and yarn workspaces, a package's version is taken from the root when it is hoisted, which may differ from a workspace-local one.
- **JS/TS:** a text reader. Decorator-heavy code (NestJS) and unusual export forms may be missed; Universal Ctags fills some gaps.

## Output

- **Size of `survey.json`** on big repos (about 1 MB for ~300 files). Consider leaving out the `tree` and trimming `index` entries for non-code files.
- **Publishing a map** as a shareable page (optional; the skill offers it once today).
