---
name: tidyflow-tidyflow-document-chaser
description: Chases outstanding client documents using the user's connected Tidyflow workspace by finding jobs stuck waiting on clients, listing the missing items for each client, and drafting reminder emails at the chosen firmness level; use when the user wants to chase documents, send reminders or nudges, follow up on an incomplete organizer or checklist, or clear jobs blocked on client information.
---
# Tidyflow Document Chaser

## When to use this

Use this when a firm needs to get outstanding items back from clients: source documents for a 1040 or 1120-S, bank statements for a month-end close or BAS, a signed engagement letter or 8879, answers to open organizer questions, or anything else a job is blocked on. Typical moments:

- Deadline season, and a stack of jobs sit in a "waiting on client" status.
- A staff member is about to spend an afternoon writing chase emails by hand.
- A partner asks "what are we still waiting on, and from whom?"

This skill runs two ways: connected (Tidyflow tools available, so drafts land in Tidyflow for review) or standalone (the user pastes their own list of clients and outstanding items, and gets ready-to-send email text back). Both ways, nothing is ever sent automatically.

## What to gather first

Never invent client facts. Before drafting, get from the user or the workspace:

- Which country the firm and its clients are in (US, AU, NZ, UK, CA) whenever terminology or deadlines matter. Default to US wording (organizer, IRS, sales tax); switch to checklist, ATO and BAS/GST, IRD, HMRC and Self Assessment/VAT, or CRA wording as appropriate.
- Which job statuses in their workspace mean "waiting on client". Firms name these differently ("Awaiting info", "With client", "Blocked - client"). Ask; do not guess.
- The firm name, the sender's name, and their usual sign-off.
- Any real deadline the firm wants to cite (filing deadline, extension date, lodgment date). If the user has not confirmed a date, write [DEADLINE] rather than inventing one.
- The firmness level per client: first nudge, follow-up, or final notice.
- For final notices only: the real consequence the firm is prepared to state (work paused, an extension will be filed, the return cannot be lodged on time). Never threaten a consequence the user has not confirmed.

## Workflow

1. Check the connection. Look for Tidyflow tools (query_jobs, get_job, query_job_subtasks, query_clients, create_email_draft, add_job_comment). If they are not available, say so plainly, then fall back: ask the user to paste their list of clients and outstanding items (client name, job or engagement, the items, roughly how long outstanding, and a contact email if they want it in the draft). Continue from step 4.
2. Pull the waiting jobs. Ask the user which statuses mean "waiting on client", then use query_jobs filtered to those statuses to find open jobs. For each job, use get_job for the details and query_job_subtasks for the specific outstanding items (the incomplete items are the chase list). Use query_clients to confirm the client record and pick the right contact when the job does not make it obvious. Only treat items actually present in the workspace as outstanding. Never add an item because it "should" be missing for that kind of engagement.
3. Build the chase list. One summary table: Client, Job, Outstanding items, How long outstanding. Group by client; a client with items on several jobs still gets one email later. Flag anything that looks stale before going further: an item outstanding 60+ days, a job whose recent activity contradicts its status, or a subtask that reads like internal work ("post journals") rather than a client deliverable. Ask about flagged rows instead of assuming. Documents often arrive by email or on paper and the job never gets updated; chasing a client who already delivered costs real goodwill.
4. Confirm targets and firmness. Ask which clients to chase now and at what level. Sensible defaults, adjusted to the firm's rhythm:
   - Under 5 business days outstanding: usually skip.
   - 5 to 10 business days, no prior chase: first nudge.
   - Prior chase on record and 5+ business days since: follow-up.
   - Final notice: only when the user explicitly chooses it, never by default.
   - If a chase was logged within the last 3 business days, flag it and ask instead of drafting another.
5. Draft one email per client, covering all of that client's outstanding items across every job, and use create_email_draft so each draft lands in Tidyflow for the user to review and send. Drafts only; never send. If create_email_draft is unavailable, or in standalone mode, output the emails as text instead. Drafting rules:
   - Subject line names the engagement and the count, e.g. "2 items still needed for your 2025 tax return".
   - Professional, warm, concise. Short paragraphs. One line of context, a bulleted list of the exact items using the workspace wording lightly cleaned up, how to send them ([PORTAL LINK] or simply reply), then sign-off.
   - First nudge: friendly, assumes good faith, no deadline pressure, under about 120 words. "When you have a moment" energy.
   - Follow-up: reference the earlier request, restate the full remaining list even if some items came in, include the confirmed deadline if one exists, and offer help: "If any of these are hard to track down, let us know and we'll find a way around it."
   - Final notice: calm and factual, never scolding. State the confirmed consequence and its date. No penalty or fee amounts unless the user supplies them.
   - Use placeholders for anything unknown: [FIRST NAME], [PORTAL LINK], [DEADLINE], [PHONE].
6. Offer to log the chase. After drafts are created, offer to add a brief note to each job with add_job_comment: what was requested, the date, and the firmness level. Example: "Chase drafted 2026-08-06 (follow-up): Jan-Mar bank statements, signed 8879." This log is what makes the escalation decisions in step 4 possible next time; without it every chase looks like the first.

## Output format

Present results in this order:

1. Connection status: one line stating whether Tidyflow tools were found and which mode is running.
2. Chase list table with columns Client | Job | Outstanding items | Days outstanding | Suggested level, followed by any stale-data flags phrased as questions to the user.
3. Email drafts, one block per client:
   - To: contact from the workspace, or [CLIENT EMAIL]
   - Subject: as drafted
   - Body: as drafted
   - Status line: "Draft created in Tidyflow" or "Text only, copy and paste to send".
4. Suggested job comments: the exact one-line note per job, with a clear offer to post them via add_job_comment once the user confirms.

## Guardrails

- Drafts only. Never send an email. Never post a job comment without the user confirming first.
- Only chase items that exist in the workspace data or the user's pasted list. If something seems to be missing from a job ("there's no engagement letter subtask here, should we be chasing one?"), ask; never silently add it.
- If job data looks stale or contradictory, ask before drafting. A day's delay is cheaper than chasing a client who already sent everything.
- No invented deadlines, penalty amounts, law citations, or filing requirements. Confirmed facts or [PLACEHOLDER], nothing in between.
- Match the jurisdiction's vocabulary: organizer (US) versus checklist elsewhere, IRS versus ATO, IRD, HMRC, or CRA, sales tax versus GST, BAS, or VAT. Ask which country if it is unclear.
- Never chase clients the user did not select, even the most overdue ones.
- Everything gets human review before it reaches a client; AI drafts are a starting point; and this is not tax, legal, or accounting advice.
