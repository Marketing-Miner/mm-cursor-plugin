# Marketing Miner MCP — exact tool reference

The 39 tools you have when the Marketing Miner MCP is connected. An argument
that isn't in a tool's schema is silently dropped by the server, so use the
exact parameter names below. Pick the tool by the question, not by habit.

Prefixes: `keyword_*` and `website_*` = Marketing Miner market data/estimates
(any domain; credits per call, the price depends on the tool and `lang`).
`gsc_*` = the user's own Google Search Console measured data (owned properties
only, 10 credits per call; `gsc_properties` is free). `analytics_*` /
`sheets_values` = the user's own Google Analytics pages and a Google
spreadsheet column (10 credits; `analytics_accounts` is free). `serp_*` /
`ai_tracking_*` = the user's own SERP and AI tracking projects in Marketing
Miner (free). `market_langs` = every market with its prices (free).

## Shared conventions

- **`lang`** (all `keyword_*` / `website_*`): market. Default `sk`/`cs` for this
  audience unless told otherwise. 94 markets in total (`pl, hu, ro, de, at, gb,
  us`, …); `market_langs` lists them all with their prices. Markets differ a lot
  in price (e.g. `de` costs several times `cs`), so don't switch markets casually.
- **`target`** (all `website_*`): a domain or a subdomain. `example.com`
  (also `www.example.com` or `https://www.example.com/`) = the domain with ALL
  its subdomains; `blog.example.com` = that subdomain alone. `website_keywords`,
  `website_top_pages` and `website_serp_competition_domains` also take a URL
  with a path (`example.com/blog/post`) = that one page. No `type`/`scheme`
  parameter.
- **`limit` / `offset`**: on list tools of `keyword_*` / `website_*` `limit` is
  **1–100** (default 100); on `gsc_*` it goes up to **1000** (default 100). Don't
  cap a GSC pull at 100 out of habit. Start 20–30 on broad MM queries;
  `rows_count` in the response is the full match size. `offset` (0–20000) reads
  the next page — **each MM page is charged again**, so narrow with `filters`
  rather than paging through a broad list.
- **`filters`** (MM list tools): up to 10 `{field, operator, value}` items, all
  must match. Operators `eq, ne, like (contains), not_like, gt, lt, gte, lte,
  between ([min, max]), isin, notin ([...])`. Each tool lists its filterable
  fields. Example: `[{"field": "search_volume", "operator": "gte", "value": 50}]`.
- **`site_url`/`website`** (all `gsc_*`): pass EXACTLY as `gsc_properties`
  returned it (`sc-domain:example.com` or `https://example.com/` with slash).
- **`country` vs `lang` — different formats, easy to crash.** The MM market
  parameter is **`lang`**, a 2-letter code (`sk`, `cs`, `pl`, `hu`, `ro`, `gb`,
  `us`). The GSC filter parameter is **`country`** (on `gsc_top_queries`,
  `gsc_top_pages`, `gsc_performance_timeseries`, `gsc_striking_distance`,
  `gsc_cannibalization`), and it wants **ISO-3166-1 alpha-3**: `svk`, `cze`,
  `pol`, `hun`, `rou`, `gbr`, `usa`. Passing `lang`-style `sk`/`cs` to GSC
  `country` fails validation (it requires exactly 3 letters). `country` is
  optional — omit it to get all countries; only set it to isolate one market.

## Marketing Miner — keyword tools

**`keyword_search_volume`** — one keyword's real monthly volume, CPC,
`yoy_change`, `peak_month`, `monthly_sv` (seasonality). Params: `keyword`,
`lang`. One keyword per call; call again for more. `search_volume: null` = no
demand. Use to validate a phrase before committing it to a title/heading.
**SK/CZ: query BOTH the diacritic and the no-diacritic spelling — two calls.**
This tool returns one exact phrase, so the diacritic split is invisible here
(unlike `keyword_suggestions`, which lists both rows). Real case: `kaderníctvo
žilina` = 120 but `kadernictvo zilina` = 1 300 — same tool, 10× apart. Checking
only one form makes you report a tenth of the real demand and wrongly conclude
"there's no market". Call both, then apply the three-layer diacritic rule
(`references/on-page.md`): keep both figures, target one page, write the correct
spelling.

**`keyword_suggestions`** — related real phrases from one seed. Params:
`keyword`, `lang`, `limit`, `offset`, `filters` (fields `keyword`,
`search_volume`, `yoy_change`, `difficulty`, `serp_features`). Every row carries
`difficulty` and `serp_features`. `difficulty: null` means the keyword has not
been analysed, which is not the same as easy. Use for variants, H2/H3,
long-tail.

**`keyword_questions`** — the same list narrowed to question phrasings
("how/what/why…" in the market's language). Same params. Use for FAQ and
question H2s.

**`keyword_trending`** — the same list narrowed to keywords searched more than
twice as much as a year before. Same params. Use for growing topics.

## Marketing Miner — website tools

**`website_stats`** — current estimated organic traffic of a target: monthly
visits (`estimated_traffic`) and `number_of_keywords`. Params: `lang`,
`target`. **Call it first on any site task** — it's a cheap, high-value
scale/coverage signal. Like every `website_*` call it costs credits (see the
cost section).
A target with no data comes back with zeros; that is NOT proof the site is
invisible — re-check `lang`/`target` first.

**`website_stats_range`** — month-by-month estimated organic traffic
(`stats_range`: `date`, `estimated_traffic`), optionally with competitors on
the same timeline. Params: `lang`, `target`, `competitors` (a list of up to 9
domains). **Each domain (target + every competitor) is charged**, so add
competitors only when the comparison is the question.

**`website_keywords`** — the keywords a target ranks for, one row per keyword
and URL: `position`, `position_change`, `search_volume`, `estimated_traffic`,
`difficulty`, `serp_features`, plus the target's totals. A URL target gives the
keywords of that one page. Params: `lang`, `target`, `limit`, `offset`,
`filters` (fields `keyword`, `url`, `position`, `total_position`,
`search_volume`, `estimated_traffic`, `difficulty`). Market estimate; the
measured counterpart for an owned site is `gsc_top_queries`.

**`website_top_pages`** — the target's top URLs by estimated organic traffic,
with `estimated_traffic` and `keyword_count`. Params: `lang`, `target`, `limit`,
`offset`, `filters` (fields `url`, `estimated_traffic`, `keyword_count`).
Market estimate; the measured counterpart is `gsc_top_pages`.

**`website_serp_competition_domains`** — domains that rank for the same keywords
(SERP overlap, strongest first), with `same_keywords`, `same_percentage`. Use to
find the real SEO competitors. Params: `lang`, `target`, `limit`, `offset`,
`filters` (fields `domain`, `same_keywords`).

**`website_content_gap`** — keywords competitors rank for but the target does
NOT. Params: `lang`, `target` (a domain), `other_domain_1` (required),
`other_domain_2`, `other_domain_3`, `limit`, `offset`, `filters` (fields
`keyword`, `search_volume`, `number_of_competitors`). **Pull `limit=100` here**
(one price whatever the limit and the number of competitors; you filter hard
afterwards — the "start at 20–30" habit is for broad seeds, not this). Filter the noise (brands, people's
names, navigational, single-word generics, off-topic YMYL) and drop rows where no
competitor ranks top ~20 *before* sorting — see `references/content-strategy.md`.
If a named `other_domain_*` returns no rows, say so (no measured overlap), don't
skip it silently. Cross-check hits against `gsc_top_queries` — anything with
impressions is optimize, not gap.

There is no Marketing Miner tool for SERP-inferred cannibalization. For the
user's own site use `gsc_top_queries` (measured) and `gsc_cannibalization`; for
a competitor use `website_keywords`, `website_content_gap` and
`website_top_pages`.

## Google Search Console — measured, owned properties only

**`gsc_properties`** — list properties the user can access. Params: `website`
(optional; omit to list all). **Call FIRST** whenever the user names a site in
words; take the exact `site_url` from here.

**`gsc_performance_summary`** — headline clicks/impressions/ctr/position for a
period + change vs preceding equal period. Params: `website`, `from_date`,
`to_date`, `search_type`, `data_state`. THE source for totals. `position_delta`
inverted: negative = better. First call for "how are we doing".

**`gsc_top_queries`** — queries the property gets impressions/clicks for.
Params: `website`, `from_date`, `to_date`, `search_type`, `data_state`, `limit`,
`country`, `device`, `page`, `page_operator` (filter by URL). Rows never sum to
totals (Google withholds rare queries). Not for `discover`/`googleNews`.

**`gsc_top_pages`** — URLs by real clicks/impressions. Params like top_queries
but with `query`, `query_operator` to filter. Reality check on
`website_top_pages`.

**`gsc_performance_timeseries`** — metrics over time. Params: `website`, dates,
`search_type`, `data_state`, `country`, `device`, `granularity`
(`day` default | `hour`), `query`/`query_operator`, `page`/`page_operator`.
Hourly = last 10 days, partial, monitoring only. Daily settles ~2–3 days.

**`gsc_compare_periods`** — winners/losers between two periods by query or page.
Params: `website`, `dimension` (`query`|`page`), `period_a_from/to`,
`period_b_from/to`, `limit`, `search_type`, `data_state`. `status` =
new|lost|up|down|flat. Sort by absolute `clicks_delta`. Compare like with like.

**`gsc_striking_distance`** — queries with impressions just outside the top
(default avg position 8–20). Params: `website`, dates, `search_type`,
`data_state`, `limit`, `country`, `device`, `min_position`, `max_position`,
`min_impressions`. Feed the queries to `keyword_search_volume` to rank quick
wins by real upside.

**`gsc_cannibalization`** — queries where multiple pages get impressions.
Params: `website`, dates, `search_type`, `data_state`, `limit`, `country`,
`device`, `min_page_count`, `min_impressions`. `page_count`>1 + even split =
worse. Measured; strongest cannibalization signal. **Each row carries a nested
per-URL `items` list, so the response balloons fast** — always call it with a
low `limit` and a `min_impressions` floor (and `min_page_count`) so you get the
few real cases, not every long-tail query with a handful of impressions split
across pages. Widen only if the filtered set is genuinely empty. **On a
multi-language site, also pass `country`** (alpha-3) — scoping to one market
removes most cross-language false positives up front (see
`references/cannibalization.md`).

**`gsc_sitemaps`** — submitted sitemaps and status. Params: `website`,
`sitemap_index`. Read-only; `indexed` counts are legacy/unreliable. Can't
submit/delete sitemaps here.

**`gsc_search_analytics`** — raw Search Analytics for cases the shaped tools
don't cover (custom dimension combos, regex filters, searchAppearance). Params:
`website`, dates, `search_type`, `data_state`, `dimensions`, `filters`, `limit`.
Prefer the shaped tools; adding dimensions changes average position, so don't
compare position across dimension sets.

**`gsc_rows`** — queries, pages or query-page pairs with clicks, impressions,
ctr, position (web search). Params: `website`, `dimension`
(`query`|`page`|`query_page`), dates, `device`, `limit`, `offset`. The simple
way to get query×page pairs and to page past the first 1000 rows.

**`gsc_values`** — the queries or pages of a property as a plain string list
(up to 1000), for feeding into other tools. Params: `website`, `dimension`
(`query`|`page`), dates, `device`, `limit`.

## Google Analytics and Sheets — the user's own data

**`analytics_accounts`** — Analytics accounts with their properties (free).
Take `property_id` from here.

**`analytics_rows`** — pages of a property with `sessions` and `bounce_rate`.
Params: `property_id`, `filter` (`all`|`landing`|`landing_organic`|
`landing_paid`|`landing_referral`), dates, `limit`, `offset`.
`landing_organic` = measured organic landing pages — the closest thing to "which
pages bring SEO sessions".

**`analytics_values`** — the page URLs of a property as a plain list. Same
`filter`.

**`sheets_values`** — the non-empty cells of one column of a Google
spreadsheet's first sheet. Params: `spreadsheet_id` (id or URL), `column`
(default `A`), `limit`, `offset`. Use when the user points at a sheet of
keywords or URLs.

All three need Google connected in Marketing Miner under Integrations; the error
text says so when it isn't.

## SERP tracking — the user's own rank-tracking projects (free)

**`serp_projects`** — the projects (own and shared): `id`, `domain`, `lang`,
`engines`, `keywords_count`, `tags`, `competitors`. Take `project_id` and
`tag_ids` from here.

**`serp_keywords`** — the ranking table of one day: `keyword_id`, `keyword`,
`position`, `position_change`, `landing_page`, `search_volume`. Params:
`project_id`, `engine` (`google`|`seznam`), `date` (default last measured day),
`tag_ids`, `limit`, `offset`. **Measured rankings**, more reliable than MM
estimates for the tracked keywords.

**`serp_positions`** — position history, one row per keyword and day. Params:
`project_id`, `engine`, `from_date`, `to_date` (default 30 days), `keyword_ids`
(from `serp_keywords`), `tag_ids`, `limit`, `offset`. Use for "when did we drop".

**`serp_position_stats`** — daily visibility: `estimated_traffic`, `improved`,
`declined`, `position_distribution` (`1-3` … `21+`). Params: `project_id`,
`engine`, dates.

A position one past the tracked depth (21 on Google, 61 on Seznam and in older
Google rows) means "not ranking", not position 21.

## AI tracking — the user's own AI visibility projects (free)

**`ai_tracking_projects`** — the projects: `id`, `brand`, `domain`,
`providers` (chatgpt, gemini, perplexity, ai_mode, ai_overviews), `tags`,
`competitors`.

All the following take `project_id`, `from_date`, `to_date` (default the last
month for weekly projects, the last week for daily), `providers`, `tag_ids`,
`limit`, `offset`:

- **`ai_tracking_competitors`** — the brand vs competitors: `visibility`,
  `rank`, `avg_position`, `share_of_voice`, `sentiment`. The dashboard numbers.
- **`ai_tracking_prompts`** — each prompt with `visibility` and `sentiment` of
  the brand: which prompts make the brand visible.
- **`ai_tracking_sources`** — the URLs (or domains, `type="domain"`) the models
  cite, with `share`. The SEO lever: which pages to be on.
- **`ai_tracking_citations`** — every citation with date, prompt and model;
  `source` narrows it to one URL/domain.
- **`ai_tracking_responses`** — the answers (`brand_mentioned`, `position`);
  `prompt_ids` narrows them.
- **`ai_tracking_fan_out_queries`** — the searches the models ran (ChatGPT
  only).

**`ai_tracking_response`** — one answer in full (`answer_text`, `mentions`,
`sources`, `fan_out_queries`). Params: `project_id`, `response_id`.

This is the only measured AI-visibility data on the server; GSC and MM
`serp_features` have none.

## GSC errors are messages to you, not bugs to retry

- "No Google Search Console connected, or the authorization expired or was
  revoked" → the user must connect or re-authorize Search Console in Marketing
  Miner under Integrations. Tell them; don't retry.
- "No property for this site" → the site isn't a GSC property the user owns. **Think about whose site it is first.** If you're analysing a **competitor / any site the user doesn't own**,
  this is expected — GSC only covers owned properties, so switch to Marketing
  Miner (`website_*`) + a crawl for that domain; don't dump the user's own
  property list as if it were the fix. Only if it's the user's **own** site
  (typo'd or wrong variant — `sc-domain:` vs `https://`, www vs non-www) is it
  worth calling `gsc_properties` to find the exact `site_url`.
Never loop a failing GSC call.

## When the Marketing Miner credits are used up

`keyword_*` / `website_*`, `gsc_*`, `analytics_*` and `sheets_values` calls draw
on the account's credits (tier-dependent). When they run out, a call will
error / refuse — treat it exactly like a GSC error: **a message to you, not a
bug to retry.**
- **Don't retry the call in a loop.** It won't succeed until the credits are
  topped up. `serp_*` and `ai_tracking_*` are free and still work.
- **Deliver what you already have.** Give the partial answer from data already
  pulled this session plus the best qualitative advice, and clearly label which
  parts are now ungrounded because the credits ran out — don't silently drop the
  request.
- **Tell the user plainly** that the account's current usage limit is reached,
  and point them to the account settings, where the account status and options
  are, with the link in their language:
  `https://www.marketingminer.com/{locale}/settings/subscription`
  Pick `{locale}` (`cs` / `sk` / `pl` / `hu` / `ro` / `en`, default `en`) from
  the language the user writes in. State the limit as a fact; don't pitch plans
  or upgrades.
- It is a per-call charge, not a per-row one — see the cost section; it just
  means "the account's limit is reached", not "this failed".

## Reading the MM numbers correctly — data traps

Marketing Miner is estimates with quirks; internalise these before quoting any
MM figure.

- **A page's `keyword_count` and traffic in `website_top_pages` are sums across
  all its keywords.** Don't present them as the demand of one phrase.
- **Two MM tools can return different volume for the same phrase.** Never mix
  them in one column; show both with the tool name and say which one the
  recommendation rests on.
- **`website_top_pages` rows on parametric/filter/session URLs are a finding,
  not a content opportunity.** Filters, pagination and session URLs in ranking
  data are noise.
- **A domain target covers all its subdomains.** `target="oma.sk"` is the whole
  domain; to isolate one subdomain pass it as the target (`bratislava.oma.sk`)
  in the tools that take a subdomain, and eyeball whether the returned URLs
  actually sit on the host you mean before trusting the list.
- **Lexical noise: filter the obviously-irrelevant before you rank.** Keyword and
  gap lists arrive with rows that share a token but not the intent — other
  brands' names (a rival's brand term is not your opportunity), navigational
  queries (site names, `.sk`/`.cz`), one-off news spikes, `site:`/operator
  strings, and off-topic YMYL. Strip these first (see
  `references/content-strategy.md` and `references/keyword-research.md`); the real
  opportunities usually sit below the eye-catching top rows.
- **`website_stats` with zeros is NOT an error and NOT proof the site is
  invisible.** A wrong `lang` or `target` produces the same empty response —
  re-check params before telling anyone their site has no coverage.
- **`ai_overviews` in `serp_features` is marginal for CZ, and a missing feature
  is not a measured zero.** Never build an AI-visibility claim on it (and GSC
  has no AI Overview click data either — see `references/situations.md`). If the
  user has an AI tracking project, `ai_tracking_*` is the measured source.
- **Marketing Miner has NO clicks and NO CTR.** Those are GSC-only (measured).
  Never present a CTR figure as MM data, and never quote a generic "CTR curve" —
  in a CZ/SK SERP with ads, Shopping, a map pack and AI Overviews above organic,
  a published CTR table is an invented number. Rank opportunities qualitatively
  unless the user has their own GSC curve.

## Cost & response size — the real model

The cost model is simple, and it is NOT row-based:

- **Every `keyword_*` / `website_*` call costs credits per call** — the price
  depends on the tool and on `lang` (e.g. 250 credits for `cs`; several times
  more for `de`), regardless of `limit`, regardless of how many rows match.
  `market_langs` (free) has the exact price list. **Each further page
  (`offset`) is charged again.** Exceptions: `website_stats_range` is charged
  per domain (the target and each competitor); `keyword_search_volume` per
  keyword. `content_gap` costs the same with 1 or 3 competitors.
- **Every `gsc_*`, `analytics_rows`, `analytics_values` and `sheets_values`
  call = 10 credits**; `gsc_properties` and `analytics_accounts` are free.
- **`serp_*`, `ai_tracking_*` and `market_langs` are free.**
- **Nothing else is charged. Quote a price only from `market_langs`.**

So there is no need to interrupt the user with "this could be expensive" credit
warnings for a normal CZ/SK task, and no need to gate `website_content_gap` /
`website_serp_competition_domains` behind a credit question. Two real constraints
remain:

1. **Credits are finite** (tier-dependent). Be economical for the user's
   sake: start broad MM queries at `limit=20-30`, reuse data across related
   questions instead of re-querying, don't fan out 15 lookups when 3 answer it,
   and add competitors to `website_stats_range` only when needed. This is
   courtesy, not a hard block.
2. **Response size is a separate, hard limit that cannot be "approved away".** A
   broad `keyword_suggestions` seed can return a very long list and overflow the
   turn (no file fallback in a browser client). So: one broad seed per turn; use
   `limit`; phase long lists into usable partial tables. This guard is always on
   and is never a question for the user.

GSC's 10 credits per call is cheap next to MM calls — but
a handful of `gsc_*` calls to answer a real question is fine; share the data
across sub-questions rather than re-pulling.
