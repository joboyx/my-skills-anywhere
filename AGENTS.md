# AGENTS.md

`my-skills-anywhere` is a Claude Code mod. When the person types `/` in the middle of a message, it adds their own skills and commands to the prompt typeahead. When the `/` token is the whole input it does nothing, because the native slash menu works there. A `/` token at the start of a prompt that already holds other text gets the menu too.
The plugin lives at the repo root. User docs are in `README.md`.

## Layout

| Path                              | Content                                                             |
| --------------------------------- | ------------------------------------------------------------------- |
| `.claude-plugin/plugin.json`      | Plugin manifest: name, `version`, listing fields                    |
| `.claude-plugin/marketplace.json` | Marketplace `my-skills-anywhere` with one plugin, `source: "./"`    |
| `.claude-plugin/icon.png`         | Listing icon, rendered from `docs/images/icon.svg`                  |
| `.claude-plugin/types/`           | Mod API types that Claude Code generates; git-ignored (see below)   |
| `hooks/hooks.json`                | Hook module list                                                    |
| `hooks/register.ts`               | `rankSkills` (pure ranking) and the `prompt.autocomplete` hook      |
| `tests/register.test.ts`          | Unit tests                                                          |
| `docs/images/`                    | Icon source and the README screenshot                               |
| `.agents/skills/`                 | Repo skill `myskillsanywhere-verify` (`.claude/skills` links here)  |
| `scripts/check.sh`                | The gate: release chain tests, unit tests and both manifest checks  |
| `scripts/tag-release.sh`          | Release script that CI runs: next free version, `chore(release)` commit and tag, local only |
| `scripts/release.test.sh`         | Tests of the tag script (temp bare origin) and guards on the workflow files |
| `.github/workflows/ci.yml`        | CI on every PR and `main` push: `check` (the gate), then `release-gate` and `release` on `main` |
| `.github/workflows/release.yml`   | Called by `ci.yml` only (`workflow_call`): tag, check, push, publish the GitHub Release |
| `.github/actions/setup-claude/`   | Installs the latest Claude Code CLI for the gate in CI              |

Claude Code writes `.claude-plugin/types/` beside the mod when it loads the mod from this folder, and writes it again after a Claude Code update. The folder's own `.gitignore` keeps it out of git. The first line of `claude-code/index.d.ts` names the Claude Code version that wrote it. A fresh clone gets the folder on the first load, such as `claude --plugin-dir .`. Do not edit it.

## Commands

Run from the repo root.

| Task                         | Command                                                  |
| ---------------------------- | -------------------------------------------------------- |
| Full gate (all four checks)  | `bash scripts/check.sh`                                  |
| Release chain tests          | `bash scripts/release.test.sh`                           |
| Unit tests                   | `claude plugin test .`                                   |
| Manifest and layout check    | `claude plugin validate . --strict`                      |
| Plugin directory check       | `claude plugin validate . --profile directory`           |
| Type check                   | `npx -y -p typescript tsc -p .` (needs `.claude-plugin/types/`) |
| Load this copy for a session | `claude --plugin-dir .`                                  |

After a code change in a running session, run `/reload-plugins`, or restart `claude`.

## Release

A merge to `main` is a release; nobody tags or publishes by hand. When the `check` job passes on a `main` push and that commit is still the tip of `main`, CI runs `scripts/tag-release.sh`: it bumps the patch of `version` in `.claude-plugin/plugin.json` past every taken tag, commits `chore(release): vX.Y.Z` as `github-actions[bot]` and makes the annotated tag `my-skills-anywhere--vX.Y.Z` (the `claude plugin tag` format), in the runner's checkout only. `release.yml` then runs the gate on that commit, pushes `main` and the tag in one atomic push, and publishes the GitHub Release with the commit list since the previous tag.

- For new behaviour with the old kept, raise the minor version in `plugin.json` in the pull request; for a removed or changed command, env var or behaviour, raise the major. CI releases that version when its tag is free.
- `main` has no ruleset, so the release job pushes with `GITHUB_TOKEN`. A push made with `GITHUB_TOKEN` starts no workflow, so the release commit does not release again.
- Never add a push or tag trigger to `release.yml`, keep every check job in the `needs` of `release-gate`, and keep the one atomic push between the check and the publish: `scripts/release.test.sh` fails otherwise.

## Behaviour

- The hook matches a token that starts with `/`. When only whitespace comes before and after the token (the token is the whole input), it returns `next(e)` unchanged, because the native menu handles it. A `/` token at the start of a prompt that already holds other text gets the rows too.
- It lists commands from `$.command.list()` with `source === 'user'`: skills and commands from `~/.claude/skills`, `~/.claude/commands` and the project's `.claude/skills`.
- Rank: fuzzy match on the name: the query letters appear in order (case-insensitive), and other letters can come between them. A name that starts with the query ranks highest. Letters at a name-part start (after `-`, `_`, `:`, `/`, `.` or a space) and runs of letters rank higher, so `/hellowo` finds `my-hello-world`. Ties sort by shorter name, then by name. Descriptions match as plain text and rank after every name match. At most `MAX_ROWS` (8) rows.
- Each row is `{ text: '/<name> ', label: '/<name>', description }`. The rows go after the rows of other plugins.
- Plugin skills are left out: `source: 'plugin'` holds both plugin skills and plugin commands, and a plugin command does nothing in the middle of a message.

## Rules

- Use made-up generic names only in examples, tests and docs: `release-notes`, `meeting-notes`, `design-discuss`, `code-review`. Never paste real skill lists or real project names.
- Keep the plugin free of one person's or one team's conventions.
- Ranking logic stays a pure function (`rankSkills`) with unit tests. The hook holds only the wiring to Claude Code.
- Every exported function, type and constant has a JSDoc block.

## Definition of done

A change is done when:

- `bash scripts/check.sh` passes.
- New ranking logic in `rankSkills` has unit tests.
- A behaviour change passes the repo skill `myskillsanywhere-verify`.
- CI is green on the pull request.
- The pull request into `main` is merged with a merge commit. The merge is the release: the `release` job of that `main` run publishes `my-skills-anywhere--vX.Y.Z`; nobody tags by hand.

## Skills

- `myskillsanywhere-verify` (`.agents/skills/myskillsanywhere-verify/SKILL.md`): drive a real session with this copy loaded and capture proof per scenario. Run it after a behaviour change, before the merge.
