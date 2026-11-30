# AGENTS.md

Guidance for **Cursor Auto** (and other coding agents) in this repo. The
project is worked on from more than one machine (Windows 11, Debian Linux,
and Omarchy Linux). Sessions don't share history, so anything a future
session needs goes here, in commit messages, or in the private notes repo.

## Start of every session

1. `git fetch` and `git status`. Another machine may have pushed to `main`.
   If `main` moved, pull (or merge) before starting.
   If the branch has **diverged** from `origin` with dozens of commits on
   each side, this clone predates the 2026-09-28 history rewrite (see
   Decisions): re-clone instead of pulling or pushing.
2. Read the to-do list in the private notes repo,
   `evon-troy-codes/workstation-scanner-notes` (`TODO.md`). It is cloned
   next to this repo as `../workstation-scanner-notes`; if it isn't there,
   clone it, or read it with
   `gh api repos/evon-troy-codes/workstation-scanner-notes/contents/TODO.md -H "Accept: application/vnd.github.raw"`.
   Keep the to-do list there, not here: this repo is public.
3. When work from the list lands, update `TODO.md` in the notes repo and
   push it.

## What this is

Workstation Scanner is an Electron + React desktop app that reports real
local system facts (CPU, RAM, disk, OS, network, antivirus, audio, power)
and runs a Cloudflare speed test, on Windows, macOS and Linux. The README
covers running and installing; `app/INTEGRATION.md` covers the architecture.
The GitHub repo keeps its old name, `Workstation-Health-Dashboard`; the
`whd` prefixes and `WHD_REPORT_URL` stay so existing configuration keeps
working.

## Commands

| Task | Command |
| --- | --- |
| Unit tests (node:test, under a second) | `npm test` |
| Build the renderer | `npm run build` |
| Run the app | `npm start` |
| Launch smoke test | `npm run build` then `env -u ELECTRON_RUN_AS_NODE npx electron tools/smoke.js` |
| Installers for this OS | `npm run dist` |
| Postman checks (uses the network) | `npm run test:postman` |
| Deploy the report mailer | `cd server/report-mailer && npx wrangler deploy` (see its README) |

`npm run icons` rewrites `build/` and `app/renderer/assets/logo/`, and
`npm run screenshots` rewrites `docs/screenshots/`. Run them only on purpose.

## Machine setup

- **Node 24** (what CI uses). Where it comes from depends on the machine:
  - Debian: nvm, not on PATH in a non-interactive shell. Prefix commands
    with `. ~/.nvm/nvm.sh && ...`.
  - Omarchy (Arch, host `devops`): mise, already on PATH (Node 26 there,
    which passes the tests too). There is no `~/.nvm`; skip the prefix.
- **Fresh clone**: run `npm ci` at the root *and* in `server/report-mailer`.
  `npm test` runs the Worker's tests too, and they fail to load without its
  `@anthropic-ai/sdk`. The first `npm start` downloads Electron's binary
  (about 125 MB).
- **`ELECTRON_RUN_AS_NODE`**: Cursor/VS Code may set it to `1`, which makes
  Electron run as plain Node (`app` is undefined). Run every Electron
  command as `env -u ELECTRON_RUN_AS_NODE ...` (bash, including Git Bash on
  Windows), or `Remove-Item Env:ELECTRON_RUN_AS_NODE` first in PowerShell.
- **GitHub**: pushing and CI use the `gh` CLI. Then `gh auth login` once per
  machine.
- **Git identity**: `Evon Troy Alexander <evon.codes@gmail.com>`.

## Conventions

- **Tests** sit beside the code as `*.test.js`. Renderer ES modules are
  loaded in tests from a `data:` URL (see `speedtest.test.js`). Timing uses
  a fake clock (`t.mock.timers` for `setTimeout` and `Date`, with
  `performance.now` mocked), never wall-clock time. `fetch` is stubbed.
- **OS-specific detection** (PowerShell, `pactl`, `apt`, `/sys`, app
  bundles) keeps parsing in small exported pure functions, tested against
  sample output. That's how Windows/macOS code is tested on Linux, and the
  reverse.
- **The renderer reads `facts.*` directly**, so a renamed or missing field
  shows up as `undefined` on a card, not as an error. Contract tests at the
  bottom of `app/main/system-facts.test.js` list the fields the UI reads;
  update them with any change to the shape.
- **The app reports facts; it doesn't grade them.** When a value can't be
  known, show "Unknown" or "Installed", never a guess ("Active", "100%").
- **Commit messages** follow [Conventional Commits 1.0](https://www.conventionalcommits.org/)
  (adopted 2026-10-05):
  - Subject: `type(scope): summary`. Imperative, lower case, no full stop,
    ≤50 characters where possible, never over 72.
  - Types: `feat`, `fix`, `perf`, `refactor`, `test`, `docs`, `build`,
    `ci`, `chore`. Use `!` or a `BREAKING CHANGE:` footer when needed.
  - Scope: area touched (`system`, `network`, `overview`, `share`,
    `report`, `explain`, `worker`, `build`, `deps`), or omit when broad.
  - Body after a blank line, wrapped at 72: what was wrong, why the change
    fixes it, what was verified (and what couldn't be on this machine).
  - One logical change per commit. No `wip`/`tmp` on `main`. Rebase feature
    branches instead of merging other feature branches into them.
  - PR titles use the same format.
- **Work on a branch**; merge to `main` once checked. Push to `main` runs
  CI on all three OSes and builds installers. PRs run CI without packaging;
  **Actions → CI → Run workflow** packages any branch.
- **Stacked PRs**: before merging the bottom one, retarget the one above
  with `gh pr edit <n> --base main`. Deleting a PR's base branch closes PRs
  stacked on it.

## Decisions already made

Do not re-litigate these unless the owner asks.

- **Logo**: monitor with two lines of text on the `#7d6bee` tile, from
  `tools/make-icons.js` / `assets/logo/logo-mark.svg`.
- **History rewrite 2026-09-28**: old brand/logo removed with
  `git filter-repo`. Pre-rewrite clones must not be pushed from — re-clone
  or reset to `origin/<branch>`.
- **IPC sender check** (`main.js`): identify the app window by webContents
  id, not URL string compare (Chromium re-encodes `file:` URLs). Load via
  `pathToFileURL(index.html)`, not `loadFile`.
- **Reports** are built in main from main's last scan (`buildReport`). Only
  speed-test numbers come from the renderer. MAC and Wi-Fi name stay out.
- **Share, don't server-email**: `mailto:` / save HTML / copy text in
  `app/main/share.js`. App sends nothing. Worker's `POST /` is 410
  `email-removed`; only `/explain` remains. Don't revive the mail relay.
- **AI "Explain my results"**: Worker `POST /explain`; allow-list payload
  via `buildAiScan`; Anthropic key is a Worker secret only; rate limits +
  Durable Object budget; free Workers AI fallback when paid budget is spent.
  Opt-in per click; label the answer as AI; plain-words privacy copy (no
  raw JSON in the dialog).
- **No persistent PowerShell** (`si.powerShellStart()` hung on CI). Don't
  adopt it.
- **CI Linux** pinned to `ubuntu-24.04`; `ubuntu-26.04` allowed to fail
  until it passes.
- **Packaging self-test**: fuses block harness injection; use
  `WHD_SELFTEST_FILE` + `tools/check-selftest.js`. Flip fuses in
  `tools/after-pack.js` before macOS ad-hoc signing — not via
  electron-builder's `electronFuses`. Never ship `--no-sandbox`.
- **Linux AV**: `null` when none installed (hide card). Windows/macOS always
  report a reading; Mac with no third-party product → XProtect.
- **Firewall card**: always shown on every OS; Linux reports services, never
  "No firewall"; neutral styling.
- **Snap and Flatpak updates** counted in `os.appUpdates`.
- **No Power card on desktop** (no battery); Firewall tile takes the slot.
  Reports/AI still say no battery.
- **Installer checksums**: `dist/SHA256SUMS-<OS>.txt` per packaging run.
- **Managed settings** in admin-only OS locations only (not `%ProgramData%`).
  Renderer never gets enrollment key or device token.
- **Installers are unsigned**; README walks users past SmartScreen /
  Gatekeeper / AppImage permissions.

## Subagents

Cursor Task subagents for this repo (see `.claude/agents/` for the detailed
prompts until they are migrated):

- **project-manager**: read-only review, roadmap, ship verdicts. No edits.
- **qa-engineer**: runs tests, build, and real app; may write `*.test.js`
  only; never changes app code or commits.

Use them when the task matches; don't invent parallel copies of the same
role in-chat.

## What Auto should not do by default

- Commit or push unless the user asks.
- Run `npm run icons` or `npm run screenshots` unless that is the task.
- Point `WHD_REPORT_URL` at a real Explain endpoint (it spends money); use
  an unreachable URL such as `https://127.0.0.1:9/` when testing.
- Grade facts or invent "Active" / "100%" when the reading is unknown.
- Revive server-side report email.
