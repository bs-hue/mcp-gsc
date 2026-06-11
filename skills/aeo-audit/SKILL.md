---
name: aeo-audit
description: Run an AEO (Answer Engine Optimization) audit. Checks how well the
  site is optimized for featured snippets, People Also Ask boxes, voice search,
  and direct answer results. Use when asked about AEO, featured snippets,
  voice search optimization, or answer box opportunities.
---

# AEO Audit — Answer Engine Optimization

Assess how well your content is structured to win featured snippets, People Also
Ask (PAA) boxes, and voice search answers in Google.

AEO = being the direct answer Google shows BEFORE the regular search results.
This drives trust, brand visibility, and clicks — even when users don't scroll.

## Steps

1. Call `list_properties` — confirm site URL.

2. Call `get_search_analytics` with:
   - `dimensions=query`, `row_limit=200`, last 28 days
   - Identify **question queries**: contain "how", "what", "why", "when", "who",
     "where", "best", "vs", "difference between", "how to", "can i", "should i"

3. From question queries, find **snippet opportunity candidates**:
   - Position 2–10 AND impressions > 100 = you are close to winning a snippet
   - Position 1 AND CTR > 8% = you may already have a snippet (protect it)
   - Position 1 AND CTR < 4% = snippet likely taken by someone else (reclaim it)

4. Call `get_advanced_search_analytics` with:
   - `dimensions=query,page`, last 28 days, `row_limit=200`
   - For each snippet candidate, identify which page is ranking
   - Group candidates by page so you know which pages to update

5. Call `get_search_analytics` with:
   - `dimensions=device`, last 28 days
   - Check mobile % of traffic — high mobile = voice search is more relevant

6. Call `inspect_url_enhanced` on top 5 snippet candidate pages:
   - Check structured data / schema status if available
   - Check last crawl date

7. Call `get_performance_overview` with `days=28`:
   - Note overall average position — sites with avg position < 15 have the
     most snippet opportunities

8. **Score each AEO category out of 10:**

   - **Snippet Opportunity Score**
     - Count queries at position 2–10 with impressions > 100
     - 20+ opportunities = 10, 10–19 = 7, 5–9 = 5, <5 = 3

   - **Current Snippet Score**
     - Count queries at position 1 with CTR > 8% (likely holding snippets)
     - 10+ = 10, 5–9 = 7, 1–4 = 5, 0 = 2

   - **Question Content Score**
     - % of top 100 queries that are question-format
     - >30% = 10, 15–30% = 7, 5–15% = 5, <5% = 3

   - **Mobile Readiness Score**
     - Mobile traffic > 60% AND avg position < 10 = 10
     - Mobile traffic > 60% but position weak = 6
     - Mobile traffic < 60% = 8 (less urgent)

   - **Content Structure Score** (estimated)
     - Pages ranking for many question queries likely have good structure = 8–10
     - Pages with only 1–2 question queries = likely needs FAQ/header improvements = 4–6

9. Calculate **Overall AEO Score** = average of all 5 category scores

## Output Format

---

## AEO Audit Report — [Site URL]
**Date:** [today] | **What is AEO?** Answer Engine Optimization — getting your
content selected as the direct answer shown at the top of Google results
(featured snippets, People Also Ask, voice search answers).

### Overall AEO Score: [X] / 10

| Category | Score | Status |
|----------|-------|--------|
| Snippet Opportunities | X/10 | X queries ready to target |
| Current Snippets Held | X/10 | X snippets you likely own |
| Question-Based Content | X/10 | X% of queries are questions |
| Mobile Readiness | X/10 | X% mobile traffic |
| Content Structure | X/10 | Heading/FAQ quality estimate |

---

### Snippet Opportunities (Quick Wins)
These queries are in position 2–10 and ready to be pushed to position 0 (featured snippet):

| Query | Page | Position | Impressions | What to Do |
|-------|------|----------|-------------|------------|

**What to do for each:** Add a direct 2–3 sentence answer at the top of the page
that directly answers the query. Use the exact query as an H2 heading.
Example: Query = "how to fix slow website" → Add H2 "How to Fix a Slow Website"
followed by a short paragraph answer.

### Snippets You Already Hold (Protect These)
These queries show position 1 with high CTR — you likely own the snippet:
- Do not significantly change these pages
- Keep the content fresh — update with new info every 3–6 months

### Snippets Being Taken From You
Position 1 but CTR under 4% — someone else has the snippet:
- Rewrite the opening paragraph of these pages as a direct answer (2–3 sentences)
- Add a clear H2 heading using the exact search query

### Voice Search Readiness
- Mobile traffic share: X%
- Voice search tip: Write answers in natural spoken language. Short sentences.
  "The best way to X is to Y" is better than "X can be achieved through Y methodology."

### Step-by-Step Action Plan for AEO

Numbered instructions a non-technical person can follow:
1. Open each "opportunity" page in your website editor
2. Find the section that answers the query
3. Add the exact query as a heading (H2 or H3)
4. Write a direct 2–3 sentence answer immediately after the heading
5. Below the answer, keep your existing detailed content
6. Add a FAQ section at the bottom of the page with 5–8 related questions
7. Each FAQ answer should be 2–4 sentences — direct and clear
8. Save and publish — Google typically re-evaluates within 1–4 weeks

---
