---
name: full-dashboard
description: Run a complete SEO + GEO + AEO audit dashboard for one or all sites.
  Produces a full visual HTML report saved as a file the user can open in their
  browser. Use when asked for a full audit, complete dashboard, or all-in-one
  SEO report.
---

# Full Audit Dashboard — SEO + GEO + AEO

Run all three audits (SEO, GEO, AEO) and produce a single HTML dashboard file
the user can open in their browser. The dashboard shows scores, findings,
and a unified priority action list.

## Steps

### Phase 1 — Collect All Data

1. Call `list_properties` — get all site URLs.
   If multiple sites, ask the user which site to audit (or say "all" to loop).

2. Run all data collection for the selected site:

   a. `get_performance_overview` — days=28
   b. `get_search_analytics` — dimensions=query, row_limit=200, last 28 days
   c. `get_search_analytics` — dimensions=page, row_limit=50, last 28 days
   d. `get_search_analytics` — dimensions=device, last 28 days
   e. `get_advanced_search_analytics` — dimensions=query,page, row_limit=200, last 28 days
   f. `compare_search_periods` — last 28 days vs prior 28 days, dimensions=query, limit=50
   g. `check_indexing_issues` — top 10 pages from step (c)
   h. `get_sitemaps` — check sitemap status
   i. `inspect_url_enhanced` — top 5 pages by impressions

### Phase 2 — Calculate All Scores

Using the data collected, calculate scores exactly as defined in the individual
skill files: seo-audit, geo-audit, aeo-audit.

Produce 15 category scores (5 per audit × 3 audits) and 3 overall scores.
Also calculate one **Master Health Score** = average of the 3 overall scores.

### Phase 3 — Build Priority Action List

Collect ALL action items from all three audits.
Score each action by impact × urgency:
- **P1 (Do this week):** Critical issues blocking performance
- **P2 (Do this month):** Important improvements with clear ROI
- **P3 (Do when you can):** Nice-to-have optimizations

Maximum 20 total action items, sorted P1 → P2 → P3.
Write each action in plain English — no jargon. Tell the user exactly where
to go in their website and what to change.

### Phase 4 — Generate the HTML Dashboard

Output a complete, self-contained HTML file with this structure.
Use inline CSS only (no external dependencies). Make it clean and professional.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>SEO Dashboard — [SITE_URL]</title>
  <style>
    /* Color palette */
    :root {
      --green: #22c55e; --yellow: #f59e0b; --red: #ef4444;
      --blue: #3b82f6; --purple: #8b5cf6; --dark: #1e293b;
      --light: #f8fafc; --card: #ffffff; --border: #e2e8f0;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
           background: var(--light); color: var(--dark); padding: 24px; }
    h1 { font-size: 24px; font-weight: 700; margin-bottom: 4px; }
    .subtitle { color: #64748b; font-size: 14px; margin-bottom: 32px; }
    .grid-3 { display: grid; grid-template-columns: repeat(3,1fr); gap: 16px; margin-bottom: 24px; }
    .grid-2 { display: grid; grid-template-columns: repeat(2,1fr); gap: 16px; margin-bottom: 24px; }
    .card { background: var(--card); border: 1px solid var(--border);
            border-radius: 12px; padding: 20px; }
    .score-card { text-align: center; }
    .score-big { font-size: 48px; font-weight: 800; line-height: 1; margin: 8px 0; }
    .score-label { font-size: 13px; color: #64748b; text-transform: uppercase;
                   letter-spacing: 0.05em; }
    .score-title { font-size: 16px; font-weight: 600; margin-bottom: 4px; }
    .good { color: var(--green); } .warn { color: var(--yellow); } .bad { color: var(--red); }
    .bar-row { display: flex; align-items: center; gap: 12px; margin-bottom: 10px; }
    .bar-label { font-size: 13px; width: 160px; flex-shrink: 0; }
    .bar-track { flex: 1; height: 8px; background: var(--border); border-radius: 4px; overflow: hidden; }
    .bar-fill { height: 100%; border-radius: 4px; transition: width 0.3s; }
    .bar-score { font-size: 13px; font-weight: 600; width: 32px; text-align: right; }
    table { width: 100%; border-collapse: collapse; font-size: 13px; }
    th { background: var(--light); padding: 10px 12px; text-align: left;
         font-weight: 600; border-bottom: 2px solid var(--border); }
    td { padding: 10px 12px; border-bottom: 1px solid var(--border); }
    tr:last-child td { border-bottom: none; }
    .badge { display: inline-block; padding: 2px 10px; border-radius: 999px;
             font-size: 11px; font-weight: 700; text-transform: uppercase; }
    .badge-p1 { background: #fee2e2; color: #991b1b; }
    .badge-p2 { background: #fef3c7; color: #92400e; }
    .badge-p3 { background: #dbeafe; color: #1e40af; }
    .badge-seo { background: #dcfce7; color: #166534; }
    .badge-geo { background: #ede9fe; color: #5b21b6; }
    .badge-aeo { background: #dbeafe; color: #1e40af; }
    .section-title { font-size: 18px; font-weight: 700; margin-bottom: 16px;
                     padding-bottom: 8px; border-bottom: 2px solid var(--border); }
    .stat-row { display: flex; gap: 16px; margin-bottom: 24px; flex-wrap: wrap; }
    .stat-box { flex: 1; min-width: 120px; background: var(--card);
                border: 1px solid var(--border); border-radius: 10px;
                padding: 16px; text-align: center; }
    .stat-num { font-size: 28px; font-weight: 700; }
    .stat-lbl { font-size: 12px; color: #64748b; margin-top: 2px; }
  </style>
</head>
<body>

  <h1>SEO + GEO + AEO Dashboard</h1>
  <p class="subtitle">[SITE_URL] &nbsp;·&nbsp; Audit Date: [DATE] &nbsp;·&nbsp; Data: Last 28 days</p>

  <!-- MASTER SCORE + 3 AUDIT SCORES -->
  <div class="grid-3" style="grid-template-columns: 1.2fr 1fr 1fr 1fr; gap:16px; display:grid">

    <div class="card score-card" style="background: var(--dark); color: white;">
      <div class="score-label" style="color:#94a3b8">Master Health Score</div>
      <div class="score-big" style="color:[MASTER_COLOR]">[MASTER_SCORE]</div>
      <div style="font-size:13px; color:#94a3b8">out of 10</div>
      <div style="margin-top:12px; font-size:13px; color:#e2e8f0">[MASTER_SUMMARY]</div>
    </div>

    <div class="card score-card">
      <div class="score-label">SEO Score</div>
      <div class="score-big [SEO_CLASS]">[SEO_SCORE]</div>
      <div style="font-size:12px; color:#64748b">Traditional Search</div>
    </div>

    <div class="card score-card">
      <div class="score-label">GEO Score</div>
      <div class="score-big [GEO_CLASS]">[GEO_SCORE]</div>
      <div style="font-size:12px; color:#64748b">AI Search Visibility</div>
    </div>

    <div class="card score-card">
      <div class="score-label">AEO Score</div>
      <div class="score-big [AEO_CLASS]">[AEO_SCORE]</div>
      <div style="font-size:12px; color:#64748b">Featured Snippets</div>
    </div>

  </div>

  <!-- PERFORMANCE STATS -->
  <div class="stat-row">
    <div class="stat-box"><div class="stat-num">[CLICKS]</div><div class="stat-lbl">Total Clicks (28d)</div></div>
    <div class="stat-box"><div class="stat-num">[IMPRESSIONS]</div><div class="stat-lbl">Impressions (28d)</div></div>
    <div class="stat-box"><div class="stat-num">[CTR]%</div><div class="stat-lbl">Avg CTR</div></div>
    <div class="stat-box"><div class="stat-num">[POSITION]</div><div class="stat-lbl">Avg Position</div></div>
    <div class="stat-box"><div class="stat-num">[KEYWORDS]</div><div class="stat-lbl">Ranking Keywords</div></div>
  </div>

  <!-- SCORE BREAKDOWN BARS -->
  <div class="grid-2">

    <!-- SEO Breakdown -->
    <div class="card">
      <div class="section-title">SEO Breakdown <span class="badge badge-seo">SEO</span></div>
      <!-- Repeat bar-row for each of 5 SEO categories -->
      [SEO_BARS]
    </div>

    <!-- GEO + AEO Breakdown -->
    <div class="card">
      <div class="section-title">GEO + AEO Breakdown</div>
      [GEO_AEO_BARS]
    </div>

  </div>

  <!-- PRIORITY ACTION LIST -->
  <div class="card" style="margin-bottom:24px">
    <div class="section-title">Priority Action List — What To Do Next</div>
    <table>
      <thead>
        <tr>
          <th>Priority</th>
          <th>Type</th>
          <th>Action</th>
          <th>Expected Impact</th>
        </tr>
      </thead>
      <tbody>
        [ACTION_ROWS]
        <!-- Each row: <tr><td><span class="badge badge-p1">P1</span></td>
                           <td><span class="badge badge-seo">SEO</span></td>
                           <td>[Plain English instruction]</td>
                           <td>[Impact description]</td></tr> -->
      </tbody>
    </table>
  </div>

  <!-- TOP PAGES TABLE -->
  <div class="card" style="margin-bottom:24px">
    <div class="section-title">Top Pages by Clicks</div>
    <table>
      <thead><tr><th>Page</th><th>Clicks</th><th>Impressions</th><th>CTR</th><th>Avg Position</th></tr></thead>
      <tbody>[TOP_PAGES_ROWS]</tbody>
    </table>
  </div>

  <!-- TOP QUERIES TABLE -->
  <div class="card" style="margin-bottom:24px">
    <div class="section-title">Top Queries by Clicks</div>
    <table>
      <thead><tr><th>Query</th><th>Clicks</th><th>Impressions</th><th>CTR</th><th>Avg Position</th></tr></thead>
      <tbody>[TOP_QUERIES_ROWS]</tbody>
    </table>
  </div>

  <p style="text-align:center; color:#94a3b8; font-size:12px; margin-top:24px">
    Generated by mcp-gsc · Data from Google Search Console · [DATE]
  </p>

</body>
</html>
```

Fill every `[PLACEHOLDER]` with real data from the audit steps.
For color classes: score ≥ 7 = `good`, score 4–6 = `warn`, score < 4 = `bad`.
For bar fills: use `background: var(--green)` if ≥7, `var(--yellow)` if 4–6, `var(--red)` if <4.
Bar width = score/10 × 100%.

### Phase 5 — Save and Deliver

Tell the user:
> "Your dashboard is ready. Save the HTML below as `seo-dashboard.html` and
> open it in any browser (Chrome, Safari, Edge). No internet needed to view it."

Then output the complete filled-in HTML.
