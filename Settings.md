# Project settings (`herd.toml`)

All optional. Without a `herd.toml`, Herd uses the defaults below. This repository's [`herd.toml`](https://github.com/Beovulfo/herd-sdlc/blob/main/herd.toml) is an annotated example.

| Table | Default | What it does |
| --- | --- | --- |
| `[floor]` | `high`: `migrations/**`, `auth/**`, `billing/**`, `herd.toml`; `medium`: `api/**`; any other path is medium | Path rules for the risk floor; a high floor means one approval question and no quick route |
| `path_extensions` (top level) | `["py", "ts", "js", "sql", "toml", "json", "md"]` | File extensions `herd triage` reads as paths in a task description |
| `[worktree] required = true` | off | Every task must start in its own worktree (`herd init --worktree`) |
| `[pr] open = true` | off | `herd pr` may push the task branch and open its pull request without `--yes` |
| `[review]` | `tiers = ["haiku", "sonnet", "opus"]`, `step = 1` | Model tiers, lowest first (a model's tier is the first name its id contains), and how many tiers above the builder the reviewer must be (1: Haiku builds, Sonnet reviews; Opus reviews Opus; 0: the same model, the default in 0.8.0 and 0.9.0), capped at the top tier and at `sonnet` (a Sonnet builder gets a Sonnet reviewer), never below the builder's own tier |
| `[guard]` | the built-in lists | `protected_paths` (globs relative to the project root) and `deny_commands` (token prefixes such as `"npm publish"`) add to the guard's lists; nothing can remove a built-in entry |
| `[lint]` | off | Per-file lint after each edit, see below |

**Lint feedback after each edit (opt-in).** Add a `[lint]` table to your project's `herd.toml`:

```toml
[lint]
command = "ruff check {file}"
globs = ["**/*.py"]
timeout_s = 20
```

`timeout_s` is 20 by default and `globs` is `["**/*"]`. While a Herd task is active, each `Edit` or `Write` runs the command on that file, and a failure is handed back to the agent as context (it does not block). Other editing tools such as `MultiEdit` and `NotebookEdit` are not covered. The command comes from the repository and runs with your permissions, the same trust as a `check` in `task.toml`.
