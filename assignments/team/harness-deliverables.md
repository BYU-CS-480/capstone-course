# Harness Deliverables Guide

This guide describes the deliverables named in the [harness iterations](harness-iterations.md) assignment. It explains what each one is; the assignment page lists which are due at each milestone. Section numbers refer to *[Agentic Programming](https://agenticprogrammingbook.com/)*. File names are examples, and your harness may use different ones.

## Milestone commit or tag

A Git tag or commit hash that marks the exact version of the harness to be graded. Work pushed after it is not part of the milestone.

If you need a later commit included, move the tag to that commit and push the updated tag:

```
git tag -f <tag-name> <commit>
git push --force origin refs/tags/<tag-name>
```

If you submitted a commit hash instead of a tag, resubmit with the new hash.

Moving the tag or resubmitting a hash after the deadline counts as a late submission under the [late policy](../../syllabus/syllabus.md#late-policy).

## Architecture and runbook document

A short document, kept in the harness repository, with two parts:

- **Architecture:** the harness's main components, its workflow stages, and where it stores state and artifacts.
- **Runbook:** the steps for operating the harness. Cover setup (prerequisites, configuration, and credentials needed, without including any secrets), planning and running a story, and recovering a run that was interrupted or escalated.

The setup and recovery steps are reproducible when someone outside the team can follow them on another machine and get a working harness, without asking the team for help.

## Story execution package

The complete record of one story's run, from GitHub issue to reviewable result. Most of it should come directly from the run directory your harness creates. Include:

- The source issue and the approved plan.
- The execution log: a time-ordered record of stage starts, completions, retries, and escalations.
- Stage artifacts: the files each stage produced, such as a change summary or patch.
- Test output and the independent verifier's result.
- The completion report: a short summary of the story, its outcome, the branch, and the evidence that supports the outcome.

*See Section 17.3 for run state and artifacts, and Section A.7 for a complete run with its event log and completion report.*

## Board evidence

Proof that the harness moved the story's project board item as the run progressed. Screenshots at each status, or a log of the harness's status updates alongside the item's history on GitHub, are both suitable.

*See Section 17.9. The book's example columns differ from this course's [required statuses](harness-iterations.md#shared-acceptance-principles); use the course's.*

## Failure-path output

Output from a run in which verification failed and the harness retried or escalated. Show what failed, what the harness did next, and how the run ended.

*See Sections 17.4, 17.5, and 17.8.*

## Restart demonstration

Evidence that a stopped run continues from where it left off. Stop the harness process on purpose partway through a run, then resume it. Include:

- The stage at which the run was stopped, and how.
- The persisted state and log from just before the stop.
- The log after resuming, showing that completed work was not repeated and verification was not skipped.

*See Section 18.6.*

## Inspector report

The Inspector's output from examining the project. For each finding, give the condition found, the files involved, its severity, the Inspector's confidence, and the supporting evidence. Link each actionable finding to the GitHub issue created from it.

*See Section 18.3.*

## Iteration retrospective

A brief team reflection on what worked, what did not, what the team will change in the next iteration, and the risks that remain.

## Acceptance evidence

A list of every required capability, plus the selected optional feature, with a link for each to the test, log, or artifact that shows it working.

## Team contribution note

A brief list of the milestone's main pieces of work, with who owned and who reviewed each one.
