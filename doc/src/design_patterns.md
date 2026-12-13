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

\newpage

## 4. Structural patterns

### 4.1 Adapter — external messaging, payment and PDF services

**Intent (GoF):** convert the interface of a class into another interface that clients expect, so that classes with incompatible interfaces can work together.

**Problem in our design.** The system must send messages by email and WhatsApp (FR-12), read payments from Stripe (FR-14) and generate PDFs (FR-11). Each provider has its own API (`sendMime(...)`, `postTemplateMessage(...)`, `listPaymentIntents(...)`), which we cannot change, and TurbineH explicitly asked for a **payment-provider-agnostic** system.

**Why Adapter.** In Submission 2 we already defined the domain interfaces `MessageSender`, `PaymentGateway` and `PdfGenerator` (dependency inversion). Submission 3 completes the pattern by making explicit the **adaptees** (the third-party clients) and what each adapter translates. This is the classic *object adapter*: the adapter implements our interface (target) and holds a reference to the provider client (adaptee).

**How it is applied.**

![Adapter](../img/patterns/pattern_adapter.png)

| Target (domain) | Adapter (infrastructure) | Adaptee (external library) | What it translates |
| --- | --- | --- | --- |
| `MessageSender` | `EmailAdapter` | `SmtpMailClient` | Invoice/reminder → subject, HTML body and PDF attachment; provider id → `DeliveryStatus` |
| `MessageSender` | `WhatsAppAdapter` | `WhatsAppCloudClient` | Invoice/reminder → approved template + parameters; HTTP response → `DeliveryStatus`; checks consent |
| `PaymentGateway` | `StripePaymentAdapter` | `StripeClient` | `PaymentIntent` → `Payment`; webhook signature check |
| `PdfGenerator` | `CorporatePdfAdapter` | PDF template engine | `Invoice` → branded PDF path (NFR-03) |

**Consequences.** (+) Changing provider (for example Stripe → a bank API) only means writing a new adapter; controllers do not change. (+) Adding a channel (e.g. SMS) only means adding a `MessageSender`. (+) Adapters can be replaced by fakes in tests. (−) One extra class per provider.

**Note on Adapter vs Strategy.** `MessageController` keeps a list of `MessageSender` objects and uses the ones the client consented to. Although this list looks like a Strategy, the *intent* here is to adapt external APIs, so we document it only as Adapter. Our Strategy example is a different one (section 5.3).

### 4.2 Facade — `InvoiceIssuingFacade`

**Intent (GoF):** provide a unified, simplified interface to a set of interfaces in a subsystem.

**Problem in our design.** Issuing an invoice (UC-03 steps 8-11) means: assigning the sequential number, generating the PDF (UC-14), sending it (UC-15), scheduling reminders (FR-13), writing the audit entry (UC-17) and creating an inbox task if something fails (ext. 9a, 10a). In Submission 2 `InvoiceController` did all of that itself, with 5 dependencies, and the same sequence was needed again by `SchedulerJob` for the monthly invoices (FR-06) and for the one-off invoices with a future issue date (UC-03 ext. 7b). Duplicating it in two places would make the numbering and failure rules diverge.

**Why Facade.** A single high-level operation, `issue(user, invoice)`, hides the subsystem and is reused by every client. It does not forbid direct access to the subsystem (for example, `MessageController` is still used directly by UC-05).

**How it is applied.**

![Facade](../img/patterns/pattern_facade.png)

* `InvoiceIssuingFacade` (application layer) depends on `InvoiceRepository`, `PdfGenerator`, `MessageController`, `TaskRepository` and `AuditLogRepository`.
* `issue()` runs in **one transaction**: if the audit log cannot be written, the issue is reverted (UC-17 ext. 3a) and the number is not consumed.
* It returns an `IssueResult` (invoice, deliveries per channel and warnings), which is exactly what wireframe W-03c shows.
* Clients: `InvoiceController.issueInvoice()` and `SchedulerJob.runDailyJobs()`.

**Consequences.** (+) `InvoiceController` goes from 5 to 2 collaborators for issuing. (+) Manual, monthly and scheduled invoices follow exactly the same rules. (+) The sequence diagram of UC-03 (sequence 2) becomes simpler: controller → facade. (−) The facade must not grow into a "god class": it only coordinates, the logic stays in the subsystem.

### 4.3 Proxy (protection proxy) — `InvoiceRepositoryProtectionProxy`

**Intent (GoF):** provide a surrogate for another object to control access to it.

**Problem in our design.** The minimal guarantees of UC-04 and UC-05 say that *invoice data of clients outside the employee's scope is never shown*, and NFR-04 requires that *100 % of out-of-scope accesses are blocked and logged*. In Submission 2 this depended on every controller calling `AuthController.checkPermission()` with the right client id. A single forgotten check (for example, opening an invoice by its id from a link) would expose data of another employee's client.

**Why Proxy.** A **protection proxy** has the same interface as the real repository, so controllers do not change, but every read is checked against the scope of the current user. It is a second line of defence at data level ("defence in depth"), independent of the controllers.

**How it is applied.**

![Proxy](../img/patterns/pattern_proxy.png)

* Subject: `InvoiceRepository` (domain interface). Real subject: `MySqlDatabaseAdapter`. Proxy: `InvoiceRepositoryProtectionProxy` (infrastructure), which holds the real repository, the current `User` and the `AuditLogRepository`.
* `RepositoryFactory.invoicesFor(user)` creates one proxy per request for the controllers that act on behalf of a user (`PaymentController`, `MessageController`, `InvoiceController`). System processes without a user (payment webhook, `SchedulerJob`) receive the real repository.
* The proxy uses **the same rule** as UC-18: `User.canAccessClient(client)` (Administrators and the Superadministrator can access every client). Out-of-scope reads throw `AccessDeniedException` and write an `ACCESS_DENIED` entry; lists are filtered.
* `AuthController.checkPermission()` keeps checking the **role** of the operation at the start of each use case; the proxy checks the **client scope** of the data.

**Consequences.** (+) NFR-04 no longer depends on the discipline of each controller. (+) Every denied access is logged. (+) Transparent for the controllers. (−) A small cost for each read (an in-memory check of the assigned clients, loaded with the session).

\newpage

## 5. Behavioral patterns

### 5.1 Observer — invoice payment events

**Intent (GoF):** define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

**Problem in our design.** When a payment is matched (UC-16), the system must: cancel the pending reminders (step 5, FR-13), notify the assigned employee in the inbox (step 6, FR-15), complete the cancellation of a subscription pending settlement (step 7, FR-07) and write the audit entry (step 8, FR-03). Similar reactions happen when an invoice becomes overdue (ext. 4a) or a payment does not match (ext. 3a, 3b). In Submission 2 `PaymentController` called all those components directly, so it had 5 repositories and every new reaction meant modifying it.

**Why Observer.** The payment controller only needs to say *"invoice X has been paid"*. Who reacts, and how, is the responsibility of each listener. New reactions (for example, notifying the external accountant) are added by subscribing a new listener, without touching `PaymentController` (open/closed principle).

**How it is applied.**

![Observer](../img/patterns/pattern_observer.png)

| Role | Class |
| --- | --- |
| Subject | `InvoiceEventPublisher` (`subscribe`, `unsubscribe`, `publish`) |
| Event | `InvoiceEvent` with `InvoiceEventType`: `INVOICE_PAID`, `INVOICE_OVERDUE`, `AMOUNT_MISMATCH`, `PAYMENT_UNMATCHED` |
| Observer | `InvoiceEventListener.onInvoiceEvent(event)` |
| Concrete observers | `ReminderCancellationListener` (step 5), `InboxNotificationListener` (step 6, ext. 3a, 3b, 4a), `SubscriptionSettlementListener` (step 7), `AuditLogListener` (step 8) |
| Publishers | `PaymentController.processPaymentEvent()` and `PaymentController.markOverdueInvoices()` |

The listeners are registered once at start-up. They run in the same transaction as the payment, so if one fails the whole update is reverted and the payment event is processed again later (UC-16 ext. 1a).

**Consequences.** (+) `PaymentController` only depends on the publisher. (+) Each listener is small and testable. (+) Easy to extend. (−) The order of execution is not explicit; none of our listeners depends on another, and the audit listener is registered last so it records the final state.

### 5.2 State — subscription lifecycle

**Intent (GoF):** allow an object to alter its behaviour when its internal state changes; the object will appear to change its class.

**Problem in our design.** A subscription can be `ACTIVE`, `PAUSED`, `CANCELLATION_PENDING_SETTLEMENT` or `CANCELLED`, and every operation depends on that status: an active subscription can be paused, modified or cancelled; a paused one can be resumed; one pending settlement cannot be modified and becomes cancelled when the last invoice is paid (UC-02 ext. 7a3); a cancelled one accepts nothing, and only active subscriptions generate invoices (FR-06, FR-07). In Submission 2 these rules would have been `if/switch` blocks on `status` repeated in `pause()`, `cancel()`, `generateMonthlyInvoice()` and in the UI.

**Why State.** Each status becomes a class that implements the operations that make sense for it. UC-02 ext. 4a (*"the chosen action does not apply to the current status: the system offers only the actions that apply"*) is solved directly with `availableActions()`, which is also what decides the buttons of wireframe W-02.

**How it is applied.**

![State](../img/patterns/pattern_state.png)

* Context: `Subscription`, which delegates `modifyTerms()`, `pause()`, `resume()`, `cancel()`, `onLastUnpaidInvoicePaid()`, `generatesInvoices()` and `availableActions()` to its `state`.
* States: `ActiveState`, `PausedState`, `CancellationPendingSettlementState`, `CancelledState`. Transitions are done by the states themselves with `subscription.changeState(...)`.
* Persistence: the `status` attribute (enum) is **kept** and updated on every transition, so the column `subscriptions.status` of the ER diagram does not change. When a subscription is loaded, `SubscriptionState.from(status)` restores the state object.
* `SubscriptionSettlementListener` (Observer) calls `onLastUnpaidInvoicePaid()`, so both patterns work together for UC-16 step 7.

| State | modifyTerms | pause | resume | cancel | generatesInvoices |
| --- | --- | --- | --- | --- | --- |
| Active | ✔ | → Paused | ✖ | → Pending settlement / Cancelled | yes |
| Paused | ✔ | ✖ | → Active | → Pending settlement / Cancelled | no |
| Cancellation pending settlement | ✖ | ✖ | ✖ | ✖ | no (→ Cancelled when the last invoice is paid) |
| Cancelled | ✖ | ✖ | ✖ | ✖ | no |

**Consequences.** (+) No conditional logic on the status spread through the code. (+) Invalid transitions are impossible. (+) UI and business rules use the same `availableActions()`. (−) Four small classes instead of one enum.

### 5.3 Strategy — dashboard export formats

**Intent (GoF):** define a family of algorithms, encapsulate each one, and make them interchangeable, so that the algorithm varies independently from the clients that use it.

**Problem in our design.** UC-10 lets the administrator export the dashboard in **CSV or PDF** (step 2), and the exported figures must always match the figures on the screen (minimal guarantee). In Submission 2, `DashboardController.exportFigures(user, figures, format : String)` would need an `if (format.equals("CSV")) ... else ...` with both algorithms inside.

**Why Strategy.** Each format is an interchangeable algorithm chosen at runtime by the user (dialog W-10). The controller only passes the same `DashboardFigures` object to the chosen strategy, which guarantees that every format exports the same data.

**How it is applied.**

![Strategy](../img/patterns/pattern_strategy.png)

* Strategy: `ExportStrategy` (`getFormat()`, `export(figures)`). Concrete strategies: `CsvExportStrategy` and `PdfExportStrategy` (which reuses the `PdfGenerator` adapter).
* Context: `DashboardController`, which receives every available strategy and indexes them by `ExportFormat`.
* `DashboardFigures` replaces the `Map<String, Double>` of Submission 2, so the figures are typed and include the period and generation date written in the file (UC-10 step 4).

**Consequences.** (+) A new format (e.g. XLSX) is one new class. (+) Each format can be tested alone. (−) The client (the dialog) must know the list of formats, which comes from `ExportFormat`.

\newpage

## 6. Whole class diagram with the patterns (overview)

The following diagram integrates the eight patterns in the class diagram of Submission 2. To keep it readable, attributes and methods are hidden (they are in the detailed diagrams of sections 3-5 and in `class_diagram.pu`) and **each pattern has its own colour**. White classes are unchanged from Submission 2.

![Whole class diagram with patterns](../img/class_diagram_patterns.svg)

How the patterns collaborate in the main flows:

* **UC-03 Create and issue a one-off invoice:** `InvoiceView` → `InvoiceController` builds the invoice with **`InvoiceBuilder`** (values from **`SystemConfiguration`**) → `InvoiceIssuingFacade` (**Facade**) → `PdfGenerator` / `MessageSender` (**Adapters**) → audit log.
* **FR-06 Monthly invoices:** `SchedulerJob` → `Subscription.generatesInvoices()` (**State**) → `Subscription.generateMonthlyInvoice()` (**Builder**) → **Facade**.
* **UC-16 Payment received:** `PaymentWebhookEndpoint` → `PaymentController` → `StripePaymentAdapter` (**Adapter**) → `InvoiceEventPublisher` (**Observer**) → `SubscriptionSettlementListener` → `Subscription.onLastUnpaidInvoicePaid()` (**State**).
* **UC-04 / UC-05 Employee queries:** controllers read invoices through `InvoiceRepositoryProtectionProxy` (**Proxy**).
* **UC-10 Export:** `DashboardController` → `ExportStrategy` (**Strategy**).

## 7. Changes made to the Submission 2 models

| Model | Change | Reason |
| --- | --- | --- |
| Domain class diagram | `Invoice` constructors protected; new `InvoiceBuilder`. | Builder |
| Domain class diagram | `Subscription` gets `state : SubscriptionState`, `resume()`, `onLastUnpaidInvoicePaid()`, `availableActions()`; new `SubscriptionState` hierarchy and `SubscriptionAction` enum. `status` is kept. | State |
| Domain class diagram | New `InvoiceEvent` and `InvoiceEventType`. | Observer |
| Application class diagram | New `SystemConfiguration`, `InvoiceIssuingFacade`, `IssueResult`, `RepositoryFactory`, `InvoiceEventPublisher` + listeners, `ExportStrategy` + strategies, `DashboardFigures`, `ExportFormat`. | Singleton, Facade, Proxy, Observer, Strategy |
| Application class diagram | `InvoiceController` and `PaymentController` lose direct dependencies (PDF, messages, tasks, audit) in favour of the facade and the publisher. | Facade, Observer |
| Infrastructure | New `InvoiceRepositoryProtectionProxy`; adaptees (`SmtpMailClient`, `WhatsAppCloudClient`, `StripeClient`) made explicit. | Proxy, Adapter |
| Physical ER diagram | **No change**: states are stored in the existing `status` columns and parameters in `system_parameters`. | Criterion 3 |
| Sequence diagrams | Still valid. In UC-03 sequence 2, the calls to PDF, messages and audit are now grouped behind `InvoiceIssuingFacade.issue()`; this is documented in the consistency review instead of redrawing the diagram. | Facade |

## 8. Summary

| Pattern | Family | Main benefit for TurbineH |
| --- | --- | --- |
| Singleton | Creational | The same business rules for every invoice and reminder (UC-11). |
| Builder | Creational | No invoice can exist in an invalid state (UC-03). |
| Adapter | Structural | Provider-agnostic messaging and payments (FR-12, FR-14). |
| Facade | Structural | One issuing process for manual, monthly and scheduled invoices. |
| Proxy | Structural | Client data protected and every denied access logged (NFR-04). |
| Observer | Behavioral | Payments trigger every reaction without coupling (UC-16). |
| State | Behavioral | Subscription rules in one place, reused by the UI (UC-02, FR-07). |
| Strategy | Behavioral | Interchangeable export formats (UC-10). |
