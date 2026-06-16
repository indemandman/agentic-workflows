# Workflow 5: Daily Executive Ops Agent
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Google Calendar · Gmail · Claude Code
**Portfolio Tag:** `agentic-ai` `executive-ops` `orchestration` `capstone`

---

## The Simple Version (ELI10)

Every morning you'd normally check five different apps: calendar, email, your job tracker, your content plan. This agent checks them all for you and writes ONE short brief instead.

It tells you:
1. What's on your calendar today.
2. Which emails actually need you (the 3 out of 24).
3. Where your job and content pipelines stand.
4. The single most important thing to do first.

You read one brief. You run your day. The agent never sends or changes anything on its own.

---

## Why This One Is The Capstone

The other four workflows each do one job. This one watches all of them. Job pipeline from Workflow 1. Interviews from Workflow 2. Content due from Workflows 3 and 4. It rolls everything into a single command brief so nothing slips through the cracks. It's the layer that turns a pile of separate systems into one operating system for your day.

---

## Pre-Flight Checklist

In Claude Code, confirm these connectors are active:
- Google Calendar: read access
- Gmail: read access
- Claude Code: for synthesis

Your Pipeline OS (Excel) and content calendar can be pasted in or pointed to via file path / Drive link.

---

## The Hard Rule: Read-Only by Default

This agent READS to build your brief. It does NOT act.

- It never sends an email.
- It never moves or creates a calendar event.
- It never deletes anything.
- It never replies on your behalf.

Every outbound action is DRAFTED for your review and waits for your explicit yes. You are always the one who hits send. This isn't just etiquette, it's the guardrail that keeps an agent with inbox access safe.

---

## Step-by-Step Prompts

Run this as one morning routine in Claude Code.

---

### STEP 1: Gather the Inputs

```
Build my morning command brief. First, just gather. Don't act on anything.

1. Pull today's events from my Google Calendar.
2. Pull my unread and recent Gmail from the last 24 hours.
3. Here's my current job pipeline status: [PASTE or point to Pipeline OS]
4. Here's my content calendar for this week: [PASTE or point to calendar]

Confirm you have all four before moving on.
```

---

### STEP 2: Filter Email to What Matters

```
From everything in my inbox, surface ONLY the emails that need a decision or
reply from me today:
- Recruiters and hiring managers
- Interview scheduling or confirmations
- Warm leads and active conversations
- Real deadlines

For each, give me:
- who it's from
- one-line summary
- the specific action needed

Ignore newsletters, promotions, receipts, and noise. If something is
borderline, list it separately under "maybe" so I can glance and decide.
```

---

### STEP 3: Roll Up the Pipelines

```
Give me a one-glance status:

JOB PIPELINE:
- Applied / awaiting (count + names)
- Screens scheduled or pending (count + names)
- On hold (count + names)
- Anything that needs a follow-up today

CONTENT:
- What's due to post today per my Tue/Wed/Thu, 8-10am cadence
- Anything in draft that's ready to go
```

---

### STEP 4: Rank the Day + Name the First Thing

```
Given everything above, do two things:

1. Order my TOP 3 priorities for today, highest leverage first.
2. Name the SINGLE most important first action, with a one-line reason why
   it comes before everything else.

Rules:
- Respect my 11am protected block (deep work, don't schedule over it)
- Warm recruiter threads beat cold admin
- A same-day reply to a live opportunity beats almost anything
- Don't overload the list. Three priorities, not ten.
```

---

### STEP 5: Draft Replies (Never Send)

```
For any email that needs a reply, draft it in my voice:
- Point-first, no em dashes, calm authority with Bay Area edge
- Short and clear, make it easy for them to act

Show me each draft. Do NOT send anything. I'll review and send each one
myself. Label each draft with who it goes to.
```

---

## The "Do This First" Principle (Core Idea)

The most valuable line in the whole brief is the first action. A list of ten things creates decision paralysis. One clear "do this first," with a reason, creates momentum. The agent's real job isn't to show you everything. It's to tell you where to start. Everything else can wait 30 minutes.

---

## Approval Gates

| Action | Allowed without asking? | Rule |
|---|---|---|
| Read calendar | Yes | Read-only |
| Read email | Yes | Read-only |
| Summarize / rank | Yes | Synthesis only |
| Draft a reply | Yes | Draft only, shown to you |
| Send an email | NO | Requires your explicit yes |
| Move/create calendar event | NO | Requires your explicit yes |
| Delete anything | NO | Never |

---

## When to Run It

Once a day, first thing in the morning, before the protected 11am block. The whole routine takes about 5 minutes to generate and 10 minutes for you to review and act on the first thing. That's 15 minutes to a fully oriented day.

---

## Portfolio Positioning Script

> "I built a daily executive ops agent that pulls my calendar, inbox, and active
> pipelines into a single morning command brief. It filters two dozen emails down
> to the few that matter, rolls up my job and content pipeline status, ranks the
> day's priorities against my goals, and names the highest-leverage first action
> with a reason. It reads everything and drafts replies, but it never sends or
> changes anything without my explicit approval. It's an executive-assistant layer
> built on the same MCP orchestration stack as my other workflows. The read-only-
> by-default design is deliberate: an agent with inbox access needs hard guardrails."

---

## Folder Structure

```
agentic-workflows/
└── 05-daily-executive-ops-agent/
    ├── DAILY_OPS_AGENT_SOP.md   ← this file
    ├── prompts/
    │   ├── step1_gather.txt
    │   ├── step2_filter.txt
    │   ├── step3_pipeline.txt
    │   ├── step4_rank.txt
    │   └── step5_draft.txt
    └── briefs/
        └── [date]_morning_brief.md
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build: gather, filter, rank, first-action, draft-only replies |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*
*https://github.com/indemandman*
