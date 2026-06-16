# Workflow 6: SMB Acquisition Screener
### Agentic AI Workflow · In-Demand Man / Jeruss Harrison
**MCP Stack Required:** Firecrawl · Claude Code (Perplexity optional for market checks)
**Portfolio Tag:** `agentic-ai` `acquisitions` `due-diligence` `operator-lane`

---

## The Simple Version (ELI10)

You find a business for sale. You want to know fast: is it worth chasing, or is it a trap dressed up in nice marketing copy? This agent does that:

1. It reads the listing (and the P&L if you have it).
2. It scores the deal on your 10 rules, 1 to 10 each.
3. It points out the good signs (green flags) and the warning signs (red flags).
4. It runs the money math and writes the exact questions to ask the broker.
5. It tells you: chase it, watch it, or just study it.

The whole point: it keeps you from falling in love with a deal before the numbers earn it.

---

## Why This One Is Different

The first five workflows serve your job search and content. This one serves the longer game: buying a business that gives you freedom, not another job. Same orchestration skill, pointed at acquisitions. It's the operator lane.

---

## The Core Rule: Listing Copy Is Marketing

The agent treats every listing as marketing until the numbers prove otherwise. When a window-cleaning listing says "cash flow = gross revenue," that's not a fact, that's a flag. When a listing says "motivated, hands-on owner needed," that's not an opportunity, that's a warning it might be a job, not an asset. Skepticism is the feature.

---

## The Two Scores

Every deal gets TWO scores, because a deal can be a great business and still be the wrong fit for you:

1. **Operator Filter Score** (1-10): Is this a good business? Clean financials, durable revenue, transferable, fairly priced?
2. **Freedom Fit Score** (1-10): Does it actually give YOU freedom, or does it buy you a job? Semi-absentee, low-chaos, manager-run?

The gap between the two scores tells the story. A high Operator score with a low Freedom score is "hustle-business energy." You're hunting "freedom-asset energy."

---

## Your Acquisition Thesis (Decision Criteria)

- **Target net:** $150K-$200K+ owner income after expenses and debt
- **Profile:** semi-absentee or manager-run, NOT owner-dependent
- **Revenue:** recession-resistant, ideally recurring or contracted
- **Compliance:** low legal / licensing / regulatory burden
- **Assets:** real hard assets or process moat, not just a client list
- **Lease:** long-term control or home-based, no landlord cliff
- **Preferred lanes:** laundromat, self-storage / RV storage, CPA / bookkeeping / payroll, low-risk B2B recurring services, clean ATM portfolios
- **Avoid:** high-chaos labor businesses, heavy compliance (moving, med spa, dispensary), franchise territories that need building from scratch

---

## The 10 Criteria

| # | Criterion | What a high score looks like |
|---|---|---|
| 1 | Verifiable cash flow | Real SDE backed by tax returns, not "potential" |
| 2 | Debt service coverage | Cash flow comfortably covers debt + leaves your target net |
| 3 | Seller motivation | Retirement, clean and unforced (not distress or "needs an owner") |
| 4 | Owner dependence | Manager-run, owner part-time or absentee |
| 5 | Revenue durability | Recurring, contracted, recession-resistant |
| 6 | Lease / location control | Long lease, home-based, or owned. No landlord cliff |
| 7 | Equipment / assets condition | Real assets or process moat, documented condition |
| 8 | Staff / operations transferability | Team + systems stay after the sale |
| 9 | Legal / tax / compliance cleanliness | Low licensing, liability, regulatory burden |
| 10 | Deal structure / downside protection | Seller financing, holdbacks, transition support, contingencies |

---

## Step-by-Step Prompts

Paste into Claude Code in order.

---

### STEP 1: Ingest the Listing + Financials

```
Here's a business-for-sale listing. Treat the listing copy as MARKETING until
the numbers prove otherwise.

[PASTE LISTING TEXT OR URL]

If this is a URL, use Firecrawl to pull the full page.
If I attach P&L or tax-return PDFs, read them and reconcile against the listing's
claimed numbers.

First, just confirm what you've got: asking price, gross revenue, claimed cash
flow / SDE, FF&E, employees, lease, reason for selling. Flag anything missing.
```

---

### STEP 2: Score the 10 Criteria

```
Score this deal 1-10 on each of my 10 Operator Acquisition Filter criteria:

1. Verifiable cash flow
2. Debt service coverage
3. Seller motivation
4. Owner dependence (am I buying an asset or a job?)
5. Revenue durability (recession-resistant? recurring?)
6. Lease / location control
7. Equipment / assets condition
8. Staff / operations transferability
9. Legal / tax / compliance cleanliness
10. Deal structure / downside protection

For each, give the score and ONE line explaining it. Be skeptical:
- If cash flow equals gross revenue, that's a red flag, not a number
- If the listing says "motivated/hands-on owner needed," that signals a job
- If no asking price or no employee count, score the unknowns down
- Don't reward "potential" or "projected" as if it were historical
```

---

### STEP 3: Dual Score + Valuation Math

```
Now give me two headline scores:

OPERATOR FILTER SCORE (1-10): Is this a good business?
FREEDOM FIT SCORE (1-10): Does it give ME freedom, or buy me a job?

Then run the valuation math:
- Price / SDE multiple
- Revenue multiple
- FF&E as % of asking price
- Cash-flow margin (SDE / revenue)

Then answer directly: based on these numbers, is my target of $150K-$200K+ net
after expenses and debt realistic for this deal? Show the rough math.
```

---

### STEP 4: Flags + Broker Questions

```
Two lists:

GREEN FLAGS: everything genuinely attractive about this deal.
YELLOW / RED FLAGS: every risk, unknown, or warning sign.

Then write the exact broker questions I should send, ordered with the BIGGEST
unknown first. These should separate signal from fog fast. Phrase them the way
I'd actually send them, professional and direct.
```

---

### STEP 5: Verdict + Bucket + Tally Row

```
Final verdict. Sort this deal into ONE bucket:

- ACTIVE TARGET: available now, scores well, worth pursuing
- BACKUP WATCHLIST: sale pending or flawed, but worth monitoring
- COMP / BENCHMARK: study it to sharpen my eye, even if I can't buy it

Give one line on why it lands there.

Then format a single row for my deal tally:
Business | Location | Asking | SDE | Operator Score | Freedom Score | Bucket | One-line take
```

---

## The Three Buckets

| Bucket | What goes here | What you do with it |
|---|---|---|
| **Active Targets** | Available, scores well | Broker outreach, real diligence |
| **Backup Watchlist** | Sale pending or flawed but strong | Monitor for fall-through |
| **Comps / Benchmarks** | Unavailable but instructive | Study to sharpen the next call |

A note on sale-pending deals: they fall through often. Financing, SBA underwriting, lease assignment, license transfer, key-employee retention, diligence surprises, cold feet on either side. A strong sale-pending deal belongs on the watchlist, not in the trash.

---

## Approval Gates

| Action | Rule |
|---|---|
| Scoring + analysis | Agent does this freely |
| Valuation math | Agent does this freely |
| Broker outreach | YOU send it, never the agent |
| NDA / LOI / any signature | YOU only, with professional review |
| Moving money | Never automated. Period. |

This agent screens and analyzes. It never contacts a broker, signs anything, or moves money. Those are yours alone.

---

## Portfolio Positioning Script

> "I built an acquisition screening agent that runs business-for-sale listings
> through a 10-criteria filter, scores each deal on two axes (business quality and
> owner-freedom fit), runs the valuation math, generates targeted broker questions,
> and sorts deals into active, watchlist, or benchmark buckets. It treats listing
> copy as marketing until the financials verify it. The same skeptical, structured
> analysis applies to any decision filter: vendor selection, competitive analysis,
> investment screening. The discipline is the product."

---

## Folder Structure

```
agentic-workflows/
└── 06-smb-acquisition-screener/
    ├── SMB_ACQUISITION_SCREENER_SOP.md   ← this file
    ├── prompts/
    │   ├── step1_ingest.txt
    │   ├── step2_score.txt
    │   ├── step3_valuation.txt
    │   ├── step4_flags.txt
    │   └── step5_verdict.txt
    └── deals/
        └── [date]_[business]_scorecard.md
```

---

## Version History

| Version | Date | Notes |
|---|---|---|
| v1.0 | June 2026 | Initial build · 10-criteria filter, dual scoring, valuation math, bucketing |

---

*Part of the In-Demand Man Agentic AI Workflow Suite*
*Built by Jeruss Harrison, AI Social Media & Brand Strategist*
*https://github.com/indemandman*
