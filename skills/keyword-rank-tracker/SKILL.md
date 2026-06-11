---
name: keyword-rank-tracker
description: Track keyword ranking changes across multiple GSC properties. Shows
  which keywords went up, dropped, or are new compared to the previous week.
  Use when asked to monitor rankings, check rank changes, or get a keyword
  movement report across all sites.
---

# Keyword Rank Tracker (Multi-Site)

Monitor keyword position changes across all your Google Search Console properties.
Identifies winners, losers, and new keywords appearing this week vs last week.

## Steps

1. Call `list_properties` to get all your GSC properties.

2. For each property, call `compare_search_periods` with:
   - `dimensions=query`
   - `current_start_date` = 7 days ago, `current_end_date` = yesterday
   - `previous_start_date` = 14 days ago, `previous_end_date` = 8 days ago
   - `limit=100`

3. For each property, also call `get_search_analytics` with:
   - `dimensions=query`
   - `row_limit=100`
   - `start_date` = 7 days ago, `end_date` = yesterday

4. From the comparison data, classify every keyword into one of four buckets:
   - **Climbers** — position improved by 3 or more spots (e.g. was 12, now 9)
   - **Droppers** — position fell by 3 or more spots (e.g. was 5, now 9)
   - **New** — keyword appears this week but had no data last week
   - **Stable** — position changed by less than 3 spots in either direction

5. For each site, calculate a **Site Health Score**:
   - Score = (number of Climbers − number of Droppers) / total keywords × 100
   - Positive score = site is improving. Negative = site is declining.

## Output format

Produce one section per site, in this order:

---

### [Site URL]
**Health Score: +12** *(or negative if declining)*

| Keyword | Last Week | This Week | Change | Status |
|---------|-----------|-----------|--------|--------|
| buy running shoes | 14 | 8 | ▲ 6 | Climber |
| best sneakers | 4 | 9 | ▼ 5 | Dropper |
| trail running gear | — | 11 | NEW | New |

**Climbers (top 5):** List the 5 biggest position gains with their change value.

**Droppers (top 5):** List the 5 biggest position drops — these need attention.

**New Keywords (top 5):** Keywords that appeared for the first time this week.

**Action items:**
- For each Dropper with more than 5 spots lost: suggest one specific fix (e.g. update the title tag, improve page speed, add internal links, check for cannibalization).
- For each New keyword in position 6–20: flag it as a quick-win opportunity — a small push could get it to page 1.

---

After all sites, add a **Cross-Site Summary** table:

| Site | Total Keywords | Climbers | Droppers | New | Health Score |
|------|---------------|----------|----------|-----|--------------|
| site1.com | 87 | 12 | 5 | 8 | +8 |
| site2.com | 64 | 3 | 11 | 2 | −13 |

End with one overall recommendation: which site needs the most urgent attention and why.
