# Consistency Review and Traceability (Submission 3)

> Issue #56. Checks that the new artifacts of Submission 3 (wireframes, navigation model, design patterns, user manual) are consistent with each other and with the requirements, use cases and design of the previous submissions, as required by section 2.2 of the Operations Guide (*Requirements → Use cases → Design → Data and architecture → Interface*).

## 1. Method

1. For each use case, we followed its main scenario and extensions through: wireframe → navigation transition → boundary → control → pattern / domain class → user manual section.
2. Every status badge, button and field of the wireframes was compared with the enums, methods and attributes of the class diagrams.
3. Every class added by a pattern was checked against the ER diagram (no new tables or columns are allowed without updating it).
4. The problems found were fixed in the artifact that was wrong (section 4).

## 2. Traceability matrix: use case → interface → design

| Use case | Wireframe(s) | Boundary → Control | Pattern(s) involved | User manual |
| --- | --- | --- | --- | --- |
| UC-01 Daily inbox | W-01, W-01m | `InboxView` → `InboxController` | Observer (creates the tasks) | 4.1 |
| UC-02 Modify / cancel subscription | W-02 | `SubscriptionView` → `SubscriptionController` | State | 4.2 |
| UC-03 One-off invoice | W-03a, W-03b, W-03c | `InvoiceView` → `InvoiceController` | Builder, Singleton, Facade, Adapter | 4.3 |
| UC-04 Payment tracking | W-04a, W-04b | `PaymentTrackingView` → `PaymentController` | Proxy, Adapter | 4.4 |
| UC-05 Message deliveries | W-05 | `MessageView` → `MessageController` | Adapter, Proxy | 4.5 |
| UC-06 Global view | W-06 | `AdministrationView` → `ClientAdminController` | — | 5.1 |
| UC-07 Assign clients | W-07 | `AdministrationView` → `ClientAdminController` | — | 5.2 |
| UC-08 CSV import | W-08a, W-08b | `AdministrationView` → `ClientAdminController` | — | 5.3 |
| UC-09 Dashboard | W-09 | `AdministrationView` → `DashboardController` | — | 5.4 |
| UC-10 Export | W-10 | `AdministrationView` → `DashboardController` | Strategy | 5.4 |
| UC-11 Global parameters | W-11 | `SettingsView` → `SettingsController` | Singleton | 6.1 |
| UC-12 User roles | W-12 | `SettingsView` → `SettingsController` | — | 6.2 |
| UC-13 Modification log | W-13 | `SettingsView` → `SettingsController` | — | 6.3 |
| UC-14 Corporate PDF | inside W-03c, W-04b | — (subfunction) | Facade, Adapter | 4.3, 7 |
| UC-15 Send invoices & reminders | inside W-03c, W-05 | — (subfunction) | Adapter, Facade | 4.5, 7 |
| UC-16 Payment sync | inside W-01, W-04a | `PaymentWebhookEndpoint` → `PaymentController` | Adapter, Observer, State | 7 |
| UC-17 Audit log | read in W-13 | — (subfunction) | Facade, Observer, Proxy (write entries) | 6.3 |
| UC-18 Authenticate & permissions | W-00 + menu by role | `LoginView` → `AuthController` | Proxy | 3 |

## 3. Requirements coverage in Submission 3

| Requirement | Interface | Design pattern |
| --- | --- | --- |
| UR-01 / FR-15 inbox | W-01 is the home screen | Observer (`InboxNotificationListener`) |
| FR-02 roles / NFR-04 security | Side menu by role; navigation guards | Proxy |
| FR-03 audit log | W-13 read only, no edit/delete | `AuditLogListener`, Facade |
| FR-06 monthly invoices | Inbox task "invoice to be issued" | Builder, Facade, State |
| FR-07 pause / cancel | W-02 actions from `availableActions()` | State |
| FR-08 annual review campaign | — | — (see section 5) |
| FR-11 / NFR-03 corporate PDF | W-03b preview = PDF layout | Adapter (`CorporatePdfAdapter`) |
| FR-12 consented channels | W-05 disables non-consented channels | Adapter (`WhatsAppAdapter` checks consent) |
| FR-13 reminder schedule | W-05, W-11 | Singleton (schedule), Observer (cancel on payment) |
| FR-14 payment integration | W-04a "last update from Stripe" | Adapter, Observer |
| NFR-01 click minimisation | Inbox → invoice issued in 4 clicks | Builder (pre-filled form) |
| NFR-02 multi-device | W-01m and responsive rules | — |

## 4. Inconsistencies found and fixed

| # | Inconsistency | Artifacts | Fix |
| --- | --- | --- | --- |
| 1 | The first version of the wireframes did not show several extensions: UC-01 3a (no tasks), UC-03 5a (invalid line), UC-04 3a (Stripe down) and UC-08 7a (rows with errors). | Wireframes / use cases | Error, warning and empty states added to W-01, W-03a, W-04a and W-08b. |
| 2 | Employee and administrator wireframes used different names for the same action ("Send invoice" / "Issue", "Allocate" / "Assign"). | Wireframes / glossary | Fixed vocabulary in the UI style guide (from the Submission 2 glossary). |
| 3 | The navigation model had a dead end (W-13 entry detail without a way back) and the dashboard was reachable from the employee menu. | Navigation model | *Back to the log* transition and guard `[role >= Administrator]` on every administration entry. |
| 4 | W-02 showed *Pause* for a paused subscription. | W-02 / State pattern | The buttons now come from `availableActions()`; a paused subscription shows *Resume*. |
| 5 | Status badges used "Overdue payment" while the enum value is `OVERDUE`. | Wireframes / domain class diagram | Badges always show the enum value. |
| 6 | `DashboardController.exportFigures()` received `format : String` and `Map<String, Double>`. | Application class diagram / Strategy | `ExportFormat` enum and typed `DashboardFigures`. |
| 7 | The Builder and State patterns seemed to require new columns (`subscriptions.state`). | Patterns / ER diagram | The existing `status` column is used and the state object is restored with `SubscriptionState.from(status)`. No ER change. |
| 8 | The UC-03 sequence diagram (Submission 2) shows `InvoiceController` calling PDF, messages and audit directly, while now it calls `InvoiceIssuingFacade.issue()`. | Sequence UC-03 / Facade | Documented here: the messages after step 7 are the internal steps of `issue()`, in the same order. The diagram was not redrawn because elements evaluated in previous submissions are not evaluated again. |

## 5. Open point from Submission 2: FR-08 (annual review campaign)

The consistency review of Submission 2 left FR-08 without a use case. In the meeting of 29/11/2026 the team analysed it again and decided to **keep it out of the scope of this design**, for these reasons:

* There is no use case for it in Submission 1, and creating one now would also require changing the ER diagram (rate tiers), the class diagrams and the sequence diagrams, which were already evaluated.
* It is a once-a-year process that does not block the daily invoicing and collection flows that are the core of the client's needs (BR-01, BR-02).

The decision is reflected in the user manual (section 9, *Current limitations*) and the item stays in the product backlog for a future release. If it is designed later, the Strategy pattern is the natural option to model different rate-tier policies (`RateTierPolicy`), and the review results would appear as a new task type in the inbox.

## 6. Conclusion

All use cases with a human actor have at least one wireframe, every wireframe is reachable in the navigation model, every pattern is linked to at least one use case, and no pattern requires changes in the physical data model. The only requirement without design is FR-08, by explicit team decision.
