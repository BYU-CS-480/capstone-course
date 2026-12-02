# Individual Assignment: Initial Level 3 Harness

**Weight:** 12%

## Purpose

Build a small, working story execution system individually. Use it to implement a status command in the harness itself. This gives every student direct experience with the architecture before joining a team.

Follow *[Agentic Programming](https://agenticprogrammingbook.com/)*, Chapter 17 and the Appendix through the status-command story in the “Harness Builds Itself” section. This assignment is a bounded first version; it is not expected to include all final team requirements such as GitHub integration, an Inspector, restartability, or parallel worktrees.

## Required behavior

Your harness must:

1. Accept a structured story brief and create a plan with implementation steps and verification requirements.
2. Present the plan for human approval before implementation begins.
3. Run a deterministic sequence of stages to implement the story, run tests, independently verify the result, and produce a completion report.
4. Preserve the outputs of each stage and make them available to later stages.
5. Handle failed verification with a bounded retry or a clear escalation to the human.
6. Include meaningful automated tests for the harness workflow.
7. Use the harness to implement a status command that reports useful state about the harness or its most recent run.

The human remains responsible for approving the plan and deciding what to do with an escalated run. The harness should not claim success without verification evidence.

## Deliverables

Submit:

- A link to the source repository and the commit corresponding to the submission.
- A successful end-to-end execution log showing the harness building its status command.
- Test output showing all required tests passing.
- The generated plan, stage artifacts, verification evidence, and completion report for the run.
- A short README explaining how to configure and run the harness, including any model or tool prerequisites.

Do not include API keys, tokens, or other secrets in the repository or logs.

## Rubric (12%)

| Criterion | Course points |
|---|---:|
| Structured brief, useful plan, and explicit human approval gate | 2% |
| Deterministic stage flow with artifacts passed between stages | 2% |
| Implementation, tests, and independent verification work end to end | 2% |
| Bounded retry or explicit escalation preserves useful failure evidence | 1.5% |
| Harness-built status command works and reports meaningful state | 1.5% |
| Automated tests cover success and at least one failure or recovery path | 1.5% |
| Reproducible run log, completion report, and setup documentation | 1.5% |

## Scope guidance

Keep the example small enough to finish within the assignment window. Demonstrate the control flow and evidence trail clearly; avoid adding features that are not needed to prove the basic story lifecycle.
