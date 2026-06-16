# Workflow 3: Viral Trend + Content Intelligence Agent
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Perplexity · Firecrawl · Claude Code (Playwright optional)
**Portfolio Tag:** `agentic-ai` `trend-intelligence` `content-strategy` `SIGNAL-Method`

---

## The Simple Version (ELI10)

Every morning, lots of stuff goes viral online. Most of it has nothing to do with you. This agent does the sorting for you:

1. It checks what's blowing up across social, search, and newsletters.
2. It throws out anything that doesn't fit your five topics or your industry.
3. It ranks what's left by how fast it's growing.
4. It writes you a draft post for each one, in your voice.

Then you pick the best, tweak it, and post it.

You do step 5 (pick and post). The agent does 1 through 4.

---

## Why This One Matters

This is your differentiator. Most people react to trends after they peak. A system that surfaces the right trends before they saturate, filtered to your exact lane, is the thing that proves you understand modern social strategy AND AI orchestration at the same time. It's a portfolio centerpiece and a daily content engine in one.

---

## Pre-Flight Checklist

In Claude Code, run:

```
/mcp
```

Confirm connected:
- Perplexity: for research and trend discovery
- Firecrawl: for scraping competitor pages, newsletters, trend sources
- Playwright: optional, for pages that resist scraping

---

## Your Two Filters (The Core of This Agent)

### Filter 1: The Five Content Pillars
A trend must fit at least one:

1. **Frameworks & First Principles**: breaking big ideas to base parts
2. **AI as Operator Infrastructure** · AI as plumbing, not novelty (your MCP stack, agentic workflows)
3. **Behind the Numbers**: real campaign data, case studies, proof
4. **SIGNAL Method Drops**: pieces of your framework, one at a time
5. **The Operator's Lens**: your take, your voice, Bay Area edge

### Filter 2: The Vertical
Weight toward **Media & Entertainment** (your target industry). A trend that fits a pillar AND connects to M&E scores highest. Gaming, AI/Tech, and Creator Economy are secondary verticals.

If a trend fits neither filter, it gets dropped. No exceptions. That discipline is what keeps the brand coherent.

---

## Step-by-Step Prompts

Paste into Claude Code in order.

---

### STEP 1: Scan Rising Trends

```
Use the perplexity_research and Firecrawl MCP tools to find rising topics.

VERTICAL: [Media & Entertainment / AI-Tech / Gaming / Creator Economy]
WINDOW: [last 48 hours / last 7 days / last 30 days]

Pull from:
- Social platforms (TikTok, YouTube, X, Reddit, LinkedIn)
- Google Trends and search-interest signals
- Industry newsletters and trade press (Variety, The Information, etc.)
- Competitor and adjacent-creator accounts

For each topic found, return:
- topic / headline
- source(s)
- growth signal (what tells you it's rising)
- rough age (how new is this)

Cast a wide net here. Filtering comes next. Return 15-25 raw topics.
```

---

### STEP 2: Filter by Pillars + Vertical

```
Now filter the raw topics against my brand.

KEEP a topic only if it fits at least ONE of my five content pillars:
1. Frameworks & First Principles
2. AI as Operator Infrastructure
3. Behind the Numbers (data / case studies)
4. SIGNAL Method Drops
5. The Operator's Lens (voice posts)

AND weight heavily toward Media & Entertainment connection.

DROP everything else. Be ruthless. A coherent brand beats a busy one.

For each survivor, tag:
- which pillar it fits (primary, and secondary if any)
- strength of Media & Entertainment connection (strong / medium / weak)
```

---

### STEP 3: Score Velocity + Window

```
Score each surviving trend.

For each, give me:
- velocity_score (1-10): how fast is this climbing right now?
- window_days: estimated days before this saturates and stops being fresh
- why_now: one line on why this is the moment to post on it

Rank by velocity_score descending. Flag any trend with a window under 3 days
as "post today or skip."
```

---

### STEP 4: Draft Posts in Voice

```
For the top [N] trends, write a LinkedIn post for each.

VOICE PROFILE (follow exactly):
- Point-first structure: lead with the takeaway, then support it
- NEVER use em dashes (use ellipses, parentheses, colons, or semicolons instead)
- Tone: conversational, calm authority, wit + Bay Area edge
- No filler openers, no hustle-culture clichés, no corporate speak
- Frame AI as operational infrastructure, not magic
- When relevant, bridge to the SIGNAL Method naturally (don't force it)

For each post, give me:
- HOOK (the first line that stops the scroll)
- BODY (3-6 tight lines or a short list)
- CTA (a question or invitation that drives comments)
- PILLAR TAG (which of the five it belongs to)
- SUGGESTED FORMAT (text post / carousel / short-form video script)
```

---

### STEP 5: Output the Daily Brief

```
Compile everything into a scannable daily content brief:

For each trend:
TREND: [headline]
VELOCITY: [score]/10 · WINDOW: [days]
PILLAR: [pillar]
ANGLE: [one line on how I make it mine]
DRAFT: [the post]
---

Order by velocity. I'll pick the strongest, tweak, and post on my
Tue/Wed/Thu cadence at 8-10am PST.
```

---

## Posting Cadence

| Day | Slot | Notes |
|---|---|---|
| Tuesday | 8-10am PST | Primary post |
| Wednesday | 8-10am PST | Primary post |
| Thursday | 8-10am PST | Primary post |

Three posts a week. Quality over volume. The agent gives you more than three options so you always post the strongest, not just whatever you had time for.

---

## Approval Gates

| Output | Review required | Why |
|---|---|---|
| Trend selection | Yes | You know your brand better than any signal |
| Post drafts | Yes | Voice must be yours, not generic |
| Anything published | Yes | This is your public brand |

The agent surfaces and drafts. You decide what's worth your name.

---

## Portfolio Positioning Script

> "I built a trend intelligence agent in Claude Code using Perplexity and Firecrawl.
> It scans social platforms, search trends, and industry press daily, filters
> everything against my defined content pillars and target vertical, scores each
> trend by velocity and estimates the window before saturation, then drafts
> platform-ready posts in brand voice. It's the difference between reacting to
> trends after they peak and running a system that surfaces the right ones early.
> The same architecture works for any brand: swap the pillars, swap the vertical,
> the engine holds."

---

## Folder Structure

```
agentic-workflows/
└── 03-trend-content-intelligence-agent/
    ├── TREND_CONTENT_AGENT_SOP.md   ← this file
    ├── prompts/
    │   ├── step1_scan.txt
    │   ├── step2_filter.txt
    │   ├── step3_score.txt
    │   └── step4_draft.txt
    └── briefs/
        └── [date]_daily_brief.md
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build: scan, pillar/vertical filter, velocity scoring, voice drafting |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*
*https://github.com/indemandman*
