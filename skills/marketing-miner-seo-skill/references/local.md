# Local & service-area SEO

For any business tied to a place — a shop with a physical location, a tradesperson,
a clinic, a restaurant, a service area — local search is a **separate channel with
its own mechanics**, not just "SEO with a city in the title". This applies whether
or not the business also sells online; an e-shop with a branch has both jobs.

## The local pack runs on Google Business Profile, not the website

- **Google Business Profile (GBP) is the core** of the map pack (the three
  businesses shown on the map): claimed, complete, correct primary category,
  photos, accurate hours, and a steady stream of genuine reviews. This drives
  local ranking far more than the website does.
- **This MCP can't manage or measure GBP.** Tell the user to set it up directly
  in Google Business Profile; GSC does **not** report GBP/map-pack performance
  either. Say so rather than implying you can track it.
- **Proximity dominates.** The searcher's distance to the business is a huge
  factor you cannot change — set the expectation that ranking in the pack depends
  heavily on location and GBP signals, not only on-page work.

## On-site local basics

- **Consistent NAP** (Name, Address, Phone) across the site and directories.
  Which directory matters depends on the market: **Firmy.cz** in **CZ**;
  **Azet.sk/katalog** and **Zoznam.sk/katalog** in **SK** (Firmy.cz is a Czech
  catalogue — don't cite it for a Slovak business). See `references/markets-cz-sk.md`.
- **A real, indexable location/contact page** per branch: address, embedded map,
  opening hours, phone, and local-intent wording ("kaviareň Bratislava"). One
  genuine page per real location.
- **Local intent keywords** — look up `<thing> <city>` demand in Marketing Miner.
  **On SK/CZ, query both the diacritic and no-diacritic spelling** — it's one
  phrase per `keyword_search_volume` call and the split is huge: `kaderníctvo
  žilina` returned **120** but `kadernictvo zilina` **1 300**. Checking one form
  makes you tell the owner "local demand is tiny" when it's 10× that. `website_
  stats` returns a `local_pack` result type, so you can also see whether local
  results are in play for the term before optimising for them.
- **Most local searches don't include the city at all** — someone in Žilina just
  searches `kaderníctvo` (~8 800) and Google localises the results by their
  location. So a small `<thing> <city>` number is NOT the whole demand: the big
  volume sits on the bare term, captured through GBP + proximity, not a
  city-in-title page. Factor that in before calling a local niche "too small".
- Locally-relevant content and reviews build local trust and relevance.

## City / service-area pages — the doorway-page trap

A page per city or service is fine **only with real local demand and genuinely
unique, useful content per location.** Thin, near-duplicate "město + service"
clones (same text, swapped city name) are **doorway pages** — against Google's
guidelines and a common self-inflicted penalty risk.
- Verify local demand (`<thing> <city>` volume) before minting the pages.
- If you can't make each page genuinely distinct and useful, **don't create it.**
  One strong page beats ten thin clones.

## Order by commercial value, not raw volume

For services and local, **`cpc` often matters more than volume**: 70 searches at a
high CPC can be worth more than 5 000 at zero. Order shortlists by commercial
value, not by search volume alone — a marketer chasing the biggest number often
chases the least valuable traffic.

## When there's no GSC / no Marketing Miner

You can still advise on GBP, NAP, location pages, and the doorway-page risk
qualitatively — those don't need data. What needs data is local *demand*
(`<thing> <city>` volume) and whether a `local_pack` shows for the term; without
MM, say those parts are ungrounded and give the connect link
(`references/data-sources.md`). GBP/map performance is never available here
regardless.
