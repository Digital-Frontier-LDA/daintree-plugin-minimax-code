# MiniMax Code — Daintree plugin

A user-scope Daintree plugin that registers the MiniMax Code CLI, `mcode`, as one launchable agent. The plugin is static: a single `agent:register` contribution, no activation, no main entry, no build output.

## The agent

| | |
| --- | --- |
| id | `mcode` |
| command | `mcode` (resolved on `PATH`) |
| discovery | `packages.npm`: `@minimax-ai/code` — passive: after a `PATH` miss, Daintree asks npm for its global prefix and checks `<prefix>/bin/mcode`; it never installs or updates anything |

## Launch forms

The agent declares an `initialPromptForm` so a launch prompt lands where the CLI reads it:

- **Interactive** — `mcode [prompt]`. The TUI takes the prompt as a bare positional argument; a launch with no prompt adds nothing.
- **Headless** — `mcode exec [prompt]`. A prompted headless launch runs the `exec` subcommand in place (subcommand `exec`, replacing `exec`; the agent declares no own args, so it lands straight after the command). The prompt then sits in the `exec` option scope, and `exec` answers and exits (`caveat: exits-after-reply`). A headless launch **without** a prompt projects to bare `mcode`, which is the TUI — the form (and its subcommand) applies only to launches that carry a prompt. See `EVIDENCE.md` and `fixtures/launch-v1.json` for that divergence and the reserved-word cases.

## Deliberately not declared

- **`resume`** — the pinned source shows `--session [id]` (picker when the id is omitted), `-c/--continue`, and a hidden `--resume`, but no verifiable session-id print to capture. Without exact capture/retention proof, Daintree does not auto-resume.
- **`detection`** — no regex state claims; the pane runs as an untracked named terminal.
- **`permissionBypassArgs`** — no automatic-approval flag. Headless defaults to the `smart` permission policy in this source, which is a source default, distinct from a policy guarantee; `full`/`off` remain the CLI's own explicit options.
- **`launchMcp`**, provider settings, install settings, `nativePaths` — none. npm discovery is sufficient for this candidate.
- **Control-looking prompts** — named static candidate: arbitrary control-looking prompts (option-shaped tokens, reserved subcommand names) are held at the offline admission policy only; the manifest claims no neutralization by quoting or a delimiter until proof (`EVIDENCE.md`, `fixtures/launch-v1.json`).

## Controls are the CLI's own

`--model`, `--effort`, `--permission smart|full|off` (default `smart`), `--output-format text|json|stream-json`, `--timeout`, `--max-steps`, and `--file` attachments are `mcode`'s own options (pinned source; see `EVIDENCE.md`). The manifest declares none of them and passes none by default.

## Contents

- `plugin.json` — the manifest (pinned schema, `engines.daintree >=0.54.0`, capability `agent:register`).
- `icons/mcode.svg` — an original static mark.
- `EVIDENCE.md`, `fixtures/` — authoring material, kept out of the packaged surface by `.dntrignore`.
