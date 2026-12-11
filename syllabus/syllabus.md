# CS 480/481 Syllabus — Software Engineering Capstone

**6 credits**

## Course description

CS 480 and CS 481 are taught together as one six-credit capstone course. Students work in teams of three or four to design and build a Level 3 agentic harness, following the principles in *[Agentic Programming](https://agenticprogrammingbook.com/)*. Each team uses its harness to build a demo project selected by the team. Students demonstrate both the harness and the project at the capstone celebration near the end of the semester.

The course combines individual work, which establishes each student's understanding of harness construction, with team work, where students integrate and harden a shared harness and use it to build their demo project.

## Learning outcomes

By the end of the course, students should be able to:

1. Explain the architecture and human/agent boundaries of a Level 3 harness.
2. Build a story-centered workflow with planning, approval, implementation, testing, verification, bounded retry, escalation, and durable run artifacts.
3. Use GitHub Issues as a source of story briefs and reflect harness execution state on a GitHub project board.
4. Isolate story work using branches and Git worktrees, and safely resume interrupted runs.
5. Design an Inspector that turns findings into actionable issue briefs without making code changes on its own.
6. Use a team-built harness to deliver and explain a useful demo project.
7. Collaborate effectively on a team by planning work, coordinating contributions, integrating changes, and communicating decisions.
8. Evaluate harness and project quality using evidence, tests, and human judgment.

## Course content and preparation

The primary reading is from the book: *[Agentic Programming](https://agenticprogrammingbook.com/)*. The schedule identifies assigned chapters. Chapter 7 is not assigned; students are expected to have experience beyond basic “vibe coding.” Reading preparation is a small part of the course grade and supports discussion and applied work.

The course website and assignment specifications are maintained in this GitHub repository. Canvas will be used only for grade reporting, assignment submission, and course announcements.

## Course format

The course begins with six closely spaced class meetings, followed by a small number of milestone-centered meetings and substantial team work time. See the [course schedule](../schedule/course-schedule.md) for meeting and event information.

No in-class project demos are planned. Teams demonstrate progress through repository artifacts, run evidence, and milestone submissions. The final celebration is the course's live demo event.

## Team and individual work

Students complete an individual project idea and initial harness build before joining a team. Teams of three or four then select a demo project, write a three-iteration plan, build required harness capabilities, and use the harness to build the demo project. Team submissions identify each member's contributions. Each student also submits an individual analysis and reflection.

### Required harness capabilities

By the final harness milestone, every team harness must demonstrate:

- Basic story workflow execution, as shown in the [story workflow diagram](#story-workflow).
- Restartability: a run can resume safely after the harness process stops, using persisted state and artifacts rather than starting over blindly.
- A continuously available Inspector that evaluates completed work and creates actionable GitHub issue briefs. Findings do not directly modify project code.
- Story isolation using a separate branch and Git worktree for each story run.
- GitHub issue integration: the planner accepts a selected issue identifier from the command line and reads that issue as the brief.
- A GitHub project board whose status reflects execution state, including Planning, Planned, In Progress, Ready for Review, and Escalated.
- A human decision point: a person chooses an Inspector finding or an Assist Agent harness issue to turn into the next planned story.
- At least one additional harness feature from the [optional features menu](../assignments/team/optional-features.md).

#### Story workflow

![An approved story plan moves through implementation, testing, documentation, and verification. A failed verification retries implementation if allowed. The story ends as completed or escalated.](../images/story-workflow.png)

From *Agentic Programming*, Chapter 17.

## AI usage

This course uses the [BYU Computer Science AI usage levels](https://cs.byu.edu/department/ai-policy). The default level is **level 4, Full Use: "AI builds it. You specify and verify it."** It applies to all course work unless an assignment's instructions set a different level.

No programming is to be done manually in this course. AI writes the code; your job is to specify, review, and verify it.

## Grading

Percentages are course-grade points. Team assignment scores are shared unless an assignment specifies an individual adjustment.

| Category / assignment | Weight |
|---|---:|
| [Reading preparation](../assignments/individual/reading-preparation.md) | 5% |
| [Individual project idea and team preference ranking](../assignments/individual/project-idea.md) | 2% |
| [Individual initial harness build](../assignments/individual/initial-harness.md) | 12% |
| [Individual run analysis](../assignments/individual/run-analysis.md) | 6% |
| [Team demo project plan](../assignments/team/demo-project-plan.md) | 5% |
| [Team Harness Iteration 1](../assignments/team/harness-iterations.md#harness-iteration-1-github-backed-story-execution) | 10% |
| [Team Demo Project Iteration 1](../assignments/team/demo-project-iterations.md#iteration-1-thin-working-slice) | 7% |
| [Team Harness Iteration 2](../assignments/team/harness-iterations.md#harness-iteration-2-restartability-and-inspector) | 10% |
| [Team Demo Project Iteration 2](../assignments/team/demo-project-iterations.md#iteration-2-core-user-value) | 7% |
| [Team Harness Iteration 3](../assignments/team/harness-iterations.md#harness-iteration-3-hardening-and-team-selected-improvement) | 6% |
| [Team Demo Project Iteration 3](../assignments/team/demo-project-iterations.md#iteration-3-completion-and-release-candidate) | 5% |
| [Individual contribution record and reflection](../assignments/individual/contribution-reflection.md) | 10% |
| [Final demo materials and video](../assignments/team/final-capstone-demo.md#final-materials) | 5% |
| [Capstone celebration demo](../assignments/team/final-capstone-demo.md#live-capstone-celebration-demo) | 10% |
| **Total** | **100%** |

Detailed rubrics are in the [assignment specifications](../assignments/assignments.md).

## Late policy

10% penalty per school day late. Late penalties are capped at 50%, meaning that you will never receive more than a 50% late penalty, even if you submit something more than 5 days late.

Late penalties may be waived if extenuating circumstances exist. If you feel that this is your situation, please talk to your instructor. However, please note that "I had to do assignments for my other classes" and "I had to work extra hours at my job" are not considered extenuating circumstances. Extenuating circumstances are unusual things you could not have planned for.

Assignments may not be submitted for credit after the last day of classes for the semester.
