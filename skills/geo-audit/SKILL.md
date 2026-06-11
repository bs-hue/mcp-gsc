---
name: geo-audit
description: Run a GEO (Generative Engine Optimization) audit. Checks how well
  the site's content is structured to be cited by AI tools like ChatGPT, Google
  AI Overviews, Gemini, and Perplexity. Use when asked about AI search visibility,
  GEO audit, or AI Overview optimization.
---

# GEO Audit — Generative Engine Optimization

Assess how well your content is positioned to be picked up and cited by
AI-powered search tools (Google AI Overviews, ChatGPT Search, Perplexity, Gemini).

GEO is about being the SOURCE that AI uses when answering questions.
The signals we measure here come from GSC data patterns that correlate with
AI citation likelihood.

## Steps

1. Call `list_properties` — confirm site URL.

2. Call `get_search_analytics` with:
   - `dimensions=query`, `row_limit=200`, last 28 days
   - Filter mentally for **informational queries**: questions starting with
     who, what, when, where, why, how, best, top, vs, review, guide, tips

3. Call `get_advanced_search_analytics` with:
   - `dimensions=query,page`, `row_limit=200`, last 28 days
   - Look for queries where position is 1–5 but CTR is unusually LOW (< 2%)
   - This pattern often signals a Google AI Overview is showing above the result,
     absorbing clicks — your content may already be cited but getting fewer clicks

4. Call `get_search_analytics` with:
   - `dimensions=query`, last 28 days
   - Count how many queries are question-format (contain a "?" word or phrase)
   - Question queries = AEO/GEO opportunity

5. Call `inspect_url_enhanced` on the top 5 pages by impressions:
   - Check last crawl date — pages not crawled in 30+ days are less likely to be
     used by AI tools

6. **Score each GEO category out of 10:**

   - **Informational Content Score**
     - % of top 50 queries that are informational/question-based
     - >40% = 10, 20–40% = 7, 10–20% = 4, <10% = 2

   - **AI Overview Signals Score**
     - Number of queries with position 1–5 AND CTR < 2% (likely AI Overview present)
     - More of these = your content IS being used by AI = higher score
     - 5+ signals = 10, 3–4 = 7, 1–2 = 5, 0 = 3

   - **Freshness Score**
     - Based on last crawl dates from URL inspection
     - All pages crawled within 14 days = 10, within 30 days = 7, older = 4

   - **Content Depth Score** (estimate from query data)
     - If your pages rank for 10+ related queries each = deep content = 10
     - 5–9 queries per page = 7, fewer = 4

   - **Entity Coverage Score**
     - Count unique topics/entities in top 50 queries
     - Wide topic coverage = AI tools are more likely to cite you as an authority
     - 20+ topics = 10, 10–19 = 7, <10 = 4

7. Calculate **Overall GEO Score** = average of all 5 category scores

## Output Format

---

## GEO Audit Report — [Site URL]
**Date:** [today] | **What is GEO?** Generative Engine Optimization — getting your
content cited by AI tools like ChatGPT, Google AI Overviews, and Perplexity.

### Overall GEO Score: [X] / 10

| Category | Score | What It Means |
|----------|-------|---------------|
| Informational Content | X/10 | How much of your content answers questions |
| AI Overview Signals | X/10 | Signs your content is already used by AI |
| Freshness | X/10 | How recently Google crawled your pages |
| Content Depth | X/10 | How thoroughly you cover each topic |
| Entity Coverage | X/10 | How many topics you are an authority on |

---

### Key Findings

**Likely already cited by AI (protect these pages):**
- List pages showing position 1–5 with low CTR — these are your AI Overview pages

**Best opportunities to get cited by AI:**
- List informational queries where you rank 6–20 — one improvement could get you cited

**Content gaps for AI visibility:**
- List question-type queries you appear for but rank poorly — write better answers

### Step-by-Step Action Plan for GEO

Write numbered instructions a non-technical person can follow:
1. For each "cited by AI" page — explain how to keep it fresh (update date, add new info)
2. For each opportunity query — explain what kind of content to add or improve
3. Structural tips: add FAQ sections, use clear headings, write direct 1–2 sentence
   answers at the top of each section (AI tools prefer direct answers)
4. Recommend adding an FAQ section to the top 3 opportunity pages

---
