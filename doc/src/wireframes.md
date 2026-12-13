# Graphical User Interface Design: Wireframes and Navigation Model

> TurbineH Invoicing & Subscription System · Submission 3 (issues #44 – #49).
> Low-fidelity wireframes of the main screens, each one linked to the use case of Submission 1 that it executes, and the navigation model that connects them. Common rules: [UI style guide](ui_style_guide.md). Sources: `doc/src/wireframes/*.pu` (PlantUML Salt) and `doc/src/navigation_model.pu`.

## 1. Screen inventory and traceability

Every use case with a human actor has at least one screen. The three subfunction use cases without a human actor (UC-14 PDF, UC-15 sending, UC-16 payment sync, UC-17 audit log) have no screen of their own: their results are shown inside the screens of the use cases that include them.

| Screen | Name | Use case(s) | Actor | Author |
| --- | --- | --- | --- | --- |
| W-00 | Sign in | UC-18 | Every user | Álvaro |
| W-01 / W-01m | Daily inbox (desktop / mobile) | UC-01 (+ UC-16 results) | Employee | Álvaro |
| W-02 | Client and subscription | UC-02 | Employee | Álvaro |
| W-03a | New one-off invoice (form) | UC-03 steps 3-5 | Employee | Álvaro |
| W-03b | Invoice summary | UC-03 steps 6-7 | Employee | Álvaro |
| W-03c | Invoice issued | UC-03 steps 8-12 (+ UC-14, UC-15) | Employee | Álvaro |
| W-04a | Payment tracking | UC-04 steps 4-7 (+ UC-16) | Employee | Álvaro |
| W-04b | Invoice detail and history | UC-04 step 8 | Employee | Álvaro |
| W-05 | Messages and reminders | UC-05 (+ UC-15 "Resend now") | Employee | Álvaro |
| W-06 | All clients and invoices | UC-06 | Administrator | Javier |
| W-07 | Assign / unassign dialog | UC-07 | Administrator | Javier |
| W-08a | Import CSV: upload | UC-08 steps 3-5 | Administrator | Javier |
| W-08b | Import CSV: preview and report | UC-08 steps 6-12 | Administrator | Javier |
| W-09 | Financial dashboard | UC-09 | Administrator | Javier |
| W-10 | Export dialog | UC-10 | Administrator | Javier |
| W-11 | Global parameters | UC-11 | Superadministrator | Javier |
| W-12 | Users and roles | UC-12 | Superadministrator | Javier |
| W-13 | Modification log | UC-13 (reads UC-17 entries) | Superadministrator | Javier |

Users: *Laura Gómez* (Employee), *Marta Ruiz* (Administrator) and *Carlos Vidal* (Superadministrator) are fictitious users used in all the wireframes. Clients and amounts are fictitious as well.

\newpage

## 2. Access

### W-00 · Sign in — UC-18 Authenticate & Check User Permissions

![W-00 Sign in](../img/wireframes/wf_00_sign_in.png)

**Use case (summary of Submission 1):** if there is no active session, the system requests the company email and password (2), the user submits them (3), the system checks the `@turbineh.com` domain (4) and the password (5), opens the session and loads role and assigned clients (6), records the sign-in (7) and checks the permission of the requested operation (8).

| UC step / extension | How the screen supports it |
| --- | --- |
| 2-3 | Email and password fields and *Sign in* button. *Keep me signed in* covers ext. 1a (active session, the screen is skipped). |
| 3a Missing fields | Empty fields are marked and the typed data is kept. |
| 4a Email outside the domain | Yellow banner "Only TurbineH company accounts can sign in". |
| 5a Invalid credentials | Red banner "Invalid email or password" (never says which one). |
| 5b Deactivated / no role | Message "Contact the Superadministrator". |
| 6 → home | On success the user goes to W-01 (daily inbox). |

\newpage

## 3. Employee screens

### W-01 · Daily inbox — UC-01 Access Daily Work Inbox

![W-01 Daily inbox](../img/wireframes/wf_01_daily_inbox.png)

**Use case:** after UC-18 (2) the system collects the pending tasks of the employee's assigned clients (3): invoices to be issued soon, reminders for today, overdue invoices, confirmed payments and failed deliveries; it shows them (4); the employee selects one (5) and the system shows its details and the actions that apply (6); the employee completes one action (7) and the task is marked as resolved (8).

| UC step / extension | How the screen supports it |
| --- | --- |
| 3-4 | Table ordered by priority with type, client, invoice, amount and date. Filters by task type and client. |
| 5-6 | The *Selected task* panel shows the history and one button per action: *Track payment* (UC-04), *Manage messages* (UC-05), *New one-off invoice* (UC-03), *Subscription* (UC-02). |
| 8 | *Mark as resolved* (and automatic when the action is completed). |
| 3a No tasks | Empty state "No pending tasks for today". |
| 5a Task no longer valid | Message "This task has already been resolved" and refresh. |

### W-01m · Daily inbox on mobile — UC-01, NFR-02

![W-01m Mobile inbox](../img/wireframes/wf_01m_daily_inbox_mobile.png)

Responsive version of W-01 for a 360 px phone (NFR-02): each task becomes a card and the *MY WORK* entries move to a bottom navigation bar. The same layout rule applies to every table of the application.

\newpage

### W-02 · Client and subscription — UC-02 Modify / Cancel Subscriptions

![W-02 Subscription](../img/wireframes/wf_02_subscription.png)

**Use case:** after UC-18 (2) the system shows status, monthly fee, next billing date and unpaid invoices (3); the employee chooses modify or cancel (4); the system applies it (5), keeps unpaid invoices in the collection flow (6), records the audit entry (7) and confirms (8).

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 | *Brain OS subscription* box and *Unpaid invoices* table. |
| 4-5 | *Save new terms*, *Pause*, *Cancel subscription*. |
| 4a Action not applicable | Only the actions returned by `Subscription.availableActions()` are shown (State pattern): e.g. a paused subscription shows *Resume* instead of *Pause*. |
| 6a Not confirmed | *Keep subscription* in the confirmation dialog discards the change. |
| 7a Cancellation with unpaid invoices | The dialog explains the *Cancellation pending settlement* status before confirming. |

\newpage

### W-03a · New one-off invoice — UC-03 Create or Issue One-Off Invoices (steps 3-5)

![W-03a New invoice](../img/wireframes/wf_03a_new_invoice.png)

**Use case:** the system shows a new invoice already filled in with the client's tax data, today's date and a due date calculated from the default payment terms (3); the employee enters the lines and may change the dates (4); the system checks the data and calculates base, VAT and total (5).

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 | Client data, issue date and due date pre-filled (values from `SystemConfiguration`, Singleton pattern). |
| 4 | Editable lines table and *Add line*. |
| 5 | *Totals* box recalculated on every change (`InvoiceBuilder`, Builder pattern). |
| 3a Incomplete billing data | The form is blocked with "Missing billing data: tax ID". |
| 5a Invalid data | Error next to the line ("Amount must be positive"); valid lines are kept. |
| 7a Save as draft | *Save as draft* button. |

### W-03b · Invoice summary — UC-03 (steps 6-7)

![W-03b Summary](../img/wireframes/wf_03b_invoice_summary.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 6 Summary for review | Preview with the same layout as the PDF and the list of what will happen when issuing (number, PDF, channels, reminders). |
| 7 Confirm | *Issue and send* (primary button). |
| 7a Draft | *Save as draft*. |
| 7b Future issue date | *Schedule issue*. |

### W-03c · Invoice issued — UC-03 (steps 8-12), UC-14, UC-15

![W-03c Issued](../img/wireframes/wf_03c_invoice_issued.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 8 PDF (UC-14) | *Download PDF*. |
| 9 Delivery (UC-15) | Delivery status per channel (`DELIVERED`, `PENDING CONFIRMATION`, `FAILED`). |
| 10 Reminders | *Next reminders* box. |
| 12 Confirmation | Green banner with the assigned number. |
| 9a / 10a PDF or delivery failed | Yellow banner and a task created in the inbox. |

\newpage

### W-04a · Payment tracking — UC-04 Track Assigned Client Payment Statuses (steps 4-7)

![W-04a Payment tracking](../img/wireframes/wf_04a_payment_tracking.png)

**Use case:** after UC-18 (2) and UC-16 (3) the system lists the invoices of the assigned clients with status, amount, dates, days overdue and reminders sent (4); the employee filters (5); the system shows the results in under 1.5 s (6); the employee selects an invoice (7).

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 (UC-16) | "Last update from Stripe" in the breadcrumb. |
| 4 | Table with every column required by step 4. |
| 5-6 | Filters by status, type, client, date range and business area; result time shown. |
| 3a Payment service down | Yellow banner with the time of the last successful update. |
| 6a No results | Empty state that keeps the filters. |

### W-04b · Invoice detail — UC-04 (step 8)

![W-04b Invoice detail](../img/wireframes/wf_04b_invoice_detail.png)

Step 8: payment events, delivery log, reminders and access to the stored PDF, organised in tabs. *Manage messages* opens UC-05 (W-05).

\newpage

### W-05 · Messages and reminders — UC-05 Manage Message Deliveries (+ UC-15)

![W-05 Messages](../img/wireframes/wf_05_message_deliveries.png)

**Use case:** after UC-18 (2) the system shows the delivery history and the pending reminders (3); the employee selects a reminder and chooses a new date, time and channels (4); the system checks the date and the consent (5), stores (6), logs (7) and confirms (8).

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 | *Delivery history* and *Scheduled reminders* tables. |
| 4-8 | *Reschedule* opens the dialog with date, time and channels. |
| 4a "Resend now" (extended by UC-15) | *Resend now* button next to each failed delivery. |
| 4b Cancel reminder | *Cancel* button next to each pending reminder. |
| 5a Channel not consented | The WhatsApp checkbox is disabled with the text "not consented by this client". |
| 5b Invalid date | Message "Choose a future date". |
| 3a Invoice paid | Only "Resend copy of the invoice" is offered. |

\newpage

## 4. Administrator screens

### W-06 · All clients and invoices — UC-06 View All Clients & Invoices Globally

![W-06 Global view](../img/wireframes/wf_06_global_view.png)

**Use case:** after UC-18 checks the Administrator role (2), the system retrieves every client and invoice (3) and shows them with assigned employee, subscription status and outstanding balance (4); the administrator filters (5); results in under 1.5 s even with 10,000+ records (6); selecting a row shows its details and actions (7-8).

| UC step / extension | How the screen supports it |
| --- | --- |
| 4 | *Clients* and *Invoices* tabs with the columns of step 4. |
| 5-6 | Filters by name / tax ID, employee, area, city and subscription; paging and result time. |
| 7-8 | *Open* (goes to W-02 / W-04b) and multiple selection for UC-07. |
| 4a Unassigned clients | Highlighted with the "Unassigned" warning badge. |
| 6a No results | Empty state that keeps the filters. |

### W-07 · Assign / unassign clients — UC-07

![W-07 Assign](../img/wireframes/wf_07_assign_clients.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 Current assignment | Table with the current employee and pending tasks of each selected client. |
| 4 Target and action | *Assign to another employee* / *Unassign* and employee selector (with the number of clients each one has). |
| 5-6 | Information about the tasks that will move to the new inbox. |
| 8 Confirmation | Green banner. |
| 4a Unassign without new employee | Warning that the tasks will go to the administrators' inbox. |

\newpage

### W-08a · Import clients: upload — UC-08 Import Clients in Bulk via CSV (steps 3-5)

![W-08a Upload](../img/wireframes/wf_08a_import_upload.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 Expected columns | *Expected format* table and downloadable template. |
| 4 Provide file | File selector and optional employee for the new clients (step 9). |
| 5 / 5a Structure check | Error banner naming the problem; nothing is stored. |

### W-08b · Import clients: preview and report — UC-08 (steps 6-12)

![W-08b Preview](../img/wireframes/wf_08b_import_preview.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 6-7 Row check and preview | Counters of valid rows, errors and duplicates, with one tab each. |
| 7a Rows with errors | Row number and reason, *Download error report*, *Import valid rows* or *Fix the file*. |
| 7b Duplicates | *Skip* / *Update existing record* per duplicate. |
| 7c Cancelled client | *Reactivate and keep history*. |
| 8 / 8a | *Import N valid rows* / *Cancel import*. |
| 12 Final report | Step 3 summary with the clients created and rows skipped. |

\newpage

### W-09 · Financial dashboard — UC-09

![W-09 Dashboard](../img/wireframes/wf_09_dashboard.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 3-4 Period | Period type (weekly, monthly, quarterly, annual), current month by default. |
| 5-6 Figures | Invoiced, collected, outstanding, overdue and active subscriptions, with the comparison with the previous period and the evolution table. |
| 5a No data | Figures at zero with an explanation. |
| 6a "Export" | *Export* button (UC-10). |

### W-10 · Export dialog — UC-10

![W-10 Export](../img/wireframes/wf_10_export_dialog.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 2-3 Format | CSV or PDF (each format is one `ExportStrategy`, Strategy pattern). |
| 4-5 File | File name with period and generation date, *Download*. |
| 3a Cancel | *Cancel* returns to W-09. |
| 4a Generation error | Error banner; the dashboard stays available. |

\newpage

## 5. Superadministrator screens

### W-11 · Global parameters — UC-11

![W-11 Parameters](../img/wireframes/wf_11_parameters.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 3 Current values | Each field shows its current value. |
| 4-5 Change and validation | Editable fields with errors next to each one (5a). |
| 6 Summary | *Summary of changes* with the effective date. |
| 6a Reminders already scheduled | Choice: move them or keep their dates. |
| 7 / 7a | *Save parameters* / *Discard changes*. |

### W-12 · Users and roles — UC-12

![W-12 Roles](../img/wireframes/wf_12_user_roles.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 2 User list | Table with email, role and status. |
| 3-6 Select and change | *Change role* opens the dialog with current and new role (`Employee` / `Administrator`). |
| 10 Confirmation | Green banner. |
| 3a / 7a / 8a | Error banners ("user not found", "invalid role", "could not be saved"); the previous role is kept. |

### W-13 · Modification log — UC-13

![W-13 Audit log](../img/wireframes/wf_13_audit_log.png)

| UC step / extension | How the screen supports it |
| --- | --- |
| 2-3 Entries | Read-only table, newest first, with filters. No edit or delete button exists (FR-03). |
| 4-5 Detail | *Entry detail* panel with previous and new values. |
| 2a / 3a / 4a | "Log temporarily unavailable", "No operations recorded", "Entry cannot be retrieved". |

\newpage

## 6. Navigation model

The navigation model (UML state machine diagram) shows how the screens are connected. **Nodes** are screens or dialogs (W-xx), **transitions** are user actions (buttons, links, menu entries) and **guard conditions** in brackets are the rules that allow each transition: role (FR-02), client scope, and data conditions taken from the use case extensions.

![Navigation model](../img/navigation_model.svg)

Main rules of the model:

1. **Entry point:** W-00 Sign in. A successful sign-in always goes to W-01 Daily inbox, which is the home screen.
2. **Side menu:** from any screen of the workspace the user can go to every menu entry allowed for their role. The guards `[role >= Administrator]` and `[role = Superadministrator]` correspond to the three sections of the menu.
3. **Inbox as hub:** every inbox task leads to the screen that resolves it (UC-01 step 6) and every flow ends by returning to the inbox, so there are no dead ends.
4. **Dialogs** (cancel confirmation, reschedule, assign, export) always return to the screen that opened them, with *Cancel* or after confirming.
5. **Self-transitions** represent validation errors and filters that keep the user on the same screen (UC-03 5a, UC-04 6a, UC-08 5a, UC-11 5a).
6. **Permission denied:** if a URL of a screen is opened without the required role or client scope, the server refuses it (UC-18 8a) and the user stays where they were with the message "You do not have permission".
