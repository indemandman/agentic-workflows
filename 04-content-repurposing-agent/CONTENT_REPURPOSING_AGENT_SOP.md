# Workflow 4: Content Repurposing Agent
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Firecrawl · Claude Code (Pika · Higgsfield optional for assets)
**Portfolio Tag:** `agentic-ai` `content-ops` `repurposing` `SIGNAL-Method`

---

## The Simple Version (ELI10)

You have one piece of content: a video, a podcast, an article, or just a thought. The agent does this:

1. It reads your source.
2. It finds the strongest ideas inside it.
3. It rewrites those ideas into every format you need (LinkedIn, X, video script, carousel, newsletter, hooks).
4. It makes sure every piece sounds like you.

One thing in. Ten things out. You review and post.

---

## Why This One Matters

This pairs with Workflow 3. Trend Intelligence finds the idea worth posting. Repurposing turns one post into a full week of content across every platform. Together they're a content engine: one finds the signal, the other multiplies it. This is the workflow that proves you can run content operations at scale, not just write one-off posts.

---

## Pre-Flight Checklist

In Claude Code, run:

```
/mcp
```

Confirm connected:
- Firecrawl: to pull article/URL text
- Pika: optional, for video assets from the script
- Higgsfield: optional, for carousel and image assets

---

## What Goes In (Source Types)

The agent handles four kinds of input:

1. **Transcript**: podcast, YouTube, a recorded talk
2. **Article / URL**: your own or someone else's (Firecrawl pulls the text)
3. **Raw thought**: just an idea you typed out, even messy
4. **Past post**: something that performed, repurposed into new angles

---

## What Comes Out (Output Formats)

| Format | Shape | Platform |
|---|---|---|
| LinkedIn post | Point-first, calm authority | Your home base |
| X thread | 5-7 punchy posts, one idea each | X |
| Short video script | Hook in 3 seconds, vertical | Reels / TikTok / Shorts |
| Carousel outline | Slide-by-slide, one beat per card | LinkedIn / Instagram |
| Newsletter section | Long-form, room to breathe | Email |
| Hook bank | 10 scroll-stoppers to test | Any |

---

## Step-by-Step Prompts

Paste into Claude Code in order.

---

### STEP 1: Ingest the Source

```
Here's my source. Type: [transcript / article / URL / raw thought / past post]

[PASTE SOURCE OR URL HERE]

If this is a URL, use the Firecrawl MCP tool to pull the full text first.
Read it, then confirm in one line what the core subject is. Don't start
repurposing yet.
```

---

### STEP 2: Extract the Strongest Ideas

```
Pull the 3-5 STRONGEST ideas from this source.

For each idea, give me:
- the idea, stated in one clear line
- why it would resonate (the tension, surprise, or value in it)
- which of my five content pillars it fits:
  1. Frameworks & First Principles
  2. AI as Operator Infrastructure
  3. Behind the Numbers
  4. SIGNAL Method Drops
  5. The Operator's Lens

Skip filler. I want the ideas that can carry a whole post on their own.
```

---

### STEP 3: Build Each Format

```
Turn these ideas into the following outputs:
[LIST SELECTED OUTPUTS: LinkedIn post, X thread, video script, etc.]

Rules per format:
- LinkedIn post: point-first, 3-6 tight lines or a short list, a CTA that drives comments
- X thread: 5-7 posts, one idea per post, the first post is the hook
- Short video script: 3-second hook, then 20-40 seconds of payoff, built for vertical, note the on-screen text
- Carousel: one beat per slide, slide 1 is the hook, last slide is the CTA
- Newsletter: the long version, room to develop the idea, subhead included
- Hook bank: 10 different opening lines for the strongest idea

Keep the MESSAGE consistent across formats. Change the FORM, not the point.
```

---

### STEP 4: Voice Check + Pillar Tag

```
Run every output through my voice profile:
- Point-first structure: takeaway first, support after
- NEVER use em dashes (use ellipses, parentheses, colons, or semicolons instead)
- Tone: conversational, calm authority, wit + Bay Area edge
- No filler openers, no hustle-culture clichés, no corporate speak
- AI framed as operational infrastructure, not magic

Flag anything that sounds generic or off-voice and rewrite it.
Tag each final output with its content pillar.
```

---

### STEP 5 (Optional): Generate the Visual Assets

```
For the video script, hand it to Pika to generate the clip.
For the carousel, use Higgsfield to generate the slide visuals in my
In-Demand Man palette (cream #FDFAF5, burnt orange #D85A30, amber #C17B2A).
For captions on the video, queue it to Submagic.
```

(This step turns the text package into ready-to-post assets. Optional, but it's where the full pipeline becomes visible as a portfolio piece.)

---

## The Voice Lock (Core Idea)

The thing that makes this an agent and not just a chopping tool is the voice lock. Most repurposing tools slice a transcript into quotes. This one rewrites each piece for its platform while holding your voice constant. Same point, different shape, always sounds like you.

That consistency across ten outputs is the hard part, and it's the part that signals real content operations maturity to a hiring manager.

---

## Approval Gates

| Output | Review required | Why |
|---|---|---|
| Extracted ideas | Yes | Confirm the agent found the RIGHT ideas |
| Each draft | Yes | Voice and accuracy |
| Generated assets | Yes | Brand palette, no AI artifacts |
| Anything published | Yes | Your public brand |

---

## Portfolio Positioning Script

> "I built a content repurposing agent that takes one source... a transcript, an
> article, a raw idea... and produces a full multi-platform package: LinkedIn post,
> X thread, short-form video script, carousel, newsletter, and a hook bank. Every
> output runs through a defined brand voice profile and gets tagged to a content
> pillar, so ten pieces stay consistent. Optionally it hands the video script to
> Pika and the carousel to Higgsfield to generate the actual assets. One input, a
> week of on-brand content. That's content operations at scale, not one-off posting."

---

## Folder Structure

```
agentic-workflows/
└── 04-content-repurposing-agent/
    ├── CONTENT_REPURPOSING_AGENT_SOP.md   ← this file
    ├── prompts/
    │   ├── step1_ingest.txt
    │   ├── step2_extract.txt
    │   ├── step3_build.txt
    │   └── step4_voice.txt
    └── packages/
        └── [date]_[topic]_package.md
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build: source ingest, idea extraction, multi-format build, voice lock |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*
*https://github.com/indemandman*
