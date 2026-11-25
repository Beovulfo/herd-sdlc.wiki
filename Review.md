# Review

The review was removed in Herd 0.13.0. This page keeps its name so old links work.

Why, from the [changelog](https://github.com/Beovulfo/herd-sdlc/blob/main/CHANGELOG.md): the owner asked to remove the reviews and attack the plan early instead. On the bus task, review rounds were about 40% of Herd's cost, and 2 of 3 runs stopped at the review limit. On the supermarket task, 4 of 6 Sonnet runs stopped the same way.

What went: the `herd-reviewer` subagent and its SubagentStop hook; `herd review`, `herd review-brief` and `herd review-hook` (each now exits 2); the reviewer tier rules, the `[review]` setting and the review limit.

What stays: risk and triage, the required fields at medium and high risk, the human question at high risk, the guard, red first, frozen human criteria, the six [attacks](Attacks) and escalation after 3 failing verifies. The attacks are now all logged before the first `herd verify`, so they shape the design.

Known limits: no fresh-context look at the code, and bugs outside the attacks and criteria are not caught. In the Sonnet supermarket runs the review alone found real bugs. No model leg has measured 0.13.0.

A task started on 0.12.x still loads and finishes, and its review notes stay in the report.
