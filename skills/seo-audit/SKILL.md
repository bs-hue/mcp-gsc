---
name: seo-audit
description: Run a full SEO audit for a site using GSC data. Checks rankings,
  click performance, crawl issues, indexing problems, and cannibalization.
  Use when asked for an SEO audit, site health check, or SEO diagnosis.
---

# SEO Audit

Run a complete SEO audit using Google Search Console data. Produces a scored
report with prioritized action items the user can follow one by one.

## Steps

1. Call `list_properties` — confirm the site URL to audit. If the user manages
   multiple sites, ask which one (or run for all).

2. Call `get_performance_overview` with `days=28` — collect:
   - Total clicks, impressions, average CTR, average position

3. Call `get_search_analytics` with:
   - `dimensions=query`, `row_limit=50`, last 28 days
   - Note the top 10 queries by clicks

4. Call `get_search_analytics` with:
   - `dimensions=page`, `row_limit=50`, last 28 days
   - Note the top 10 pages by clicks

5. Call `get_advanced_search_analytics` with:
   - `dimensions=query,page`, `row_limit=200`, last 28 days
   - Find keyword cannibalization: same query ranking for 2+ different pages

6. Call `get_advanced_search_analytics` with:
   - `dimensions=query`, filter `country` if possible, last 28 days
   - Find queries with impressions > 500 but CTR < 2% — these are title/meta issues

7. Call `check_indexing_issues` on the top 10 pages from step 4 —
   flag any pages with crawl errors, noindex, or redirect issues

8. Call `get_sitemaps` — check if a sitemap exists and has no errors

9. **Score each category out of 10:**
   - **Visibility Score** — based on average position (1–3 = 10, 4–10 = 7, 11–20 = 4, 20+ = 2)
   - **CTR Score** — based on average CTR (>5% = 10, 3–5% = 7, 1–3% = 5, <1% = 2)
   - **Indexing Score** — 10 minus 1 point per page with issues (min 0)
   - **Content Score** — 10 minus 2 points per cannibalized keyword (min 0)
   - **Technical Score** — 10 if sitemap exists with no errors, 5 if sitemap missing, 0 if errors

10. Calculate **Overall SEO Score** = average of all 5 category scores

## Output Format

---

## SEO Audit Report — [Site URL]
**Date:** [today] | **Period:** Last 28 days

### Overall SEO Score: [X] / 10

| Category | Score | Status |
|----------|-------|--------|
| Visibility | X/10 | Good / Needs Work / Critical |
| CTR | X/10 | Good / Needs Work / Critical |
| Indexing | X/10 | Good / Needs Work / Critical |
| Content | X/10 | Good / Needs Work / Critical |
| Technical | X/10 | Good / Needs Work / Critical |

---

### Performance Snapshot
- Total Clicks (28d): X
- Total Impressions (28d): X
- Average CTR: X%
- Average Position: X

### Top 5 Pages by Clicks
(table: Page | Clicks | Impressions | CTR | Position)

### Issues Found

**Critical (fix this week):**
- List each critical issue with a one-line plain-English explanation of what to do

**Important (fix this month):**
- List each important issue with a one-line plain-English explanation

**Quick Wins (easy improvements):**
- List queries with high impressions but low CTR — suggest rewriting the title/meta

### Step-by-Step Action Plan
Number each action. Start with the highest impact. Write instructions a non-technical
person can follow (e.g. "Go to your WordPress editor, open page X, change the title to...").

---
