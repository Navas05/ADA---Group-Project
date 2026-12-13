# Scrum Report: Delivery 3

<!-- SECTION:1.1 -->

## 1. Team Identification

| Full Name               | Role in Submission 3                                                                  |
| ----------------------- | ------------------------------------------------------------------------------------- |
| Juan Miguel Reyes Pérez | **Scrum Master** · User manual (administration)                                       |
| Álvaro Navas Martínez   | Interface design (Employee screens, style guide, wireframes document) · AI prototype  |
| Javier Pérez Rubio      | Interface design (Administration screens, navigation model) · User manual (employee)  |
| Daniel Ortega Casado    | Design patterns (selection, creational and behavioral)                                |
| Antonio Doblás Sánchez  | Design patterns (structural, whole class diagram) · Consistency review · Presentation |

**Scrum Master justification:** the team keeps rotating the role so that every member coordinates one submission. Juan Miguel was chosen for Submission 3 in the meeting of 22/11/2026 for some reasons: he had not been Scrum Master yet and he prepared the Submission 2 presentation, useful for a delivery whose artifacts (interface, patterns and manual) depend on all the previous ones. Daniel, the previous Scrum Master, helped him during the first week to configure the new GitHub Project.

### Distribution of responsibilities

| Member                  | Main responsibilities in Submission 3                                                                                                                                                                                                      | Issues                        |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------- |
| Juan Miguel Reyes Pérez | Scrum Master: GitHub Project and sprint setup, meeting minutes, Scrum Report, board screenshots, PDF export and Campus Virtual delivery. User manual: administrator and superadministrator chapters, automatic processes, troubleshooting. | #38 – #43, #57, #59, #60, #62 |
| Álvaro Navas Martínez   | UI style guide and common layout, Employee wireframes, wireframes document with associated use cases, AI prototype.                                                                                                                        | #44, #45, #46, #49, #61, #66  |
| Javier Pérez Rubio      | Administrator and Superadministrator wireframes, navigation model, user manual (introduction, getting started and employee chapter).                                                                                                       | #44, #47, #48, #57, #58, #64  |
| Daniel Ortega Casado    | Pattern selection and justification, creational patterns (Singleton, Builder), behavioral patterns (Observer, State, Strategy).                                                                                                            | #50, #51, #52, #54, #65       |
| Antonio Doblás Sánchez  | Structural patterns (Adapter, Facade, Proxy), whole class diagram with patterns, consistency review and traceability, submission presentation.                                                                                             | #50, #53, #55, #56, #63, #67  |

Parent issues were assigned to a pair (interface: Álvaro + Javier; patterns: Daniel + Antonio; manual: Javier + Juan Miguel) so that every artifact had an author and a second person who knew it in depth and reviewed it. All members reviewed the final version of every artifact and completed their own internal peer evaluation (balls method).

## 2. Work Organization

Work on Submission 3 started on **22/11/2026**, after the presentation of Submission 2, and was divided into two sprints.

- **Product Backlog:** all the work required by the Submission 3 statement was broken down into issues with one parent issue and some sub-issues each:
  - #38 Complete Scrum Report → #39 Initial structure, #40 Sprint #1, #41 Sprint #2, #42 Board screenshots, #43 Export deliverables to PDF and prepare .zip
  - #44 Graphical User Interface Design → #45 UI style guide and common layout, #46 Employee wireframes, #47 Administrator & Superadministrator wireframes, #48 Navigation model, #49 Wireframes document with associated use cases
  - #50 Design Patterns → #51 Selection and justification, #52 Creational (Singleton, Builder), #53 Structural (Adapter, Facade, Proxy), #54 Behavioral (Observer, State, Strategy), #55 Whole class diagram, #56 Consistency review
  - #57 User Manual → #58 Getting started and Employee operations, #59 Administrator & Superadministrator operations
  - #60 Internal peer evaluation → #61 – #65 (one per member)
  - #66 Extra: AI prototype, #67 Submission presentation
- **Sprint Backlog:** at each Sprint Planning the issues of the sprint were given the value of the custom field **Sprint** (_Sprint 1_ / _Sprint 2_), moved from _Backlog_ to _Ready_ and **assigned in GitHub to the member responsible**. Items without sprint stay in _Backlog_ as Product Backlog.
- **Board fields:** _Status_ (Backlog, Ready, In progress, In review, Done), _Sprint_, _Priority_ (High / Medium / Low), _Estimate_ (hours), assignees, labels (`type: scrum`, `type: ui`, `type: diagram`, `type: documentation`, `type: evaluation`, `type: presentation`, `type: ai`) and the milestone **Submission 3** (due 15/12/2026). Two views: a _Backlog_ table grouped by Sprint and a _Board_ (Kanban) grouped by Status.
- **Definition of Done:** a task was moved to _Done_ only when (1) its files were pushed to the `sprint3` branch with a commit that references the issue, (2) it had been reviewed by another member and (3) its diagrams rendered without errors.
- **Meetings:** the team met **every Sunday at 11:00** (online, average duration one hour). Sprint Planning, follow-up and Sprint Review/Retrospective were held in these meetings. Between meetings the coordination was done through the team's group chat, including a written mid-week check-in on Wednesday 09/12 (improvement agreed in the Submission 2 retrospective).
- **Version control:** all the work was done in the `sprint3` branch, created from `main` after Submission 2. Every commit includes the issue number (e.g. `Closes #46`), so the board shows the commits of each task. New Submission 3 artifacts follow the structure of the Operations Guide: sources in `doc/src/` and deliverables in `doc/`. The branch was merged into `main` with a pull request at the end of Sprint 2.

<!-- SECTION:1.2 -->

## 3. Meetings Held

### Meeting 1 – Sprint 1 Planning

- **Date:** Sunday 22/11/2026
- **Time:** 11:00 – 12:10 (70 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - Reading of the Submission 3 statement and of section 4.5 of the Operations Guide.
  - Election of the new Scrum Master (Juan Miguel) and handover from Daniel.
  - Follow-up of the Submission 2 retrospective actions: dependencies between artifacts must be decided at planning, the board must be updated when a task changes, and FR-08 must be decided.
  - Dependency map of the delivery: wireframes → navigation model → user manual, and pattern selection → pattern diagrams → whole class diagram → consistency review.
  - Choice of tools: **PlantUML Salt** for the wireframes (Álvaro had started a draft in Figma, see problem P1), PlantUML class and state diagrams for patterns and navigation, Markdown + PDF for documents.
  - Criteria to accept a design pattern: it must solve a real problem of our design, be traceable to a use case or requirement, and not break the previous models.
- **Agreements / tasks assigned for Sprint 1:**
  - **Juan Miguel:** create the GitHub Project, the fields and the issues; initial structure of the Scrum Report (#39).
  - **Álvaro:** style guide and common layout (#45) **before** any screen, then Employee wireframes (#46).
  - **Javier:** Administrator and Superadministrator wireframes (#47) using Álvaro's layout.
  - **Daniel:** pattern candidates and justification (#51), then creational patterns (#52).
  - **Antonio:** structural patterns (#53).
  - **All:** read again the use cases of Submission 1, since every wireframe must cite the steps it implements.

### Meeting 2 – Sprint 1 Follow-up

- **Date:** Sunday 29/11/2026
- **Time:** 11:00 – 12:00 (60 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - Review of the style guide and of the first Employee wireframes (W-00 to W-03c). Comparison with Javier's first admin screens: different menus and different names for the same buttons (problem P2).
  - Review of the pattern selection: 8 patterns accepted (2 creational, 3 structural, 3 behavioral); Factory Method, Abstract Factory, Command, Decorator and Template Method discussed and rejected (reasons in `design_patterns.md`).
  - Discussion on whether `MessageSender` is an Adapter or a Strategy (problem P3) and on whether the Proxy duplicates `checkPermission()` (problem P4).
  - **Decision on FR-08** (annual review campaign): out of scope of this design, documented in the consistency review and the manual (problem P12).
  - Javier warned that he would have less time during the week of 30/11 because of a project deadline in another course (problem P5).
- **Agreements / tasks assigned until the end of Sprint 1:**
  - **Álvaro and Javier:** apply the common layout and the fixed vocabulary to every screen.
  - **Antonio:** finish Adapter and Facade; rewrite the Proxy as a client-scope protection proxy that reuses `User.canAccessClient()`.
  - **Daniel:** finish Singleton and Builder and, as he had time left, start the behavioral patterns earlier than planned.
  - **Juan Miguel:** update the board and prepare the Sprint 1 section of the report (#40).

### Meeting 3 – Sprint 1 Review & Retrospective / Sprint 2 Planning

- **Date:** Sunday 06/12/2026
- **Time:** 11:00 – 12:15 (75 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - **Review:** #39, #45, #46, #51 and #52 done. #47 (5 of 9 admin screens finished) and #53 (Proxy pending review) moved to _In review_ and carried over to Sprint 2.
  - **Retrospective:** the style guide first was a good decision but came too late for Javier's first screens; the dependency map avoided blocked tasks; the pattern discussions in the meeting were useful but long.
  - **"UI freeze":** from 08/12 no screen changes its structure, so that the user manual can be written on stable wireframes (problem P11).
  - **Sprint 2 Planning:** navigation model, behavioral patterns, whole class diagram, consistency review, user manual, AI prototype, presentation and delivery.
- **Agreements / tasks assigned for Sprint 2:**
  - **Javier:** finish #47 by 08/12, navigation model (#48), user manual chapters 1-4 (#58).
  - **Álvaro:** wireframes document with the associated use cases (#49) and AI prototype (#66).
  - **Daniel:** behavioral patterns (#54).
  - **Antonio:** close #53, whole class diagram (#55), consistency review (#56) and presentation (#67).
  - **Juan Miguel:** user manual chapters 5-10 (#59), board screenshots, Scrum Report and delivery (#40 – #43).
  - Rule for shared files: only one person edits each section of `design_patterns.md` and `user_manual.md`, and always after `git pull` (problem P10).

### Meeting 4 – Sprint 2 Review & Retrospective

- **Date:** Sunday 13/12/2026

_To be completed._

## 4. Sprints Performed

### Sprint 1

- **Start date:** 22/11/2026
- **End date:** 05/12/2026
- **Sprint Goal:** Design the interface of every use case with a human actor following a common style, and select, justify and model the creational and structural design patterns.
- **Planned tasks:**
  - #39 Scrum Report – initial structure (Juan Miguel)
  - #45 UI style guide and common layout (Álvaro)
  - #46 Employee wireframes: W-00 – W-05 (Álvaro)
  - #47 Administrator & Superadministrator wireframes: W-06 – W-13 (Javier)
  - #51 Pattern selection and justification (Daniel)
  - #52 Creational patterns: Singleton and Builder (Daniel)
  - #53 Structural patterns: Adapter, Facade and Proxy (Antonio)
- **Completed tasks:** #39, #45, #46, #51 and #52. #47 and #53 reached _In review_ and were finished at the start of Sprint 2 (problems P2, P4, P5).
- **Meetings held:** 2 (22/11/2026 and 29/11/2026), plus the review held on 06/12/2026.
- **Issues encountered:** wireframe tool change (P1), inconsistent layouts between the two wireframe authors (P2), Adapter vs Strategy confusion (P3), Proxy overlapping with the permission check (P4), reduced availability of one member (P5).
- **Solutions applied:** PlantUML Salt with a shared `_layout.iuml`; style guide with fixed vocabulary; clear documentation of the role of each pattern; protection proxy focused on client scope; Daniel advanced part of his Sprint 2 work.

#### Board Status at Sprint Planning

![Sprint 1 Planning - backlog](../img/sub3_sprint1_planning_table.png)
![Sprint 1 Planning - board](../img/sub3_sprint1_planning_board.png)

#### Board Status at Sprint Retrospective

![Sprint 1 Retrospective - backlog](../img/sub3_sprint1_retrospective_table.png)
![Sprint 1 Retrospective - board](../img/sub3_sprint1_retrospective_board.png)

### Sprint 2

_To be completed._

## 5. Task Information

_To be completed._

## 6. Issues and Risks

_To be completed._

## 7. Review and Retrospective

_To be completed._
