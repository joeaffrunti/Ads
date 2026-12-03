# How We Deliver Each Package (draft v1)

This is the inside view of `packages.md`: what happens every month for a client, what Claude does, what we do ourselves, and what each package costs us to deliver.

---

## 1. The monthly cycle (every client)

| Week | What happens | Who |
|---|---|---|
| **Kickoff (first month only)** | 30-min call; set up or get access to their Meta Business and Google Ads accounts; install tracking (Meta Pixel, Google conversion tag, call tracking) | Us, with Claude preparing the questions and setup checklist |
| **Week 1: Plan** | Pick this month's offer and angle; write video scripts, a shot list, and ad copy drafts | Claude drafts, we edit and send the client a 1-page plan to approve |
| **Week 1–2: Shoot** | Film at their location (half-day) | Us |
| **Week 2: Edit** | Cut the finished videos; make vertical/square cutdowns; captions; music | Us for the main edit, OpusClip for quick cutdowns and captions |
| **Week 2–3: Launch** | Upload videos and copy into Meta and Google; set budgets and targeting | Us, from Claude's draft campaign setup |
| **Every week: Optimize** | Check results, pause weak ads, try new copy | Us (15–30 min per client per platform); Claude reads the numbers and suggests changes |
| **Month end: Report** | 1-page plain-English report: money spent, leads/calls, cost per lead, what we'll change | Claude writes it from the exported numbers; we check it and send |

The client sees: one plan to approve, one shoot day, finished ads, and one report. That's it. That simplicity is the selling point for non-tech-savvy owners.

---

## 2. What Claude does vs. what we do

| Service | Claude handles | We handle |
|---|---|---|
| **Short commercials** | Scripts, hooks, shot lists, on-screen text, captions, interview questions for the owner | Filming, directing, editing, final quality check |
| **Meta ads** | Ad copy variations, headline ideas, audience suggestions, reading weekly results and suggesting changes | Building campaigns in Ads Manager, budgets, approving every change |
| **Google ads** | Keyword lists, negative keywords, responsive search ad copy, reviewing search-term reports | Building campaigns, bidding and budget decisions |
| **Google Business Profile** | Weekly post drafts, review replies | Posting, photos from shoots |
| **Reporting** | Turning exported numbers into a plain-English 1-page report | Exporting the numbers, checking the report is accurate, sending it |
| **Sales and admin** | Proposals, follow-up emails, onboarding checklists | Calls, relationships, closing |

**Rule:** Claude drafts, a human approves. Nothing goes live in a client's ad account or to a client's inbox without one of us reading it.

---

## 3. How we use Claude without clients needing a subscription

**Phase 1 (now, first 1–5 clients): just our own Claude plans.**
Each of us has a Claude plan (Pro, or Max at $100/mo if we hit limits). We keep a Claude Project per client with their brand notes, past ads and results, so every draft sounds like them. Clients never touch Claude. No coding needed.

**Phase 2 (5+ clients): automate the repetitive parts with the Claude API.**
The API is pay-as-you-go on an account the agency owns, so it runs the same automations for every client. The first three worth building:
1. **Monthly report generator:** drop in Meta and Google exports, get the client's 1-page report.
2. **Ad copy generator:** client profile + this month's offer in, 10–20 ad variations out, in each platform's character limits.
3. **Intake to plan:** kickoff notes in, scripts + shot list + first ad copy out.

**What the API costs:** Claude Opus 5.5 is about $4 per million tokens read and $20 per million written (a token is roughly three-quarters of a word). A month of reports, copy and scripts for one client is very roughly 1 million tokens read and 250,000 written, so **about $5–15 per client per month**. We bake that into our price; the client never sees a separate bill.

Don't share our personal Claude logins with clients or give them access to our accounts.

---

## 4. Cost to deliver each package

### Hours per client per month (estimates)

| Task | Starter | Growth | Full Service |
|---|---|---|---|
| Shooting + travel | 1.5 (one shoot spread over 3 months) | 5 | 10 |
| Editing | 3 | 6 | 10 |
| Ads setup + weekly optimizing | 2 | 4 | 6 |
| Google Business Profile | 0 | 1 | 2 |
| Planning, report, calls, messages | 1.5 | 3 | 5 |
| **Total hours** | **~8** | **~19** | **~33** |

### Money per client per month

Shared tools (estimates, check current prices): two Claude plans (~$40+), editing software (~$25), Higgsfield (~$50) for AI-generated b-roll and extra ad versions, OpusClip (~$20–30), stock music license (~$15–20). Call it **~$175/month total**. Spread over 5 clients, that's **~$35 per client**.

| | Starter | Growth | Full Service |
|---|---|---|---|
| Monthly price | $600 | $1,200 | $2,000 |
| Shared tools (5-client split) | −$35 | −$35 | −$35 |
| Claude API (once we automate) | −$10 | −$10 | −$15 |
| Gas / travel | −$7 | −$20 | −$40 |
| **Left for our time** | **~$548** | **~$1,135** | **~$1,910** |
| **Per hour of our time** | **~$68/hr** | **~$60/hr** | **~$58/hr** |

**What this tells us:**
- All three packages pay us roughly $60/hour. That's fair for a new agency, and it goes up as Claude takes over more of the planning, copy and reporting.
- Editing is the biggest time cost. Getting faster at editing (templates, OpusClip cutdowns) raises our hourly rate more than anything else.
- **Capacity:** at about 100 billable hours each per month, the two of us can handle roughly **8–10 Growth-sized clients** before we need help.
- The setup fee ($300) covers the kickoff, account setup and tracking install, which take about 4–5 hours.

### One-time gear (if we don't already have it)
Camera or recent phone with a gimbal, wireless mics, 2 lights, tripod, extra storage: roughly **$1,500–3,000**. One Starter client covers it in about 3–5 months.

---

## 5. Open questions for us

1. Who shoots and edits, and who runs ads and sales?
2. What do we already own for gear and software?
3. Do we want to pay ourselves hourly at first, or reinvest everything until we have 5 clients?
