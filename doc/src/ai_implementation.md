# Extra: Partial Implementation with Generative AI

> Issue #66 (optional artifact of Submission 3). A clickable front-end prototype of the Employee workspace, generated with a generative AI assistant from our own design artifacts and then reviewed and corrected by the team. Source: [`prototype/index.html`](../../prototype/index.html) (one file, no installation: open it in any browser).

## 1. Goal and scope

The goal was to check whether the design of Submissions 2 and 3 is detailed enough to be implemented, and to have something the client can click during the presentation. We implemented the part of the system that TurbineH's financial team uses most:

| Implemented | Use case | Design elements reused |
| --- | --- | --- |
| Simulated sign in with the `@turbineh.com` domain check | UC-18 (steps 3-4, ext. 4a) | W-00 |
| Daily inbox: list, task detail, actions, resolve | UC-01 | W-01, responsive rules of W-01m |
| Subscription: modify fee, pause, resume, cancel with "pending settlement" | UC-02 | W-02, **State** pattern (`availableActions()`) |
| One-off invoice: pre-filled form, lines, automatic totals, validation, summary, issue | UC-03 | W-03a/b/c, **Builder**, **Singleton** (`SystemConfiguration`), **Facade** (`InvoiceIssuingFacade`) |
| Payment tracking list with status filter | UC-04 | W-04a |

**Out of scope:** back-end, database, real Stripe / email / WhatsApp integration (deliveries are simulated), administrator and superadministrator screens. All data lives in memory and is lost when the page is reloaded; no data is sent anywhere.

## 2. Tool and process

* **Tool:** a general-purpose generative AI assistant (large language model) used through its chat/coding interface.
* **Inputs given to the AI** (all from our repository): the use case specification of UC-01 to UC-04 and UC-18, the wireframes W-00 to W-04a, the UI style guide, and the detailed diagrams of the Singleton, Builder, Facade and State patterns.
* **Process:**
  1. *Prompt 1:* generate a single-file HTML + JavaScript prototype (no frameworks, no external libraries) with the layout of `_layout.iuml` and the screens W-00, W-01, W-03a, W-03b, W-03c and W-04a, using the same texts, buttons and messages as the wireframes.
  2. *Prompt 2:* implement the business rules with classes named as in our class diagrams: `SystemConfiguration` (Singleton), `InvoiceBuilder` with `validate()`, `totals()` and `buildOneOff()`, `InvoiceIssuingFacade.issue()`, and `Subscription` with the states and `availableActions()` of `pattern_state.pu`.
  3. *Prompt 3:* add the W-02 subscription screen and the responsive rules for screens under 760 px.
  4. **Human review** by the team (section 3), with corrections made partly by hand and partly with new prompts.

Example of the prompt used for step 2 (summarised):

> *"Using the attached class diagram, implement in plain JavaScript an `InvoiceBuilder` with fluent methods `forClient`, `issuedOn`, `dueOn`, `withVatRate`, `addLine`. `validate()` must return the errors of UC-03 extension 5a (empty concept, quantity or amount not positive, due date before issue date) and extension 3a (client without tax ID or address). Do not create the invoice if there are errors. Totals: base, VAT and total."*

## 3. Review of the generated code

The generated code worked at first sight, but the review found the following problems, which were fixed:

| # | Problem in the AI output | Risk | Fix |
| --- | --- | --- | --- |
| 1 | Amounts were calculated with floating point numbers (`0.1 + 0.2`), so some totals were off by one cent. | Legally wrong invoices. | Every amount is stored in **integer cents** and rounded once per line and once for the VAT. |
| 2 | Negative quantities and unit prices were accepted. | Breaks UC-03 ext. 5a. | Validation added in `InvoiceBuilder.validate()`. |
| 3 | The invoice number was generated when opening the form. | Gaps in the numbering (minimal guarantee of UC-03). | The number is assigned only in `InvoiceIssuingFacade.issue()`; drafts have no number. |
| 4 | Every subscription button was always visible and the status was changed with a `switch`. | Breaks UC-02 ext. 4a and the State pattern. | Buttons are generated from `availableActions()`; invalid transitions throw an error. |
| 5 | Client names were inserted with `innerHTML` without escaping. | HTML injection (security, NFR-04). | All user data goes through `esc()`. |
| 6 | WhatsApp was used for every client. | Breaks FR-12 (consent). | Channel only added when the client has consented. |

## 4. Result and conclusions

* The prototype implements the main flows of UC-01, UC-02, UC-03 and UC-04 with the same names as the class diagrams, which shows that the design is **implementable as it is**: no new class or method was needed beyond the ones in the diagrams.
* Generative AI was very useful to turn wireframes into working screens quickly, but **every business rule had to be checked against the use cases**: 4 of the 6 problems found were violations of extensions or minimal guarantees that the AI did not respect even though they were in the prompt.
* Lessons: give the AI the exact names of the design; always review money calculations, numbering and permissions by hand; never use the output without reading it.

## 5. How to try it

1. Open `prototype/index.html` in a browser.
2. Sign in with any `@turbineh.com` email (try another domain to see UC-18 ext. 4a).
3. Suggested demo: select the first inbox task → *New one-off invoice* → fill in two lines (try a negative price to see the validation) → *Review invoice* → *Issue and send* → *Payment tracking*. Then *My clients* → pause, resume and cancel a subscription.
