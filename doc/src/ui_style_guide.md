# UI Style Guide and Common Layout

> Rules shared by every wireframe of the TurbineH Invoicing & Subscription System (Submission 3, issue #45). The goal is that the Employee screens and the Administrator / Superadministrator screens, drawn by different members of the team, look and behave as one application.

## 1. Tool and files

* Wireframes are drawn with **PlantUML Salt**, the same tool family used for every diagram since Submission 1. The sources are plain text, so they are versioned and reviewed in GitHub like the rest of the models.
* All screens include [`wireframes/_layout.iuml`](wireframes/_layout.iuml), which defines the top bar, the side menu and the feedback banners. A screen only describes its own content:

```plantuml
@startuml wf_01_daily_inbox
!include _layout.iuml
title W-01 · Daily work inbox
caption UC-01 Access Daily Work Inbox · steps 3-8
salt
$open("Laura Gómez", "Employee", "inbox")
  ... content of the screen ...
$close()
@enduml
```

* Naming: `wf_<UC number><letter>_<name>.pu` and screen code `W-<UC number><letter>` (e.g. `W-03b`). The sign-in screen is `W-00`, and `W-01m` is the mobile version of the inbox.

## 2. Layout

| Zone | Content | Requirement |
| --- | --- | --- |
| Top bar | Product name, global search (clients and invoices), notifications counter, user name and role, *Sign out* | NFR-01 (search from anywhere), UC-18 |
| Side menu | Entries grouped by role: **MY WORK** (every role), **ADMINISTRATION** (Administrator and Superadministrator), **SETTINGS** (Superadministrator). The active entry is shown in bold blue. | FR-02: a user never sees an option they are not allowed to use |
| Content | Heading + breadcrumb, filters, main table or form, action buttons at the bottom right | Nielsen: consistency and standards |

The **daily inbox (W-01) is the home screen** of every user after signing in, as required by UR-01 / UC-01.

### Responsive behaviour (NFR-02)

* **Desktop / tablet landscape (≥ 1024 px):** side menu always visible.
* **Tablet portrait (768–1023 px):** the side menu collapses into the ☰ button of the top bar.
* **Mobile (< 768 px):** tables become cards (one card per row, the 3 most important fields), and the four *MY WORK* entries move to a bottom navigation bar (see `W-01m`). Administration and settings screens are still available from the ☰ menu.

## 3. Components and vocabulary

| Element | Rule |
| --- | --- |
| Primary button | One per screen, at the right of the button row, with a verb: *Issue and send*, *Confirm assignment*, *Save parameters*. |
| Secondary buttons | *Cancel* / *Back* always on the left of the row. Cancel never changes data. |
| Destructive actions | Always ask for confirmation in a dialog that explains the consequence (e.g. cancelling a subscription with unpaid invoices, W-02). |
| Status badges | Same colours everywhere: green = OK (`PAID`, `ACTIVE`, `DELIVERED`), blue = in progress (`ISSUED`), yellow = attention (`PENDING CONFIRMATION`, `PENDING SETTLEMENT`), red = problem (`OVERDUE`, `FAILED`), grey = inactive (`PAUSED`, `DRAFT`). The text of the badge is the value of the enum of the class diagram. |
| Feedback banners | Green ✔ success, yellow ⚠ warning, red ✖ error, shown at the top of the content (`$ok`, `$warn`, `$error` in `_layout.iuml`). |
| Validation | Errors appear next to the field that caused them and the valid data is kept (UC-03 ext. 5a, UC-11 ext. 5a, UC-18 ext. 3a). |
| Dates and amounts | `dd/mm/yyyy`, 24 h times, amounts with two decimals and the € symbol (`1,452.00 €`). |
| Empty states | A sentence that explains why the list is empty, never an empty table (UC-01 ext. 3a, UC-04 ext. 6a). |

**Fixed vocabulary** (taken from the glossary of Submission 2): *invoice* (never "bill"), *one-off invoice*, *recurring invoice*, *reminder*, *message delivery*, *assign / unassign*, *issue* (never "send" for invoices: issuing includes number, PDF and delivery).

## 4. Usability and accessibility principles applied

* **Visibility of system status:** last update of payment statuses (W-04a), delivery status per channel (W-03c), progress steps in multi-step forms (W-03a/b, W-08a/b).
* **Error prevention:** consented channels only (W-05), automatic totals (W-03a), preview before importing (W-08b), summary before saving parameters (W-11).
* **User control:** every dialog has *Cancel*; drafts can be saved (W-03a).
* **Recognition rather than recall:** each inbox task shows the actions that solve it (W-01).
* **Click minimisation (NFR-01):** from the inbox, a one-off invoice is issued in 4 clicks: *New one-off invoice* → *Add line* → *Review invoice* → *Issue and send*.
* **Accessibility (WCAG):** colour is never the only signal (badges always include text), every icon has a text label, contrast ratio ≥ 4.5:1, full keyboard navigation in forms.
