# claude-hook-kit

Claude Hook Kit gives Claude Code users thirteen per-project hooks that guard against stalls, drift and unsupported claims. [A Fork Commons project](https://forkcommons.org/projects/claude-hook-kit.html).

Manual: [docs/MANUAL.md](docs/MANUAL.md) · Landing page: [docs/index.html](docs/index.html)

Thirteen Claude Code hooks, made per-project: six ported from the hooks Scott ran before the kit, plus `double-check` (added Oct 14, 2026), the two agent-build gates `read-ledger-gate` and `measure-gate` (added Oct 15, 2026), and four ports from the wider guardrail family, `citation-gate`, `sprint-gate`, `command-gate` and `ran-before-done` (added Oct 17, 2026). `node doctor.mjs` checks that the install is live.

The hooks Scott runs today live in `~/.claude/settings.json`, so they fire in **every** project.
Several of them are wired to one project: the rules injector reads one fixed `RULES.md`, the
watchdog hooks read one fixed `runs` folder, and the guards match TownReporter commands, paths
and port 5433 by name. This kit keeps the same behavior but moves every project-specific value
into a small config file, so a hook is active only where a project asks for it.

Read `reference/` for the originals this was ported from: the six TownReporter hooks, `audit-citation-gate.ps1`, AntiStallClaude's `antistall-gate.py` + `antistall.py`, hardgate's `gate.py` + `commit-size-gate.py`, dev-rigor-stack's `dev-rigor-ground.js`, and fleet-smoke's `hook_liveness.py`. They are the spec.

## How a hook finds its project

Every hook reads the JSON Claude Code sends on stdin, takes `cwd` from it, and walks **up** the
folder tree to the nearest `.claude/hook-kit.json`. The nearest one wins.

- **No config file anywhere up the tree → the hook does nothing** (exit 0, no output).
- **`"enabled": false` at the top of a config → the whole kit is off for that folder tree.**
- **A hook with no section in the config → that one hook is off.**
- A relative path inside a config is relative to the project folder: the folder that holds `.claude/`.

So the kit is off everywhere by default. Nothing runs until a project opts in.

## The hooks

| Script | Event | What it does |
| --- | --- | --- |
| `hooks/inject-rules.mjs` | SessionStart, UserPromptSubmit | Adds a rules file to every prompt as context. |
| `hooks/deploy-gate.mjs` | PreToolUse Bash/PowerShell | Blocks a production deploy until a complete gate file exists for the exact commit. |
| `hooks/walk-brief-guard.mjs` | PreToolUse Write/Edit/Bash/PowerShell | Blocks a walk brief that bans publishing or is missing its required lines and sections. |
| `hooks/read-ledger-gate.mjs` | PreToolUse Write/Edit/Bash/PowerShell | Blocks any write to a code file until `.claude/READ-LEDGER.md` lists the upstream files that were read, with true line counts. |
| `hooks/db-write-guard.mjs` | PreToolUse Bash/PowerShell | Keeps a live database read-only: reads pass, writes need a fresh go file. |
| `hooks/command-gate.mjs` | PreToolUse Bash/PowerShell | Blocks forbidden shell verbs even behind `sudo`, a path prefix, a pipeline or `sh -c`. Default rules: never kill a process by name or pattern. Optional commit-size gate. |
| `hooks/ran-before-done.mjs` | PostToolUse + Stop | Records edits to runnable files and tool calls that ran anything; blocks the stop once if code was edited and nothing ever ran. |
| `hooks/no-idle.mjs` | Stop | Won't let a turn end with finished-but-unhandled workers, a stalled worker, or a running worker and no waiter. |
| `hooks/double-check.mjs` | Stop | Blocks the first stop of every turn with a check-it-twice list; the second stop goes through, so it never loops. |
| `hooks/measure-gate.mjs` | Stop | Won't let a turn end while the newest code file is newer than the newest measurement receipt. Gives up after `maxBlocks`, with a note. |
| `hooks/citation-gate.mjs` | Stop, SubagentStop | An audit, review or handoff document written this session may not end the turn until every `VERIFIED: claim \| path:line` names a real file, a real line, and a file the transcript shows a tool call actually read. `UNVERIFIED:` is always accepted. |
| `hooks/sprint-gate.mjs` | Stop (+ CLI) | While a sprint is armed, the agent cannot end the turn; only a human with the release passphrase can disarm. Pauses (never disarms) at a block cap. |
| `hooks/wake.mjs` | Stop (asyncRewake) | Sleeps, then exits 2 so Claude wakes up with a worker status report. |

## Config keys

One example per key. Full working files are in `examples/`.

### `inject-rules`

```json
"inject-rules": {
  "rulesFile": ".claude/RULES.md",
  "heading": "PROJECT RULES (obey every line, no exceptions):"
}
```

- `rulesFile` — the rules text. If it is missing, nothing is injected.
- `heading` — the line put in front of the text.

### `deploy-gate`

```json
"deploy-gate": {
  "commandPattern": "deploy-production[.]ps1|promote[.]ps1",
  "skipPatterns": ["<<|Set-Content|Add-Content|Out-File|\\becho\\b|Select-String", "-Rollback\\b|\\brollback\\b|-WhatIf\\b"],
  "repoDir": "C:/dev/mysite",
  "shaFrom": "origin/main",
  "gatesDir": "C:/dev/notes/gates",
  "requiredKeys": [
    { "key": "devServerRun", "test": "length", "min": 8, "message": "devServerRun: what ran on :3100 and the result" },
    { "key": "ci", "test": "ieq", "expected": "PASS", "message": "ci must be \"PASS\"" }
  ],
  "mustEqual": [
    { "key": "testServerCommit", "other": "commit", "message": "testServerCommit must equal the sha" }
  ],
  "reportKey": "publishWalkReport",
  "reportMustContain": "^PUBLISH-WALK:\\s*PASS\\s*$",
  "findingsFile": "C:/dev/notes/OPEN-FINDINGS.md",
  "openPattern": "^\\|\\s*([A-Z][A-Z0-9-]*\\d)\\s*\\|\\s*OPEN\\b[^|]*\\|\\s*([^|]*)\\|"
}
```

- `commandPattern` — regex string for a deploy command. No match, the hook stays out of the way.
- `skipPatterns` — regex strings; a match means this is a note, a rollback, or a read-only call, not a deploy.
- `repoDir` — the git repo the commit comes from.
- `shaFrom` — `"origin/main"` (fetch `origin`, then read `origin/main`, the same method as today) or `"HEAD"`.
- `gatesDir` — folder of `<sha>.json` gate files.
- `requiredKeys` — field checks on the gate file. `test` is one of `truthy` (the default), `eq`, `neq`, `ieq`, `length` (with `min`), `match` (with `pattern`). `message` is what the block says.
- `mustEqual` — this key must equal another key, e.g. the Test server ran the same build.
- `reportKey` — the gate field holding the path to a walk report.
- `reportMustContain` — regex string that report must match.
- `findingsFile` / `openPattern` — optional findings list; a row still `OPEN` blocks the deploy.
- `textOnly` — optional smaller rule set for a text-only push. Set `textOnlyKey` if the flag is named something else.
- `skillName`, `label`, `pathLine`, `nextStep` — the project's own words in the block message.

### `walk-brief-guard`

```json
"walk-brief-guard": {
  "pathPattern": "briefs[\\\\/]+walk-[^\\\\/\\s\"']+\\.md",
  "heredocPattern": "<<",
  "bannedPatterns": [{ "pattern": "do not publish", "message": "it bans publishing." }],
  "requiredLines": [{ "pattern": "PUBLISH-WALK", "onlyFullBody": true, "message": "no closing line." }],
  "requiredSections": [{ "pattern": "^EVERY DOOR:", "onlyFullBody": true, "message": "no EVERY DOOR: section." }]
}
```

- `pathPattern` — regex string matching a walk brief path. Matched against the file path for Write/Edit, and against the command text for shell writes.
- `heredocPattern` — regex string that marks a shell command as writing a whole file, so its body can be checked.
- `bannedPatterns` — regex strings that block, each with its own `message`.
- `requiredLines` — regex strings the text must contain.
- `requiredSections` — the same, checked line by line, for things like a heading.
- `onlyFullBody` — check this one only when the whole file body is visible (a Write or a heredoc), never on a small Edit.
- `skillName`, `footer` — the project's own words in the block message.

### `db-write-guard`

```json
"db-write-guard": {
  "port": 5433,
  "databases": ["townreporter"],
  "okFile": "C:/dev/notes/live-db-write-ok.txt",
  "okMinutes": 30
}
```

- `port` — the live database's port. A different port is left alone.
- `databases` — names that mean "the live one". A test or dev database on the same port is left alone. No database named at all counts as aimed at the live one.
- `okFile` — a file whose modification time is the go-ahead. Missing or older than `okMinutes` means no go.
- `okMinutes` — how long a go lasts.
- `ownerName` — the owner's name in the go line of the block message, e.g. `"Scott"`. Default: `the owner`.
- `clientPattern`, `writePattern`, `filePattern`, `restorePattern`, `skipPattern`, `sqlArgPattern`, `portPattern` — optional overrides for the matching rules; the defaults match the current hook.
- `skillName`, `label`, `explanation` — the project's own words in the block message.

### `read-ledger-gate`

Scott, Oct 15 2026, after Siftwing: three agents in a row were told "read the upstream repos
first" and none did. The rule lived in a prompt. This hook makes it a gate.

```json
"read-ledger-gate": {
  "ledgerFile": ".claude/READ-LEDGER.md",
  "upstreamRoots": ["C:/Users/me/upstream/wagalo", "C:/Users/me/upstream/wigolo"],
  "mustMention": ["wagalo", "wigolo"],
  "minEntries": 10,
  "minLines": 2000,
  "label": "mysite"
}
```

- A `Write` or `Edit` to a code file, or a shell command that writes one (`>`, heredoc, `Set-Content`,
  `cp`, `git apply` ...), is blocked until the ledger passes. Docs, `.md`, `.txt`, `.json`, and anything
  under `.claude/` are never gated.
- `ledgerFile` - the ledger. One row per file read: `- <path> - <lines> lines`. A table row
  `| path | 312 |` or `path, 312` also works. Default `.claude/READ-LEDGER.md`.
- `upstreamRoots` - folders a relative row path is looked up in. Default: the project folder.
- `requireExisting` (default true) - every row must name a real file. `verifyLines` (default
  true) - the stated count must equal the file's real line count. A made-up row or a wrong count
  blocks, and the message names the row.
- `minEntries` (default 1), `minLines` (default 0) - how much must be read before code is written.
- `mustMention` - words that must appear in some row path, one per upstream project.
- `codePattern`, `exemptPattern`, `shellWritePattern`, `rowPattern` - regex overrides; the
  defaults are in the hook's header comment.
- `label`, `skillName`, `nextStep` - the project's own words in the block message.

### `measure-gate`

Scott, Oct 15 2026: "every step ends with a number you can read yourself." A turn may not end as
done while code is newer than the newest measurement receipt.

```json
"measure-gate": {
  "receiptDir": "work/receipts",
  "receiptPattern": "^receipt-.*\\.json$",
  "requireMatch": "\"found\":\\s*\\d+",
  "codeDirs": ["apps", "packages"],
  "measureCommand": "node work/measure/run.mjs",
  "maxBlocks": 3,
  "label": "mysite"
}
```

- `receiptFile`, or `receiptDir` + `receiptPattern` - where receipts live; the newest one counts.
  No location set means the hook is off.
- `requireMatch` - a regex the newest receipt must contain, so an empty file is not a receipt.
- `codeDirs` (default: the project folder), `codePattern`, `ignorePattern` (default skips
  `.git`, `node_modules`, `vendor`, `third-party`, `.claude`, `dist`, `build`), `maxDepth` (8).
- `maxBlocks` (default 3) - a Stop hook that blocks forever would burn tokens forever. After this
  many blocks in one turn it lets the turn end and prints a note that the receipt is still stale.
  The turn is identified by the last real user message in the transcript.
- `measureCommand` - shown in the message so the agent knows what to run.
- `label`, `hookName` - the project's own words in the block message.

### `citation-gate`

Port of `~/.claude/hooks/audit-citation-gate.ps1` (Aug 27, 2026). Scott, Oct 17: "the '7 of 28'
failure, solved in August and never registered."

```json
"citation-gate": {
  "docPattern": "audit|verdict|review|handoff|evidence|assessment|findings",
  "label": "mysite"
}
```

- Governed documents are `.md` files this session wrote (Write/Edit/NotebookEdit in the transcript)
  whose name matches `docPattern` and which sit under the project folder (`scope: "project"`, the
  default; `"session"` reaches every folder). Anything under a `memory/` folder is skipped
  (`excludePattern`). On `SubagentStop` the subagent's own transcript is read.
- Each governed document must have a `## Verification ledger` heading (`ledgerHeading`). Each
  `VERIFIED: <claim> | <path>:<line>` row must name a file that exists (as written, or relative to the
  document's folder, the cwd, or the project), a line inside it, and a path some tool call in the
  transcript read. Otherwise the row must be `UNVERIFIED: <claim> - not checked`.
- A document that states a verdict (PASS, FAIL, APPROVE, VERDICT, "I recommend") with an empty
  ledger blocks. Fenced code blocks are stripped before checking, so a format example is not a claim.
- Fails open only when there is no transcript. Never for a failed citation.
- If the original PowerShell hook is still registered globally in `settings.json`, this per-project
  hook duplicates it; register one or the other.

### `sprint-gate`

Port of `scottconverse/AntiStallClaude` v0.3.2. The agent can arm a sprint and can never disarm it.

```json
"sprint-gate": {
  "gateDir": ".claude/sprint",
  "cap": 25,
  "label": "mysite"
}
```

- Hook: while `<gateDir>/gate-<session>.json` (or an unowned `gate.json`) is armed, every Stop is
  blocked with a "keep working" message. A per-session counter climbs; at `cap` the hook **pauses**
  (allows that one stop, toasts the human, resets the counter) and the gate stays armed. A corrupt
  or unreadable counter also pauses. Nothing here ever clears the gate.
- `honorStopHookActive` (default false): the original ignores `stop_hook_active` on purpose; the cap
  is the only brake. Set true to let a continuation through.
- CLI, from the project folder (`node ~/.claude/hook-kit/hooks/sprint-gate.mjs <command>`):
  `set-release-secret` (human, once; PBKDF2-SHA256, 240k iterations, user-level file),
  `arm "<goal>"` (refused until a secret exists), `status`, `request "<why>"` (notifies, does not
  disarm), `release [--all]` (masked Windows password box; the agent can open it, not fill it).
  `done`, `disarm`, `off` do not exist and exit 7.
- `secretFile` default: `~/.claude/antistall-release.hash` if it exists (the original's file, same
  record format), else `~/.claude/sprint-release.hash`. `SPRINT_RELEASE` / `ANTISTALL_RELEASE` env
  bypasses the dialog for non-interactive human use.

### `command-gate`

Port of two pieces of `scottconverse/hardgate`: the tokenizer and nested-shell walk from its `gate.py`
template, and `commit-size-gate.py`. Scott, Oct 12, 2026: a `Stop-Process` filter on a command-line
pattern killed 31 node services. The default rule set is that rule.

```json
"command-gate": {
  "label": "mysite",
  "commitSize": { "maxLines": 800 }
}
```

- Default `forbidden` rules: `pkill -f`, `pgrep -f`, `killall`, `taskkill /IM` or `/FI`, `Stop-Process -Name`
  (and `kill`/`spps` aliases), `Get-Process ... | Stop-Process`, `Where-Object ... | Stop-Process`. Killing one
  PID (`kill 4242`, `taskkill /PID`, `Stop-Process -Id`) passes.
- A rule is `{ "verbs": [...], "flags": [...], "message": "..." }` (verb matches after stripping `sudo`, `env`,
  `KEY=value` and path prefixes; flags, when given, must appear) or `{ "pattern": "<regex>", "message": "..." }`
  on the whole command. Setting `forbidden` replaces the defaults; `[]` turns verb rules off.
- Pipelines are split on `;`, `|`, `&&`, `||` outside quotes. A `sh -c "<string>"` argument is walked as a
  command string, down to `maxShellDepth` (2); deeper, or unparseable inside `-c`, fails closed. An
  unparseable outer command fails open, as the original (the shell would reject it anyway).
- `blockInlineCode: true` also blocks `python -c`, `node -e`, `perl -e`, `ruby -e`, `php -r`, `deno eval`
  outright, as the hardgate original did.
- `commitSize` (absent = off): `git commit -m "<msg>"` is blocked when the staged diff, from
  `git diff --cached --numstat` in the event's `cwd`, exceeds `maxLines` and the message carries no literal
  tag matching `tagPattern` (default `[MVP]`, `[LARGE-CHANGE]`, `[REFACTOR]`, `[INITIAL]`, `[MERGE]`,
  `[REVERT]`, `[SCOPE-EXPANSION: <reason>]`). `--amend`, `-F` and editor commits are not parseable here and pass.
- Human override: touch `overrideFile` (default `.claude/command-gate-override`); the next gated command
  within `overrideSeconds` (60) runs once and the marker is deleted. A stale marker is deleted and grants nothing.

### `ran-before-done`

Port of `plugin/hooks/dev-rigor-ground.js` from `scottconverse/dev-rigor-stack`. You edited runnable code
and never ran anything.

```json
"ran-before-done": {
  "stateDir": ".claude/state",
  "label": "mysite"
}
```

- PostToolUse on `Write|Edit|MultiEdit|NotebookEdit|Bash|PowerShell`: an edit to a file matching
  `runnablePattern` (source and view extensions by default) appends `E<ext>` to a per-session ledger
  `<stateDir>/ran-<session id>.log`; any other tool that reached the hook appends `X`. The matcher decides
  what counts as execution, not a list inside the hook.
- Stop: if the ledger has edits and zero `X`, block once (exit 2) and record `B`. The next stop passes. A
  continuation stop (`stop_hook_active`) passes. No `session_id` in the event: record nothing, block nothing.
- Deliberate floor: it catches the case where nothing ever ran. `measure-gate` covers "is the receipt fresh".

### `no-idle`

```json
"no-idle": {
  "runsDir": "C:/dev/notes/runs",
  "logNames": ["run.jsonl"],
  "quietMinutes": 15,
  "handledFile": "handled.txt",
  "waiterHeartbeat": "C:/dev/notes/runs/.waiter-heartbeat",
  "waiterFreshMinutes": 3
}
```

- `runsDir` — the folder of worker folders. Missing folder means nothing to check.
- `logNames` — log file names, tried in order; the first one that exists is the worker's log. Default: `run.jsonl`, then `stream.jsonl`. (The original TownReporter hook read only `run.jsonl`; its example config sets that.)
- `quietMinutes` — a running worker whose log has been quiet this long counts as stuck.
- `handledFile` / `finishedFile` — the marker file names inside each worker folder.
- `lookbackHours` — ignore workers whose log is older than this. Default 48.
- `waiterHeartbeat` / `waiterFreshMinutes` — the file a live waiter keeps touching. If no waiter is alive while workers run, the turn is blocked.
- `waiterCheck` / `waiterCheckArgs` — optional alternative: a command that exits 0 when a waiter is alive. It is spawned directly, with no shell, so it fails closed if it cannot run.
- `handledHint`, `stuckHint`, `waiterHint`, `header`, `hookName` — the project's own words in the block message.

### `wake`

```json
"wake": {
  "minutes": 20,
  "runsDir": "C:/dev/notes/runs",
  "logNames": ["run.jsonl", "stream.jsonl"],
  "label": "mysite"
}
```

- `minutes` — how long to sleep before waking Claude.
- `runsDir` — the same worker folder the no-idle hook reads.
- `logNames` — as in no-idle; the default is also `run.jsonl`, then `stream.jsonl`, matching the original wake hook.
- `lockFile` — only one sleeper at a time. Default `.rewake-lock.json` inside `runsDir`.
- `minutesFile` — a file holding a seconds value that overrides `minutes`, useful for tests. Default `.rewake-seconds` inside `runsDir`.
- `quietMinutes`, `handledFile`, `finishedFile`, `lookbackHours` — as in no-idle.
- `timeZone`, `timeZoneName`, `label`, `hookName`, `footer` — the project's own words in the wake message.
- `tokenModule` — optional path to a module exporting `tokenInfo(name)` and `tokenLine(info)`, for a per-worker token line.

### `double-check`

Scott, Oct 14 2026: "Check everything twice, read everything, do not skim, check the code."

```json
"double-check": {
  "quote": "Owner: \"Check everything twice, read everything, do not skim, check the code.\"",
  "label": "mysite"
}
```

- The first time a turn tries to end, the hook exits 2 with a checklist, so Claude makes one more pass. Claude Code marks the next stop with `stop_hook_active`, and the hook lets that one end the turn.
- `quote` — the owner's own words, shown above the list (optional).
- `checklist` — your own list of lines; the default is: re-read every changed file end to end, read the code each claim depends on, read every diff and output in full, name the proof for each fact, re-run the narrowest check, then start the reply with "Checked twice:".
- `minToolCalls` — only ask after a turn with at least this many tool calls (default 0 = every turn). If the transcript cannot be read, it asks anyway.
- `label` — the project name in the message.

## Turning the kit on or off

**On, for one project.** Put a `.claude/hook-kit.json` in the project's root. Start from
`examples/minimal.hook-kit.json`. Only the hooks you write a section for will run.

**Off, for one folder tree.**

```json
{ "enabled": false }
```

**Off, for one hook.** Delete that hook's section, or set `"enabled": false` inside it.

**Background runs skip the Stop hooks.** A `claude -p` run started by a script (a worker, a test
run) has `CLAUDE_CODE_SESSION_ATTENDED=0`. In that run every `Stop` and `SubagentStop` hook does
nothing, so a check-it-twice or no-idle hook cannot hold a headless run that has no person to answer
it. The tool gates (`PreToolUse`, `PostToolUse`) still run. A session where the variable is `1` or
not set keeps every hook. Added Oct 18, 2026: the Stop hooks blocked a `claude -p` run 9 times, and
Claude Code ended it with no answer.

**Off everywhere.** Remove the `hooks` block from `~/.claude/settings.json`. With no hook
registered nothing runs, and `reference/` still holds the originals.

## Install on a new machine

Node 18 or newer, and no npm packages — the installers use only Node's built-ins.

```
git clone <this repo> claude-hook-kit
cd claude-hook-kit
node install.mjs
```

That is the whole install. It:

1. Copies `hooks/` and `lib/` into `<settings folder>/hook-kit/`, so the clone can be moved or
   deleted afterward.
2. Merges the kit's hook entries into `<settings folder>/settings.json` — creating the file if
   it is missing — with the same events, matchers, timeouts and `asyncRewake` flag as the rest
   of this README describes. Every other hook and every other setting in that file is left
   alone.
3. Writes a backup first: `settings.json.bak-hookkit-<yyyyMMdd-HHmmss>` beside the settings
   file. It prints the path it used.

Re-running it is safe: it replaces its own entries rather than adding them again, so there are
never duplicates. It also recognizes entries left by an older local clone
(`claude-hook-kit/hooks/`) and replaces those.

The **settings folder** is, in order of precedence: `--config-dir <dir>`, the
`CLAUDE_CONFIG_DIR` environment variable, then `<home>/.claude`. On Windows that last one is
`%USERPROFILE%\.claude`.

```
node install.mjs --dry-run      # print the settings it would write, change nothing
node install.mjs --config-dir "D:/claude-config"
```

Then give a project its config:

```
node init-project.mjs <projectDir>                    # writes <projectDir>/.claude/hook-kit.json
node init-project.mjs <projectDir> --example townreporter
```

It copies one of the files in `examples/`, and refuses to overwrite an existing config unless
you pass `--force`.

### Check the install

```
node doctor.mjs
node doctor.mjs --project <folder>
node ~/.claude/hook-kit/doctor.mjs --project .   # installed copy, no repo needed
```

Port of fleet-smoke's hook-liveness check. Read-only. It fails loudly on `"disableAllHooks": true`, the one
settings line that switches off every hook on the machine (it was on for two days in Oct 2026 before anyone
noticed; the fix for one noisy hook is `"<hook>": { "enabled": false }` in that project's config). It parses `settings.json`, checks that every registered
hook command (kit or not) points at a file that exists, that every kit hook is registered under its event,
and runs each installed kit hook once with a no-config event in an empty temp folder, expecting exit 0 and
silence. With `--project` it also parses that folder's `.claude/hook-kit.json`, names sections that match no
hook, and checks that path keys such as `rulesFile` resolve. One line per row, `PASS`, `FAIL` or `PARTIAL`;
`--json` for machines; exit 1 when any row is `FAIL`. `--config-dir` as for the installer.

### Turning a hook on or off

Edit that project's `.claude/hook-kit.json`. The keys are described above under **Config keys**;
`examples/minimal.hook-kit.json` is a small file to copy from. A hook with no section in the
config stays off. To switch the whole kit off for a folder tree, set `"enabled": false` at the
top of the file.

**The hooks do nothing in a folder with no `.claude/hook-kit.json`.** The kit is off
everywhere until a project asks for it.

### Uninstall

```
node uninstall.mjs                    # removes the kit's hook entries, keeps every other hook and setting
node uninstall.mjs --remove-files     # also deletes <settings folder>/hook-kit/
node uninstall.mjs --dry-run
```

It backs up first and removes only the entries the kit owns.

### Roll back

Restore the backup the installer printed:

```
copy "%USERPROFILE%\.claude\settings.json.bak-hookkit-20261014-131205" "%USERPROFILE%\.claude\settings.json"
```

(or `cp` on macOS and Linux.) That puts the settings back exactly as they were. Or run
`node uninstall.mjs`, which removes the kit's entries and leaves the rest.

### The snippet file

`install/settings-snippet.json` is the `hooks` block the installer merges, shown for reading.
It uses the placeholder `<HOOK_KIT_DIR>` where the installer puts the real path, so it names no
machine. It is generated from `lib/hook-entries.mjs` by `node tools/write-snippet.mjs`, the
same module `install.mjs` builds from, so the two cannot drift.

### About the examples

`examples/townreporter.hook-kit.json` is a real, working config from Scott's own machine, so it
names Scott's paths (`C:/Users/scott/...`) and Scott's project folders. That is fine: it is an
example to read and adapt, not something the installer copies by default.
`node init-project.mjs` uses `examples/minimal.hook-kit.json` unless you ask for the other one.

## Tests

```
node --test "tests/**/*.test.mjs"
```

140 tests. Each ported hook has a parity suite that runs the reference hook and the kit hook on the
same input and compares the exit code and the message, using temp folders for the gate files,
walk reports, findings list and runs folders. There are also scope tests: with no config every
hook exits 0 and says nothing, `"enabled": false` switches the kit off, a missing section
switches one hook off, the nearest config wins, and the event's `cwd` drives the lookup.

`tests/install.test.mjs` covers the installers — a fresh install writes the kit hooks, an
unrelated hook (`notify.ps1`) and unrelated settings survive, a second install adds no
duplicates, the old local-clone path is replaced, backups are written and never clobbered,
`--dry-run` writes nothing, uninstall removes only kit entries, and `init-project` writes and
refuses to overwrite. Every case uses a temp settings folder and never touches the real
`~/.claude`:

`npm test` runs the same command.

`tests/command-gate.test.mjs` runs the kit against `reference/hardgate-gate.py` (needs Python) and
`reference/hardgate-commit-size-gate.py` (Python and git, in a temp repo). One test records where the kit is
stricter than the original: a `;` or `|` inside a quoted `-c` string, and a third nesting level, all pass
the original and are blocked by the kit. `tests/ran-before-done.test.mjs` replays one tool sequence through
the kit and `reference/dev-rigor-ground.js` and compares the block decisions. `tests/doctor.test.mjs` builds
a temp settings folder with the kit installed and checks every row the doctor can print.

**Note on the runner.** The kit was checked with `node --test "tests/**/*.test.mjs"`. The
shorter `node --test tests/` does not work on this Node build (v24.21.0 on Windows): Node
resolves a bare directory argument as a module path and fails with `MODULE_NOT_FOUND` before
any test loads. Passing the glob, or running `node --test` from inside `tests/`, works.

## What is not a full port

- `lib/config.mjs` reads `cwd` from the hook event and falls back to the process working
  directory. That every event's stdin carries `cwd` is unverified; the fallback covers it.
- The original gate file's `ci` and `commit` checks are named in the messages, not hard-coded,
  so a project can rename them and still read a sensible block message.
