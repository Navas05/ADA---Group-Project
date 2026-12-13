# User Manual

**TurbineH Billing** — Invoicing, Subscription and Payment Tracking System
Version 1.0 · December 2026 · Submission 3 (issues #57 – #59)

> This manual explains how to use the system designed by the team for TurbineH. The screens shown are the wireframes of the design (`doc/wireframes.pdf`), so the final look may change, but the steps, buttons and messages are the ones defined in the design.

## Contents

1. Introduction
2. Users and roles
3. Getting started (sign in, screen layout, mobile use, sign out)
4. Employee operations
5. Administrator operations
6. Superadministrator operations
7. What the system does automatically
8. Messages and troubleshooting
9. Current limitations
10. Glossary

## 1. Introduction

TurbineH Billing is the internal web application used by TurbineH's financial team to manage the invoices and subscriptions of the companies subscribed to Brain OS. With it you can:

* see every morning the tasks that need your attention (daily inbox);
* create and issue one-off invoices, which are numbered, converted to a corporate PDF and sent automatically;
* follow the payment status of your clients' invoices, which is updated with the payments received in Stripe;
* manage the reminders and messages sent to your clients by email and WhatsApp;
* modify, pause or cancel subscriptions;
* (administrators) supervise every client, share the clients among employees, import clients and consult the financial dashboard;
* (superadministrator) configure the global rules, assign roles and consult the log of modifications.

The application works in the web browser of any computer, tablet or phone (Windows, macOS, Linux, Android and iOS). You do not need to install anything.

## 2. Users and roles

Each user has one role. Each role can do everything the previous one can do, plus its own operations.

| Role | What it can do | Menu sections |
| --- | --- | --- |
| **Employee** | Work with the clients assigned to them: inbox, invoices, payments, messages and subscriptions. | MY WORK |
| **Administrator** | Everything an employee can do, for **every** client, plus global view, client assignment, CSV import and financial dashboard. | MY WORK, ADMINISTRATION |
| **Superadministrator** | Everything an administrator can do, plus global parameters, user roles and modification log. | MY WORK, ADMINISTRATION, SETTINGS |

> ℹ The menu only shows the options of your role. If you need an option you cannot see, ask the Superadministrator to review your role.

## 3. Getting started

### 3.1 Signing in

![Sign in screen](../img/wireframes/wf_00_sign_in.png)

1. Open the address of the application in your browser.
2. Type your **company email** (it must end in `@turbineh.com`) and your password.
3. (Optional) Tick *Keep me signed in on this device* only on your own device.
4. Click **Sign in**. You will see your **daily inbox**.

If something goes wrong:

| Message | What it means | What to do |
| --- | --- | --- |
| *Invalid email or password* | The email or the password is wrong (the system does not say which one, for security). | Type them again. After several failed attempts, contact the Superadministrator. |
| *Only TurbineH company accounts can sign in* | The email is not a `@turbineh.com` address. | Use your company email. |
| *Contact the Superadministrator* | Your account is deactivated or has no role. | Ask the Superadministrator to activate it. |

### 3.2 Screen layout

![Layout of the application](../img/wireframes/wf_01_daily_inbox.png)

* **Top bar:** search box (type a client name, tax ID or invoice number from any screen), notifications (🔔), your name and role, and **Sign out**.
* **Side menu:** the options of your role, grouped in *MY WORK*, *ADMINISTRATION* and *SETTINGS*. The option you are using is shown in blue.
* **Content:** title and breadcrumb (where you are), filters, the main table or form, and the buttons. The main button is always on the right; *Cancel* or *Back* on the left.
* **Coloured labels:** green = correct (paid, delivered, active), blue = in progress (issued), yellow = attention (pending), red = problem (overdue, failed), grey = inactive (paused, draft).

### 3.3 Using the application on a phone

![Mobile inbox](../img/wireframes/wf_01m_daily_inbox_mobile.png)

On a phone the side menu is replaced by the ☰ button, tables are shown as cards, and the four main options (Inbox, Clients, Payments, New invoice) are at the bottom of the screen.

### 3.4 Signing out

Click **Sign out** in the top bar. For security, the session also ends automatically after a period of inactivity; you will be asked to sign in again and you will return to the inbox.

\newpage

## 4. Employee operations

### 4.1 Working with the daily inbox

The inbox is the first screen you see. It lists, by priority, the tasks of **your** clients:

| Task | Why it appears | Typical action |
| --- | --- | --- |
| Invoice overdue | The due date passed and no payment was received. | Track the payment, contact the client, reschedule reminders. |
| Delivery failed | An invoice or reminder could not be delivered on a channel. | Manage messages → *Resend now*. |
| Reminder scheduled today | A reminder will be sent today. | Review it or reschedule it. |
| Invoice to be issued soon | A recurring invoice will be generated in the coming days. | Check the subscription data. |
| Payment confirmed | Stripe confirmed a payment of one of your invoices. | Mark as resolved. |
| Amount mismatch / unmatched payment | A payment does not match the invoice amount. | Review the invoice and the payment. |

**Steps:**

1. Click a task in the list. The **Selected task** panel shows the client, invoice, amount and history.
2. Click the button of the action you want: **Track payment**, **Manage messages**, **New one-off invoice** or **Subscription**.
3. When you complete the action, the task disappears from the list. You can also click **Mark as resolved**.

> ℹ If there are no tasks you will see *"No pending tasks for today"*. If a task was solved by someone else while you were looking at it, you will see *"This task has already been resolved"* and the list will be refreshed.

### 4.2 Modifying, pausing or cancelling a subscription

![Subscription screen](../img/wireframes/wf_02_subscription.png)

1. Open the client: menu **My clients** → client, or **Subscription** from an inbox task.
2. Open the **Subscription** tab. You will see the status, monthly fee, next billing date and the unpaid invoices.
3. Choose an action. **Only the actions allowed for the current status are shown:**
   * **Active:** *Save new terms* (new monthly fee), *Pause*, *Cancel subscription*.
   * **Paused:** *Save new terms*, *Resume*, *Cancel subscription*.
   * **Cancellation pending settlement** and **Cancelled:** no actions.
4. To change the fee, type the new amount and click **Save new terms**. It applies from the next invoice.
5. To cancel, click **Cancel subscription** and read the confirmation:
   * if the client has **no unpaid invoices**, the subscription becomes *Cancelled*;
   * if the client **has unpaid invoices**, it becomes *Cancellation pending settlement*: no new invoices are generated, the unpaid ones keep receiving reminders, and the subscription becomes *Cancelled* automatically when the last one is paid.
6. Click **Confirm cancellation** (or **Keep subscription** to leave it as it was).

> ⚠ Invoices already issued are never changed or deleted by a subscription change. Every change is recorded in the modification log.

### 4.3 Creating and issuing a one-off invoice

**Step 1 – Details**

![New one-off invoice](../img/wireframes/wf_03a_new_invoice.png)

1. Click **New one-off invoice** (side menu or inbox task) and choose the client.
2. The client data, the issue date (today) and the due date (today + default payment terms) are already filled in. Change the dates only if needed. To issue the invoice on a later date, tick *Issue on a future date*.
3. Type each line: concept, quantity and unit price. Click **Add line** for more lines. The taxable base, VAT and total are calculated automatically.
4. Click **Review invoice**.

If a field is wrong (empty line, negative amount, due date before the issue date), the error appears next to it and the rest of the data is kept. If the client has incomplete billing data (tax ID or address), the invoice cannot be created: ask an administrator to complete the client record.

**Step 2 – Review and issue**

![Invoice summary](../img/wireframes/wf_03b_invoice_summary.png)

5. Check the summary: it has the same layout as the PDF the client will receive.
6. Choose:
   * **Issue and send**: the invoice gets its number, the PDF is generated, it is sent by the channels the client consented to, and the reminders are scheduled.
   * **Save as draft**: it is stored without number and without being sent. You can open it later from *My clients → Invoices*.
   * **Schedule issue**: it will be issued and sent automatically on the chosen date.

**Result**

![Invoice issued](../img/wireframes/wf_03c_invoice_issued.png)

7. You will see the number and the **delivery status** of each channel (*Delivered*, *Pending confirmation* or *Failed*) and the next reminders. Click **Download PDF** to get a copy.

> ⚠ If the PDF could not be generated or the invoice could not be delivered on any channel, the invoice keeps its number and a task appears in your inbox to resend it (section 4.5).

> 💡 From the inbox, a one-off invoice with one line is issued in 4 clicks: *New one-off invoice → Add line → Review invoice → Issue and send*.

### 4.4 Tracking payments

![Payment tracking](../img/wireframes/wf_04a_payment_tracking.png)

1. Click **Payment tracking** in the side menu.
2. The list shows the invoices of your clients with status, amounts, dates, days overdue and reminders sent. The breadcrumb shows the time of the last update from the payment service.
3. Use the filters (status, recurring or one-off, client, dates, business area) and click **Search**.
4. Click an invoice to see its **detail**: history of events, payments, messages and reminders, and the PDF.

![Invoice detail](../img/wireframes/wf_04b_invoice_detail.png)

Invoice statuses: **Draft** (not issued), **Scheduled** (will be issued on a date), **Issued** (sent, waiting for payment), **Pending delivery** (issued but not delivered), **Paid**, **Overdue** (due date passed without payment), **Cancelled**.

> ⚠ If you see *"Stripe is not responding. Statuses may be outdated"*, the list shows the last known statuses. They will be updated automatically when the service is back.

### 4.5 Managing messages and reminders

![Messages and reminders](../img/wireframes/wf_05_message_deliveries.png)

1. From the invoice detail (or an inbox task) click **Manage messages**.
2. **Delivery history** shows every message sent (invoice or reminder), its channel, date and status.
3. To **resend** a message straight away, click **Resend now** next to it.
4. To **reschedule** a pending reminder, click **Reschedule**, choose the new date and time and the channels, and click **Save new date**. The date must be in the future.
5. To **cancel** a pending reminder, click **Cancel** next to it.

> ℹ WhatsApp can only be selected if the client has consented to it. If the invoice is already paid, no reminders apply and only *Resend copy of the invoice* is available.
