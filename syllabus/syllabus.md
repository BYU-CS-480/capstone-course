# CS 480/481 Syllabus — Software Engineering Capstone

**Winter Semester 2027 · 6 credits · Draft for instructor review**

## Course description

CS 480 and CS 481 are taught together as one six-credit capstone course. Students work in teams of three or four to design and build a Level 3 agentic harness, following the principles in *Agentic Programming*. Each team uses its harness to build a demo project selected by the team. Students demonstrate both the harness and the project at the capstone celebration on April 13.

The course combines individual work, which establishes each student's understanding of harness construction, with team work, where students integrate and harden a shared harness and use it on a real project.

## Learning outcomes

By the end of the course, students should be able to:

1. Explain the architecture and human/agent boundaries of a Level 3 harness.
2. Build a story-centered workflow with planning, approval, implementation, testing, verification, bounded retry, escalation, and durable run artifacts.
3. Use GitHub Issues as a source of story briefs and reflect harness execution state on a GitHub project board.
4. Isolate story work using branches and Git worktrees, and safely resume interrupted runs.
5. Design an Inspector that turns findings into actionable issue briefs without making code changes on its own.
6. Use a team-built harness to deliver and explain a useful demo project.
7. Evaluate harness and project quality using evidence, tests, and human judgment.

## Course content and preparation

The primary reading is *Agentic Programming*. The schedule identifies assigned chapters. Chapter 7 is not assigned; students are expected to have experience beyond basic “vibe coding.” Reading preparation is a small part of the course grade and supports discussion and applied work.

The course website and assignment specifications are maintained in this GitHub repository. Canvas may be used for grade reporting and course announcements.

## Course format and calendar

The semester runs **January 6 through April 14, 2027**. The course begins with six closely spaced class meetings, followed by a small number of milestone-centered meetings and substantial team work time. The final capstone celebration and demo day is **Tuesday, April 13**. There is no class meeting on April 14.

No in-class project demos are planned. Teams demonstrate progress through repository artifacts, run evidence, and milestone submissions. The final celebration is the course's live demo event.

No class is planned on **January 18**, **February 15**, or **March 19** (spring break). The detailed schedule is a draft and should be checked for room and meeting-time details before publication.

## Team and individual work

Students complete an individual project idea and initial harness build before joining a team. Teams of three or four then select a demo project, write a three-iteration plan, build required harness capabilities, and use the harness on the project. Team submissions identify each member's contributions. Each student also submits an individual analysis and reflection.

### Required harness capabilities

By the final harness milestone, every team harness must demonstrate:

- Restartability: a run can resume safely after the harness process stops, using persisted state and artifacts rather than starting over blindly.
- A continuously available Inspector that evaluates completed work and creates actionable GitHub issue briefs. Findings do not directly modify project code.
- Story isolation using a separate branch and Git worktree for each story run.
- GitHub issue integration: the planner accepts a selected issue identifier from the command line and reads that issue as the brief.
- A GitHub project board whose status reflects execution state, including Planned, In Progress, Verification, Retry, Escalated, and Ready for Review.
- A human decision point: a person chooses an Inspector finding or an Assist Agent harness issue to turn into the next planned story.

The scratch adjudicator and appeal workflow is optional. See the [optional feature menu](../assignments/team/optional-features.md) for other choices.

## Grading

The following is a draft grading model. Percentages are course-grade points; team assignment scores are shared unless an assignment specifies an individual adjustment.

| Category / assignment | Weight |
|---|---:|
| Reading preparation | 5% |
| Individual project idea and team preference ranking | 2% |
| Individual initial harness build | 12% |
| Individual run analysis | 6% |
| Team demo project plan | 5% |
| Team Harness Iteration 1 | 10% |
| Team Demo Project Iteration 1 | 7% |
| Team Harness Iteration 2 | 10% |
| Team Demo Project Iteration 2 | 7% |
| Team Harness Iteration 3 | 6% |
| Team Demo Project Iteration 3 | 5% |
| Individual contribution record and reflection | 10% |
| Final demo materials and video | 5% |
| Capstone celebration demo | 10% |
| **Total** | **100%** |

Detailed rubrics are in the [assignment specifications](../assignments/assignments.md). The instructors may adjust weights and criteria before the course begins.

## Draft policies to complete

The following policies are intentionally left for the teaching team to finalize: prerequisites, late work, resubmissions, attendance, collaboration and contribution adjustments, academic integrity, AI use on course work, accessibility accommodations, and grade scale. The final syllabus should link to current BYU and Computer Science department policies where applicable.
