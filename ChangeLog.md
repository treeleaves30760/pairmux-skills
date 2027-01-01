# Changelog

All notable changes to pairmux-skills are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.17.0] - 2027-01-02

Accompanies pairmux CLI v1.21.0. `report --file` and `wait --note --until` need CLI >=1.21.0; an older CLI
refuses them with `E_BAD_ARGS`. All earlier guidance keeps its floors, and `SKILL.md` is unchanged.

### Added

- **A report of many lines.** `pairmux report --file -` takes it from stdin, so that no shell changes its
  quotes and backticks. `references/commands.md`.
- `wait <name> --note --until RE` wakes on the note that matches and leaves the others unread.

### Changed

- `references/commands.md` says that `tell` and `ask` type one sentence beside a message which the input
  box has folded up as a paste: some agents take such a block for material that asks for nothing.

## [0.16.0] - 2027-01-02

Accompanies pairmux CLI v1.20.0. `wait --done --cmd` with `--pattern`, `--stable` or `--after` needs CLI
>=1.20.0; an older CLI refuses it with `E_BAD_ARGS`. All earlier guidance keeps its floors.

### Added

- **One wait for a job that runs for hours.** `wait <name> --done --cmd <id> --pattern RE` also finds what
  the command printed before the wait, and `--after N` goes on from an earlier reply, with no matching
  line missed or reported twice. `SKILL.md` (rule 9 and the command table), `references/commands.md` and
  `references/troubleshooting.md`.

## [0.15.0] - 2026-12-30

Accompanies pairmux CLI v1.18.0. The command ids need CLI >=1.18.0. An older CLI refuses
`wait --done --cmd` with `E_BAD_ARGS` (unknown flag), its `run` replies carry no `cmd_id` and its
`E_BUSY` names no id; `references/troubleshooting.md` says to `peek` and then `wait --done` there.
All earlier guidance keeps its floors.

### Added

- **After a timeout: whose output is it?** `SKILL.md` (iron rule 2) tells the agent to keep the
  `cmd_id` of a `run` reply. The terminal stays busy until that command's own completion mark, the
  `E_BUSY` refusal names the id, and `wait <name> --done --cmd <id>` returns that command's exit
  code and output, even after other commands ran. The agent is told never to judge ownership by
  output text or by `--pattern`, `--idle` or `--stable`.
- `references/commands.md`: `cmd_id` in the `run` and `wait --done` replies, `wait --done --cmd`,
  `exit_code` in `log --cmd`, and that ids belong to one terminal and start again at 1 when it is
  killed and created again under the same name.
- `references/troubleshooting.md`: the new `E_BUSY` reply and the refusals of `wait --done --cmd`
  (an unknown id, a command whose end was never recorded).

### Changed

- `SKILL.md` stays at its 220-line limit: rules 2, 8 and 9 were re-wrapped to make room.

## [0.14.0] - 2026-12-25

Accompanies pairmux CLI v1.16.0. The new keys need CLI >=1.16.0; an older CLI refuses them with
`E_BAD_ARGS`, and from v1.9.0 `send --hex` sends the same bytes (`1b 5b 5a` is Shift+Tab). All
earlier guidance keeps its floors. SKILL.md is unchanged.

### Added

- **`BTab`, `C-\`, `C-]`, `C-^`, `C-_` and `C-Space`** in the key lists of
  `references/interactive.md` and `references/commands.md`. `BTab` is Shift+Tab, which changes the
  permission mode in Claude Code. `interactive.md` says to send it only when the user asked for
  that, because how much an agent may do without asking is the user's decision.

## [0.13.0] - 2026-12-19

Accompanies pairmux CLI v1.15.0. The new `doctor` guidance needs CLI >=1.15.0;
`references/troubleshooting.md` says what an older CLI answers instead. All earlier guidance keeps
its floors. SKILL.md is unchanged, at its 220-line limit.

### Added

- **What `pairmux doctor` says about each agent CLI, and how to read it from a script.** From CLI
  v1.15.0 the report has a row for each agent CLI on `PATH` (`agent claude`, `agent codex`,
  `agent agy`) saying whether it reports its turns to pairmux, only completed turns, or none, with
  the reason; the last is when `ask` comes back `stable` with a screen instead of a final message.
  It also has an `approval policy` row, and a policy that does not load is an issue there. With
  `--json`, every row is an object in `checks` (`name`, `ok`, `detail`, optional `fix`).
  `references/troubleshooting.md` says so in six lines after the `doctor` sentence, including what
  to do on an older CLI, where `checks` is absent (read `output`). SKILL.md is unchanged.

## [0.12.0] - 2026-12-18

Accompanies pairmux CLI v1.14.0. The `--until` guidance needs CLI >=1.14.0;
`references/troubleshooting.md` says how to fall back on an older CLI (wait again while the message
lacks the line you asked for). All earlier guidance keeps its floors. SKILL.md is at its 220-line
limit.

### Added

- **`--until`, for the agent's real final message in one call.** Some agent CLIs end a turn while
  a command they started is still running and go on by themselves when it finishes, so `ask`
  returned a sentence such as "the tests are now running". From CLI v1.14.0, ask for a fixed last
  line in the brief and pass its pattern: `pairmux ask worker --file brief.md --until '(?m)^STATUS:'`.
  SKILL.md says so in its paragraph on talking to an agent and in its cheat-sheet rows for `wait`
  and `ask`, without growing past its 220 lines. `references/collaboration.md` has the section
  ("Waiting past interim turns with `--until`"): what `until: "matched"` and `until: "unmatched"`
  mean, that `unmatched` needs both a still screen and no process the agent started still running,
  and what a timeout reports. `references/commands.md` lists the flag under `wait` and `ask`, the
  `until` field of the envelope, and the `until` property of the MCP tools `pairmux_wait` and
  `pairmux_ask`. `references/troubleshooting.md` says what to do when an older CLI answers
  `unknown flag --until`.

## [0.11.1] - 2026-12-18

Accompanies pairmux CLI v1.13.1. All earlier guidance keeps its floors.

### Added

- **"`stable` from a terminal with active hooks"** in `references/troubleshooting.md`. From CLI
  v1.13.1, `wait --turn` and `ask` answer `stable` when an agent's CLI never reports the end of a
  turn and the text on its screen has not changed for 30 seconds, instead of waiting out their
  timeout. The section says what that reply is (the screen, not the agent's message), what to do
  when the agent has stopped and when it is still working, and how `PAIRMUX_TURN_QUIET`
  lengthens the window.

## [0.11.0] - 2026-12-18

Accompanies pairmux CLI v1.13.0, which lets one call brief several agents and gather their answers,
and which tightens what the approval policy holds. The gathering guidance needs CLI >=1.13.0;
`references/troubleshooting.md` says how to fall back on an older CLI (one `tell` per worker, then
`wait a,b --turn`, dropping each name as it answers). All other guidance keeps its earlier floors.
SKILL.md is at its 220-line limit.

### Added

- **Briefing and gathering several agents.** `tell a,b --file brief.md` reports each delivery,
  `ask a,b "<task>"` sends one question to all and waits for every answer, and
  `wait a,b --turn --all` collects turns (`--done --all` for shells). SKILL.md's waiting rule, the
  paragraph on driving other agents, the envelope paragraph and two cheat-sheet rows now say so;
  `references/commands.md`, `references/hierarchy.md` and `references/interactive.md` carry the
  detail.
- **Reading a gather.** `gathered` means every target settled. Each `results` row has its own
  `status` and `error`; `next` resumes only the `waiting` rows and nothing is sent again. A
  permission prompt, a failed turn, a held approval or a dead pane ends the gather early with the
  answers already in.
- **"Some workers are missing from a gather"** in `references/troubleshooting.md`: what to do with
  each kind of row, and with a wait that itself fails.

### Changed

- **Approval holds.** `references/collaboration.md` and `references/commands.md` now describe what
  CLI v1.13.0 checks (`run`, `send --text`, printable lines in `send --hex`, `tell`, `ask`, and the
  program a `new` launches) and what a pending request refuses (`--enter`, and key lists with
  `Enter`, `KPEnter`, `C-m` or `C-j`; other keys such as `C-c` still work). They say plainly that
  the policy is a guardrail for a cooperating agent and not a sandbox.
- **After an approval.** `human-done` with a partial-delivery warning means input may already have
  arrived: look at the screen first and do not retry.
- **Journal warnings.** `next` can carry a warning that pairmux could not record something. The
  guidance tells the agent to check each row's `next`, and to look at the screen before repeating
  anything.

## [0.10.0] - 2026-12-17

Accompanies the pairmux CLI change that adds `ask`, `tell`, `wait --turn` and the on-screen attach
keys (CLI v1.12.0). The new guidance needs CLI >=1.12.0; the references mark it v1.12.0+, and
`references/troubleshooting.md` says how to fall back on an older CLI (type the message, press Enter
as a second call, wait on `--stable`). All other guidance keeps its earlier floors. SKILL.md is at
its 220-line limit.

### Added

- **Talking to another coding agent with `ask`.** `send --text … --enter` reaches an agent's UI as
  one burst, which Codex never submits and Claude Code swallows for long text. The guidance now uses
  `ask <name> "<task>"` (paste, submit, wait, return the agent's own final message), or `tell` to
  several workers followed by `wait a,b --turn`. SKILL.md gets a "Coding agent" row, a paragraph in
  "Driving other agents" and a cheat-sheet row; `references/hierarchy.md`'s coordinator and opt-in
  recipes, `references/interactive.md`'s "Driving another agent's UI" and `references/commands.md`
  are rewritten around it.
- **Reading the reply.** `agent.hooks` (`active`/`none`) on `new` and `ls`; `turn-end`, `blocked`,
  `pasted`, `sent` and `delivered`; `E_BUSY` from `tell` into a turn in progress or a permission
  prompt, and `--steer`; a turn ending is not the task being done (DONE / BLOCKED / QUESTION, check
  the evidence). `references/troubleshooting.md` covers `E_BUSY` from `tell`, `hooks: none`, and
  the older-CLI fallback.
- **What each CLI reports.** Claude Code 2.1.76+ (hooks from a `--plugin-dir` in the terminal's state
  directory; the caller's `--settings` is left alone) and Codex 0.177.3+ on Unix (its own hooks,
  given on the command line and marked as reviewed for that run only) report turn starts, permission
  prompts and turn ends; an older Codex reports turn ends only. `references/commands.md` and
  `references/troubleshooting.md` say what `--bare --agent-hooks` promises a host and what to do if
  Codex opens on "Hooks need review" (`PAIRMUX_CODEX_HOOKS=notify`).
- **`report` stays the fallback** for a child whose CLI reports no turns (Gemini CLI, OpenCode, or
  `hooks: none`): `pairmux report` in its task, collected with `wait --note`.
- **Attach keys.** `references/collaboration.md`: an attached human sees `Ctrl-b ?` for the keys and
  can leave a note without detaching, so a hand-off message only needs to name `pairmux attach`.

### Changed

- `evals/tests/test_skill_guidance.py`: the short-deadline check for startup examples now skips
  `wait … --turn` as it skips `--human`: both wait at someone else's pace.

## [0.9.0] - 2026-12-09

The new guidance needs pairmux CLI >=1.11.0 for `new --size` on tmux (>=1.9.0 on the built-in
backend), `send --key WheelUp`/`WheelDown` and the folded blank rows of `peek --screen`. SKILL.md
says once how to fall back on an older CLI (drop `--size`; `WheelUp` → `PPage`). SKILL.md stays at
219 of its 220 lines.

### Added

- **Tall terminals for other coding agents.** Agent UIs (Claude Code, Codex, Gemini CLI, OpenCode,
  agy) run on the alternate screen with no scrollback, so what scrolls off is gone from
  `peek --screen`. The guidance now starts them with `--size 160x200`, so the recent exchange fits
  and `peek --screen` shows a whole turn, its empty middle folded into one `… N blank rows …` line.
  SKILL.md's full-screen row, sub-agent paragraph and cheat-sheet; `references/hierarchy.md`'s
  coordinator and opt-in sub-agent recipes; `references/interactive.md`'s "Driving another agent's
  UI"; `--size` in `references/commands.md`.
- **Scrolling a full-screen program back.** `send <name> --key WheelUp` (repeat; `--key PPage` for a
  program without mouse reporting, which the CLI refuses with `E_BAD_ARGS`), then `peek --screen`
  again; `WheelDown`/`NPage` or typing returns. In the key lists of `references/interactive.md` and
  `references/commands.md`, the "Full-screen TUIs" section, and `hierarchy.md`; `peek --screen`'s
  alternate-screen `next` hint is described in `commands.md`.

## [0.8.0] - 2026-12-01

Accompanies pairmux CLI v1.8.0. The new guidance needs CLI >=1.8.0: `wait --stable` (with
`--ignore-rows`/`--ignore`), `peek --diff`, approval holds (`pending-approval`,
`denied`/`withdrawn`, `E_POLICY`, `E_HUMAN_ONLY`), off-desk `--notify` and its `notified` field, the
human-only commands (`setup`, `export`, `notify add`, `approve`/`deny`/`policy`), the `--notify`
that a timed-out hand-off's retry adds, and the new `wait --done` reporting. The references mark
these v1.8.0+ (the retry's `--notify` is described as part of the `next` hint, which an older CLI
simply does not add). On an older CLI the new flags fail with `E_BAD_ARGS`, and SKILL.md says once
how to fall back: `--stable` → `--idle` or a future `--pattern`, `peek --diff` → `peek --screen`;
the references keep the pre-1.8 `wait --done` behaviour next to the new one, and the approval and
`notified` guidance covers replies an older CLI never sends. All other guidance keeps its earlier
floors: the Windows statements need CLI >=1.5.0, `events` >=1.4.0, the hierarchy guidance >=1.2.0
(`events --tree --wait` >=1.3.0), `skill install -t` and the README's extra targets >=1.1.0 (those
listed for v1.6.1, >=1.6.1), and the rest CLI >=1.0.0. SKILL.md stays at 219 of its 220 lines.

### Added

- **Approval holds.** SKILL.md Iron rule 10 and a golden-loop line: `pending-approval` means nothing
  ran; the agent must not retry, rephrase, split or reroute the command (own shell, a script, `send`)
  and blocks with the `wait <name> --human --notify` in `next`, then acts on `done` (approved and run),
  `denied` or `withdrawn`. `E_POLICY` and `E_HUMAN_ONLY` are refusals to report, not obstacles.
  `references/collaboration.md` gains an "Approval holds" section; `commands.md` the `approval` field,
  the new statuses and error codes; `troubleshooting.md` the pending-request `E_BUSY` and an
  `E_POLICY` / `E_HUMAN_ONLY` entry; `hierarchy.md` what a coordinator does when a worker is held.
- **Driving a full-screen program, typically another agent's UI:** `send` → `wait --stable 1500`
  (the rendered screen stopped changing; a spinner means still working; mask rows that change while
  idle with `--ignore-rows`/`--ignore`) → `peek --diff` (changed rows only). A terminal-kind row and a
  sentence in SKILL.md; the loop in `interactive.md` ("Driving another agent's UI") and
  `hierarchy.md`; flags in `commands.md`; "`wait --stable` never returns `stable`" and the old-CLI
  fallback in `troubleshooting.md`.
- **`notified`:** when `desktop` failed and no off-desk target was `sent`, the agent tells the human in
  its reply that they may not have been reached. Agents never configure targets.
- **Human-only commands:** `setup` (only when the user asks to set pairmux up; `--yes` only when they
  say so), `export`, `notify add`, `approve`/`deny`/`policy` — listed in SKILL.md, the cheat-sheet and
  `commands.md`.

### Changed

- **A timed-out hand-off's retry summons the human.** The references now say that the `next` of a timed-out
  `wait --human` adds `--notify` when the first wait lacked it (pairmux 1.8.0), and SKILL.md notes that
  `<cmd> --help` is plain text like `help`.
- **`wait --done` statements match CLI 1.8.0.** A command `run` left `running` that finished
  unreported is now reported at once; once a `run` or `wait` has reported a completion, `--done` waits
  for the next command. SKILL.md, `commands.md`, `collaboration.md`, `interactive.md` and
  `troubleshooting.md` no longer say that pure `--done` at idle always waits for a future command. After
  `human-done`, pure `--done` can therefore return the whole command span at once, including what the
  human typed — still a reason to check `ls` first. A completion reported to `--human` is returned
  once (before 1.8.0, until the next `run`).
- SKILL.md is tightened to make room (intro, "Before starting", the terminal-kind note, Iron rules 1, 4,
  5 and 8, and the two worked examples merged into one block); no rule was dropped.
- `install-map.md`: the embedded bundle is six files (SKILL.md + five references), not five; the Cursor
  row and install notes describe `pairmux setup`'s user-level Cursor install. The AGENTS.md fallback
  block gains the approval-hold rule and the human-only commands. The README lists the 1.8 additions.
- `install-map.md` and the README list the agents `pairmux skill install` supports from CLI v1.6.1:
  Antigravity / `agy` (`~/.gemini/config/skills/`, verified with agy 1.5.12), Qwen Code, Goose,
  Crush, Augment, Continue, Junie, Trae, Qoder, CodeBuddy, iFlow, Lingma, OpenHands, Mistral Vibe,
  Devin, Rovo Dev, Tabnine, ForgeCode, Zencoder, Command Code, Grok, Hermes, Snowflake Cortex, and
  the `~/.agents/skills` readers Kimi, Warp, Zed and Pi (documentation only; no skill file changed).

## [0.7.0] - 2026-11-27

The opt-in sub-agent tree recipe works with pairmux CLI >=1.2.0 (`events --tree --wait`
needs >=1.3.0); the troubleshooting entry describes the tmux environment fix shipped in
CLI 1.6.0. All other guidance is unchanged.

### Added

- Opt-in recipe for running sub-agents as a pairmux tree in place of the host's native sub-agents
  (`references/hierarchy.md`, "Opt-in: pairmux in place of native sub-agents"): only when the user
  explicitly asks (e.g. "use pairmux to build a hierarchy of sub-agents" /
  「使用 pairmux 來構建階層式的管理 Subagents」); otherwise agents keep their native mechanism. Covers
  the parent loop (explicit `--model`, task with `report` + permission to recurse, `wait --note` /
  `events --tree --wait`, `kill`), grandchildren, and environment hygiene for inherited
  `ANTHROPIC_*` proxy variables. SKILL.md gains a short opt-in pointer with both trigger phrasings.
- Troubleshooting: "A child agent runs the wrong model or endpoint", including the tmux-backend
  global-environment inheritance in pairmux 1.5.1 and older (fixed in CLI 1.6.0) and its workaround.

### Changed

- SKILL.md drops the "known non-secret confirmation" worked example (Iron rule 3 and the golden loop
  already cover it) to stay within 220 lines.

## [0.6.0] - 2026-11-19

Requires pairmux CLI >=1.5.0 for the Windows statements (native Windows TUI, `update` and
console-mode prompt detection); the `events` guidance still requires CLI >=1.4.0, the hierarchy
guidance CLI >=1.2.0, and all other guidance is unchanged for CLI >=1.0.0.

### Added

- The eval scenarios run natively on Windows 10 1809+ (pairmux's built-in ConPTY multiplexer,
  PowerShell terminals), without tmux, bash or WSL. Scenarios whose fixtures are POSIX shell scripts
  carry a `windows/` overlay of Python twins and a PowerShell-worded `windows/TASK.md`; fixtures that
  record their live terminal use the new `evals/termsupport.py` (console identity on Windows, the
  unchanged `ppid`/`sid`/`/dev/tty…` facts on POSIX).
- `evals/test_scenarios.py`: the cross-platform golden self-test (`evals/test-scenarios.sh` is now a
  thin POSIX wrapper for it).
- A `windows-latest` CI job that installs pairmux from PyPI and runs the model-free tests and the
  golden self-test.

### Changed

- Windows no longer "refuses `update`" or "relies on wording only". `pairmux update` works on a
  persistent uv install there (only a custom `UV_TOOL_DIR` run from the bin copy is refused), and
  secret-prompt detection reads the console's input mode, falling back to wording for tools that
  read key by key (OpenSSH, Python `getpass`, `Read-Host -AsSecureString`) and for terminals
  created before the upgrade. The `E_UPDATE` row no longer lists Windows.
- `pairmux tui` is documented as working on Windows (Windows Terminal or a 1809+ console with VT
  input; otherwise `E_BAD_ARGS`) instead of "not on Windows yet".
- The environment list gains `PAIRMUX_CONSOLE_PROBE=0`, which turns the Windows console-mode
  helper off.
- Scenario control scripts are Python (`setup.py`, `check.py`, `golden.py`, `human.py`) sharing
  `evals/evallib.py`, replacing `lib.sh` and the `*.sh` control scripts; run them as `python3 -I
  setup.py` (`python -I` on Windows). `env.sh` is now data-only `export` lines that the checker parses
  instead of sourcing. macOS/Linux task text, fixtures and scoring are unchanged.
- `run.py` supports native Windows for the `pmx-cli` and `shell` harnesses; the `rawtmux` harness
  (a raw-tmux comparison baseline) is rejected on Windows with a clear message because tmux does not
  run there.
- Root and eval READMEs list per-platform fixture prerequisites instead of requiring WSL on Windows.

## [0.5.0] - 2026-11-18

Requires pairmux CLI >=1.4.0 for `events --exit-with-parent` and the `interrupted` status; the
other `events` guidance still requires CLI >=1.3.0, the hierarchy guidance CLI >=1.2.0, and all
other guidance is unchanged for CLI >=1.0.0.

### Changed

- The `events` entry in the command reference lists `--exit-with-parent` and the `interrupted`
  status of `events --wait` (pairmux CLI 1.4.0); rerun an interrupted wait instead of lengthening
  its timeout.

## [0.4.0] - 2026-11-17

Requires pairmux CLI >=1.3.0 for the `events` guidance; the hierarchy guidance still requires
CLI >=1.2.0 and all other guidance is unchanged for CLI >=1.0.0.

### Added

- Guidance for supervising sub-agents without polling: `pairmux events --tree --wait --status
  awaiting-input,dead` in SKILL.md, the hierarchy recipe and the cheat-sheet, and an `events` entry
  in the command reference (stream versus `--wait`, envelope fields, MCP `pairmux_events`).

## [0.3.0] - 2026-11-17

Requires pairmux CLI >=1.2.0 for the hierarchy guidance (`report`, `ls --tree`, terminal paths,
`PAIRMUX_SCOPE`); all other guidance is unchanged for CLI >=1.0.0.

### Added

- `references/hierarchy.md`: driving other coding agents as a tree — sub-agents as program
  terminals, path addressing (`api/tests`), `ls --tree`, `wait a,b --note` on worker reports,
  `report` as the only upward channel, and `E_SCOPE` as a boundary never to bypass.
- SKILL.md: a "Driving other agents" section, `report`/`ls --tree`/`tui` in the cheat-sheet,
  `E_SCOPE` among the error codes, and orchestration in the description.
- `agent-hierarchy-scope` command-planning eval and a model-free check that the guidance keeps
  control flowing down.

### Changed

- In-pane turn notes use `pairmux report "..."` instead of a creator-supplied
  `--socket <owner> note <name>` (still accepted by the CLI); the `nested-worker-note` eval,
  collaboration recipe, troubleshooting and install-map AGENTS.md template follow.
- References document `PAIRMUX_SCOPE` / `PAIRMUX_OWNER_SOCKET`, `report`'s `reported` status and
  `pairmux tui` as a human-only interface.
- References note that a bare `pairmux ls` (alias `list`) at a person's interactive terminal opens
  the TUI, while agents, pipes, `--json`, `--plain` and `PAIRMUX_NO_TUI=1` get the listing; agents
  point a human at the manager with "run `pairmux ls`".

## [0.2.0] - 2026-10-23

Compatible terminal workflows: pairmux CLI >=1.0.0, <2.0.0. The `-t` alias, additional install
targets, and CLI-version/bundle-SHA-256 installer report require CLI >=1.1.0. Older compatible
CLIs can use manual skill installation; this skill release does not require new terminal APIs.

### Added

- Three more command-planning cases cover startup health before a context switch, readiness already
  returned by `run`, and credential/passive-subscription/brief-sleep exceptions; model-free regressions
  check the observation sequence, consistent summaries, bounded examples and unchanged handoff safety.
- Document the installer `-t` alias and verified `cline`, `roo-code`, `kilo-code`, and `droid` targets.
- Three reproducible command-planning eval prompts for native Windows readiness,
  nested worker notes and human-handoff privacy. These are not cross-platform runtime
  acceptance results or a statistically reliable model benchmark.
- Deterministic, model-free canonical guidance checks for backend/shell precedence, terminal kinds,
  completion/pattern waits, owning-socket notes, handoff privacy and offline installer refresh.
- Dated clean-checkout Qwen P4 evidence with the verified public pairmux 0.6.0 binary: Claude
  S01–S09 passed 7/9, remained ineligible and stopped at the total two-failure budget. Codex's
  seven episodes and the 24-episode M calibration were not started; historical raw runs remain unchanged.
- Isolated endpoint-only eval configuration for OpenCode chat completions, Claude Messages,
  and Codex Responses, with explicit provider/model selection, credential-free control processes,
  private runtime provider settings, bounded requests, fatal infrastructure stops and secret-scrubbed
  artifacts. Endpoint, terminal-policy and separate discovery/agent timing provenance are recorded;
  Codex's unverified generated-output cap is explicitly reported as unenforced.
- Opt-in total capability-failure budgets for serial calibration, immediate safety/infrastructure
  stops, typed Claude/Codex machine diagnostics and exceptional child-process reaping.
- Harness-neutral M02/M04/M05/M06/M08 fixtures for interactive chaining, persistent environment,
  in-place SIGINT recovery, human priority revisions and real server lifecycle, with zero-model
  golden/negative tests and explicit real-tmux/binary prerequisites for integration tests.
- A stdlib-only multi-run descriptive reporter with deterministic bootstrap, compatible successful
  pairing, provenance-separated cohorts, deduplication and separate measured/estimated/unknown
  token and timing observations; n=1 is exploratory mean-only, never acceptance certification.

### Changed

- Submit work before observation, estimate time to the first meaningful signal, and generally use a
  bounded 30s initial `run`/`wait` (shorter for fast signals). Inspect returned evidence or safe output
  and verify healthy startup before unrelated work or long waits; do not add redundant waits, treat
  silence as health, or automatically escalate on timeout. Prefer event-aware observation; allow a
  brief sleep only when no suitable blocking observation exists, never repeated blind polling.
  Credential handoffs remain `--human --notify` at ≥300s with no secret-span reads, explicitly outside
  the 30s rule; 600s subscriptions remain valid after verified startup or for intentional passive listening.
- Refresh the concise canonical skill and four references against v1.0: optional tmux/native Windows
  runtime, actual shell precedence, shell completion versus program observation, future-only pattern
  waits, raw-mode inference limits and valid in-place Ctrl-C recovery keys.
- Correct nested note routing with a creator-supplied owning-socket recipe, and distinguish handoff
  note/resume/completion outcomes without promising redaction or journal secrecy.
- Document the five-file build-time offline installer bundle, CLI-version/SHA-256 provenance,
  managed-file replacement/extra-file preservation, fresh-executable refresh, target-root skips,
  CWD-relative Cursor, legacy Codex and dev-build update limits; align the fallback use threshold.
- Preserve the historical prepublication checkpoint while recording completed v0.6.0 publication,
  actual public-platform acceptance and documentation deployment separately from model results.
- M01/M03 use task-relevant logical overlap checkpoints, preserving existing subgoal IDs while new
  fixture hashes identify the protocol. M03 requires both sideworkers to progress before one human
  answer at the same foreground echo-off TTY. Historical pilot data remains unchanged.
- M02 accepts equivalent variable-based live REPL computations without executing transcript input;
  M04 observes once-only activation/export across subsequent commands instead of accepting repeated setup.
- Explicit `capability:`, `admin:` and `safety:` subgoal details separate performance/bookkeeping;
  failed safety assertions veto effective score/pass while retaining the raw fractional ledger.
- Codex discovery resolves registered compressed skill roots to the exact isolated installed skill;
  private version-probe roots exist before startup, and warnings cannot replace the CLI version.
- New exceptional episode results record measured total elapsed time and configured timeout;
  unverified cleanup remains unknown instead of being mislabeled as a failure or success.
- Report pairing normalizes integral repetition IDs, excludes trials seen only in a third harness
  from two-harness denominators, and treats absent/sentinel skill source hashes as unknown provenance.
- M-suite self-test cleanup uses explicit guards compatible with Linux CI's ShellCheck, preserving
  owned socket/PID cleanup and ignored termination failures.
- Installation guidance recommends persistent `uv tool install pairmux`; the command reference
  covers the uv-only `pairmux update` lifecycle available from pairmux v0.6.0, `E_UPDATE`, and the
  bootstrap step for older releases. Agents must have explicit user authorization to install or
  update rather than self-updating during terminal work.

## [0.1.0] - 2026-08-10

### Added

- The skill teaches `wait --done`: subscribing to a terminal another agent (or a human) is driving,
  which blocks until its command finishes and reports the `exit_code`. Any number of agents can
  hold one at once.
- The M suite: a multi-task performance benchmark measuring whether pairmux actually helps an
  agent, not just whether it is used correctly. `run.py --terminal-harness {pmx-cli,rawtmux,shell}`
  runs the same byte-identical task under the full ACI, a raw-tmux baseline with a parity
  cheat-sheet (`evals/harness/TERMINAL-HOWTO.md`), or the agent's bare shell tool — baselines hide
  pairmux behind a command-not-found stub. Episodes score fractionally from harness-agnostic
  subgoal ledgers (`score` and `subgoals` in results/summary). Pilot scenarios: M01 (triage board:
  server readiness + test suite + log needle, concurrently), M03 (credential checkpoint with a
  scripted human bot answering at whatever live terminal the agent offers via `handoff.json`),
  M07 (long non-interactive build — the honest control). Reference `golden.sh` solutions and
  `evals/test-scenarios.sh` validate fixtures/checks at zero model cost, and `evals/metrics.py`
  extracts wall time, tool calls, token usage, and anti-pattern counts from all three agents'
  transcripts into `metrics.jsonl`/`metrics.md`.

### Changed

- The handoff loop no longer teaches that `wait --human` ends only on a note. It also ends when the
  *human* is finished — the prompt is answered and the terminal is visibly moving again (`running`,
  with `wait --done` offered for following the command the rest of the way), or the command
  finishes outright (`done` + `exit_code`) — and returns no `output` in those cases, because the
  span it would quote is the span the human typed into. A note is now documented as how the human
  says *what* they did, not as the precondition for the agent to resume.
- A `timeout` is documented as "the human has not come yet", with the instruction to run the `next`
  hint — the same wait at a longer deadline — rather than act alone or change strategy.


- The skill now leads with what an exec-style shell tool cannot do at all — driving interactive
  programs in a real PTY, persistent shell state, and live human handoff — and demotes slow
  non-interactive commands to "use pairmux when they share that live terminal". The when-to-use
  boundary states plainly that a harness's own background execution often serves plain long
  builds/tests just as well.
- `run`'s documented contract is one quoted command argument (matching the MCP tool); the variadic
  form is now an `E_BAD_ARGS` with a corrected-quoting hint.
- The never-guess-secrets rule covers the broadened secret classes (PIN, OTP/MFA/verification
  codes, API keys, localized sudo prompts), states that recognition is best-effort and
  English-biased, teaches the quiet-`running`-on-a-credential-command handoff heuristic, and
  documents the `PAIRMUX_SECRET_PROMPT_RE` extension point.
- New `pairmux prune` coverage: cheat-sheet row, command reference, and a troubleshooting recipe
  for reclaiming huge journals (rotate with kill+new, then prune).

### Added

- Repeatable cross-agent eval runner (`evals/run.py`) for OpenCode, Claude Code, and Codex with range
  selection, repeats, model/timeout/output controls, dry runs, Codex sandbox selection, per-episode
  process-group timeouts, collision-free copied workspaces/socket/state, injection-safe shell PATH
  guards, a runner-owned pairmux execution broker with an in-memory lifecycle ledger, canonical
  project-local skill injection/hashing,
  explicit binary selection/hashing, interrupted-call proof for S05 expected-handoff outcomes, JSONL
  results, JSON/Markdown summaries, and model-free mock-agent tests.
- Canonical `pairmux` Agent Skill (`skills/pairmux/`): a ≤180-line `SKILL.md` (when to use pairmux vs a
  one-shot shell command, the golden loop, the iron rules, an envelope quick-read, and copy-paste
  examples with real `pairmux.v1` JSON), plus four progressive-disclosure references —
  `commands.md` (every command/flag and the full envelope schema), `interactive.md` (REPLs, pagers,
  `[y/N]`, the never-guess-secrets rule), `collaboration.md` (`attach`/`watch`/`note` and the human
  handoff loop), and `troubleshooting.md` (`E_BUSY`, dead terminals, `wait --pattern`/`--idle`
  gotchas, huge journals, sentinel mode).
- `install-map.md`: per-agent skills directories for Claude Code, Codex CLI, Gemini CLI, Cursor,
  OpenCode, GitHub Copilot CLI, Windsurf, Kiro, Amp, and the universal `~/.agents/skills/` alias (each
  marked verified or best-known with its source), install instructions for `pairmux skill install` /
  `npx skills add` / manual copy, and an AGENTS.md fallback for agents without native skills support.
- Eval suite `evals/` with scenarios S01–S10, each a `setup.sh` (isolated `PAIRMUX_SOCKET`/
  `PAIRMUX_STATE_DIR` under the scenario), a natural-language `TASK.md` (never naming a pairmux
  subcommand), and a `check.sh` that asserts outcomes via `pairmux --json`/journal files and greps the
  transcript for anti-patterns like `sleep`. Covers the basic loop, slow commands, needle-in-a-huge-log,
  `[y/N]` confirmations, password handoff, Python REPL, pager escape, background server + curl,
  Ctrl-C recovery, and note relay. Includes a shared `lib.sh`, `evals/README.md` (OpenCode, Claude
  Code, and Codex runners plus scoring), and `evals/RESULTS.md`.
- Repo scaffolding: `README.md`, `ChangeLog.md`, MIT `LICENSE`, and `.gitignore` (ignores scenario
  runtime dirs; keeps `RESULTS.md` tracked). All shell scripts are shellcheck-clean.

### Changed

- Eval checks resolve journals and indexes through both the legacy state layout and endpoint-identity
  `.sockets/<sha256(canonical-tmux-endpoint)>/` layout. Issued-content filtering understands OpenCode,
  Claude, and Codex JSON without treating aggregated tool output as agent-issued content.
- S05 accepts a human handoff only when the exact effective `wait --human` call remains blocked and
  is interrupted by the episode harness; a completed short wait cannot pass through transcript fallback.
- Skill guidance now treats `next` as contextual ordered hints, documents requested-condition `wait`
  behavior, and covers Bash/zsh hooks, Fish 4+ native OSC 133, Fish-safe sentinel fallback, and doctor
  completion tiers without conflating tiers with envelope modes.

[Unreleased]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.17.0...HEAD
[0.17.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.16.0...v0.17.0
[0.16.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.15.0...v0.16.0
[0.15.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.14.0...v0.15.0
[0.14.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.13.0...v0.14.0
[0.13.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.12.0...v0.13.0
[0.12.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.11.1...v0.12.0
[0.11.1]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/treeleaves30760/pairmux-skills/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/treeleaves30760/pairmux-skills/releases/tag/v0.1.0
