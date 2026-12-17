# Content strategy: what to write next, content gaps

"What should we write about?" answered with data instead of brainstorming.

## The core distinction: gap vs optimize

The most common mistake is writing a new page for a topic you already have
impressions for. Split every idea into one of two buckets:

- **Genuine content gap** — competitors rank, you have *nothing*. → New page.
- **Already have impressions** — you rank somewhere, just not well enough. →
  Optimize the existing page, don't create a competitor to it (that's how
  cannibalization starts).

The chain that separates them:
1. `website_content_gap` (target = user's site, `other_domain_1..3` =
   competitors) → keywords competitors rank for and the user doesn't. This is
   the market view of the gap. **Use `limit=100` here** — the call costs the
   same whatever the limit and the number of competitors, and you're about to filter hard, so pull the
   full page and cut it down rather than starving yourself at `limit=20`. (This is
   the exception to the "start at 20–30" habit, which is about broad *seed*
   queries.) **If a named competitor returns no rows at all, say so** — it means
   the domain has no measured overlap in this market (wrong domain, wrong `lang`,
   or genuinely no shared keywords), not that there's no gap. Don't quietly
   proceed as if that competitor didn't exist.
2. Cross-check against `gsc_top_queries` — anything the user *already* gets
   impressions for is NOT a gap; it's an optimization target. Remove it from the
   "new page" list.

## Finding the right competitors to compare against

Use both sources of competitors, not just one:
- **Whoever the user names.** If the user names their business rivals, use them —
  they know their market. Feed those domains straight into `website_content_gap`
  as `other_domain_*`.
- **Whoever overlaps in the SERP.** Business rivals and *search* rivals aren't
  always the same site, so also pull `website_serp_competition_domains`
  (target = user's site) → domains that rank for the same keywords, sorted by
  overlap. These surface SEO competitors the user may not have thought of.

Combine them: take the user's named rivals plus the top real overlappers as the
`other_domain_*` inputs. If a named rival doesn't actually overlap in the SERP
(low/zero shared keywords), say so — it may be a business rival but not an SEO
one — and don't silently drop it without telling the user.

**Pick competitors of the same site TYPE, not just by overlap.** A `content_gap`
is only meaningful against a site that plays the same game. An e-shop's real
gap-competitors are other e-shops; a magazine's are other magazines; a local
service's are other local providers. A raw overlap list mixes in marketplaces,
Wikipedia, and giant brand sites that share keywords but can't be a template for
what *you* should publish. Filter the overlappers to the user's type before
feeding them to `content_gap` (keep CZ/SK platforms visible but labelled as
platforms, not beatable rivals — see `references/markets-cz-sk.md`).

**Mind the subdomain trap.** The gap target is a domain: `oma.sk` covers all its
subdomains, so a list for the "bratislava" section can come back full of
other-city / other-brand noise ("obi zilina", "promenada nitra"). Check the
returned rows actually belong to the section you mean before trusting them (see
`references/mcp-tools.md`).

## Prioritizing the gap list

**First filter the noise, THEN rank** — the raw gap list is full of rows that
look like big opportunities but aren't. Strip these before sorting by volume:
- **Other brands' names.** The top rows are often a competitor's brand term
  (e.g. "Merkury Market", 166 000) — the brand's own site owns that SERP and you
  can't win it. A foreign brand name is not a content gap. Drop it.
- **Navigational queries** — someone looking for a specific site (often ending
  `.sk`/`.cz`, or a brand + "prihlásenie/kontakt"). They'll click that site, not
  yours. Drop them (same rule as quick-wins in `references/keyword-research.md`).
- **One-off news / event spikes** — a query that trended once (a scandal, a
  one-time event) is not durable demand; don't build evergreen pages for it.
- **People's names** — a person's name (a politician, celebrity, author) that a
  rival ranks for is almost never a page your business should build; drop it
  unless the person is genuinely part of the site's topic.
- **Single-word generic queries** — a bare one-word term ("kompostér", "topánky")
  is usually too broad and ambiguous to be a real gap: sky-high difficulty, mixed
  intent, and the incumbents own it. Treat multi-word, specific phrases as the
  actionable gaps; flag a lone generic as "too broad", not a quick win.
- **Off-topic YMYL** a rival ranks for via sponsored content — not a gap to chase
  (see `references/best-practices.md`).
- **Drop rows where no competitor ranks in the top ~20 BEFORE you sort.** Make it
  a hard pre-sort cut, not a soft weighting: a "gap" where the best competitor
  sits at position 40–60 isn't proven demand you're missing — it's a term nobody
  ranks well for. Since you pulled `limit=100`, you can afford to cut these and
  still have plenty; rank only what survives.

After filtering, the real opportunities are usually **below** the eye-catching
top rows — e.g. "kaufland otváracie hodiny" (8 800) or "klientske centrum
bratislava" (4 600), not the brand term at the top. Then rank by upside:
- **Volume** (`search_volume` on the gap rows) — bigger demand first.
- **Difficulty** — from `keyword_suggestions`; treat it as
  a rough band, not a score. **Both `null` AND `0` usually mean "not measured",
  not "easy".** `0` is the worse trap because it sorts to the top and looks like
  the easiest win — don't read `0` or `null` as "open market / nobody competing";
  they're mostly false positives, so never rank them as the easy path to win the
  SERP. When difficulty is genuinely measured, favor achievable terms for a site
  without huge authority, and sanity-check any suspiciously-low figure against
  the live SERP (see `references/keyword-research.md`).
- **Intent fit** — does it match what the site sells/covers? A high-volume term
  off the site's core is a bad bet.
- **Number of competitors ranking** (`number_of_competitors` on gap rows) — if
  all 3 competitors rank for it, it's proven demand in the niche.
- **Trend** — `keyword_trending` and
  `yoy_change` surface rising topics worth getting ahead of.
- **Seasonality** — `peak_month`/`monthly_sv`; schedule the piece to publish
  ahead of its peak.

Deliver a short ranked list: keyword, volume (sourced), difficulty, intent,
suggested page type, and whether it's new vs optimize.

## From topic to page

For each chosen topic, build a brief per `references/keyword-research.md`
(primary + secondary keywords, title/meta, H2 outline from real questions, SERP
features, competitor pages to beat). Crawl the competing pages
(`website_top_pages` of the competitors, `website_serp_competition_domains` to find them) to set the quality bar and find the angle
they're missing.

## Optimize-the-existing-page play (the cheaper win)

Often higher ROI than new content:
- `gsc_striking_distance` (position 8–20) → pages one push from page 1. Feed
  those queries to `keyword_search_volume`, rank by volume × achievability, and
  improve the page: sharpen title to the exact query, add the subtopics it's
  missing, improve internal links to it, match intent better.
- `gsc_top_pages` with declining trend → refresh before they slide further.

## Topical authority

For a site trying to own a topic, cover it comprehensively: the core page plus
the cluster of related questions/subtopics (`keyword_suggestions`), internally
linked. Breadth + depth on one theme beats scattered one-off posts. But every
sub-page must have its own distinct intent — otherwise you're building
cannibalization (see `references/cannibalization.md`).

## If data is missing

Without Marketing Miner you can't see the gap or the volumes; without GSC you
can't tell gap from optimize for the user's own site. Reason qualitatively from
the site's topic and crawled competitors, flag exactly what's ungrounded, and
give the connect link (`references/data-sources.md`). Never invent a gap list.
