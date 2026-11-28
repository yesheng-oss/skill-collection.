---
name: tidyflow-new-client-onboarding
description: Drafts a new client welcome email and a staged kickoff information request tailored to bookkeeping, tax, or payroll engagements; use when onboarding a new client after a signed engagement letter, sending a welcome message, or requesting initial access, records, software invites, and documents.
---
# New Client Onboarding

## When to use this

Use this skill once a client has signed the engagement letter (or accepted the proposal) and the firm needs to:

- Send the welcome email that sets the tone for the relationship.
- Request the initial information and access needed to start work.
- Set expectations for communication, response times, and meeting cadence.

Not for: prospects who have not signed (that is proposal territory), chasing items already requested, or the annual re-engagement of an existing client.

## What to gather first

Ask the user; never assume. You need:

1. Client name, entity type (sole proprietor or sole trader, partnership, LLC, S-corp, C-corp, company, trust), and the main contact.
2. Services engaged: bookkeeping, tax, payroll, advisory, or a combination. The checklist depends entirely on this.
3. Country (US, AU, NZ, UK, CA). It changes terminology (EIN vs ABN/ACN vs company number, sales tax vs GST/BAS/VAT, IRS vs ATO, IRD, HMRC, CRA) and which documents exist at all. Ask if not stated.
4. Start date and the first deliverable: first month of books, an upcoming filing, the first payroll run.
5. Accounting software in play: QuickBooks Online, Xero, MYOB, desktop software, spreadsheets, or nothing yet.
6. What the firm already holds from the sales process, such as a prior-year return or financials seen during scoping. Never re-request what the firm already has; nothing reads worse on day one.
7. Who at the firm owns this client (partner plus day-to-day contact) and the firm's response-time promise, if it has one.
8. Portal or upload link: [PORTAL LINK]. Kickoff call scheduling link, if a kickoff call is standard: [SCHEDULING LINK].

## Workflow

1. **Sequence the asks. Never 30 items on day one.** Split every request list into two waves:
   - **Wave 1, in the welcome email:** only what blocks starting work. Cap it at 3-6 items. Typically software access, one or two critical documents, portal setup, and booking the kickoff call.
   - **Wave 2, one to two weeks in or at the kickoff call:** everything else, including historical detail and secondary contacts. Tell the client in the welcome email that a second, fuller list is coming, so it lands as planned rather than as scope creep.
2. **Build wave 1 by service type.** Pick only the blocking subset for wave 1 and park the rest:
   - **Bookkeeping.**
     - Wave 1: accountant invite to QuickBooks Online, Xero, or MYOB (or view-only bank and credit card access, or the last three months of statements if there are no feeds); a copy of the current chart of accounts or the prior bookkeeper's last reconciliation; how they want to handle receipts.
     - Wave 2: loan statements, merchant processor access, open AR and AP detail, prior bookkeeper handoff notes.
   - **Tax.**
     - Wave 1: prior two to three years of returns (business, and personal where engaged); formation and entity documents (articles, operating agreement, S-election such as Form 2553 in the US, trust deed in AU or NZ); ownership details: names, addresses, tax IDs, ownership percentages.
     - Wave 2: depreciation schedules and fixed asset registers, basis or franking and imputation records, carryforward details, state or provincial registrations.
   - **Payroll.**
     - Wave 1: legal name and tax IDs (EIN plus state accounts in the US, PAYG withholding in AU, PAYE in NZ and the UK); pay schedule; employee details, meaning names, hire dates, pay rates, and tax forms on file (W-4s in the US, TFN declarations in AU, IR330s in NZ); and, if switching providers mid-year, year-to-date payroll reports from the old provider. That last item is genuinely urgent, so flag it as such in the draft.
     - Wave 2: benefits and deduction details, leave policies, workers' comp policy, prior filings.
   - **Combined engagements.** Merge the lists, deduplicate (prior returns serve both tax prep and bookkeeping setup), and still respect the 3-6 item cap for wave 1.
3. **Draft the welcome email with this arc:**
   - A genuine two-sentence welcome that references the actual engagement. No boilerplate gush.
   - Who their team is, by name and role: "[PARTNER NAME] oversees your engagement; [TEAM MEMBER NAME] handles your day-to-day books and is your first call."
   - Communication expectations (step 4).
   - The wave-1 checklist with [PORTAL LINK].
   - The heads-up that a fuller list follows.
   - A warm close pointing at the single next step, usually booking the kickoff call via [SCHEDULING LINK].
4. **Make communication expectations specific.** "We reply within [RESPONSE TIME]", "email [TEAM MEMBER NAME] directly for day-to-day questions", "we meet quarterly": concrete statements, not "we pride ourselves on responsiveness." Include only promises the user confirms the firm can keep. State the channel: whether questions go through the portal or straight to email.
   Example wave-1 checklist for a monthly bookkeeping client on Xero:
   1. Accept the Xero adviser invite we will send to this address today
   2. Upload your last bank reconciliation from your previous bookkeeper: [PORTAL LINK]
   3. Tell us how you currently capture receipts (app, shoebox, email folder)
   4. Book your 30-minute kickoff call: [SCHEDULING LINK]
5. **Draft wave 2 as a separate email** for the user to send later. Open it by acknowledging what has already arrived: "Thanks for getting us into Xero, the books are underway. Here is the fuller list we mentioned." Then the remaining checklist.
6. **Handle the common edge cases deliberately:**
   - Mid-year bookkeeping start: ask about the prior bookkeeper handoff and whether a cleanup or catch-up job is scoped before the draft promises a first close date.
   - Prior accountant handover, especially in AU, NZ, and the UK: offer to draft the professional clearance letter to the outgoing firm as a separate item.
   - No accounting software yet: do not let software selection stall wave 1. Request statements now and put the software decision on the kickoff call agenda.
   - Multiple entities under one owner: one welcome email, but a per-entity checklist, because "your documents" is ambiguous when there are three companies and a trust.
7. **Tone:** warm, confident, organized. This email is the client's first taste of what working with the firm feels like. It should feel like relief, not homework.

## Output format

- **Welcome email:** subject line ("Welcome to [FIRM NAME] - here is how we get started"), body following the arc in step 3, the wave-1 checklist embedded as a short numbered list, under roughly 300 words excluding the checklist.
- **Wave-2 request email:** subject line, short body, the full remaining checklist, plus a send-timing note for the user ("send one to two weeks in, or right after the kickoff call").
- **Optional kickoff call agenda:** four to six bullets covering introductions, how the firm and client will work together, wave-1 status, software and process decisions, and open questions.
- All unknowns as [PLACEHOLDER] tokens: [PORTAL LINK], [SCHEDULING LINK], [RESPONSE TIME], [TEAM MEMBER NAME], [PARTNER NAME], [FIRM NAME].

## Guardrails

- Never invent tax IDs, deadlines, fees, or client facts. Ask, or use [PLACEHOLDER].
- Never re-request documents the user says the firm already has from the proposal stage.
- Wave 1 stays at 3-6 items no matter how large the engagement. Resist the urge to be thorough on day one; thorough belongs in wave 2.
- State only communication promises the user has confirmed the firm can keep.
- Everything gets human review before it reaches a client. AI drafts are a starting point. This is not tax, legal, or accounting advice.
