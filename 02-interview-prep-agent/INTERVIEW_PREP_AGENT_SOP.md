# Workflow 2: Interview Prep Agent
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Perplexity · Firecrawl · Claude Code (Playwright optional)
**Portfolio Tag:** `agentic-ai` `interview-prep` `research` `SIGNAL-Method`

---

## The Simple Version (ELI10)

You're about to talk to someone for a job. This agent does four things so you walk in ready:

1. It looks up the person online.
2. It figures out what they care about most.
3. It writes the hard questions they'll probably ask.
4. It gives you a way to answer each one.

Then you practice out loud with it until your answers feel natural.

You do step 5 (practice). The agent does 1 through 4.

---

## Why This One Matters Now

You've already had real screens (Aurora, Luma), and another is pending at Kodiak. Every future screen needs the same depth of prep you put into the strongest of those calls. This agent does that in ten minutes instead of a whole evening.

---

## Pre-Flight Checklist

In Claude Code, run:

```
/mcp
```

Confirm connected:
- Perplexity: for researching the person and company
- Firecrawl: for pulling LinkedIn and company pages
- Playwright: optional, only if a page won't scrape

---

## What You Type In

Before you start, gather these four things:

1. Company + role (e.g. "Kodiak Robotics · Director, Brand Communications")
2. Interviewer name (e.g. "the recruiter or hiring manager")
3. Their title + stage (e.g. "Senior Recruiter: first screen")
4. Their LinkedIn bio, pasted in (optional, but it makes the read much sharper)

---

## Step-by-Step Prompts

Paste these into Claude Code in order.

---

### STEP 1: Research the Person + Company

```
Use the perplexity_research MCP tool to research my interviewer and the company.

INTERVIEWER: [Name]
THEIR ROLE: [Title]
COMPANY: [Company]
ROLE I'M INTERVIEWING FOR: [Title]

Find and return:
1. Their full career history: every role, every company, in order
2. Their current role and how long they've been in it (new hires are still building teams)
3. Any recent posts, talks, or public statements
4. The company's recent news: funding, launches, leadership changes, strategic shifts
5. The team this person is on and who they report to

If LinkedIn or a company page won't load, use Firecrawl to scrape it.
Return as a clean profile.
```

---

### STEP 2: Read the Room

```
Based on everything you found, read this person's mindset.

Answer these:
1. What is the THROUGH-LINE in their career? The one theme that connects every role?
2. Given that, what do they care about MOST in a candidate?
3. What is the ONE FREQUENCY I need to hit so they feel I understand their world?
4. What are their likely biases or blind spots for this specific role?
5. What should I AVOID saying that would signal I don't get it?

Be specific. "They care about creators" is weak. "Their whole arc is creator
marketing, so they don't think about social as posting content, they think about
turning users into a growth engine" is what I need.

MY BACKGROUND (for matching):
- AI Social Media & Brand Strategist, 8+ years
- Managed direct reports at DAT Freight, Cutera, Elite Apprenticeships
- SIGNAL Method (proprietary framework: Clarity & Execution Architect)
- Claude Code + MCP orchestration stack (157 tools)
- GameU Live Xbox 360 tour host (gaming/live events)
- Disney English curriculum music production
- DAT Freight = fluent in freight/logistics (carrier/broker/shipper/TMS)
- Live portfolio site (Netlify) with the SIGNAL Method + stats + tool stack
- Based in Concord, CA

GAP FRAMING RULE (important):
Rideshare is NOT on my resume, so do not generate or rehearse any question
that references a rideshare gap: naming it plants a flag no interviewer is
looking for. For any "what have you been doing lately" question, the answer is
receipts, not excuses: a deliberate AI deep-dive that produced the SIGNAL Method
and a live portfolio site. The time was an investment, and it's demonstrable.
```

---

### STEP 3: Generate the Question Bank

```
Generate the 10 most likely interview questions for this stage.

STAGE: [recruiter screen / hiring manager round / panel / final]
INTERVIEWER: [Name]
ROLE: [Title]

Mix these four types:
- HARD / PRESSURE (gaps, weaknesses, "why you")
- BEHAVIORAL (tell me about a time...)
- STRATEGIC (how would you approach X)
- CULTURE FIT (how you work, what you value)

For EACH question:
- Write the question the way THEY would actually phrase it
- Give me an ANSWER FRAMEWORK using my real background: a shape, not a script
- For behavioral questions, point me to the specific story (DAT, Cutera, GameU, etc.)
- Flag any question where I should lead with the SIGNAL Method

Label each question by type. Keep frameworks tight · I need a structure I can
deliver naturally, not a paragraph to memorize.
```

---

### STEP 4: Run the Mock Interview

```
Now act as [Name] interviewing me for [Role].

Rules:
- Ask ONE question at a time
- Wait for my full answer before responding
- After each answer, give me honest, specific feedback:
  what landed, what was weak, what to tighten
- Push back the way [Name] actually would, given their background
- Don't be soft. I'd rather hear it now than in the real room.

Start with your first question.
```

(Optional: turn on voice mode in Claude Code or use dictation to practice
speaking the answers out loud, not just typing them.)

---

### STEP 5: Save the Dossier

```
Compile everything into a one-page interview prep dossier:

- Interviewer name, role, and the through-line read
- The one frequency to hit
- The 10 questions with answer frameworks
- My 3 best stories mapped to likely questions
- 3 smart questions for me to ask THEM at the end

Format it clean and scannable. I'll review it 30 minutes before the interview.
```

Save the output. Bring it to the interview. Review it 30 minutes before.

---

## The Frequency Concept (Core Idea)

The most powerful move this agent makes is finding the "frequency"... the one thing the interviewer cares about most, based on their career arc.

Real example (a Head of Marketing at an AI company):

> The hiring manager's whole 12-year career was creator marketing: creator
> marketing at a major streaming platform, then a creator-economy startup, then
> the AI company.
> **The frequency:** "This person understands that the company's growth comes from
> empowering creators to make things they couldn't make before, then turning
> that into a community flywheel." Not "I'll manage your content calendar."

When you hit someone's frequency, the interview stops feeling like a test and starts feeling like a conversation between two people who see the same thing.

---

## Approval Gates

| Output | Review required | Why |
|---|---|---|
| Persona read | Yes | Confirm it matches your own read |
| Answer frameworks | Yes | They must sound like YOU, not generic |
| Questions to ask them | Yes | Make sure they're sharp, not filler |

The agent drafts. You make it yours. Never deliver a memorized script: use the framework and speak naturally.

---

## Portfolio Positioning Script

> "I built an interview prep agent in Claude Code using Perplexity and Firecrawl.
> It researches the interviewer's full career, identifies the through-line in their
> background, and tells me the single priority they care about most. Then it
> generates the likely questions with answer frameworks tuned to my experience,
> and runs a live mock interview that pushes back the way the real interviewer
> would. It's the same research-and-synthesis workflow I'd use for competitive
> intelligence or audience analysis in a brand role."

---

## Folder Structure

```
agentic-workflows/
└── 02-interview-prep-agent/
    ├── INTERVIEW_PREP_AGENT_SOP.md   ← this file
    ├── prompts/
    │   ├── step1_research.txt
    │   ├── step2_read_room.txt
    │   ├── step3_questions.txt
    │   └── step4_mock.txt
    └── dossiers/
        └── [company]_[name]_dossier.docx
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build: persona read + question bank + mock interview |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*
*https://github.com/indemandman*
