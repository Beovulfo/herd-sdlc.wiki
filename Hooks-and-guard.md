# Hooks and guard

The hooks are the Stop record (`herd stop-record`), the pre-init hook (`herd preinit`, before `herd init` and `herd status`), the guard (`herd guard`), the design hook (`herd design-hook`, when the `herd-designer` or `herd-judge` subagent stops) and the optional lint hook (`herd lint`). [Commands](Commands) lists each one and [Settings](Settings) the lint hook.

## Guard

While the task is active, a guard hook denies, with a reason, edits to secrets (`.env` in any folder, keys, `.git`; `.env.example` stays editable) and to Herd's own state files, and irreversible commands in any part of a chain, inside `if` or `for` blocks and behind `sudo` or `env`: `git push` (publish with `herd pr`), `git reset --hard`, `git clean -f`, `git branch -D`, `git checkout -- .` (or `.`, or `-f`), `git restore .`, `git stash drop` or `clear`, `git switch -f`, `git commit --no-verify`, `gh pr merge`, `gh repo delete`, `rm -rf` of `/`, `~` or the current folder. Quoted text, heredoc bodies and `#` comments are not read as commands. `[guard]` in `herd.toml` adds paths and commands; it cannot remove any. Running Herd's hook commands by hand (`herd preinit`, `herd guard`, `herd design-hook`) is denied too.

With no task active, the guard also enforces `herd init` first (rule `guard-init-first`): in a session whose latest `/herd:run` message has no successful `herd init` or `herd reopen` after it, an edit inside the project is denied, so red first can be proven. After that session's `herd done`, an edit is denied until `herd reopen` (rule `guard-done-final`). Since 0.23.1, shell commands that write into the project count as edits too: `sed -i`, `cat >`, `tee`, `cp`, `mv`, `rm` and a python, node or ruby heredoc or `-c` that writes files. Read-only commands, test runs, herd's own commands and writes outside the project pass. Since 0.23.2, `$VAR` paths are expanded from the environment, so a write under `$TMPDIR` passes, and a grep for the text "herd done" no longer counts as running it. A script file that writes is still not seen.

Since 0.24.6, after the first `herd verify` the guard denies an Edit, Write or MultiEdit that changes the check of a human criterion in `task.toml`, and names the check to keep (rule `guard-human-check`). A `herd note --human-change` for that id, and narrowing a shared human check, are still allowed.

## Stop record (the Stop hook never blocks)

Until 0.19.0 a Stop hook, the Stop gate, kept a session from ending until the checks passed. It was removed (issue
#297): `herd done` alone decides, with every rule the gate had (`herd rules` lists them). Since 0.23.0 the Stop hook
is `herd stop-record`. It never blocks: when a turn ends while a task is active, it appends one line to the task's
`stops.jsonl` (host, session, whether `herd done` was tried, the evidence state, the open problems), in Claude Code
and Codex. With no task it writes nothing. A refused `herd done` is recorded in `done-refused`.

To drop a task, `herd cancel` closes it, keeps its files as a record and writes `stopped.json`: why it stopped, the
problems left and the evidence state. `herd status` prints that first, and `herd status --json` prints the record.

A session can still end before `herd done`. For a run nobody watches, `herd supervise` runs the agent and judges done
from outside the session, with limits, retries from `herd resume-brief` and optional hidden acceptance tests
([How Herd works](How-Herd-works)).

Since 0.24.12 the guard lets an edit restore one human criterion's check while another one is still changed, so a
`herd done` that asks to restore both can be satisfied one edit at a time.
