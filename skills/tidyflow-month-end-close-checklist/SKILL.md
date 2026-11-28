---
name: tidyflow-month-end-close-checklist
description: Builds a client-specific month-end close checklist with ordered tasks, owners, and day offsets; use when closing the books, setting up a month-end close process for a new bookkeeping or CAS client, standardizing reconciliations and the reporting package, or handing a close between staff.
---
# Month-End Close Checklist Builder

## When to use this
- Onboarding a new bookkeeping or client accounting services (CAS) client and you need a repeatable close.
- The current close is ad hoc ("we just kind of reconcile things") and you want it documented.
- Handing a client's close from one staff member to another, or from the owner to a new hire.
- Upgrading a growing client from a basic bookkeeping close to a controller-level close with a reporting package.

## What to gather first
Ask the user for every item below. Never assume; if an answer is unknown, mark the related checklist rows [CONFIRM WITH CLIENT] instead of guessing.

1. Country: US, AU, NZ, UK, or CA. This drives terminology (sales tax vs GST/BAS vs VAT) and the payroll tie-out details.
2. Entity type: sole proprietor, partnership, S corp (1040 Sch C, 1065, 1120-S in the US), C corp, trust, or the local equivalent.
3. Accounting software: QuickBooks Online, Xero, MYOB, Sage, other.
4. Number of bank accounts, credit cards, and lines of credit.
5. Payroll: yes or no, provider (Gusto, ADP, Paychex, Xero Payroll, etc.), and pay frequency.
6. Inventory: yes or no, and whether it is tracked in the accounting software or externally.
7. Sales tax / GST obligations: which registrations or states, and filing frequency.
8. Loans: how many, and whether amortization schedules exist.
9. Revenue recognition quirks: deferred revenue, retainers, progress billing, daily POS imports, merchant clearing accounts.
10. Who does the work: solo bookkeeper, bookkeeper plus reviewer, or a team with a controller.
11. The client's reporting expectation (for example, reports delivered by business day 10).

## Workflow
1. Pick a sizing tier using the decision rules below, tell the user which tier you chose and why, and let them override it.
   - **Light**: 1-2 bank accounts, outsourced or no payroll, no inventory, no sales tax filings, cash basis. Solo bookkeeper; the close is a few hours across days 1-5.
   - **Standard**: 3-6 accounts, payroll, sales tax/GST filings, a loan or two, simple accruals and prepaids. Bookkeeper prepares, senior reviews; days 1-10.
   - **Complex**: inventory, deferred revenue, multiple entities or locations, intercompany, controller review, board or lender reporting. Days 1-15 with hard checkpoint dates.
2. Build the checklist in true close order: client documents and transaction capture first, then reconciliations, then subledgers (AR, AP, payroll, inventory), then accruals and adjustments, then balance sheet and P&L review, then the reporting package. A balance sheet review scheduled before reconciliations finish is wasted work; sequence matters more than the task list.
3. Assign every task an owner role: Bookkeeper, Senior/Reviewer, Controller, or Client. If the team is one person, still keep "prepare" and "self-review" as separate rows on separate days; same-day self-review catches almost nothing.
4. Assign day offsets relative to month end (for example "day 1-3 after month end") and check they fit the client's reporting deadline. If they do not fit, compress the low-risk tasks and say so rather than silently promising the deadline.
5. Put client-dependency rows (paper statements, loan statements, inventory counts, unsubmitted receipts) at day 1 with the Client as owner. The close stalls wherever the client stalls, so those requests go out first and anything still outstanding moves to a chase list instead of blocking the critical path.
6. Add software-aware notes where they help (undeposited funds and bank feeds in QuickBooks Online, bank rules and find-and-recode in Xero) but only for the software the user named.
7. Scale the tiers honestly. A light close drops inventory, deferred revenue, and formal accrual rows entirely; a complex close adds intercompany eliminations, margin review by product or location, and a controller sign-off row. Do not pad a solo bookkeeper's checklist with controller theater.
8. Present the table, then a short "how to run this close" note.

## Output format
Start with one line stating the tier and country, for example: "Standard close, US S corp on QuickBooks Online, targeting reports by day 10."

Then a markdown table:

| # | Task | Owner | Timing | Notes |
|---|------|-------|--------|-------|
| 1 | Request missing bank, credit card, and loan statements from client | Client | Day 1 | Anything not on bank feeds |
| 2 | Code all uncategorized bank feed transactions | Bookkeeper | Day 1-3 | Zero left in suspense/Ask My Accountant |

Continue in order, covering at minimum (scaled to tier):
- Bank reconciliations (one row per account if few; grouped if many)
- Credit card reconciliations
- Undeposited funds / merchant clearing accounts cleared to a supportable balance
- AR review: aged receivables, unapplied payments applied, balances over [PLACEHOLDER] days flagged for follow-up
- AP review: aged payables, missing bills entered, duplicate bills checked
- Payroll tie-out: wages and payroll taxes in the GL agree to the payroll provider's reports; payroll liability accounts look like one period's accrual, not a growing pile
- Inventory count or adjustment and COGS entry (standard/complex where applicable)
- Accruals and prepaids: amortize the prepaid schedule, accrue known unbilled expenses, roll deferred revenue
- Loan schedule update: split payments between principal and interest per the amortization schedule; GL balance ties to the lender statement
- Sales tax / GST / BAS: liability account reasonable against filings; filing due dates shown as [CONFIRM], never invented
- Balance sheet review: every line supported by a schedule, statement, or explanation; any negative balance investigated
- P&L review: month vs prior month and budget, swings over a threshold explained
- Reporting package assembly (light: BS + P&L; standard: add AR/AP agings and cash summary; complex: add budget vs actual, KPIs, commentary)
- Close/lock the period in the software
- File workpapers in the client folder

Finish with 3-5 bullets titled "Running this close," for example: reconciliations should not slip past day 5; anything waiting on the client moves to a chase list; the reviewer reviews the workpapers, not just the reports.

## Guardrails
- Never invent filing deadlines, tax rates, thresholds, or client facts. Ask, or use [PLACEHOLDER] / [CONFIRM WITH CLIENT].
- Day offsets are workflow targets, not statutory deadlines. Never present them as legal due dates.
- If the client's industry raises issues the user did not mention (trust accounting, franchises, marketplace ecommerce with settlement clearing), ask about them rather than guessing.
- Keep the checklist proportional to the tier; do not inflate a small client's close.
- Everything gets human review before it reaches a client; AI drafts are a starting point; this is not tax, legal, or accounting advice.
