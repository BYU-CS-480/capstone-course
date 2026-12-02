# Optional Level 3 Harness Feature Menu

Teams should first complete the required workflow in the [harness iterations](harness-iterations.md). Choose at least one optional feature for Harness Iteration 3. A team may propose an equivalent Level 3 capability with instructor agreement.

## Feature choices

1. **Adjudicator with appeal path.** Use an adjudicator to evaluate whether a story meets its acceptance criteria; let a human appeal or override the adjudication with a recorded rationale. This feature is optional.
2. **Per-agent logs and run watcher.** Record agent-specific activity and provide a live or near-live view of the current stage and run health.
3. **Governance hooks.** Add configurable checks before or after selected stages, such as secret scanning, policy validation, or required artifact checks.
4. **Capacity-aware pause and resume.** Detect exhausted model/tool capacity, pause safely, and resume without losing completed work or duplicating effects.
5. **Durable history and Assist trend analysis.** Compare runs over time and let the Assist Agent identify recurring failures, slow stages, or repeated issue patterns, with evidence and proposed briefs.
6. **Inspector backlog grooming.** Group or prioritize related Inspector findings, identify duplicates, and suggest clearer acceptance criteria while leaving issue selection to a person.
7. **`l5-init` project setup.** Detect a supported project stack and create a harness configuration, instructions, and basic verification setup for a second repository.
8. **Safe parallel story execution.** Run independent stories concurrently using separate worktrees, with conflict/dependency checks and clear rules for shared resources.
9. **Environment pools or locks.** Coordinate access to shared services, test accounts, or limited environments so parallel stories do not corrupt one another.
10. **Multi-agent stage.** Use multiple agents within a stage with explicit coordination and a measurable quality or speed benefit. Treat this as experimental and keep a single-agent fallback.
11. **Execution budgets and stage reports.** Set bounded time/token/tool budgets and report stage-level usage and completion status.
12. **Review artifact automation.** Generate a pull request or structured review package with plan, change summary, tests, verifier evidence, and known limitations. Human review and merge remain required.

## Proposal format

For the selected feature, write a short issue brief that defines the user value, constraints, acceptance criteria, tests, and how it will be demonstrated. Identify its owner and dependencies. A feature is complete only when its behavior is tested and its evidence is included in the final harness package.

## Board reflection requirement

Moving GitHub project items across columns as the harness execution state changes is required for all teams; it is not counted as an optional feature. The board reflects execution state and must not become an alternative source of workflow decisions.
