# Workflow 1: Job Search Agent
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Perplexity · Firecrawl · Playwright · Claude Code  
**Portfolio Tag:** `agentic-ai` `job-search` `orchestration` `SIGNAL-Method`

---

## What This Workflow Does

Turns raw job descriptions into scored, ranked, and fully packaged applications: in one Claude Code session instead of 10 separate conversations. Solves the throughput bottleneck: batch 10–20 JDs at once, get fit scores, company research, and complete application packages for every role scoring 7+.

**Time saved per role:** ~45–60 min → ~5 min review  
**Proof of concept:** Demonstrates orchestration-layer thinking, not just prompt literacy

---

## Pre-Flight Checklist

Before running this workflow, confirm the following in Claude Code:

```
/mcp
```

Verify these servers show "connected":
- Perplexity · 4 tools (perplexity_ask, perplexity_research, etc.)
- Firecrawl · 20 tools (firecrawl_scrape, firecrawl_crawl, etc.)
- Playwright · 23 tools (browser automation, screenshot, etc.)
- Higgsfield / Pika: optional for this workflow

If any show "disconnected": exit Claude Code, relaunch, wait 60 seconds, recheck.

---

## Tier Criteria (Decision Filter)

### Tier 1 · Priority targets
- Director or VP level
- Base salary: $130K+
- Industries: AI/Tech, Healthcare AI, Autonomous Vehicles, Creator Economy, Entertainment, Gaming
- Agentic/generative AI component preferred
- Remote or Bay Area hybrid

### Tier 2 · Floor/backup
- Manager or Senior Specialist level
- Base salary: $80K+ with benefits
- Industries: Entertainment, Music, Gaming, Sports, Fitness/Wellness, AI, Finance, Toys
- Must have growth opportunity to Tier 1 equivalent

### Auto-pass criteria (do not apply)
- Roles requiring 50%+ digital marketing execution (not strategy)
- Industries: ammunition, MLM/direct sales, heavily regulated pharma
- Contract-only with no conversion path

---

## Step-by-Step Prompts

Copy and paste these into Claude Code in sequence.

---

### STEP 1: Bulk JD Intake via Firecrawl

```
Use the Firecrawl MCP tool to scrape the following job posting URLs.
For each URL, extract and return as structured JSON:
- title
- company
- location
- work_model (remote/hybrid/onsite)
- salary_range (if listed)
- seniority_level
- requirements (bullet list)
- key_skills (array)
- reporting_structure (if mentioned)
- team_size (if mentioned)
- ai_component (true/false + notes)

URLs:
[PASTE 10–20 JOB URLS HERE]

If a URL fails to scrape, use Playwright to open it in a browser and extract the same fields.
Return all results as a numbered JSON array.
```

---

### STEP 2: Fit Scoring

```
You are a senior executive recruiter evaluating job descriptions against a specific candidate profile.

CANDIDATE PROFILE · Jeruss Harrison:
- Title: AI Social Media & Brand Strategist
- Experience: 8+ years
- Direct reports managed: Social Media Coordinator (DAT Freight), Graphic Designer + agency direction (Cutera), Videographer/Graphic Designer (Elite Apprenticeships)
- Key employers: DAT Freight & Analytics (B2B freight tech), Cutera (medtech/aesthetics), Eventbrite, Competitive Edge Marketing
- Proprietary framework: SIGNAL Method (Clarity & Execution Architect)
- AI stack: Claude Code + MCP orchestration (Perplexity, Firecrawl, Playwright, Pika, Higgsfield, 157 tools), Kling, Suno, Canva, Submagic
- Agentic AI: Custom workflow architecture, batch JD processing, content pipelines
- Background: 20-year music producer, trained actor/VO/on-camera talent
- Gaming credential: GameU Live Xbox 360 College Tour host/emcee · 18 states, live Halo 2 + Forza tournaments (2007)
- Disney credential: Produced complete musical foundation for Disney English Language Learning curriculum (China)
- Location: Concord, CA: open to Bay Area hybrid and remote

TIER 1 CRITERIA (Director+, $130K+, AI/Tech/Healthcare/AV/Creator Economy/Gaming/Entertainment)
TIER 2 CRITERIA (Manager/Specialist, $80K+, Entertainment/Music/Gaming/Sports/Fitness/AI/Finance)

Score each role 1–10 using this rubric:
- 9–10: Near-perfect match; apply immediately, lead with SIGNAL Method
- 7–8: Strong fit with addressable gaps; apply with tailored package
- 6: Borderline; apply only if pipeline is thin
- 1–5: Pass

For each role, return:
- fit_score (1–10)
- tier (1 or 2)
- green_flags (list)
- yellow_flags (list)
- red_flags (list)
- positioning_note (1–2 sentences: what angle to lead with)
- recommended_action (apply / apply with caveats / pass)

Sort results by fit_score descending.
Input: [PASTE JSON FROM STEP 1]
```

---

### STEP 3: Company Intelligence (Perplexity)

```
For every role with fit_score >= 7, use the perplexity_research MCP tool to research each company.

Find and return:
1. Recent funding rounds or financial news (last 12 months)
2. Leadership changes: especially in marketing, brand, content, social
3. Recent product launches or strategic pivots
4. Content strategy signals (tone of their social, creator partnerships, campaigns)
5. Likely hiring manager name and LinkedIn URL (Head of Social, VP Marketing, CMO, or equivalent)
6. Any signals they need someone with my specific background (AI content, brand strategy, social growth)

Return as a company brief for each, formatted as:

COMPANY: [Name]
ROLE: [Title]
---
INTEL: [bullet points]
HIRING MANAGER: [Name + LinkedIn if found]
OUTREACH ANGLE: [One-sentence hook specific to their current situation]
```

---

### STEP 4: Application Package Generation

```
For each role with fit_score >= 7, generate a complete application package.

Use this voice profile for all written outputs:
- Tone: conversational, calm authority, wit + Bay Area edge
- Energy: blend of Ryan Leslie precision + Denzel Washington gravitas + Donald Glover cultural fluency
- Never use em dashes (use ellipses, parentheses, colons, or semicolons instead)
- Point-first structure; lists over paragraphs
- No filler openers, hustle-culture clichés, or corporate speak
- Frame AI tools as operational infrastructure, not novelty
- Lead with SIGNAL Method when role involves brand/content strategy

For each role, produce:

A) RESUME BULLETS (5 tailored bullets)
   - Mirror the JD's language and keywords
   - Quantify where possible (DAT: 2.1M impressions, Cutera: agency direction, etc.)
   - Lead each bullet with a strong action verb

B) COVER LETTER (200–250 words)
   - Opening: specific hook about why this company/role, not generic
   - Body: 2–3 SIGNAL Method-adjacent paragraphs showing how my background solves their specific challenge
   - Close: confident, no begging... "I'd welcome a conversation"
   - Subject line: [Company]... [My Name] / [Title They're Hiring]

C) LINKEDIN DM TO HIRING MANAGER (under 100 words)
   - Reference something specific about them or the company
   - Connect my background to their current challenge
   - Clear, low-friction ask: a 20-minute call
   - No "I hope this message finds you well"

D) INTERVIEW PREP (3 questions)
   - The 3 most likely hard questions for this specific role
   - Suggested answer framework for each (not a script: a structure)

Label each section clearly. Separate packages with ---

Input: [PASTE SCORED ROLES + COMPANY INTEL]
```

---

### STEP 5: Pipeline OS Update

After completing Steps 1–4, update your Excel Pipeline OS.

**Add each 7+ role to the "Active Pipeline" sheet with:**
- Company name
- Role title
- Fit score
- Tier (1 or 2)
- Application date (today)
- Status: Applied / Ready to Apply
- HM contact name + LinkedIn
- Package location (folder path or Google Drive link)
- Next action + date

```
Here's a summary prompt to use:
"Update my job search pipeline. Here are the new roles I processed today:
[PASTE SCORED RESULTS SUMMARY]

For each, give me a formatted row I can paste into my Excel Pipeline OS with:
Company | Role | Fit Score | Tier | Date | Status | HM Contact | Next Action"
```

---

## Approval Gates · Non-Negotiable

Before anything goes out, you review it. Period.

| Output | Review required | Why |
|---|---|---|
| Cover letter | Yes | Brand voice, accuracy, tone |
| Resume bullets | Yes | No hallucinated metrics |
| LinkedIn DM | Yes | This is your personal brand |
| Recruiter note | Yes | Relationship management |
| Pipeline log | Yes | Data integrity |

**Rule:** AI does the heavy lifting. You make the call. Nothing goes out without your eyes on it.

---

## Portfolio Positioning Script

When showing this to a hiring manager or recruiter, say:

> "I built a job search automation workflow using Claude Code with Perplexity, Firecrawl, and Playwright MCP integrations. It bulk-ingests job descriptions, scores fit against defined criteria, researches companies for intelligence and hiring manager identification, and generates tailored application packages: resume bullets, cover letters, and LinkedIn outreach: for every qualifying role. I can process 10–20 JDs in a single session versus the 45–60 minutes a typical manual application takes. This is the same orchestration-layer thinking I'd apply to content pipelines, competitive research, and brand strategy at scale."

---

## Folder Structure

```
agentic-workflows/
└── 01-job-search-agent/
    ├── JOB_SEARCH_AGENT_SOP.md     ← this file
    ├── prompts/
    │   ├── step1_intake.txt
    │   ├── step2_scoring.txt
    │   ├── step3_research.txt
    │   └── step4_packages.txt
    ├── outputs/
    │   ├── [date]_scored_roles.json
    │   ├── [company]_package.md
    │   └── pipeline_update.csv
    └── README.md
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build: batch JD scoring + package generation |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*  
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*  
*https://github.com/indemandman*
