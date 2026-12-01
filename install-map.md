# install-map: where the pairmux skill goes, per agent

There is **one canonical skill** — [`skills/pairmux/`](skills/pairmux/) (a `SKILL.md` plus
`references/`). Installing it into any SKILL.md-capable agent means copying that folder to the agent's
skills directory as `.../skills/pairmux/`. No per-agent rewrite; the same folder works everywhere.

```
<agent skills dir>/pairmux/
  SKILL.md
  references/{commands,interactive,collaboration,troubleshooting,hierarchy}.md
```

## Verified paths (new targets checked 2026-11-27)

Legend: **✓ verified** = confirmed on this machine or in the agent's own current docs; **~ best-known**
= from current third-party/community docs, confirm on your version.

| agent | user / global path | project path | status | source |
|-------|--------------------|--------------|--------|--------|
| **Claude Code** | `~/.claude/skills/pairmux/` | `.claude/skills/pairmux/` | ✓ verified (this machine: `~/.claude/skills/` exists and loads skills) | authoritative for this repo |
| **Codex CLI** | `~/.agents/skills/pairmux/` | `.agents/skills/pairmux/` | ✓ verified (Codex 0.144.6 local discovery probe + docs) | [developers.openai.com/codex/skills](https://developers.openai.com/codex/skills) |
| **Gemini CLI** | `~/.gemini/skills/pairmux/` (alias `~/.agents/skills/pairmux/`) | `.gemini/skills/pairmux/` (alias `.agents/skills/`) | ✓ verified (docs) | [github.com/google-gemini/gemini-cli · docs/cli/skills.md](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/skills.md) |
| **OpenCode** | `~/.config/opencode/skills/pairmux/` (also reads `~/.claude/skills/`, `~/.agents/skills/`) | `.opencode/skills/pairmux/` | ✓ verified (docs) | [opencode.ai/docs/skills](https://opencode.ai/docs/skills/) |
| **Cursor** | `~/.cursor/skills/pairmux/` (~ best-known from Cursor's docs, not checked against a running Cursor; Cursor also loads `~/.claude/skills/`) | `.cursor/skills/pairmux/` | ✓ verified project path (docs) | [cursor.com/docs/skills](https://cursor.com/docs/skills) |
| **GitHub Copilot CLI** | `~/.copilot/skills/pairmux/` (also reads `~/.agents/skills/`) | `.github/skills/pairmux/` | ✓ verified (docs) | [docs.github.com · Adding agent skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| **Windsurf Cascade** | `~/.codeium/windsurf/skills/pairmux/` (also reads `~/.agents/skills/`) | `.windsurf/skills/pairmux/` | ✓ verified (docs) | [docs.windsurf.com · Cascade Skills](https://docs.windsurf.com/windsurf/cascade/skills) |
| **Kiro** | `~/.kiro/skills/pairmux/` | `.kiro/skills/pairmux/` | ✓ verified (docs) | [kiro.dev · Agent Skills](https://kiro.dev/docs/skills/) |
| **Amp** | `~/.config/amp/skills/pairmux/` (also reads `~/.agents/skills/`) | `.agents/skills/pairmux/` | ✓ verified (docs) | [ampcode.com · Owner's Manual](https://ampcode.com/manual#agent-skills) |
| **Cline** | `~/.cline/skills/pairmux/` | `.cline/skills/pairmux/` | ✓ verified (docs) | [docs.cline.bot · Skills](https://docs.cline.bot/customization/skills) |
| **Roo Code** | `~/.roo/skills/pairmux/` | `.roo/skills/pairmux/` | ✓ verified (docs) | [docs.roocode.com · Skills](https://docs.roocode.com/features/skills) |
| **Kilo Code** | `~/.kilo/skills/pairmux/` | `.kilo/skills/pairmux/` | ✓ verified (docs) | [kilo.ai · Skills](https://kilo.ai/docs/customize/skills) |
| **Factory Droid** | `~/.factory/skills/pairmux/` | `.factory/skills/pairmux/` | ✓ verified (docs) | [docs.factory.com · Skills](https://docs.factory.com/cli/configuration/skills) |
| **Antigravity (`agy`)** | `~/.gemini/config/skills/pairmux/` (also reads `~/.gemini/skills/`; same-named skills shown once) | `.agents/skills/pairmux/` | ✓ verified (agy 1.5.12 `/skills` probe on this machine, 2026-11-27) | agy built-in `agy-customizations` guide |
| **Qwen Code** | `~/.qwen/skills/pairmux/` | `.qwen/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Goose** | `~/.config/goose/skills/pairmux/` | `.goose/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Crush** | `~/.config/crush/skills/pairmux/` | `.crush/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Augment / Auggie** | `~/.augment/skills/pairmux/` | `.augment/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Continue** | `~/.continue/skills/pairmux/` | `.continue/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Junie** | `~/.junie/skills/pairmux/` | `.junie/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Trae / Trae CN** | `~/.trae/skills/pairmux/` / `~/.trae-cn/skills/pairmux/` | `.trae/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Qoder** | `~/.qoder/skills/pairmux/` | `.qoder/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **CodeBuddy** | `~/.codebuddy/skills/pairmux/` | `.codebuddy/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **iFlow CLI** | `~/.iflow/skills/pairmux/` | `.iflow/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Lingma** | `~/.lingma/skills/pairmux/` | `.lingma/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **OpenHands** | `~/.openhands/skills/pairmux/` | `.openhands/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Mistral Vibe** | `~/.vibe/skills/pairmux/` | `.vibe/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Devin for Terminal** | `~/.config/devin/skills/pairmux/` | `.devin/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Rovo Dev** | `~/.rovodev/skills/pairmux/` | `.rovodev/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Tabnine CLI** | `~/.tabnine/agent/skills/pairmux/` | `.tabnine/agent/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **ForgeCode** | `~/.forge/skills/pairmux/` | `.forge/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Zencoder** | `~/.zencoder/skills/pairmux/` | `.zencoder/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Command Code** | `~/.commandcode/skills/pairmux/` | `.commandcode/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Grok Build** | `~/.grok/skills/pairmux/` | `.grok/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Hermes Agent** | `~/.hermes/skills/pairmux/` | `.hermes/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Snowflake Cortex Code** | `~/.snowflake/cortex/skills/pairmux/` | `.cortex/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Kimi Code CLI · Warp · Zed · Pi** | `~/.agents/skills/pairmux/` | `.agents/skills/pairmux/` | ~ best-known | [vercel-labs/skills · src/agents.ts](https://github.com/vercel-labs/skills/blob/main/src/agents.ts) |
| **Universal alias** | `~/.agents/skills/pairmux/` | `.agents/skills/pairmux/` | ✓ read by Gemini, OpenCode, Copilot, Windsurf, and Amp; ~ Kimi, Warp, Zed, Pi | multiple (above) |
| **Anything else** | — | — | AGENTS.md fallback (below) | — |

Notes:
- The `~/.agents/skills/` (and project `.agents/skills/`) location is Codex's canonical path and a
  **cross-agent alias** honored by several other agents. The `agents` target is therefore compatible
  with Codex; do not depend on the legacy `.codex/skills/` path.
- Skill discovery is one directory deep: an agent finds `<dir>/pairmux/SKILL.md`, not a bare
  `<dir>/SKILL.md`. Keep the `pairmux/` folder.
- The skill `name:` frontmatter is `pairmux`, matching the folder name (required by OpenCode/Cursor).

## Install options

### Option A — `pairmux skill install` (ships with the CLI)

The examples using `-t`, the `cline`/`roo-code`/`kilo-code`/`droid` targets, and bundle provenance
reports require pairmux **v1.1.0+**. The terminal guidance supports v1.0.x too; use manual copy
below when installing this skill with an older compatible CLI.

The pairmux executable embeds the **six canonical files at build time** (SKILL.md + five references).
`skill install` works **offline**: no network source is consulted and it does not fetch a remote
latest skill. It installs the bytes bundled in the executable you actually invoked. The report
identifies them as `source: embedded in pairmux VERSION; bundle sha256:DIGEST` (bundle SHA-256).

```bash
pairmux skill install --target claude-code          # one agent
pairmux skill install --target copilot              # Copilot CLI / agent mode
pairmux skill install --target windsurf             # Windsurf Cascade
pairmux skill install --target kiro                  # Kiro IDE / CLI
pairmux skill install --target amp                   # Amp
pairmux skill install -t cline                       # Cline
pairmux skill install -t roo-code                    # Roo Code
pairmux skill install -t kilo-code                   # Kilo Code
pairmux skill install -t droid                       # Factory Droid
pairmux skill install -t agy                         # Antigravity CLI / IDE (CLI v1.6.1+)
pairmux skill install -t qwen-code                   # Qwen Code (CLI v1.6.1+)
pairmux skill install --target agents                # universal ~/.agents/skills alias
pairmux skill install -t all                         # every agent it can find
pairmux skill install --target codex --dry-run      # print the paths it would write, do nothing
```
`-t` is an alias for `--target`. Valid targets are `claude-code`, `codex`, `gemini`, `cursor`,
`opencode`, `copilot`, `windsurf`, `kiro`, `amp`, `cline`, `roo-code`, `kilo-code`, `droid`, `agents`,
and `all`. pairmux **v1.6.1+** adds `antigravity` (aliases `agy`, `antigravity-cli`), `qwen-code`,
`goose`, `crush`, `augment`, `continue`, `junie`, `trae`, `trae-cn`, `qoder`, `codebuddy`, `iflow`,
`lingma`, `openhands`, `mistral-vibe`, `devin`, `rovodev`, `tabnine`, `forgecode`, `zencoder`,
`command-code`, `grok`, `hermes`, `cortex`, and the `~/.agents/skills` readers `kimi`, `warp`, `zed`,
`pi` (which share the `agents` destination). `cursor` installs relative to the **current working directory**
at `.cursor/skills/pairmux/`; the other named targets install to user/global paths in the table.
`pairmux setup` (CLI **v1.8.0+**, run by the user) installs every detected agent's skill in one step; for
Cursor it works at user level: it reports the skill as covered when it is already in
`~/.claude/skills/pairmux/` (which Cursor also reads) and otherwise installs to `~/.cursor/skills/pairmux/`.
`all` installs only where the agent's configuration directory already exists, reporting missing roots
as skipped (and shared destinations only once). A named target can create its destination.

Every install **replaces** the managed same-name files, including locally edited copies, and
**preserves** extra files; there is no timestamp/version gate. Back up local edits before refreshing.
The six-file embedded bundle is synced from this repo's `skills/pairmux/` before the executable is
built. The bundle SHA-256 identifies its content independently of CLI version; it is computed over
sorted relative paths plus NUL and each file's raw SHA-256 bytes. It is a provenance identifier, not
a network lookup or remote-freshness guarantee.

#### Refreshing an existing installation

1. To obtain latest bundled content, first obtain a **fresh executable** that embeds it, through the
   installation's supported release/update path and with explicit user authorization. Re-running an
   older executable installs the same older bundle, not the newest GitHub skill.
2. Run that executable's `pairmux skill install --target T --dry-run` to inspect its version, digest
   and paths; then run without `--dry-run` to replace the managed files.
3. Restart/reload the agent so it discovers the refreshed files. `codex` and `agents` write
   `~/.agents/skills/pairmux/`; they do **not** refresh a legacy `~/.codex/skills/pairmux/` tree. Review
   and remove or update a legacy copy separately so stale duplicate content does not linger.

A source reinstall must use CLI source whose embedded skill copy has first been refreshed from the
canonical repo; rebuilding stale source still embeds stale content. A normal source build/reinstall
produces a `dev` executable, and `pairmux update` refuses dev builds under existing verification policy.
A content refresh does not change that policy or turn a dev build into a supported release installation.

### Option B — `npx skills add` (community installer, Vercel Labs)

`npx skills` is a cross-agent skill installer that auto-detects the agents you have installed:

```bash
npx skills add treeleaves30760/pairmux-skills       # project scope, pick agents interactively
npx skills add treeleaves30760/pairmux-skills -g     # global (user) scope
```
It resolves the repo, finds `skills/pairmux/`, and copies it into each selected agent's directory
(`~/.claude/skills/`, `~/.agents/skills/`, `~/.cursor/skills/`,
`~/.config/opencode/skills/`, …). Subcommands: `add`, `find`, `list`, `remove`, `update`.
Source: [github.com/vercel-labs/skills](https://github.com/vercel-labs/skills).

### Option C — manual copy (works for every agent)

```bash
# pick your agent's directory from the table above, e.g. Claude Code:
mkdir -p ~/.claude/skills
cp -R skills/pairmux ~/.claude/skills/pairmux
# Gemini / OpenCode / any agent that reads the universal alias:
mkdir -p ~/.agents/skills && cp -R skills/pairmux ~/.agents/skills/pairmux
```

## Fallback: inject into AGENTS.md (no native skills support)

For an agent with no skills directory, paste this short pointer block into the project's `AGENTS.md`
(or `CLAUDE.md`/`.cursor/rules/`). It gives the agent the golden loop and the iron rules inline, and
points at the full skill for details.

```markdown
## Using pairmux (terminal control)

Use pairmux for **interactive** programs (REPL/TUI/pager/prompts), **persistent live shell state**,
**long-lived** servers/watch tasks, or **human takeover**. Slow commands qualify when they share that
live terminal/state or need a human. Use your normal shell for one-shot short commands; plain long
non-interactive builds/tests often fit your harness's background execution just as well.

- Shell loop: submit `pairmux run X "<cmd>" --timeout 30s` after `pairmux new --name X`, then estimate
  time to first meaningful signal, not total runtime. Initial bounded observation is generally 30s,
  shorter for fast tasks; a bounded `run` counts. Inspect returned output/status or a safe `peek`;
  no redundant wait when it already gives completion or healthy-startup evidence. Verify healthy
  startup before unrelated work or a long wait; unknown/silent is not healthy, timeout is not failure.
  If more evidence is needed, use `pairmux wait X --done --idle 800 --timeout 30s`, then reassess.
  On `done`, read output + exit_code; inspect prompts and answer a safe one once with `send`.
- Prefer event-aware bounded `run`/`wait`. A brief sleep is only a fallback when no suitable blocking
  observation is available, followed by a safe check, not repeated blind polling. Long subscriptions
  (e.g. 600s) suit verified startup or intentional passive listening, not an unchecked launch.
- Known program: `new --cmd "<program>"`, then `send`/`peek`, `wait --idle`, future `--pattern`, or an
  explicit note; `run`/`wait --done` are shell-only, even if the program reports sentinel mode.
- Read already-printed readiness/truncated output via `peek`/`log --grep`; don't re-run or wait for
  a past pattern. Raw-mode inferred awaiting-input is not proof a turn completed or input is safe.
- `pending-approval` (CLI v1.8.0+) means nothing ran: a human's policy holds the command. Never retry,
  rephrase or run it another way; block with the `wait X --human --notify` in `next`, then act on
  `done`/`denied`/`withdrawn`. `setup`, `export`, `notify add`, `approve`/`deny`/`policy` are human-only.
- Never type or guess a secret: `pairmux wait X --human --notify`; keep the 300s default or ≥300s,
  explicitly excluded from the 30s startup rule. Repeat after client interruption/timeout.
  Resumed is not completed; a note is not completion. Never put credentials in notes or automatically
  read a sensitive span, including for startup checks; handoff is not redaction.
- Inside a pane, PAIRMUX_SOCKET is a child layer; tell the creator with `pairmux report "turn complete"`.
  Drive your own layer and below (paths like `api/tests`, `ls --tree`); anything above or beside is
  `E_SCOPE` by design — never bypass it.
- Ordinary CLI replies support `--json` envelopes (help stays text; MCP uses JSON-RPC). Read `next`
  in order, obey safety/prose, replace placeholders, choose an applicable command, and read `notes`.
- Full reference: the `pairmux` skill (SKILL.md + references/) or `pairmux help`.
```
