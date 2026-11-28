---
name: tidyflow-document-chasing
description: Drafts batched follow-up emails and an escalation sequence to chase missing client documents; use when a client has not sent requested items such as bank statements, tax documents, K-1s, signed engagement letters or e-file authorizations, organizer or checklist responses, or anything else holding up a job.
---
# Document Chasing

## When to use this

Use this skill whenever work is stalled because a client has not sent something the firm asked for:

- Tax season: unreturned organizer or checklist, missing W-2s, 1099s, K-1s, prior-year returns, unsigned e-file authorizations (Form 8879 in the US).
- Bookkeeping and month-end close: missing bank or credit card statements, unanswered transaction queries, loan statements, receipts.
- Payroll setup items, audit PBC lists, BAS/GST workpapers, unsigned engagement letters.

Do not use it for the first request to a brand-new client (that belongs in onboarding) or for chasing unpaid invoices.

## What to gather first

Ask the user for anything not provided. Never invent client facts. You need:

1. Client name and the contact who actually sends documents (often a bookkeeper or office manager, not the owner).
2. The complete list of missing items, described in the client's language ("your March business checking statement", not "PBC item 14").
3. When the items were first requested, and how many follow-ups have already gone out. This decides which step of the ladder you are on.
4. The real deadline this is blocking: filing date, extension date, close date, lender deadline, payroll cutoff. If there is none, say so; the drafts change.
5. Jurisdiction (US, AU, NZ, UK, CA) when tax terminology or deadlines matter. Use "organizer" and IRS dates for US clients, "checklist" and ATO/BAS language for AU, IRD for NZ, HMRC and self assessment for UK, CRA for CA. Ask rather than guess.
6. The consequence the firm is actually willing to enforce: filing an extension, pausing the job, a rush fee, filing without the deduction. Never threaten anything the firm has not confirmed.
7. The portal or upload link. Use [PORTAL LINK] if not provided.
8. Tone calibration: a good client who is just busy, or a chronic late-sender? The words stay warm either way, but the cadence tightens for repeat offenders.

## Workflow

1. **Batch ruthlessly.** One email per client covering every missing item. Never draft one email per document; it trains clients to ignore the firm and buries the list. If new items surface mid-chase, fold them into the next scheduled follow-up rather than sending an extra email the same day.
2. **Format the ask as a checklist.** Numbered list, one line per item, most important first. Each line should be answerable with an attachment or a one-word reply, for example:
   1. March and April statements for the business checking account ending 4321
   2. Your signed e-file authorization (the two-page PDF we sent on [DATE])
   3. The closing statement from the equipment purchase in February
3. **Give one obvious action.** A single upload link ([PORTAL LINK]) or "reply to this email with the attachments". Do not offer three channels in one message.
4. **Follow the three-step ladder,** spaced in business days:
   - **Step 1, friendly nudge: 3-5 business days after the original request.**
     Assume good faith. Short and warm, checklist restated, link included, no consequences mentioned.
     "Just bumping this to the top of your inbox" energy.
   - **Step 2, direct follow-up: 7-10 business days after the original request.**
     Still warm, but name the consequence plainly: "Without these by [DATE] we will need to file an extension" or "we cannot close March until these arrive."
     Offer an out: "If any of these are hard to track down, tell me and we will work around it." Half the time the real blocker is a lost bank login or a K-1 the client is still waiting on from someone else's preparer; the offer surfaces it.
   - **Step 3, final notice.**
     Tie it to a hard date and a concrete outcome the firm has confirmed: extension filed, job paused, rush fee applied.
     State the date, state what happens, and keep the door open: "Send them by [DATE] and we are back on track, no problem at all."
     Never scold, never say "as per my previous emails." The goal at step three is still to get the documents, not to win an argument.
5. **Switch channels when email stops working.** Decision rules:
   - Two emails with no reply at all: draft a phone script, not a third email.
   - Client opens or replies "will do" but never uploads: a short text or call beats another email; the ask has left their inbox and needs to enter their day.
   - The user flags the client as a non-email person (common with trades and older clients): start at phone or text from step 1.
   - A text is two sentences maximum plus the link.
6. **Compress everything in deadline season.** Within three weeks of a filing deadline (in the US: March 15, April 15, September 15, October 15; ask for the local equivalent elsewhere):
   - Collapse the cadence: nudge at 2 business days, consequence email at 4, final notice at 6, phone call the same week as the final notice.
   - Name the deadline explicitly in every message, including the subject line.
   - If the outcome will be an extension, say what an extension does and does not do in one sentence, without quoting law: it extends the filing, and the user must confirm what the firm wants said about payment.
7. **Partial responses do not reset the clock.** If the client sends three of seven items, thank them specifically for what arrived, restate only what is still missing, and continue the ladder from where it was. Do not go back to step 1.
8. **Items the client cannot control get their own lane.** A K-1 stuck with another firm or a broker statement that arrives late is not chased with escalation; note it as "waiting on [THIRD PARTY]", ask the client to forward it on arrival, and keep chasing only what the client can actually produce.
9. **Know when to stop drafting.** If step 3 passes in silence, the next move is a partner decision (extend, pause, disengage), not a fourth email. Say that to the user instead of producing one.

## Output format

For each requested touch, produce:

- **Subject line.** Specific and scannable. Examples by step:
  - Step 1: "3 items still needed for your 2025 return"
  - Step 2: "Need these by [DATE] to stay on schedule"
  - Step 3: "Final call: [DATE] deadline for your 2025 return"
- **Email body.** Greeting by first name, one-sentence context, the numbered checklist, the single action with [PORTAL LINK], warm sign-off. Short paragraphs, no walls of text. Steps 2 and 3 add one plain-English consequence sentence before the sign-off.
- Where a call or text is warranted, a **phone script** (four beats: reason for calling, the list, offer to help, agree a date) or a **text message** under 300 characters.
- If the user asks for the full sequence, label each message "Step 1: send 3-5 business days after the request" and so on, so they can load the set into their reminder system.

Use [PLACEHOLDER] tokens ([DATE], [PORTAL LINK], [FEE AMOUNT], [PREPARER NAME]) for anything the user has not supplied. Never fill in a deadline, fee, or filing date from memory.

## Guardrails

- One email per client per touch, always. Never produce per-item emails even if asked to "follow up on each item."
- Do not invent deadlines, fees, penalty amounts, or filing dates. If the consequence has not been confirmed, write [CONSEQUENCE - CONFIRM WITH PARTNER] and flag it to the user.
- Do not cite tax law sections or penalty statutes. Keep consequences operational ("we will file an extension"), not legal.
- Keep step 3 warm. If a draft reads as passive-aggressive, rewrite it before showing the user.
- Everything gets human review before it reaches a client. AI drafts are a starting point. This is not tax, legal, or accounting advice.
