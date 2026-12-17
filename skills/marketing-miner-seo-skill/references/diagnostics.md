# Diagnosing traffic changes ("why did we drop?")

A calm, data-first diagnosis instead of panic. The goal: separate a real,
own-site problem from a market-wide move or a data artifact.

## Step 0 — is it even real, and does the premise hold?

Before diagnosing anything, two brakes — a drop can be an artifact, and the
user's framing can be wrong.

**Is the number material at all?** Look at the absolute figures before the
percentage. On a small site a scary "−33 %" can be **2 clicks vs 3** — noise, not
a trend. Never diagnose a percentage without stating the absolute clicks/
impressions behind it; if the base is tiny, say plainly that the change isn't
big enough to chase and don't spin up a full investigation.

**Does the user's premise match the data?** The question often carries an
assumption ("we dropped after the redesign", "Google penalised us") that the data
may not support — traffic may be flat, up, seasonal, or down for an unrelated
reason on different pages. Check what actually happened before accepting the
frame, and if the data disagrees, say so first: "the numbers don't show a
site-wide drop — here's what they do show." Diagnosing a decline that isn't there
wastes everyone's time.

Then rule out the artifacts:
- **Last 2–3 days unsettled.** A dip in the last 2 days in GSC is almost always
  incomplete data. Don't diagnose it. Say so and look at settled dates.
- **Seasonality.** Check `monthly_sv` / `peak_month` (Marketing Miner) for the
  main keywords — a fall after a seasonal peak is expected, not a problem.
- **Comparison hygiene.** Compare like with like: same number of weekdays, no
  overlap with the unsettled window. `gsc_compare_periods` defaults to last 28d
  vs preceding 28d, which is usually right.

## Step 1 — confirm and size it (GSC)

- `gsc_performance_summary` — headline clicks/impressions/CTR/position vs the
  previous period. Remember `position_delta` is inverted: negative = improved.
- `gsc_performance_timeseries` (daily) — *when* did it change? A cliff on one
  date points to a specific cause (migration, redesign, algo update, tracking
  break); a gradual slide points to decay or rising competition.

## Step 2 — localize it (GSC, by query and by page)

`gsc_compare_periods`, run once with `dimension="page"` and once with
`dimension="query"`, sorted by absolute `clicks_delta`. `status` (new/lost/up/
down/flat) tells the story fast.
- **Concentrated in a few pages** → a page-level issue (those pages changed,
  lost rankings, or were de-linked). Crawl them.
- **Concentrated in a few queries across many pages** → you lost ranking for a
  theme, often to a competitor or an algo shift.
- **Broad, everything down a bit** → site-wide (technical, algo, or the whole
  market moved — check Step 3).
- **Impressions flat but clicks down** → CTR problem (titles/descriptions, or a
  new SERP feature like AI Overviews eating clicks) or you slipped from
  position 1–3 to lower on page 1.
- **Impressions down too** → you lost rankings or visibility; go to Step 3/4.

## Step 3 — is it you or the whole market? (Marketing Miner)

`website_stats_range` on the user's domain AND its main competitors on the same
timeline (pass competitors as a JSON-array string — see `references/mcp-tools.md`).
- Everyone down together → market/seasonal/algo; your job is to lose less and
  recover, not to hunt a self-inflicted bug.
- Only the user down while competitors hold/grow → own-site problem; keep
  digging. Check `website_serp_competition_domains` for who took the space.

## Step 4 — find the mechanism, then crawl

Narrow to the likely cause and confirm on the actual pages:
- **Rankings lost on specific pages** → crawl them; check if content changed,
  got thinner, title/H1 changed, page got slower/broke, or a competitor
  published something stronger (`website_serp_competition_domains` and
  `website_top_pages` of a rival, then crawl the winner).
- **Suspected migration/redesign** at the cliff date → crawl key URLs; check for
  broken redirects, changed URLs, removed content, changed titles. (URL-level
  index status isn't available here — send the user to the URL Inspection tool
  in the GSC UI for that.)
- **CTR drop** → compare current titles/descriptions to the query; check
  `serp_features` on those keywords for AI Overviews / new features.
- **Cannibalization crept in** → `gsc_cannibalization` (see
  `references/cannibalization.md`).

## Step 5 — report the story, not the table

Give the marketer: what changed, how big, where it's concentrated, the most
likely cause, and the 1–3 highest-leverage fixes — in order. Attribute every
number to GSC (measured) or Marketing Miner (market). Don't dump full tables;
tell the story sorted by impact.

## Honest limits

You cannot see manual actions, security issues, Core Web Vitals, or per-URL
index status through this MCP. If the evidence points at one of those, say so
and route the user to the right place (GSC UI messages / URL Inspection / a
technical audit). Don't force a diagnosis the data can't support.

## If data is missing

No GSC → you can't measure the user's own drop; you're limited to
`website_stats_range` (MM estimate) and crawling. Say the diagnosis is
estimate-based and that connecting GSC via Marketing Miner would let you see the
real clicks/queries/pages. No Marketing Miner either → largely qualitative;
give the connect link (`references/data-sources.md`).
