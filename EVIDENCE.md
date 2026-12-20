# Evidence

Authoring material for `digitalfrontier.minimax-code`. Kept out of the packaged plugin surface by `.dntrignore`. All references are to pinned, offline sources; nothing here is a record of execution.

## 1. Published identity

- Package: `@minimax-ai/code`
- Published version pinned: `0.8.5` (npm metadata)
- npm `latest` at sample time: `0.8.8`
- The npm package is the discovery target (`packages.npm`). Discovery is passive: Daintree checks the npm global prefix (`npm config get prefix` → `<prefix>/bin/mcode`) and never installs or updates.

## 2. Pinned official source

- Repository: `https://github.com/MiniMax-AI/minimax-code`
- Tag: `v0.8.5`
- Commit: `bafeb38276f881d152fbb17848f81f3b063cdc9a`
- Read offline from the local read-only snapshot of the pinned tag supplied with the brief (the `minimax/` proof directory). Every cited file was verified by direct read.

Provenance caveat: matching version strings do not prove the source tree reproduces the published npm tarball (the snapshot's own note, `open-source-status.md:16`). The source pin is a pin of CLI behavior, not a provenance claim for npm bytes.

Stale-snapshot note: `open-source-status.md` still names the older baseline (TUI 0.7.2, line 3; npm 0.6.9 `latest` on 2026-10-13, line 11). The pins in this document (source tag `v0.8.5` = the commit above; published `0.8.5`; npm `latest` `0.8.8` at sample) supersede the stale docs.

## 3. CLI surface (pinned source, file:line)

### Root / interactive TUI

- name `mcode`, description, `enablePositionalOptions` — `program.ts:101-104`
- root action: TUI launch from the positional prompt — `program.ts:111-112`
- `[prompt]` positional ("task to execute in the interactive TUI") — `contract.ts:66`
- `-m, --model <provider/model>` — `contract.ts:76-78`
- `--session [id]` (picker when the id is omitted) — `contract.ts:87-90`; resolution — `contract.ts:124-127`
- `-c, --continue` (latest Session in the current workspace) — `contract.ts:91`
- `--tui-mode`, `--mode standard|lightweight` — `contract.ts:92-101`
- hidden `--resume <id>` (`.hideHelp()`) — `contract.ts:102`
- `allowExcessArguments(false).showHelpAfterError()` — `contract.ts:105`
- retired first words `git`, `changes`, `projects` — `contract.ts:15`; as the root positional they throw `'too many arguments'` — `contract.ts:121-123`
- session-flag exclusivity (`--session`, `--continue`, `--resume` cannot be combined) — `contract.ts:133-135`; `--mode lightweight requires a new Session` — `contract.ts:136-141`

### Reserved subcommands (top-level first words)

- `init` — `program.ts:131-141` (TUI with `initialPrompt: '/init'`, directory default `.`)
- `exec` — `program.ts:144-152` ("Run one prompt without starting the TUI")
- `exec review` — `program.ts:153-163` (fixed review task; `runExec(undefined, reviewOptions)`)
- `acp` — `program.ts:165-189`
- `login` — `program.ts:203-213`; `logout` — `program.ts:215-220`
- `update` — `program.ts:222-226`
- `telemetry` (`status`, `preview`) — `program.ts:228-242`
- `provider` — `program.ts:244-348` (TUI with `initialPrompt: '/provider'`)
- `plugin` — `program.ts:350-418` (TUI with `initialPrompt: '/plugins'`)
- `mcp` — `program.ts:420-465` (TUI with `initialPrompt: '/mcp'`)

### Headless `exec`

- `[prompt]` positional ("task to execute") — `contract.ts:188`
- `--model <provider/model>`, `--effort <level>` — `contract.ts:197-198`
- `--session <id>`, `--continue` — `contract.ts:218-219`
- `--permission smart|full|off`, default `smart` — `contract.ts:223-228`
- `--output-format text|json|stream-json` — `contract.ts:231`
- also `--input`, `--input-format`, `--cwd`, `--file` (repeatable), `--mode`, `--prompt-mode`, `--config`, `--timeout`, `--max-steps`, `--diagnostics-dir`, `--output-schema`, `-o/--output-last-message` — `contract.ts:189-246`
- the exec contract does **not** call `allowExcessArguments(false)` — `contract.ts:183-250` (contrast: the review contract does, `contract.ts:273`)

### Headless runtime

- permission mapping `smart→auto`, `full→bypassPermissions`, `off→off` — `run-exec-command.ts:151-162` (wired at `run-exec-command.ts:96`)
- surface `'headless'`; `ptcDefaultOn` for ordinary exec only — `run-exec-command.ts:88-90`
- `SIGINT`/`SIGTERM`/`SIGHUP` abort the invocation — `run-exec-command.ts:57-66` (listeners removed on exit, `run-exec-command.ts:145-147`)
- stdin fallback `readTuiStdinToEnd` — `run-exec-command.ts:168-184`; the invocation resolver that decides stdin use is not in the snapshot

### Process entry

- `.parseAsync(process.argv, { from: 'node' })` — `main.ts:214`
- process title `'minimax-code'` — `main.ts:21`
- Node version gate — `main.ts:103-109`

### Dispatch (commander 12.1.0)

- Dependency pin: the official MiniMax `pnpm-lock.yaml` lines 943-945 resolve Commander 12.1.0 — `https://github.com/MiniMax-AI/minimax-code/blob/bafeb38276f881d152fbb17848f81f3b063cdc9a/pnpm-lock.yaml#L943-L945`.
- Read-only commander source supplied for the pinned build: `lib/command.js` (commander 12.1.0).
- `_parseCommand` dispatches the first recognized operand to its subcommand — `commander lib/command.js:1448-1457`.
- Option/child routing: a recognized required option consumes its value (no value is an `optionMissingArgument`), an unrecognized option goes to `unknown`, and under positional options parsing stops at a subcommand — `commander lib/command.js:1659-1678,1725-1742`.
- Consequence: a reserved single-token first word dispatches its subcommand — `mcode exec` selects `exec`, `mcode init` selects `init`, and `mcode exec review` selects the child `review` path. Shell quoting preserves a token as one argv element but is removed before the CLI argv, so quoting does not neutralize a reserved word.

### Packaging

- workspace-internal name `@minimax/code`, `private: true`, version `0.8.5` — `package.json:2-4`
- `engines.node ">=22.19 <23 || >=24.2 <27"` — `package.json:10-12`
- `commander ^12` — `package.json:33`

## 4. Daintree-side ground truth (pinned schema commit `65dbea3a71e9cf6dc4f312cea5387f400000689e`)

- Agent contribution schema (strict; every field either used or deliberately omitted) — `electron/schemas/plugin/agents.ts:676-730`
- Prompt-form schema: exactly one `{prompt}` as a whole arg; subcommand word grammar; `caveat` enum — `electron/schemas/plugin/agents.ts:615-674`
- `packages` npm grammar (bare name, optionally scoped) — `electron/schemas/plugin/agents.ts:592-613`
- Prompt handling: prompt trimmed; form applied only when a prompt remains; subcommand searched among the agent's own args, else straight after the command; prompt quoted as one token — `shared/types/agentSettings.ts:1146-1188`
- Caller flags appended after everything the host built — `shared/utils/agentLaunchPlan.ts:388-398`, `shared/utils/callerLaunchFlags.ts:57-66`
- Offline caller gates: unknown agent id refused; model refusal — `shared/utils/agentLaunchValidation.ts:51-73,92-109`
- Manifest shape (strict; `$schema` accepted and never fetched; `scope` is `"project"`-only, so a user plugin omits it) — `electron/schemas/plugin/manifestShape.ts:223-497`
- `agent:register` capability gate for `contributes.agents` — `electron/schemas/plugin/validation/agents.ts:15-31`
- Built-in agent ids (no collision with `mcode`) — `shared/config/agentIds.ts:5-23`
- Name patterns (valid for `digitalfrontier.minimax-code` and `mcode`) — `electron/schemas/pluginIdentifiers.ts:13-15`
- Author schema — `electron/schemas/plugin/permissions.ts:30-35`
- Omitted `executableNames`: a bare lowercase command claims its own name for pane promotion — `electron/schemas/plugin/agents.ts:282-292`

## 5. Effective backend / effort / controls

CLI-own options for a headless run: `--model <provider/model>` (`contract.ts:197`), `--effort <level>` (`contract.ts:198`), `--permission smart|full|off` default `smart` (`contract.ts:223-228`, mapped at `run-exec-command.ts:151-162`), `--output-format text|json|stream-json` (`contract.ts:231`), `--timeout`/`--max-steps` (`contract.ts:229-230`), attachments via `--file` (`contract.ts:192-196`). These are the CLI's own controls: the manifest declares none of them, passes none by default, and declares no bypass. The headless `smart` default is a source default, distinct from a policy guarantee.

Linux proof: still held (not run offline for this draft).

## 6. Remaining gaps

- A headless launch with **no** prompt projects to bare `mcode` (the TUI), because the prompt form — and its `exec` subcommand — applies only to launches that carry a prompt (`shared/types/agentSettings.ts:1147-1153`). Recorded in `fixtures/launch-v1.json` (`headless-no-prompt`); a headless caller must carry a prompt.
- `--resume` is hidden (`.hideHelp()`, `contract.ts:102`) and there is no session-id print to capture, so no `resume` block is declared.
- The headless invocation resolver (`headless/invocation.ts`) is not in the snapshot: exec no-prompt stdin behavior is unverified.
- Reserved first-word dispatch is now verified from commander 12.1.0 (Dispatch subsection): reserved single-token names (`exec`, `init`, `review` under `exec`, and the other top-level commands) select their subcommand; quoting does not neutralize them. They are held at the offline admission policy only — not claimed as prompts and not refused by a host gate. An option-shaped prompt token is judged by the option scope of the selected command (root `-m` is a required model option with no value -> missing-argument; `exec` has `--model` and no `-m` alias).
- npm `latest` (0.8.8 at sample) is ahead of the pinned published version (0.8.5).
