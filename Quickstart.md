# Quickstart

You need Claude Code, Python 3.11 or newer as `python3`, and a git repository. CI tests Python 3.11, 3.12 and 3.13. With an older `python3` the hooks stay silent and do nothing, and the CLI says which version it needs.

Since 0.14.0 the design and the build run on different models: by default Sonnet designs (criteria, a "be specific" second look, the six attacks) and Haiku builds. Herd tells your session which step to run itself and which to hand to its `herd-designer` or `herd-builder` subagent (`herd status` prints it). Change the models with `[models]` in `herd.toml` ([Settings](Settings)).

```text
/plugin marketplace add Beovulfo/herd-sdlc
/plugin install herd@herd-sdlc
```

The same from a terminal:

```bash
claude plugin marketplace add Beovulfo/herd-sdlc
claude plugin install herd@herd-sdlc
```

Optional, and recommended: Superpowers. Herd works without it and uses it for planning, test-first work and subagents when present:

```bash
claude plugin install superpowers@claude-plugins-official
```

Then, inside your project, in a new session:

```text
/herd:run Add a --json flag to the export command. Output must be valid JSON with every row.
```

Herd creates the task, writes criteria with checks and shows them to you, runs them once to see them fail, logs the six attacks before the build, builds on a `herd/<slug>` branch, tries to break the result, verifies, and ends with a six-line report that links the full evidence in `evidence.md`. High-risk changes get one approval question before building. For a trivial change, say "quick fix": one check, no ceremony. To plan with Herd how to prove a change for your project type, run `/herd:evidence`.

Two options are off by default; ask for them in the request, or switch them on in `herd.toml` ([settings](Settings)):

```text
/herd:run In its own worktree, add a --json flag to the export command. Open a draft PR when done.
```

The task then runs on a new branch in its own worktree, cut from the branch you are on, and ends with a pull request whose description is the evidence (`herd pr --draft`, and `--milestone NAME` for a milestone). Every later `herd verify` refreshes that description.
