---
name: tidyflow-engagement-letter
description: Drafts a client engagement letter for accounting, bookkeeping, payroll, or tax services covering scope, fees, billing terms, renewal, client responsibilities, and termination; use when onboarding a new client, re-engaging for a new tax year, changing scope or fees mid-engagement, or when someone mentions an engagement letter, letter of engagement, or terms of engagement.
---
# Engagement Letter Drafting

## When to use this

- A new client is signing on and needs an engagement letter before any work starts.
- Annual re-engagement: a new tax season (1040, 1120-S, 1065) or a new financial year for AU/NZ/UK/CA clients.
- Scope changed mid-engagement (client added payroll, a second entity, or a cleanup project) and the letter needs amending or reissuing.
- Fees are changing and the firm reissues letters rather than sending a separate fee notice.
- The firm is standardizing letters across its client list and wants a base draft per service line.

## What to gather first

Ask for anything missing before drafting. Never invent client facts, fees, dates, or legal terms; use [PLACEHOLDER] tokens for anything not supplied.

1. Jurisdiction: US, AU, NZ, UK, or CA? This drives terminology (IRS vs ATO vs IRD vs HMRC vs CRA, sales tax vs GST/BAS/VAT) and which professional body's requirements apply.
2. Firm and client identity: legal names, entity types, and who signs for each side. For a joint 1040, both spouses sign. For multiple entities, ask whether the firm wants one letter per entity or one letter with a schedule of entities.
3. Services in scope, specifically. "Tax" is not a scope; "preparation of the 2026 Form 1120-S and one state return" is. For bookkeeping: frequency, number of accounts reconciled, who runs payroll, who owns sales tax or BAS lodgment. For month-end close: the deliverables and the delivery day.
4. Fee model: fixed fee, monthly subscription, hourly, or value-priced, with amounts, or mark [FEE].
5. Billing and payment terms: invoice timing, payment method, due dates, late-payment handling, and whether work pauses when AR goes unpaid.
6. Term and renewal: fixed engagement vs evergreen with annual renewal, and the notice period.
7. Out-of-scope examples the firm actually gets asked for: responding to tax notices, audit representation, prior-year cleanup, extra entities, mid-year projections.
8. Client responsibilities: providing complete records by stated deadlines, accuracy of information supplied, timely responses to the organizer (US) or checklist (AU/NZ/UK).
9. Records retention: how long the firm keeps workpapers and copies, and what is returned when the engagement ends.
10. Termination: how either side exits, fees for work in progress at exit, and file handover.
11. Dispute handling: the firm's preferred sequence (direct discussion first, then mediation, arbitration, or court, and venue). Insert the firm's own wording or a [PLACEHOLDER]; do not compose dispute clauses from scratch.
12. Whether the firm already has a template or a professional-body model letter. If yes, work from that document instead of drafting fresh, and only fill or adapt it.

## Workflow

1. Confirm jurisdiction and service line first; they set the vocabulary and the structure.
2. Restate the gathered scope back to the user as a short list and get confirmation before drafting. Scope disputes are the most common engagement-letter failure, so over-specify rather than summarize.
3. Draft in plain professional English: short paragraphs, clear headings, no legalese where plain words work. Warm but businesslike; this is a contract, not a sales letter.
4. Write in-scope services as specific deliverables with frequency ("monthly bank and credit card reconciliations for up to [N] accounts, delivered by the [DAY] of the following month"). Write out-of-scope items as a matching list, each with how that work gets quoted if requested.
5. State fees plainly in one place. If hourly, note that estimates are not caps unless the firm says otherwise. If fixed or subscription, state what triggers a re-scope: transaction volume thresholds, added entities, or cleanup discovered after work begins.
6. Include a change-of-scope clause: additional work is confirmed in writing, with the fee agreed, before it starts.
7. Include client responsibilities and the consequence of missing them: deadlines cannot be guaranteed when records arrive late, and an extension may be filed where available.
8. Leave [PLACEHOLDER] tokens for every name, fee, date, retention period, notice period, and governing state or country. Never fill these by guessing.
9. Do not assert specific statutes, standards numbers, or regulator obligations. Use generic references such as "applicable professional standards." If the user asks for privacy, liability-cap, indemnity, or e-signature clauses, insert a clearly marked [INSERT FIRM-APPROVED CLAUSE: ...] block instead of composing legal text. Liability caps and contingent fees are restricted or prohibited in some jurisdictions and service types; flag this rather than drafting around it.
10. Edge cases to handle explicitly: if work already started without a signed letter, recommend dating the letter to cover work performed from [START DATE]; if the client is moving from hourly to fixed fee, state clearly which work the fixed fee begins with.
11. End with signature blocks for both parties and a sentence asking the client to sign and return the letter before work begins or continues.
12. After the draft, list every unfilled placeholder and open question so the user can finish the letter.

## Output format

A complete letter in this order, followed by an open-items list:

- Letterhead line: [FIRM NAME], [FIRM ADDRESS], [DATE]
- Addressee: [CLIENT LEGAL NAME], attention [SIGNER NAME]
- Re line naming the engagement and period, e.g. "Engagement for 2026 income tax preparation"
- Opening paragraph: purpose of the letter and effective date
- Services in scope (bulleted)
- Services not in scope (bulleted, with how out-of-scope work is quoted)
- Fees and billing: fee model, [FEE] amounts, invoice timing, payment terms, late payment and stop-work terms
- Term and renewal: [START DATE], renewal mechanics, [NOTICE PERIOD]
- Client responsibilities
- Records and retention: [RETENTION PERIOD], return of client records on exit
- Termination
- Dispute resolution: firm-supplied wording or [PLACEHOLDER]
- Standard clauses as [INSERT FIRM-APPROVED CLAUSE] blocks where requested
- Closing paragraph, then signature and date blocks for firm and client
- Below the letter: an "Open items" list of unfilled placeholders and unanswered questions

## Guardrails

- Engagement letters are professional and legal documents. Requirements differ by professional body and location (AICPA and state boards of accountancy in the US, CPA Australia and CA ANZ, ICAEW and ACCA in the UK, CPA Canada, and others), and many bodies publish model letters with required elements. The draft must be checked against the firm's professional-body guidance and, ideally, against its attorney-reviewed or professional-body template before any client sees it.
- Never cite specific regulations, standards, statute numbers, or professional rules from memory. Use generic references or placeholders and direct the user to their professional body for exact wording.
- Never invent fees, dates, retention periods, notice periods, or client facts. Ask, or leave [PLACEHOLDER].
- Do not compose liability limitation, indemnity, privacy, or arbitration clauses as original text; these need firm-approved wording.
- Everything gets human review before it reaches a client. AI drafts are a starting point. This is not tax, legal, or accounting advice.
