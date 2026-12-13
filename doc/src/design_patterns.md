# Design Patterns

> TurbineH Invoicing & Subscription System · Submission 3 (issues #50 – #55).
> This document identifies the design patterns applied to the system, justifies each one with the requirements and use cases of Submission 1, and explains how the class diagram of Submission 2 has been modified to integrate them. Every pattern has its own detailed class diagram with code fragments (`doc/src/patterns/`) and all of them are integrated in the **whole class diagram** (`doc/src/class_diagram_patterns.pu`, section 6).

## 1. Starting point and selection criteria

The starting point is the design delivered in Submission 2:

* `class_diagram.pu`: domain model (User, Client, Subscription, Invoice, Payment, Reminder, MessageDelivery, InboxTask, SystemParameter, AuditLogEntry...).
* `class_diagram_application.pu`: four layers (presentation «boundary», application «control», domain entities + interfaces, infrastructure adapters), following the BCE structure of the course example.

A pattern was only accepted if it met the three criteria agreed in the meeting of 22/11/2026:

1. **It solves a real problem of our design**, visible in a use case, a requirement or a weakness of the Submission 2 diagrams (for example, a controller with too many dependencies). We did not add patterns "to reach the number".
2. **It is traceable**: we can name the use case steps or requirements it supports.
3. **It does not break the previous models**: the ER diagram and the sequence diagrams of Submission 2 stay valid (the changes are listed in section 7).

## 2. Selected patterns

We selected **8 patterns** (minimum required: 4), covering the three GoF families seen in the course:

| # | Pattern | Family | Where (main classes) | Problem it solves | Use cases / requirements |
| --- | --- | --- | --- | --- | --- |
| 1 | **Singleton** | Creational | `SystemConfiguration` | The global parameters must be the same for every invoice and reminder, and were read from the database by several controllers. | UC-11, FR-06, FR-13 |
| 2 | **Builder** | Creational | `InvoiceBuilder` → `OneOffInvoice`, `RecurringInvoice` | Invoices are complex objects built step by step and must never exist in an invalid state. | UC-03 (3-6), FR-06, FR-09, FR-10 |
| 3 | **Adapter** | Structural | `EmailAdapter`, `WhatsAppAdapter`, `StripePaymentAdapter`, `CorporatePdfAdapter` | Third-party APIs have interfaces incompatible with ours; TurbineH wants a provider-agnostic system. | UC-15, UC-16, FR-12, FR-14 |
| 4 | **Facade** | Structural | `InvoiceIssuingFacade` | Issuing an invoice coordinates 5 subsystems and is needed from several places. | UC-03 (8-11), UC-14, UC-15, UC-17, FR-06 |
| 5 | **Proxy** (protection) | Structural | `InvoiceRepositoryProtectionProxy` | Invoice data must never be shown outside the user's client scope, and every out-of-scope access must be logged. | UC-18, UC-04, UC-05, FR-02, NFR-04 |
| 6 | **Observer** | Behavioral | `InvoiceEventPublisher`, `InvoiceEventListener` + 4 listeners | A payment triggers several independent reactions (reminders, inbox, subscription, audit). | UC-16 (4-8, ext. 3a, 3b, 4a), FR-07, FR-13, FR-15 |
| 7 | **State** | Behavioral | `Subscription`, `SubscriptionState` + 4 states | What can be done with a subscription depends on its status. | UC-02 (4-7, ext. 4a, 7a), FR-07 |
| 8 | **Strategy** | Behavioral | `ExportStrategy`, `CsvExportStrategy`, `PdfExportStrategy` | The dashboard can be exported in several formats chosen at runtime. | UC-10 |

**Patterns considered and rejected:**

* *Factory Method* for invoices: the two invoice types are built with the same steps, so Builder fits better (one process, two representations).
* *Abstract Factory* for the external providers: there are no families of related objects that must be used together.
* *Command* for undoing actions: no use case asks for undo, and the audit log already records every change.
* *Decorator* for adding channels to messages: the list of `MessageSender` adapters already covers it.
* *Template Method* for the CSV import: only one import format exists, so the extra hierarchy would not pay off now (noted as a possible extension).

**Architectural patterns of Submission 2** (layered architecture, BCE, client-server and dependency inversion) are not counted here; they are explained in `architecture.md`.
