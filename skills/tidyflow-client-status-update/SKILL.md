---
name: tidyflow-client-status-update
description: Drafts short monthly or quarterly client status emails structured as completed, in progress, and waiting on you; use when sending a recurring engagement update, a month-end close or tax return progress note, or replying to a client who asks where things stand.
---
# Client Status Update

## When to use this

Use this skill for periodic "here is where things stand" emails to a client:

- Monthly bookkeeping or month-end close updates.
- Quarterly check-ins on ongoing engagements: payroll, BAS/GST lodgments, sales tax filings, advisory retainers.
- Progress notes during long jobs: a tax return in preparation, a cleanup or catch-up project, an audit.
- Replies to a client asking "any update?" or "where are we at with this?"

It is not for chasing documents (a status update mentions blockers; a chase pursues them), delivering finished work, or bad news that deserves a call first (errors, notices, fee changes).

## What to gather first

Ask the user for anything missing. Never invent status, dates, or client facts. You need:

1. Client name and who receives the update (owner, CFO, office manager).
2. The engagement or engagements in scope, and the period covered.
3. What was actually completed since the last update, in plain terms.
4. What is genuinely in progress right now, and its honest state: started, half done, or stalled.
5. What the firm is waiting on from the client, item by item.
6. Any dates the firm has committed to. Only these may appear as promises. Internal targets and hopes stay out, or soften to a window ("later this month").
7. Whether the firm is behind, and the honest one-sentence reason.
8. Cadence and history: first update or one of a series? Monthly or quarterly?
9. Jurisdiction when terminology matters: sales tax vs GST/BAS/VAT, organizer vs checklist, IRS vs ATO, IRD, HMRC, or CRA. Ask when unsure.

## Workflow

1. **Use the three-section skeleton, always in this order:**
   - **Done.** Completed since the last update. Lead with this even when it is thin; clients read the first section most closely.
   - **In progress.** What the firm is working on now. State the what, not a play-by-play. Attach a date only if the firm committed to it; otherwise use a soft window or no date at all.
   - **Waiting on you.** Anything blocked on the client, phrased as help ("To keep things moving, we need...") rather than blame. Include [PORTAL LINK] when there are items to send.
2. **Optional traffic-light line at the top.** One line, used only if the user wants it or the series already carries it.
   - Green: on track.
   - Amber: at risk, usually because of open client items.
   - Red: behind or blocked.
   - Rules: never mark Green while a committed date is at risk. If the only blocker is the client, use Amber and let "waiting on you" explain why. Once lights appear in the series, they appear in every update; a silently dropped light reads as hiding something.
3. **Keep the body under roughly 200 words.** If it will not fit, the update is trying to do too much: cut narration, keep outcomes. Three to five bullets per section is the ceiling; one or two is normal.
4. **Never promise a hard date the firm has not committed to.** "Draft financials by Friday" appears only if the user confirmed Friday. Otherwise write "drafts are next on our list" or use [DATE - CONFIRM]. A missed promised date costs more trust than a vague one ever will.
5. **When the honest status is "we are behind":**
   - Say so in one plain sentence near the top, with no excuse longer than the admission: "We are behind where we wanted to be on your Q2 close, and that is on us."
   - Follow with the recovery plan: what happens next and, only if committed, by when.
   - Offer a call. Behind-and-available lands very differently from behind-and-hiding.
   - Do not bury the delay under a cheerful Done section, and do not skip the update; a late update that admits lateness always beats silence.
6. **When nothing moved this period:**
   - If the blocker is the client, send it anyway. Done: nothing new this month. Waiting on you: the list. That update does useful work.
   - If the firm simply did not get to it, give the user the honest options: a behind-schedule update per step 5, or holding a few days until there is real progress.
   - Never pad an empty update with filler activity.
7. **Multiple engagements, one client:** one email, engagement names as bold mini-headers, the same three sections compressed under each. Never send parallel updates on the same day.
8. **Tone:** professional, warm, first person plural. Short paragraphs. Match the reader's vocabulary: "your July books" for an owner-operator, "the July close" for a controller or CFO.

## Output format

- **Subject line:** "[Company] - [period] update" or "Your [month] update from [FIRM NAME]". Keep the pattern identical across the series so clients can find past updates.
- **Body, in order:**
  - One-sentence opener, plus the traffic-light line if used.
  - **Done**, **In progress**, and **Waiting on you** as bolded headers with short bullets.
  - A one-line close inviting questions, then sign-off with the sender's name.
- Body text under roughly 200 words.
- Use [PLACEHOLDER] tokens ([PORTAL LINK], [DATE - CONFIRM], [FIRM NAME]) for anything unconfirmed.
- If the user asks for a reusable template, produce the skeleton with bracketed slots plus a two-line note on filling it in each month. Example skeleton:

  Subject: [Company] - [Month] update

  Hi [FIRST NAME], here is where things stand on [engagement].

  **Done:** [completed items]
  **In progress:** [current work, soft window only]
  **Waiting on you:** [client items + [PORTAL LINK]]

  Any questions, just reply here. [SENDER NAME]

## Guardrails

- Every status claim comes from the user. If the user has not said an item is done, it does not go in Done.
- No hard dates unless the user confirms the firm committed to them; otherwise soft windows or [DATE - CONFIRM].
- Do not spin. "In progress" means someone has actually worked on it; work not yet started is not "underway."
- Do not use a status update to deliver news that warrants a call, such as an error, a tax notice, or a fee change. Flag that to the user instead.
- Everything gets human review before it reaches a client. AI drafts are a starting point. This is not tax, legal, or accounting advice.
