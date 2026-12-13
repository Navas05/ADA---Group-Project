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

\newpage

## 3. Creational patterns

### 3.1 Singleton — `SystemConfiguration`

**Intent (GoF):** ensure that a class has only one instance and provide a global point of access to it.

**Problem in our design.** In Submission 2, `InvoiceController`, `MessageController` and `SchedulerJob` read the global parameters (`PAYMENT_TERMS_DAYS`, `MONTHLY_INVOICE_DAY`, `VAT_RATE`, `REMINDER_SCHEDULE_DAYS`, `REMINDER_REPEAT_DAYS`) directly through `ParameterRepository`. This means repeated queries for every invoice of the monthly run (more than 1,100 subscriptions) and, worse, the risk that two parts of the system use different values in the middle of a change.

**Why Singleton.** UC-11 says that *"Employees and Administrators want rules that are consistent and predictable for every client"* and that the new values *"are used by every later invoice and reminder"*. Having exactly **one** object that holds the current configuration guarantees that every component reads the same values, and that after the Superadministrator saves the parameters (UC-11 step 8) there is a single place to refresh (`reload()`).

**How it is applied.**

![Singleton](../img/patterns/pattern_singleton.png)

* `SystemConfiguration` has a **private constructor**, a static `instance` and a static `getInstance()`.
* It is initialised once at start-up with `init(ParameterRepository)`, so it still depends on the domain interface (not on MySQL) and can be tested with a fake repository.
* `SettingsController.updateParameters()` stores the new `SystemParameter` rows (with their effective date, as in Submission 2) and then calls `SystemConfiguration.getInstance().reload()`.
* Clients: `InvoiceController` / `InvoiceBuilder` (due date and VAT, UC-03 step 3), `MessageController` (reminder schedule, FR-13), `SchedulerJob` (monthly invoice day, FR-06).

**Consequences.** (+) Consistent values and fewer queries. (+) The UC-11 change is applied in one place. (−) Global state: we limit it to *read-only* configuration and keep the repository behind an interface so tests can call `init()` with test data. `reload()` is `synchronized` to avoid half-updated values.

### 3.2 Builder — `InvoiceBuilder`

**Intent (GoF):** separate the construction of a complex object from its representation, so that the same construction process can create different representations.

**Problem in our design.** An invoice has client tax data, issue and due dates, VAT rate, one or more lines and calculated totals, and in Submission 2 it was created empty (`new OneOffInvoice()`) and then filled with setters and `addLine()`. Nothing prevented an invoice with no lines, with a due date before the issue date, or with totals that did not match its lines, which are exactly the errors listed in UC-03 ext. 5a and the minimal guarantee of UC-03. Moreover, recurring invoices (FR-06) and one-off invoices (FR-09) are built with almost the same steps.

**Why Builder.** UC-03 itself describes a step-by-step construction: the system pre-fills client and dates (step 3), the employee adds lines (step 4), the system validates and calculates (step 5) and only then the invoice exists (step 6). The Builder pattern models those steps, validates before creating the object, and offers two results from the same process: `buildOneOff()` and `buildRecurring()`.

**How it is applied.**

![Builder](../img/patterns/pattern_builder.png)

* `InvoiceBuilder` (domain) has fluent methods: `forClient()`, `fromSubscription()`, `issuedOn()`, `dueInDays()` / `dueOn()`, `withVatRate()`, `addLine()`, `validate()`, `buildOneOff()`, `buildRecurring()`.
* **Directors:** `InvoiceController` for UC-03 (the builder lives while the employee fills in form W-03a) and `Subscription.generateMonthlyInvoice()` for FR-06, called by `SchedulerJob`.
* The constructors of `Invoice`, `OneOffInvoice` and `RecurringInvoice` become **protected** and receive the builder, so the build methods are the only way to create an invoice. `build*()` calls `validate()` and `calculateTotals()`; if there are errors it throws `InvalidInvoiceException` with the list used by the form.
* The invoice number is **not** assigned by the builder: it is assigned when the invoice is issued (Facade, section 4.2), as required by the glossary (drafts have no number).

**Consequences.** (+) An invalid invoice cannot be created. (+) The same steps serve both invoice types and new ones in the future (e.g. credit notes). (+) The form W-03a maps one-to-one onto builder methods. (−) One more class to maintain.
