---
marp: true
theme: default
paginate: true
title: TurbineH - Submission 3 - Interface, Design Patterns and Documentation
style: |
  section { font-size: 24px; }
  img { max-height: 470px; display: block; margin: 0 auto; }
  table { font-size: 19px; }
---

<!-- Slides in Marp format. To export them to PDF or PPTX:
     VS Code + "Marp for VS Code" extension -> "Export slide deck",
     or with the CLI:  npx @marp-team/marp-cli doc/src/presentation_submission3.md --pdf --allow-local-files -->

# TurbineH Invoicing & Subscription System
## Submission 3: Interface, Design Patterns and Documentation

Juan Miguel Reyes (Scrum Master) · Álvaro Navas · Javier Pérez · Daniel Ortega · Antonio Doblás

---

# Where we are

* **Submission 1:** 33 requirements, 18 use cases, 3 roles (Employee → Administrator → Superadministrator)
* **Submission 2:** ER, class (BCE layers), sequence and component diagrams
* **Submission 3:** how the user **sees and uses** the system, and how the design is **improved with patterns**

Requirements → Use cases → Design → Data & architecture → **Interface + documentation**

---

# How we worked (Scrum)

* Scrum Master: **Juan Miguel** (rotation: Álvaro → Daniel → Juan Miguel)
* **2 sprints**: 22/11 – 05/12 and 06/12 – 15/12 · meetings every **Sunday at 11:00**
* GitHub Project "Submission 3": 30 issues (parents + sub-issues), fields Sprint / Priority / Estimate
* Applied the Submission 2 retrospective: dependency map, board updated per commit, FR-08 decided
* Main problems: different wireframe styles → **style guide**; Proxy vs permission check → **client-scope proxy**

---

# Interface design: 19 screens, 1 style

* PlantUML **Salt** wireframes, versioned in Git, one shared `_layout.iuml`
* Side menu **by role** (FR-02) · inbox as home screen (UR-01) · mobile layout (NFR-02)
* Every screen cites the **use case steps and extensions** it implements

![W-01 Daily inbox](../img/wireframes/wf_01_daily_inbox.png)

---

# Example: UC-03 issue a one-off invoice in 4 clicks

![W-03a](../img/wireframes/wf_03a_new_invoice.png)

Pre-filled (Singleton) · totals and validation (Builder) · ext. 3a / 5a visible on screen

---

# Navigation model

![Navigation model](../img/navigation_model.png)

Screens = states · actions = transitions · **[guards]** = role, client scope, data conditions · no dead ends

---

# 8 design patterns

| Family | Pattern | Where | Use case / requirement |
| --- | --- | --- | --- |
| Creational | Singleton | `SystemConfiguration` | UC-11, FR-06, FR-13 |
| Creational | Builder | `InvoiceBuilder` | UC-03, FR-06 |
| Structural | Adapter | Email / WhatsApp / Stripe / PDF adapters | UC-15, UC-16 |
| Structural | Facade | `InvoiceIssuingFacade` | UC-03 steps 8-11 |
| Structural | Proxy | `InvoiceRepositoryProtectionProxy` | UC-18, NFR-04 |
| Behavioral | Observer | `InvoiceEventPublisher` + listeners | UC-16 |
| Behavioral | State | `Subscription` + `SubscriptionState` | UC-02, FR-07 |
| Behavioral | Strategy | `ExportStrategy` (CSV / PDF) | UC-10 |

Criterion: solve a **real problem** of our design, be **traceable**, do **not break** the previous models

---

# Example: State (UC-02)

![State](../img/patterns/pattern_state.png)

`availableActions()` decides the buttons of W-02 → UC-02 ext. 4a solved by design

---

# Example: Observer + Facade

* **Observer (UC-16):** a payment → cancel reminders, inbox task, complete cancellation, audit. `PaymentController` only publishes the event.
* **Facade (UC-03):** number + PDF + delivery + reminders + audit behind `issue()`, reused by manual, monthly and scheduled invoices.
* **Proxy (NFR-04):** invoices outside the client scope are blocked and logged, even if a controller forgets a check.

---

# Whole class diagram

![Whole class diagram](../img/class_diagram_patterns.png)

One colour per pattern · white = unchanged from Submission 2 · **no change in the ER diagram**

---

# User manual and consistency

* **User manual:** roles, getting started, step-by-step operations per role, automatic processes, troubleshooting, limitations, glossary
* **Consistency review:** every use case → screen → boundary/control → pattern → manual section
* 8 inconsistencies found and fixed before the delivery
* **FR-08** (annual review campaign): out of scope by explicit decision, kept in the backlog

---

# Extra: AI prototype

* Clickable prototype of the Employee workspace (`prototype/index.html`), generated with AI from **our** wireframes and class diagrams
* Same class names as the design: `InvoiceBuilder`, `InvoiceIssuingFacade`, `SystemConfiguration`, `SubscriptionState`
* Human review found 6 errors (rounding, negative prices, numbering, XSS, consent) → fixed
* Conclusion: the design is implementable as it is, but AI output must always be checked against the use cases

---

# Thank you

Questions?

Repository: `doc/` (PDF deliverables) · `doc/src/` (sources) · `prototype/`
