# Keyword research & briefs

Keywords are demand made visible. The whole point of grounding in data is that
you cannot feel search volume — you have to look it up.

## The tools you use here

- `keyword_search_volume` — one keyword, exact monthly volume, CPC, YoY change,
  12-month seasonality (`peak_month`, `monthly_sv`). Use to *validate* a
  specific phrase before you commit to it.
- `keyword_suggestions` — one seed → many real related phrases with volume, and
  difficulty + SERP features. Use to *discover*
  variants, subtopics, questions, long-tail.
- `gsc_top_queries` / `gsc_striking_distance` — for the user's own site, what it
  *already* gets impressions for. Real, measured, and the best starting point
  for owned-site work.

Always pass `lang` (`sk`/`cs` default for this audience; also pl, hu, ro, gb,
us). Volume and difficulty are per-market.

## Reading the numbers correctly

- **`search_volume: null`** = no measurable demand. Treat as "replace this
  keyword," not "a little bit." Don't build a page around it. (On a new product,
  in B2B, or a narrow niche, low measured volume is weaker evidence than it looks
  — people may search with words you haven't guessed.)
- **`search_volume` is the MEAN of the 12 `monthly_sv` values, not this month.**
  For a seasonal term it says nothing about the peak: an average of 500 can be
  4 000 in one month and 0 in another. Always look at `monthly_sv` for seasonal
  topics before quoting "monthly searches".
- **`difficulty`: 0–100, but read `null` and `0` carefully.** `null` means
  the keyword has not been analysed (don't rank it as an easy win).
  `0` is the nastier trap: it usually also means "not measured" yet sorts to the
  top and looks like the easiest opportunity — never read `0` as "open market /
  nobody competing". Treat difficulty as a rough band, not a precise score; it's
  noisy (same phrase ±diacritics can read 3 vs 29). Don't hang a decision on one
  suspiciously-low figure — check the live SERP.
- **Diacritics/spelling variants: keep both figures, target one page, never sum
  as demand.** `bežecké tenisky` (1 500) and `bezecke tenisky` (860) share a
  SERP and an intent → one cluster, one page, correct spelling in the copy. But
  a sum may only be stated as "sum of spelling variants: 2 360", NEVER as real
  monthly demand or unique searchers. **Word order and plural/singular are
  different phrases** (`kompostér na balkón` ≠ `balkonový kompostér`) — check
  each separately, don't merge. See `references/on-page.md` for the full rule.
  **When you validate with `keyword_search_volume`, call BOTH spellings** (two
  calls) — that tool returns one exact phrase and won't reveal the split on its
  own (`kaderníctvo žilina` 120 vs `kadernictvo zilina` 1 300). Judging one form
  can under-report the real demand tenfold.
- **Trap — empty `serp_features` = "not measured", NOT "clean organic SERP".**
  Never call a query easier because the feature list is blank; blank = unknown.
  When features ARE present, plan content for them, but verify the real SERP
  live (`references/serp-research.md`) rather than trusting a blank field.
- **`yoy_change` reads against absolute volume.** +230 % on real volume = a
  genuine rising trend worth prioritizing; +667 % on 20 searches is just a new
  phrase, not a trend. Negative = fading; be cautious building fresh pages on it.
- **`peak_month` / `monthly_sv` = seasonality.** `monthly_sv` is keyed `"01"`–
  `"12"` (calendar months). **Always read it by the month key, never by position
  in the object, and don't assume it starts at the current month** — the series
  has been observed starting at an arbitrary month (e.g. April), so trusting
  position would shift the whole calendar. Key `"04"` is April whatever slot it
  sits in. Publish/refresh ahead of the peak: a **new page**
  needs ~4–6 months' lead time, an **update to a page that already ranks** ~6–8
  weeks. Market seasonality (when people search) is not the shop's (when they
  buy).

## Discovery workflow

1. **Seed from the user's topic or page.** If it's their page, start with what
   they already rank for: `gsc_top_queries` (filter by page) and
   `gsc_striking_distance` (position 8–20 = one push from page 1).
   **Before ranking striking-distance queries by volume, drop the navigational
   ones** — queries that are really the *name of another site* (a foreign brand,
   or anything ending `.sk`/`.cz`, or "brand + prihlásenie/kontakt"). The user's
   page picks up stray impressions on them but can never win them — the named
   site does. Left in, a high-volume brand term looks like the top quick win and
   isn't. Filter first, then sort the genuine, non-brand near-misses by volume ×
   achievability.
2. **Expand** with `keyword_suggestions` on the main seed, `limit=20-30`. `difficulty` and
   `serp_features` come with every row but are often unreliable (`difficulty`
   0/null and empty `serp_features` usually mean "not measured"); validate a
   shortlist with `keyword_search_volume`. For a broad seed, narrow with
   `filters` (e.g. `search_volume` `gte` 50) or switch the tool:
   - `keyword_questions` → FAQ, H2s, PAA/snippet targets
   - `keyword_trending` → more than doubled in a year, good for "what to write
     this quarter"
3. **Validate the finalists** with `keyword_search_volume` if you need exact
   volume/seasonality on a shortlist.
4. **Cluster by intent, not by string.** Group phrases that would be satisfied
   by the *same* page. One page per intent; don't make two pages for two
   phrasings of the same need (that's how cannibalization starts).

## Search intent — decide the page type from it

Classify each cluster and let it dictate format:
- **Informational** ("ako …", "čo je …", "…recept") → guide/article, answers
  the question, FAQ, snippet-friendly.
- **Commercial investigation** ("najlepší …", "… recenzia", "… vs …") →
  comparison/roundup/review.
- **Transactional** ("kúpiť …", "… cena", "… eshop") → product/category page,
  not a blog post.
- **Navigational** (brand) → the brand's own page; don't try to intercept.

Matching intent is the highest-leverage on-page decision there is. A great
article aimed at a transactional query loses to a mediocre product page.

## Picking the primary keyword for a page

Among the intent-matched cluster: the highest-volume phrase the page can
*honestly* satisfy. Volume from the data, not a hunch. Note it and its source.
Secondary keywords (variants, long-tail) go into H2s, body, and the description
— naturally, not stuffed.

## Turning research into a brief

A brief a marketer can hand to a writer (or write from):
- **Target URL** (existing or new) and **page type / intent**
- **Primary keyword** + volume (sourced) and 3–6 **secondary keywords**
- **Title + meta** drafted per `references/on-page.md`
- **H1 and an H2 outline** built from real question/subtopic phrases
- **SERP features to win** (snippet/PAA/etc. from the data)
- **Competitor pages to beat** — `website_serp_competition_domains` takes a
  **domain** (`target`), not a query: it returns the domains that overlap its
  keywords in the SERP, and `website_top_pages` on those domains lists their
  strongest URLs. Use them to surface competitor pages, then crawl the top 2–3 to see the
  bar (depth, format, coverage). For a brand-new topic where the user's site
  doesn't rank yet, get the competitor pages by reading the live SERP instead
  (`references/serp-research.md`) — ranking order still comes from MM, not from
  web-search order.
- **Angle / differentiator** — what this page does that the current top results
  don't (only knowable after crawling them)
- **Internal links** to add from related existing pages

## If Marketing Miner isn't connected

You can still classify intent, structure the page, and outline from best
practice — but you cannot see volume, difficulty, or which variant wins. Say
that plainly and give the connect link (see `references/data-sources.md`). Do
not fabricate volumes to fill the brief.
