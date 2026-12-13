# Scrum Report: Delivery 3

## 1. Team Identification

| Full Name               | Role         |
| ----------------------- | ------------ |
| Juan Miguel Reyes Pérez | Scrum Master |
| Álvaro Navas Martínez   | Member       |
| Javier Pérez Rubio      | Member       |
| Daniel Ortega Casado    | Member       |
| Antonio Doblás Sánchez  | Member       |

**Scrum Master justification:** Following the decision to rotate the Scrum Master role between submissions, Juan Miguel was chosen for Submission 2 through a democratic vote after he volunteered for the role.

## 2. Work Organization

Work on Submission 3 started on **22/11/2026**, after the presentation of Submission 2, and the delivery is due on **15/12/2026**. The period was divided into **two sprints** managed in the GitHub Project **"Submission 3"** linked to the repository.

- **Product Backlog:** all the work required by the Submission 3 statement was broken down into GitHub issues with one parent issue per artifact and one sub-issue per piece of work (sub-issues of GitHub):
  - #38 Complete Scrum Report → #39 Initial structure, #40 Sprint #1, #41 Sprint #2, #42 Board screenshots, #43 Export deliverables to PDF and prepare .zip
  - #44 Graphical User Interface Design → #45 UI style guide and common layout, #46 Employee wireframes, #47 Administrator & Superadministrator wireframes, #48 Navigation model, #49 Wireframes document with associated use cases
  - #50 Design Patterns → #51 Selection and justification, #52 Creational (Singleton, Builder), #53 Structural (Adapter, Facade, Proxy), #54 Behavioral (Observer, State, Strategy), #55 Whole class diagram, #56 Consistency review
  - #57 User Manual → #58 Getting started and Employee operations, #59 Administrator & Superadministrator operations
  - #60 Internal peer evaluation → #61 – #65 (one per member)
  - #66 Extra: AI prototype, #67 Submission presentation
- **Sprint Backlog:** at each Sprint Planning the issues of the sprint were given the value of the custom field **Sprint** (_Sprint 1_ / _Sprint 2_), moved from _Backlog_ to _Ready_ and **assigned in GitHub to the member responsible**. Items without sprint stay in _Backlog_ as Product Backlog.
- **Board fields:** _Status_ (Backlog, Ready, In progress, In review, Done), _Sprint_, _Priority_ (High / Medium / Low), _Estimate_ (hours), assignees, labels (type: scrum, type: ui, type: diagram, type: documentation, type: evaluation, type: presentation, type: ai) and the milestone **Submission 3** (due 15/12/2026). Two views: a _Backlog_ table grouped by Sprint and a _Board_ (Kanban) grouped by Status.
- **Definition of Done:** a task was moved to _Done_ only when (1) its files were pushed to the sprint3 branch with a commit that references the issue, (2) it had been reviewed by another member and (3) its diagrams rendered without errors.
- **Meetings:** the team met **every Sunday at 11:00** (online, average duration one hour). Sprint Planning, follow-up and Sprint Review/Retrospective were held in these meetings. Between meetings the coordination was done through the team's group chat, including a written mid-week check-in on Wednesday 09/12 (improvement agreed in the Submission 2 retrospective).
- **Version control:** all the work was done in the sprint3 branch, created from main after Submission 2. Every commit includes the issue number (e.g. Closes #46), so the board shows the commits of each task. New Submission 3 artifacts follow the structure of the Operations Guide: sources in doc/src/ and deliverables in doc/. The branch was merged into main with a pull request at the end of Sprint 2.

## 3. Meetings Held

### Meeting 1 – Sprint 1 Planning

- **Date:** Sunday 22/11/2026
- **Time:** 11:00 – 12:10 (70 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - Reading of the Submission 3 statement and of section 4.5 of the Operations Guide.
  - Election of the new Scrum Master (Juan Miguel).
  - Follow-up of the Submission 2 retrospective actions.
  - Choice of tools: **PlantUML Salt** for the wireframes, PlantUML class and state diagrams for patterns and navigation, Markdown and PDF for documents.
  - Criteria to accept a design pattern: it must solve a real problem of our design, be traceable to a use case or requirement, and not break the previous models.
- **Agreements / tasks assigned for Sprint 1:**
  - **Juan Miguel:** create the GitHub Project, the fields and the issues; initial structure of the Scrum Report.
  - **Álvaro:** style guide and common layout before any screen, then Employee wireframes.
  - **Javier:** Administrator and Superadministrator wireframes using Álvaro's layout.
  - **Daniel:** pattern candidates and justification, then creational patterns.
  - **Antonio:** structural patterns.

### Meeting 2 – Sprint 1 Follow-up

- **Date:** Sunday 29/11/2026
- **Time:** 11:00 – 12:00 (60 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - Review of the style guide and of the first Employee wireframes. Comparison with Javier's first admin screens: different menus and different names for the same buttons.
  - Review of the pattern selection: 8 patterns accepted
  - Discussion on whether MessageSender is an Adapter or a Strategy and on whether the Proxy duplicates checkPermission().
  - **Decision on FR-08** (annual review campaign): out of scope of this design, documented in the consistency review and the manual.
  - Javier warned that he would have less time during the week of 30/11 because of a project deadline in another course.
- **Agreements / tasks assigned until the end of Sprint 1:**
  - **Álvaro and Javier:** apply the common layout and the fixed vocabulary to every screen.
  - **Antonio:** finish Adapter and Facade; rewrite the Proxy as a client-scope protection proxy that reuses User.canAccessClient().
  - **Daniel:** finish Singleton and Builder and, as he had time left, start the behavioral patterns earlier than planned.
  - **Juan Miguel:** update the board and prepare the Sprint 1 section of the report (#40).

### Meeting 3 – Sprint 1 Review & Retrospective / Sprint 2 Planning

- **Date:** Sunday 06/12/2026
- **Time:** 11:00 – 11:45 (45 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - **Review:** #39, #45, #46, #51 and #52 done. #47 (5 of 9 admin screens finished) and #53 moved to _In review_ and carried over to Sprint 2.
  - **Retrospective:** the style guide first was a good decision but came too late for Javier's first screens; the dependency map avoided blocked tasks; the pattern discussions in the meeting were useful but long.
  - **"UI freeze":** from 08/12 no screen changes its structure, so that the user manual can be written on stable wireframes.
  - **Sprint 2 Planning:** navigation model, behavioral patterns, whole class diagram, consistency review, user manual, AI prototype, presentation and delivery.
- **Agreements / tasks assigned for Sprint 2:**
  - **Javier:** finish #47 by 08/12, navigation model (#48), user manual chapters 1-4 (#58).
  - **Álvaro:** wireframes document with the associated use cases (#49) and AI prototype (#66).
  - **Daniel:** behavioral patterns (#54).
  - **Antonio:** close #53, whole class diagram (#55), consistency review (#56) and presentation (#67).
  - **Juan Miguel:** user manual chapters 5-10 (#59), board screenshots, Scrum Report and delivery (#40 – #43).
  - Rule for shared files: only one person edits each section of design_patterns.md and user_manual.md, and always after git pull.

### Meeting 4 – Sprint 2 Review & Retrospective

- **Date:** Sunday 13/12/2026
- **Time:** 09:00 – 10:30 (65 min)
- **Participants:** Juan Miguel, Álvaro, Javier, Daniel, Antonio
- **Main topics:**
  - Review of the complete navigation model, the whole class diagram, the consistency review and the manual. Two extensions without screen state and one dead end in the navigation were detected by the consistency review and fixed during the week.
  - Demo of the AI prototype and discussion of the errors found in the generated code.
  - Rehearsal of the presentation: since the presenters are chosen at random, every member explained one artifact that was not their own.
  - Retrospective of Sprint 2 and of the whole project.
- **Agreements until the delivery:**
  - **All:** internal peer evaluation before Monday night.
  - **Juan Miguel:** final board screenshots, export of every deliverable to PDF, pull request and Campus Virtual delivery.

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
- **Issues encountered:** wireframe tool change, inconsistent layouts between the two wireframe authors, Adapter vs Strategy confusion, Proxy overlapping with the permission check, reduced availability of one member.
- **Solutions applied:** PlantUML Salt with a shared \_layout.iuml, style guide with fixed vocabulary, clear documentation of the role of each pattern, protection proxy focused on client scope, Daniel advanced part of his Sprint 2 work.

#### Board Status at Sprint Planning

![Sprint 1 Planning - backlog](doc/img/sprint1_planning_table.png)
![Sprint 1 Planning - board](doc/img/sprint1_planning_board.png)

#### Board Status at Sprint Retrospective

![Sprint 1 Retrospective - backlog](doc/img/sprint1_retrospective_table.png)
![Sprint 1 Retrospective - board](doc/img/sprint1_retrospective_board.png)

### Sprint 2

- **Start date:** 06/12/2026
- **End date:** 15/12/2026
- **Sprint Goal:** Complete the interface (navigation model and wireframes document), the behavioral patterns and the whole class diagram, check the consistency of every artifact, write the user manual and prepare the delivery.
- **Planned tasks:**
  - #47 and #53 carried over from Sprint 1 (Javier, Antonio)
  - #48 Navigation model (Javier)
  - #49 Wireframes document with associated use cases (Álvaro)
  - #54 Behavioral patterns: Observer, State and Strategy (Daniel)
  - #55 Whole class diagram with patterns (Antonio)
  - #56 Consistency review and traceability (Antonio)
  - #58 User manual: getting started and Employee operations (Javier)
  - #59 User manual: Administrator & Superadministrator operations (Juan Miguel)
  - #66 Extra: AI prototype (Álvaro)
  - #67 Submission presentation (Antonio)
  - #61 – #65 Internal peer evaluation (everyone)
  - #40, #41, #42, #43 Scrum Report, screenshots and delivery (Juan Miguel)
- **Completed tasks:** all the planned tasks.
- **Meetings held:** 1 (13/12/2026), plus the planning held on 06/12/2026.
- **Issues encountered:** wireframes not covering some extensions, dead end and missing guards in the navigation model, patterns that seemed to require changes in the data model, unreadable overview diagram, conflict in a shared file, manual depending on unfinished wireframes, errors in the AI-generated code.
- **Solutions applied:** traceability review screen by screen; guard conditions per role; states stored in the existing `status` column; overview without members plus one detailed diagram per pattern; one author per section and pull before editing; UI freeze on 08/12; human review of the generated code.

#### Board Status at Sprint Planning

![Sprint 2 Planning - backlog](doc/img/sprint2_planning_table.png)
![Sprint 2 Planning - board](doc/img/sprint2_planning_board.png)

#### Board Status at Sprint Retrospective

![Sprint 2 Retrospective - backlog](doc/img/sprint2_retrospective_table.png)
![Sprint 2 Retrospective - board](doc/img/sprint2_retrospective_board.png)

## 5. Issues and Risks

| Problem / Risk                                                                                                                           | Sprint | Impact                                                                      | Solution applied                                                                                     | Status   |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------ | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | -------- |
| The Employee and Administrator wireframes were drawn at the same time and used different menus and different names for the same actions. | 1      | The first admin screens had to be redone; #47 was carried over to Sprint 2. | UI style guide (#45) with a shared \_layout.iuml and fixed vocabulary for every screen.              | Resolved |
| The first Proxy design repeated the role checks already done by AuthController.                                                          | 1      | #53 was carried over to Sprint 2.                                           | The Proxy only checks the client scope of the data (which clients each user can see).                | Resolved |
| Javier had less time in the week of 30/11 because of a deadline in another course.                                                       | 1      | The admin wireframes were 3 days late.                                      | Work re-planned in meeting 2; Daniel started the behavioral patterns early to free time in Sprint 2. | Resolved |
| Merge conflict in design_patterns.md when Daniel and Antonio edited it on the same day.                                                  | 2      | About one hour lost.                                                        | One author per section, git pull before editing and commits in the agreed order.                     | Resolved |
| The AI-generated prototype had errors (wrong rounding of amounts, negative prices accepted, unescaped HTML).                             | 2      | The prototype did not match the use cases.                                  | Human review against the use cases and fixes, documented in ai_implementation.md.                    | Resolved |

## 6. Final Assessment

**What has been achieved:** We delivered all Submission 3 artifacts—19 wireframes (plus mobile), navigation model, eight patterns integrated into the class diagram, traceability, user manual, this report, and peer evaluations. We also closed FR-08 and reviewed an AI-built prototype of the Employee workspace.

**What has worked well:** Applying Submission 2's retro actions, the group's organization and the consistency of the work.

**What should be improved:** Agree on templates before splitting work.
