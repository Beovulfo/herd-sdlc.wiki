# How Herd works

Most agent workflows ask people to write long requirement lists, then trust the agent when it says "done". Herd flips that:

| You provide | The agent provides |
| --- | --- |
| A goal, and optionally criteria with a check for each | Plan, code, tests, attacks planned before the build, and **evidence** |

You review evidence (command output, commit SHA, timestamps), not process. The short version, with when to use Herd and when to think twice: [Why Herd](Why-Herd). What happens to everything a request leaves out: [How Herd fills the gaps](Filling-the-gaps).

**Why use it**
- **Done means proven.** `herd done` refuses until every check passes, with evidence newer than the last edit, the existing test suite shows no regression and the run rules hold. A session can still end before that; `herd status` says what is open, and `herd supervise` checks from outside the session.
- **Your words stay yours.** Criteria you write are quoted verbatim and never weakened: `herd done` refuses one that is not a quote of your request. Gaps are filled by the agent and marked `agent-proposed`.
- **Caveats surface early.** The agent must say what each check does not prove, try to break its own work, and log what it finds, so problems appear during the run, not after it.
- **Checks that test nothing are caught.** A check that exits 0 but ran zero tests is flagged instead of counted as proof.
- **The pull request is the evidence (opt-in).** `herd pr` opens a PR whose description shows what is proven and by which check, what is not, and how to reproduce it. It never merges.
- **Short by default.** Commands print a line or two, the agent ends with a six-line report, and the pull request collapses its details. The full detail is one flag or one file away.
- **Several tasks at once (opt-in).** `herd init --worktree` gives each task its own branch and git worktree, so several agents can work in one repository without touching each other.
- **Light.** A small Python CLI on the standard library, no dependencies, plain-text task files. It uses [Superpowers](https://github.com/obra/superpowers) when it is installed.

## The steps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Beovulfo/herd-sdlc/main/assets/workflow-dark.svg">
  <img src="https://raw.githubusercontent.com/Beovulfo/herd-sdlc/main/assets/workflow.svg" alt="How a Herd task runs: herd init, criteria, plan attacks, red first, build, break it, herd verify, herd done; guard hooks around the agent; herd supervise around it all">
</picture>

1. **Intake.** The task gets a folder, `.herd/tasks/<slug>/task.toml`, and a risk floor computed from path rules in `herd.toml` (migrations, auth, billing, and so on). The agent can raise the risk, never lower it. A trivial change takes the **quick route**: one criterion and one check, no criteria interview, no approval question. It is refused at a `high` risk floor and still ends in fresh passing evidence. A change to documentation only takes the **docs route** (`herd init --docs`, 0.24.0): no design step and no attacks, red first kept, and `herd done` refuses if any file that is not documentation changed. With `--worktree` (opt-in) the task starts on its own branch in its own git worktree: see [Several tasks at once](How-Herd-works#several-tasks-at-once).

2. **Criteria.** Every criterion has a `check`: a shell command where exit 0 means pass. Criteria you write are authoritative: the agent quotes your words, adds a `coverage` note saying what the check proves and what it does not. `herd done` refuses a `human` criterion that is not a verbatim quote of the request Herd recorded at `herd init`: your latest `/herd:run` message, read from the session log (`--request` counts only when there is none). Case, spacing, line wraps, quote marks, dashes, sentence punctuation and Markdown are ignored; words, numbers and operators are not. Your own rewording, recorded with `herd note --human-change "C1: <your words>"`, counts as a source. With no recorded request it is only a warning. Since 0.19.0 an empty `test_budget`, `known_limits` or `coverage`, or missing `inputs`, is a `herd check` warning, not a refusal. The `task.toml` that `herd init` writes shows the `[[inputs]]` table. A criterion with no check is `unchecked` and is never counted as met. `herd detect` proposes the project's real test command. Before any work, `herd verify` runs the checks once: they should fail (red first), and the report shows how many did.

   **Design on a stronger model.** On the standard route the criteria, the `inputs`, a "be specific" second look and the six attacks are the design, made on the `design` model (default Sonnet); the code is built on the `build` model (default Haiku). `herd status` says which step runs in your session and which in the `herd-designer` or `herd-builder` subagent. The second look is the fixed message `herd design-brief`, answered in the task's `ANSWERS.md` before the attacks: `herd done` refuses without it, and without a design on the `design` model. A hook records the designer's model in `design.json`, and the report and the PR name it. Settings: `[models]` in [Settings](Settings).

3. **Build.** Tests first, small steps, on a branch. Superpowers is used for planning, TDD and subagents when installed. `herd init` records the starting commit, the stash list and any files already uncommitted (those are yours, not the agent's, until the agent changes them; in Claude Code a hook moves the ones this session already edited back to the agent), so the first `herd verify` knows whether code was written before the checks, including code moved aside or stashed for that run (a check by file times and the stash list, not proof): if it was, the report says "red first not proven" and `herd done` waits for the agent's reason (`herd note --late-red`). The [guard hook](Hooks-and-guard) runs while the task is active.

4. **Break it.** The six standard attacks are planned before the build: on the standard route all of them are logged, each with a command or an `n/a:` reason, before the first `herd verify`, so they shape the design. After the build the agent tries to break the result. See [Attacks](Attacks). There is no review step: it was removed in 0.13.0 ([Review](Review)).

5. **Verify.** `herd verify` runs every check and stores evidence: status, exit code, output tail, commit SHA, a content id of the work done since the task started and a fingerprint of the workspace, a timestamp, how many checks failed on the first run (a check that was green before any work is visible), and the wall-clock time since `herd init`. A check that exits 0 but whose output says it ran zero tests (`Ran 0 tests`, `no tests ran`, `[no test files]` and the like) is marked in the evidence and the report warns about it. The warning is advisory. It also runs the `herd check` warnings every time, freezes the human criteria at the first run (changing or removing one later blocks `herd done` until the human's own words are recorded with `herd note --human-change "C1: ..."`, quoting the new text or saying it was dropped; the same holds for a changed check on a human criterion, and a changed check on an agent's criterion is shown; a change that only moves the human criteria toward your request needs no note: when every human criterion now quotes the request and every earlier human quote is still inside one of them, the changed ones are re-frozen with their checks, and the report and the PR list them for you to confirm), and counts failures in a row: after 3 on one criterion it says to escalate. The command prints one summary line plus only what needs attention. Each check records how long it took; the summary line ends with `(checks took N s)` and names each check over 60 s, as evidence only. When the work, `task.toml` and the attack notes are unchanged since the last full run, `herd verify` runs no check and keeps that evidence; `--fresh` runs every check.

6. **Done.** `herd done` runs every rule and the existing test suite once (the [regression gate](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/regression.md)): every test that passed at the start must still pass. A refusal names its rule. The Stop hook never blocks; it only records early stops ([Hooks and guard](Hooks-and-guard)). For a run nobody watches, `herd supervise` launches the agent, applies time, cost or token limits, retries from `herd resume-brief`, can run hidden acceptance tests, and judges done from outside the session.

### What changed in `herd done` since 0.24.1

- **Nothing proven** (0.24.2): a passing check that ran zero tests or skipped every test, a task with no criterion proven, a quick task whose check did not fail at the first verify or changed after it (unless a `--late-red` note says why), and a `red.json` or `frozen.json` that changed or went missing after the last verify (#410, #411, #414). `herd status` prints `verified:` before `herd done` passes, `done:` after, and `not done:` with each refusal it would give (#418).
- **Weakened tests** (0.24.3): test files that existed at `herd init`, or were written before the red run, lose a check line or gain a skip, without a `herd note --test-change` that quotes the request (#420, #439).
- **New failures** (0.24.3): the regression check at `herd done` blocks a test that newly fails, not only a lost pass: one the init baseline never saw or saw skipped (#416). A baseline that was unavailable at init is rebuilt once in a temporary worktree of the start commit (0.24.1).
- **Checks that change the work** (0.24.3): a file a check edits while `herd verify` runs; a gitignored file a check names is hashed, so editing it after verify makes the evidence stale (#413, #412).
- **Flaky or unproven checks** (0.24.3): a check whose result flips on the same work, until `herd note --fixed "<id>: <cause>"` (#421); a declared `[environment]` `build` or `typecheck` that fails (#428); a `herd note --fixed --check` that fails (#423). `herd verify --counter` runs every check against the code as at init; at high risk a check that still passes there is refused (#422).
- **Lifecycle races** (0.24.3): init, cancel, reopen and the end of `herd done` take turns on `.herd/lifecycle.lock`; done never completes a cancelled task. The TLA+ model in `tests/tla/` checks this (#431).

- **Frozen human checks** (0.24.6): after the first verify the guard denies an edit that changes a human criterion's check (rule `guard-human-check`). A PR that `herd pr` made a draft for red or running checks is marked ready once every check is green.
- **Faster runs** (0.24.7, 0.24.8): `herd init` no longer runs the regression suite when Herd can select single tests (the automatic unittest adapter and plain `pytest`). `herd done` runs the suite once, lists the start commit's tests, and reruns only the ones that do not pass now at the start commit. The start commit is checked out with `git worktree add`, or from a `git archive` when a sandbox denies writes in `.git`. The default regression timeout is 600 s (issue #451).

- **Faster `herd done`** (0.24.9 to 0.24.11): the unittest suite runs one module per process, at most 8 at once (`[regression] parallel = false` keeps one); a failure is rerun alone and decides only if it holds. The task's own test files run last and only once; a `herd done` on files that already passed the suite reuses that run; small test files that name a changed docs or config file run first and refuse at once. The run skill tells the agent never to run the whole suite itself.
- **Open notes that limit a criterion** (0.24.11): `herd note --open` needs `--limits <criterion id>` or `--limits none`, and `herd done` refuses while an open note limits a human criterion (rule `open-limits-human`).
- **Small fixes** (0.24.12): the run-first pass keeps the failures it found when its 30 s budget runs out; the guard lets one human check be restored at a time; the refusal for a missing `--refuses` says when the whole attack can be `n/a: <reason>`.

Every report ends with what Herd does not check: whether the change is worth building, UI and UX, maintainability and security, plus the changed `[floor] high` files (#426). `herd supervise --acceptance-ids FILE` makes hidden acceptance pass only when every listed test id passed (#415).

Skill guidance (0.24.4): criteria test each threshold at, just below and just above it, as given and expected values; generated-case attacks pair each property with one that rules out the trivial answer and print the seed; `/herd:evidence` drafts up to 5 critical user journeys for you to confirm when there is no `[regression] command`.

7. **Pull request (opt-in).** When the request asks for a PR, or `herd.toml` has `[pr] open = true`, `herd pr` pushes the task's `herd/<slug>` branch and opens a pull request whose description is the evidence: the result, what is proven and by which check, what is not proven (failing or unchecked criteria, coverage gaps, known limits, open caveats), then, collapsed, the run details, the caveat log and the commands to reproduce. Ask for a draft or a milestone and the agent adds `--draft` or `--milestone NAME`. Once the PR exists, every `herd verify` rewrites its description from the latest evidence, and `herd done` replaces it with the final evidence (run `herd pr` again any time; it shows stale evidence as stale). Lines after Herd's footer line, such as `Closes #N`, are kept; text above it is replaced. It needs a clean working tree, so the PR holds exactly the verified code. It leaves check output out of the description (it can hold secrets) but publishes the check commands, the criteria and the notes as written, so never put a secret in them. It pushes no other branch and never merges: you review the evidence and merge.


## Several tasks at once

Herd keeps a task's state in the checkout it runs in, so a plain `herd init` refuses while another task there is still active. To run several tasks in one repository, start each in its own worktree:

```text
$ herd init export-json "Add a --json flag to the export command" --worktree
created worktree <repo>/.claude/worktrees/herd-export-json on branch herd/export-json, cut from feature/reports. Work from there: in Claude Code, EnterWorktree with that path; otherwise cd into it. Run every herd command from it.
```

- **Its own branch, cut from where you are.** `herd/<slug>` starts at the current local branch, which is recorded as the task's base; `herd pr` opens the pull request against it. A plain `herd init` does the same in the current checkout, without a new folder.
- **Its own state.** The task's files live in the worktree. Other agents can start other tasks from the same branch at the same time; each task's commands see only its own task, and a duplicate task name fails without touching the first.
- **A forgotten move fails loudly.** `herd` commands run from the starting checkout for a task that lives in a worktree refuse and name the worktree.
- **Clean main checkout.** Herd adds `/.claude/worktrees/` and `.herd/` to the repository's own `.git/info/exclude` (never committed), so other tasks never show up in `git status` or a `git add -A`.
- **Make it the rule.** With `[worktree] required = true` in `herd.toml`, a plain `herd init` refuses outside a matching worktree.
- **Clean up after the merge** with `git worktree remove .claude/worktrees/herd-<slug>`. Uncommitted changes in the starting checkout are not carried over; Herd warns when there are some.

## Architecture

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Beovulfo/herd-sdlc/main/assets/architecture-dark.svg">
  <img src="https://raw.githubusercontent.com/Beovulfo/herd-sdlc/main/assets/architecture.svg" alt="Herd architecture: you, herd supervise, the coding agent with the Herd plugin, the herd CLI and its task records, the repository and GitHub">
</picture>

- **Short skills, details on demand, quality first.** The run skill holds the steps; the quick route, the worktree start, the adversarial pass and the PR step are separate files the agent must read in full when that step applies. Where skipping a step would cost quality, the CLI enforces it itself at `herd done`: the adversarial attacks, red first, the frozen human criteria, the design model and the commit. Budget tests keep the skills and the command output from growing back.
- **The skills are the method; the CLI is the referee.** The skills tell the agent what to do in each step. The CLI only records and checks: it runs the commands in `task.toml` and decides from their exit codes, never from what the agent says.
- **`herd done` enforces it.** It checks whether the stored evidence is passing, meets the run rules and still matches the workspace: a content id (a SHA-1 over every file that differs from the task's start commit, with its content, the same before and after a commit) plus a hash of `task.toml`. Any edit after `herd verify` makes the evidence stale; a commit alone does not, so `herd done` after a commit needs no second verify. `herd done` and `herd pr` then record the final commit as `head` (the verified one stays as `verified_head`). Outside git, and for evidence without a content id, the older fingerprint over `HEAD` and the diff decides. Herd finds the task from any subdirectory: the root is the nearest folder with `.herd/` or `herd.toml`, so a project in a subfolder of a repository keeps its own tasks.
- **State is plain files** in the project, one folder per task (in the task's own worktree when it has one), so a human can read, diff or delete it.
- **GitHub only when you opt in.** `herd pr` uses the `gh` CLI to push the task's branch and open its pull request. Nothing else talks to a service.
- **Two modules are not wired in yet.** `herd_arbiter.py` (rules on findings) and `herd_escalation.py` (one GitHub issue to pause and ask a human) are tested building blocks for the GitHub automation on the roadmap.

## Autonomy rules

- **Gaps never block.** Missing criteria or checks are filled in by the agent, marked `agent-proposed`, and listed for you.
- **Evidence over claims.** `passing` and `failing` come from commands. `unchecked` is listed and never counted as met.
- **Ask rarely, ask once.** The agent stops for an irreversible action, a real trade-off, or when stuck after 3 failed attempts on a criterion. It asks one question with numbered options.
- **Decisions are reported** in at most three lines: decision, reason, how to override.
- **Checks run as shell commands** from `task.toml`, in your repository, with your permissions. Treat a task file like code: read it, especially in a repository you do not trust.
- **Push only its own branch, never merge.** `herd pr` pushes only the task's `herd/<slug>` branch from a clean working tree and opens or updates its pull request. The merge is yours. During a task the guard hook denies `git push`, `gh pr merge` and the other irreversible commands the agent might type.
