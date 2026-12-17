# CZ/SK markets & second-language mutations

Load this when the site has a `.sk` domain, a `/sk/` section, another language
version, or the user asks whether to launch one — and any time competitors or
volumes cross the CZ↔SK line.

## A mutation is a market, not a translation

`lang` is the search MARKET, not the reply language. `lang: sk` has its own
demand, competitors, and seasonality. **Never carry a Czech volume over to a
Slovak page** — measure the same phrase twice, once per market (two calls, not
one). A literal translation often lands on a phrase nobody in that market types;
check at least two local variants of the core term before accepting one.

Database depth isn't uniform: **`cs` and `sk` are the densest; `pl`, `hu`, `ro`,
`gb`, `us` are thinner.** On a thin market, a low or empty result is weaker
evidence of absent demand than the same result in `cs`. **Missing data is not a
missing market** — always say which market you're looking at.

**Check for untranslated Czech remnants in a SK mutation (and vice versa).** A
`/sk/` page built from a Czech template routinely leaves Czech strings behind —
in the meta description, filter labels, buttons, breadcrumbs — that a quick
glance at the visible body misses. Real examples from a SK page: `např.` (CZ) for
SK `napr.`, and a filter labelled `Výprodej` (CZ) instead of `Výpredaj` (SK).
When you crawl a mutation, scan the meta and the UI chrome, not just the article
text, and flag any wrong-language leftovers — they read as sloppy to users and
blur the market signal. (A fetch may not expose meta; see
`references/crawling.md` for when the head is visible.)

For an owned site, prefer the user's own GSC filtered by `country` for measured
per-market performance; use MM per-market for volumes and competitors (see
`references/data-sources.md`). Note the format split: MM `lang` is 2-letter
(`sk`, `cs`, `pl`…) but GSC `country` wants ISO alpha-3 (`svk`, `cze`, `pol`…) —
passing the 2-letter form to GSC `country` fails (see `references/mcp-tools.md`).

## `lang=sk` returns Czech-language rows too — don't let them into Slovak copy

The Slovak database is cross-contaminated with Czech phrasing: `lang=sk` happily
returns rows like `domácí kompostér` or `kompostér do kuchyně` (Czech spelling/
grammar) alongside genuine Slovak ones. They're real search data, but the wording
is Czech. **Never copy a Czech-worded row straight into a Slovak title, H1, or
body** — `domácí` (CZ) vs `domáci` (SK), `do kuchyně` (CZ) vs `do kuchyne` (SK).
When you pull SK suggestions, sanity-check each phrase's language before you reuse
its wording; keep the demand signal, but write the Slovak spelling. (The mirror
applies to `lang=cs` picking up Slovak rows.) If unsure which language a phrase
is, say so rather than shipping a mixed-language title.

## Word forms decide more than usual

Czech/Slovak inflect heavily, and MM returns a different figure per form:
- **Plural vs singular** — the figures differ, so check both for insight, but a
  category is **named in the plural** regardless (one page, plural title/H1) —
  don't let a higher singular figure push you to a singular name or a second
  page. See `references/on-page.md`.
- **Word order** — `kompostér na balkón` and `balkonový kompostér` are different
  phrases with different demand, not two forms of one. Check both.
- **Diacritics** — the three-layer rule (keep both figures, one target page,
  never sum as demand) is in `references/on-page.md`.
- Don't bend a keyword into the nominative mid-sentence — the sentence wins.

## CZ/SK platforms are OBSTACLES, not noise

Czech and Slovak SERPs are shared with comparison platforms:
**Heureka, Zboží.cz, Glami** (fashion), **Favi / Biano** (furniture),
**Firmy.cz** (local, CZ), and the SK business catalogues **Azet.sk/katalog** and
**Zoznam.sk/katalog** (local, SK). They show up in
`website_serp_competition_domains` and are NOT an error in the data. The generic "filter out marketplaces/directories"
advice does the wrong thing here — filtering them silently hides the biggest
things standing in the SERP.

Instead, split the results:
- **Beatable rivals** — another e-shop/site the user can out-rank → normal
  competitor analysis.
- **Platforms** the user should aim to be *present on and optimised within*
  (feed, ratings, price) rather than out-rank organically → say that explicitly.

When reading `website_serp_competition_domains`, sort by `same_keywords` (not
`same_percentage`), and filter genuine noise (Wikipedia, encyclopedias) — but
keep the platforms visible and named.

## hreflang — name it, don't claim it

The most common issue on a CZ site with a SK mutation is near-identical text on
two URLs without correct `hreflang` pairing. **MM and a page fetch cannot see
hreflang** — this is a crawl checklist, not something to report as verified:
- self-reference present on each page;
- return tags from both sides;
- no `hreflang` pointing at a 3xx/4xx URL;
- no page existing in only one mutation while linked as a pair.

Slovak subpages routinely appear in Czech results. If a `/sk/` page ranks on
Czech queries, that's a finding worth reporting, not a curiosity. Language
versions ranking for the same string are hreflang variants, **not
cannibalization to merge** (see `references/cannibalization.md`).

## Local & service-area businesses

The full local playbook (GBP, map pack, NAP, city pages / doorway-page risk,
`local_pack`, CPC-over-volume) lives in `references/local.md`. The CZ/SK-specific
note: **Firmy.cz** is the local directory that matters here for NAP consistency
and shows up as a competitor in local SERPs.

## Market entry ("should we launch a PL/SK version?")

An empty `website_stats` on the user's own domain in the new market is the
**expected starting state**, not a finding. Search demand does not answer "is it
worth it" — margin, logistics, localisation cost, and competitive depth are
outside MM; say so plainly rather than letting a volume table imply a business
case. Read seasonality against the local calendar (Christmas, garden season from
March, November discounts); lead times are in `references/keyword-research.md`.
