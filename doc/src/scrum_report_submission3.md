# Scrum Report: Delivery 3

<!-- SECTION:1.1 -->
## 1. Team Identification

| Full Name | Role in Submission 3 |
| --- | --- |
| Juan Miguel Reyes Pérez | **Scrum Master** · User manual (administration) |
| Álvaro Navas Martínez | Interface design (Employee screens, style guide, wireframes document) · AI prototype |
| Javier Pérez Rubio | Interface design (Administration screens, navigation model) · User manual (employee) |
| Daniel Ortega Casado | Design patterns (selection, creational and behavioral) |
| Antonio Doblás Sánchez | Design patterns (structural, whole class diagram) · Consistency review · Presentation |

**Scrum Master justification:** the team keeps rotating the role so that every member coordinates one delivery (Álvaro in Submission 1, Daniel in Submission 2). Juan Miguel was chosen for Submission 3 in the meeting of 22/11/2026 for three reasons: he had not been Scrum Master yet; he prepared the Submission 2 presentation, which gave him an overview of every artifact of the project, useful for a delivery whose artifacts (interface, patterns and manual) depend on all the previous ones; and his workload in other courses during the last weeks of the semester was the lightest of the group. Daniel, the previous Scrum Master, helped him during the first week to configure the new GitHub Project.

### Distribution of responsibilities

| Member | Main responsibilities in Submission 3 | Issues |
| --- | --- | --- |
| Juan Miguel Reyes Pérez | Scrum Master: GitHub Project and sprint setup, meeting minutes, Scrum Report, board screenshots, PDF export and Campus Virtual delivery. User manual: administrator and superadministrator chapters, automatic processes, troubleshooting. | #38 – #43, #57, #59, #60, #62 |
| Álvaro Navas Martínez | UI style guide and common layout, Employee wireframes, wireframes document with associated use cases, AI prototype. | #44, #45, #46, #49, #61, #66 |
| Javier Pérez Rubio | Administrator and Superadministrator wireframes, navigation model, user manual (introduction, getting started and employee chapter). | #44, #47, #48, #57, #58, #64 |
| Daniel Ortega Casado | Pattern selection and justification, creational patterns (Singleton, Builder), behavioral patterns (Observer, State, Strategy). | #50, #51, #52, #54, #65 |
| Antonio Doblás Sánchez | Structural patterns (Adapter, Facade, Proxy), whole class diagram with patterns, consistency review and traceability, submission presentation. | #50, #53, #55, #56, #63, #67 |

Parent issues were assigned to a pair (interface: Álvaro + Javier; patterns: Daniel + Antonio; manual: Javier + Juan Miguel) so that every artifact had an author and a second person who knew it in depth and reviewed it. All members reviewed the final version of every artifact and completed their own internal peer evaluation (balls method).

## 2. Work Organization

Work on Submission 3 started on **22/11/2026**, after the presentation of Submission 2, and the delivery is due on **15/12/2026**. The period was divided into **two sprints** managed in the GitHub Project **"Submission 3"** linked to the repository.

* **Product Backlog:** all the work required by the Submission 3 statement was broken down into GitHub issues with one parent issue per artifact and one sub-issue per piece of work (sub-issues of GitHub):
  * #38 Complete Scrum Report → #39 Initial structure, #40 Sprint #1, #41 Sprint #2, #42 Board screenshots, #43 Export deliverables to PDF and prepare .zip
  * #44 Graphical User Interface Design → #45 UI style guide and common layout, #46 Employee wireframes, #47 Administrator & Superadministrator wireframes, #48 Navigation model, #49 Wireframes document with associated use cases
  * #50 Design Patterns → #51 Selection and justification, #52 Creational (Singleton, Builder), #53 Structural (Adapter, Facade, Proxy), #54 Behavioral (Observer, State, Strategy), #55 Whole class diagram, #56 Consistency review
  * #57 User Manual → #58 Getting started and Employee operations, #59 Administrator & Superadministrator operations
  * #60 Internal peer evaluation → #61 – #65 (one per member)
  * #66 Extra: AI prototype, #67 Submission presentation
* **Sprint Backlog:** at each Sprint Planning the issues of the sprint were given the value of the custom field **Sprint** (*Sprint 1* / *Sprint 2*), moved from *Backlog* to *Ready* and **assigned in GitHub to the member responsible**. Items without sprint stay in *Backlog* as Product Backlog.
* **Board fields:** *Status* (Backlog, Ready, In progress, In review, Done), *Sprint*, *Priority* (High / Medium / Low), *Estimate* (hours), assignees, labels (`type: scrum`, `type: ui`, `type: diagram`, `type: documentation`, `type: evaluation`, `type: presentation`, `type: ai`) and the milestone **Submission 3** (due 15/12/2026). Two views: a *Backlog* table grouped by Sprint and a *Board* (Kanban) grouped by Status.
* **Definition of Done:** a task was moved to *Done* only when (1) its files were pushed to the `sprint3` branch with a commit that references the issue, (2) it had been reviewed by another member and (3) its diagrams rendered without errors.
* **Meetings:** the team met **every Sunday at 11:00** (online, average duration one hour). Sprint Planning, follow-up and Sprint Review/Retrospective were held in these meetings. Between meetings the coordination was done through the team's group chat, including a written mid-week check-in on Wednesday 09/12 (improvement agreed in the Submission 2 retrospective).
* **Version control:** all the work was done in the `sprint3` branch, created from `main` after Submission 2. Every commit includes the issue number (e.g. `Closes #46`), so the board shows the commits of each task. New Submission 3 artifacts follow the structure of the Operations Guide: sources in `doc/src/` and deliverables in `doc/`. The branch was merged into `main` with a pull request at the end of Sprint 2.

<!-- SECTION:1.2 -->
## 3. Meetings Held

_To be completed._

## 4. Sprints Performed

### Sprint 1

_To be completed._

### Sprint 2

_To be completed._

## 5. Task Information

_To be completed._

## 6. Issues and Risks

_To be completed._

## 7. Review and Retrospective

_To be completed._
