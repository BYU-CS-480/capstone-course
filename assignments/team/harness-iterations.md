# Team Assignment: Harness Iterations

**Team size:** 3–4 students · **Total weight:** 26% across three milestones

The harness is a tool for building and verifying software and will be used to build the team's demo project. Each milestone should leave the team with a usable, tested system. Add the optional Level 3 features from the [feature menu](optional-features.md) only after the required workflow is demonstrable.

## Shared acceptance principles

- A story is a structured brief with a goal, constraints, acceptance criteria, and verification requirements.
- GitHub Issues are the source of briefs. A human chooses an issue and invokes the planner with an issue identifier, for example `l5-plan 123`. The planner fetches the issue and creates a plan for human review.
- The Inspector runs as part of the harness workflow and files its findings as GitHub issues. It does not alter code or start implementation. A person chooses an Inspector issue or a harness issue identified by the Assist Agent for a later planning run.
- The project board reflects harness state. It is a view of execution state, not an independent workflow engine. At minimum, reflect Planning, Planned, In Progress, Ready for Review, and Escalated. A story stays In Progress during verification and retries.
- Each story executes in its own branch and Git worktree. The main checkout must remain isolated from story changes until a person reviews and integrates them.
- Runs retain enough structured state, logs, and artifacts to understand what happened and to resume safely where specified.
- Tests and verification evidence must support completion claims. A green test run alone is not proof that all acceptance criteria are met.

## Harness Iteration 1: GitHub-backed story execution

**Weight:** 10%

### Build

Turn the team's individual prototypes into one shared harness that can take a GitHub issue from selection through a reviewable result.

### Required capabilities

1. Team repository has a runnable harness, setup instructions, and a small example issue/brief.
2. `l5-plan <number>` reads the specified issue from the team's GitHub repository and produces a structured plan with file-change expectations and verification criteria.
3. A person reviews and approves the plan before execution.
4. The coordinator runs a deterministic set of stages and preserves stage outputs as artifacts.
5. A story runs on a dedicated branch and Git worktree. The run records the issue ID, branch, worktree, and resulting commit or diff.
6. Tests and an independent verifier assess the result; failed verification follows a bounded retry or escalates with evidence.
7. GitHub project status is updated to reflect the run states: Planning → Planned → In Progress, then Ready for Review after successful verification or Escalated when the harness cannot complete the story.
8. A human reviews the result before merge or integration. The harness must not merge unreviewed code.

### Deliverables

Linked items are described in the [deliverables guide](harness-deliverables.md).

- Repository and pinned [milestone commit/tag](harness-deliverables.md#milestone-commit-or-tag).
- A short [architecture and runbook document](harness-deliverables.md#architecture-and-runbook-document).
- One end-to-end [story execution package](harness-deliverables.md#story-execution-package): the issue-to-result execution log and its plan, stage artifacts, test output, verification result, and completion report.
- [Evidence that the project board followed the run state](harness-deliverables.md#board-evidence).
- Test output for successful execution and at least one [failure/retry or escalation path](harness-deliverables.md#failure-path-output).
- A brief [team contribution note](harness-deliverables.md#team-contribution-note) identifying owners and reviewers.

### Rubric (10%)

| Criterion | Course points |
|---|---:|
| GitHub issue retrieval and useful structured plan | 1.5% |
| Human plan approval and deterministic stage execution | 1.5% |
| Branch/worktree isolation and traceable issue/run metadata | 2% |
| Testing, independent verification, and bounded failure handling | 2% |
| Accurate board status reflection across required states | 1.5% |
| Reproducible documentation, evidence, and shared team contribution | 1.5% |

## Harness Iteration 2: Restartability and Inspector

**Weight:** 10%

### Build

Make runs restartable and add the Inspector-to-issue feedback loop. The Inspector should identify useful follow-up work while leaving prioritization and code changes to people.

### Required capabilities

1. Persist run state and artifacts so the harness can stop and resume without losing the issue, plan, completed stages, approvals, and verification history.
2. Demonstrate recovery after an intentional process stop at a documented stage. Resume without duplicating completed side effects or silently skipping verification.
3. Run the Inspector after a completed or otherwise configured review point. It examines the project and available run evidence against explicit criteria.
4. Convert each actionable Inspector finding into a GitHub issue brief with a concise title/body, evidence, scope, and acceptance criteria. Avoid duplicate issues where practical by using a stable finding identity or an equivalent deduplication method.
5. Inspector findings do not cause implementation, planning, or code changes. A human chooses which issue to run later by passing its issue ID to the planner.
6. Board status stays synchronized as runs are planned, executed, resumed, escalated, and made ready for review.
7. Keep a trace from source issue → run → branch/worktree → verification → Inspector findings/issues.

### Deliverables

Linked items are described in the [deliverables guide](harness-deliverables.md).

- Repository and [milestone commit/tag](harness-deliverables.md#milestone-commit-or-tag).
- A [restart demonstration](harness-deliverables.md#restart-demonstration) with before-stop and after-resume logs and persisted state.
- [Inspector report](harness-deliverables.md#inspector-report) and the GitHub issues created from its findings.
- A demonstration where a person selects one Inspector issue and plans it with the CLI.
- Tests for restart, issue creation, and board state transitions, including failure handling.
- Updated [runbook](harness-deliverables.md#architecture-and-runbook-document) and an [iteration retrospective](harness-deliverables.md#iteration-retrospective) with remaining risks.

### Rubric (10%)

| Criterion | Course points |
|---|---:|
| Durable run state and correct restart behavior | 2.5% |
| Inspector produces grounded, actionable findings | 2% |
| Findings become usable GitHub issue briefs with useful evidence | 2% |
| Human selection boundary is preserved; no autonomous code changes | 1% |
| Board reflects execution state through recovery and outcomes | 1% |
| Tests, docs, traceability, and retrospective | 1.5% |

## Harness Iteration 3: Hardening and team-selected improvement

**Weight:** 6%

### Build

Harden the required workflow, add one feature chosen from the [optional feature menu](optional-features.md), and implement one improvement suggested by either the Inspector or the Assist Agent based on actual use of the harness. The team selects and approves the improvement as a story; the Assist Agent or Inspector does not make code changes directly.

### Required capabilities

1. Demonstrate the final required feature set: restartability, Inspector-to-issue flow, per-story branch/worktree isolation, GitHub issue planning, and project board execution-state reflection.
2. Complete and document one optional feature chosen by the team.
3. Select one grounded harness improvement from an Inspector issue or Assist Agent recommendation and implement it through the normal issue → plan approval → isolated run → verification workflow.
4. Show end-to-end traceability and recovery behavior on a realistic story from the demo project.
5. Resolve high-priority reliability issues, document limitations, and provide a reproducible [setup and recovery procedure](harness-deliverables.md#architecture-and-runbook-document).

### Deliverables

Linked items are described in the [deliverables guide](harness-deliverables.md).

- Final harness repository state and [release tag/commit](harness-deliverables.md#milestone-commit-or-tag).
- [Acceptance evidence](harness-deliverables.md#acceptance-evidence) for every required capability and the selected optional feature.
- Link to the Inspector/Assist-suggested issue and the implemented improvement story.
- Final tests, a [restart/recovery run](harness-deliverables.md#restart-demonstration), and a representative [story execution package](harness-deliverables.md#story-execution-package).
- Short [architecture/runbook](harness-deliverables.md#architecture-and-runbook-document) updates and known limitations.
- [Team contribution note](harness-deliverables.md#team-contribution-note).

### Rubric (6%)

| Criterion | Course points |
|---|---:|
| Required Level 3 capabilities work together and are evidenced | 2% |
| Team-selected optional feature is useful and complete | 1% |
| Inspector/Assist-suggested issue is selected by a human and implemented through the harness | 1% |
| Reliability, recovery, tests, and traceability are convincing | 1% |
| Documentation, known limitations, and contribution evidence | 1% |
