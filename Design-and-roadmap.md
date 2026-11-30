# Design and roadmap

## Status

Version 0.18.1 (see the [changelog](https://github.com/Beovulfo/herd-sdlc/blob/main/CHANGELOG.md)). Working and covered by unit tests that CI runs on Python 3.11, 3.12 and 3.13: the evidence harness (`plugin/scripts/herd.py`), the Stop gate, the run rules (red first, risk, frozen and verbatim human criteria, required fields at medium and high risk, the final report, commit before done), the quick route, project-type detection, the lint hook, the caveat log, zero-test flagging, the stop record, the guard hook, the six standard attacks (all logged before the first `herd verify`, which refuses without them), the hand-solved example frozen before the code, a design on a stronger model than the build (`[models]`, the `herd-designer` and `herd-builder` subagents and the design hook), the skip of an unchanged `herd verify` and the time per check, the `inputs` list, the opt-in `herd pr` step (draft and milestone flags, and a description that every `herd verify` refreshes), the opt-in worktree start for parallel tasks, the `--branch` option of `herd init` (0.18.1), short output by default, and the risk-floor module. Version 0.18.0 is the v0.15.0 plugin plus two guard fixes; the 0.16.0 and 0.17.0 changes were reverted (see [Benchmark](Benchmark)). Releases 0.2.7 to 0.3.0 were each built with Herd itself; 0.2.8 to 0.3.0 were opened as pull requests by `herd pr`. Benchmarked on one task ([Benchmark](Benchmark)): Sonnet and Haiku with 0.3.1, and Haiku with 0.12.0 and 0.12.1; the 0.14.0 design eval is on [Design eval](Design-eval). Not yet done: many live runs through the installed plugin across different project types, and issue-to-pull-request automation on GitHub (labelled issue to spec), which is still design work. `herd pr` covers only the last step: a finished local task opens a pull request with its evidence.

## The design behind it

Herd is built with its own method, using the [Elephant-Goldfish Model](https://github.com/google/elephant-goldfish-model): an Elephant agent with full context drafts, and Goldfish agents with no context check. The requirements and decisions are in the open:

- [`docs/PRD.md`](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/PRD.md): the product requirements, principles and roadmap.
- [`docs/designs/`](https://github.com/Beovulfo/herd-sdlc/tree/main/docs/designs): specs, each with its status at the top. Triage (used for the risk floor), the Arbiter (an agent that rules on findings) and Escalation (one issue to pause and ask a human) have tested modules in `plugin/scripts/`; the last two wait for the GitHub automation phase. Others cover the [v0.2 plan](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/designs/herd-coco-ideas.md), the [guardrails](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/designs/herd-guardrails.md), the [quality checks](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/designs/herd-quality-checks.md) and [fewer full verifies](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/designs/herd-verify-once.md).
- [`docs/spikes/`](https://github.com/Beovulfo/herd-sdlc/tree/main/docs/spikes): spike S1 ran EGM unattended on these features; the run logs say what each pass found and what broke.
- [`docs/backlog.md`](https://github.com/Beovulfo/herd-sdlc/blob/main/docs/backlog.md): ideas not yet planned, such as an optional Trail Code integration.

## Roadmap

Planned on 2026-11-30 from a review of Herd's own record and of other open-source agent workflows (superpowers, gstack, pstack, spec-kit, Kiro, and the writing of Simon Willison, Addy Osmani and Kent Beck). The finding: most agent workflow plugins publish no measured result, and Herd's one measured task is too narrow to carry a claim. So proof comes first, and each later milestone ships only if it passes its bar on that proof. Building starts after 2026-12-07; until then only docs change.

- **Now (v0.18.1):** local autopilot with evidence, a Sonnet design and a Haiku build by default, attacks planned before the code, the Stop gate and the run rules it enforces, a quick route, an opt-in `herd pr` step, an opt-in worktree start and a chosen task branch (`--branch`). Measured on one task: Haiku with Herd, 9 of 9 runs fully correct at $0.48 to $0.51 ([Benchmark](Benchmark)).
- **[M5 Proof](https://github.com/Beovulfo/herd-sdlc/milestone/12): Herd beats plain on a published suite.** Bar: Herd ties or beats plain Haiku and plain Sonnet on every task, 10 runs per arm, with 95% confidence intervals and stored runs anyone can rescore.
  - Explain the plain Sonnet score drop from 45.2 to 23.8 stores between two scoring methods ([#235](https://github.com/Beovulfo/herd-sdlc/issues/235)), store every published run ([#236](https://github.com/Beovulfo/herd-sdlc/issues/236)).
  - New tasks: the bus-transfer legs ([#237](https://github.com/Beovulfo/herd-sdlc/issues/237)), a bug fix in existing code ([#238](https://github.com/Beovulfo/herd-sdlc/issues/238)), a refactor of existing code ([#239](https://github.com/Beovulfo/herd-sdlc/issues/239)).
  - One suite report for all tasks ([#240](https://github.com/Beovulfo/herd-sdlc/issues/240)).
- **[M6 Subtract](https://github.com/Beovulfo/herd-sdlc/milestone/13): every rule earns its cost.** Bar: `herd.py` under 2500 lines (4111 today), quality not lower, cost 20% lower than 0.18.1.
  - Group every refusal and switch one group off per benchmark leg ([#241](https://github.com/Beovulfo/herd-sdlc/issues/241), [#242](https://github.com/Beovulfo/herd-sdlc/issues/242)), cut what earns nothing ([#243](https://github.com/Beovulfo/herd-sdlc/issues/243)), measure again ([#244](https://github.com/Beovulfo/herd-sdlc/issues/244)).
- **[M7 Request coverage](https://github.com/Beovulfo/herd-sdlc/milestone/14): a misread request cannot pass verify.** The largest losses so far came from the design reading the request too narrowly and the build matching that reading. Three layers, each decided by code and benchmarked before it ships. Bar: request misreads 0 of 10 runs on 2 or more tasks.
  - Every request sentence quoted verbatim by a requirement that names its criteria; uncovered sentences shown ([#245](https://github.com/Beovulfo/herd-sdlc/issues/245)).
  - Seeded property checks: an invariant run on many random inputs, the failing seed kept so it reproduces ([#246](https://github.com/Beovulfo/herd-sdlc/issues/246)).
  - An independent answer key: two designers solve cases from the request alone, and code compares their outputs ([#247](https://github.com/Beovulfo/herd-sdlc/issues/247)).
  - Each layer measured alone and together ([#248](https://github.com/Beovulfo/herd-sdlc/issues/248)).
- **[M8 Brownfield](https://github.com/Beovulfo/herd-sdlc/milestone/15): Herd protects existing code.** Bar: a gain on the bug-fix and refactor tasks, no loss on the others.
  - The project's own suite may not get worse ([#249](https://github.com/Beovulfo/herd-sdlc/issues/249)), tests and assertions may not drop without a recorded reason ([#250](https://github.com/Beovulfo/herd-sdlc/issues/250)), a spike on capping a session's cost ([#251](https://github.com/Beovulfo/herd-sdlc/issues/251)), the benchmark ([#252](https://github.com/Beovulfo/herd-sdlc/issues/252)).
- **[M9 Launch](https://github.com/Beovulfo/herd-sdlc/milestone/16): evidence-first public release.** Bar: install works without an SSH key, Herd is in the official plugin directory, the README opens on the suite table, the launch post is out.
  - [#253](https://github.com/Beovulfo/herd-sdlc/issues/253), [#254](https://github.com/Beovulfo/herd-sdlc/issues/254), [#255](https://github.com/Beovulfo/herd-sdlc/issues/255), [#256](https://github.com/Beovulfo/herd-sdlc/issues/256), [#257](https://github.com/Beovulfo/herd-sdlc/issues/257).
- **Later:** GitHub automation (a labelled issue becomes a spec, then a pull request, with the Arbiter and Escalation modules), a release gate for high-risk changes, and other agent harnesses.

## Development

```bash
python3 -m unittest discover -s tests -t .
ruff check .
claude plugin validate ./plugin
claude plugin validate .
```

Python standard library only, no dependencies. Try the plugin from a clone with `claude --plugin-dir /path/to/herd-sdlc/plugin`. When plugin files change, bump `version` in `plugin/.claude-plugin/plugin.json` and add a [changelog](https://github.com/Beovulfo/herd-sdlc/blob/main/CHANGELOG.md) entry, because `claude plugin update` compares version numbers only.
