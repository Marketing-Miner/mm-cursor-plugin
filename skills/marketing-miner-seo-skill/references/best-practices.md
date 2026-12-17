# SEO best-practices knowledge base

The principles behind the advice. These reflect Google Search Central
documentation, Google's public guidance (including John Mueller's Search Central
office-hours answers), and widely-held practitioner consensus (e.g. Aleyda
Solis's frameworks). Use them to reason; ground the specifics in the user's data
and crawl. Where you're unsure whether something is current Google guidance vs
folklore, say so — don't state SEO myths as fact.

## First principles (what actually moves the needle)

1. **Make a genuinely useful page for a real query, better than what ranks
   now.** Google's whole "helpful content" direction rewards content created for
   people, not for search engines. The durable wins come from satisfying intent
   better than the competition — not from tricks.
2. **Match search intent above all.** The right page *type* for the query beats
   a better-optimized wrong type. This is the highest-leverage decision on the
   page (see `references/keyword-research.md`).
3. **Demand is a fact you look up, not feel.** Which phrasing, how much volume,
   how hard — always from data (see `references/keyword-research.md`).
4. **One strong page beats two weak ones.** Consolidate rather than split
   overlapping intent (see `references/cannibalization.md`).
5. **Most sites don't have a "Google penalty" — they have a "someone else is
   better" problem or a self-inflicted technical one.** Diagnose before
   prescribing.

## Crawling, indexing, rendering (how Google sees a page)

- Google must **crawl → render → index → rank**. A page blocked in robots.txt
  can still be indexed (URL only) but not read; a `noindex` page is read but
  kept out of the index. Don't confuse the two.
- **`robots.txt` disallow ≠ noindex.** To keep a page out of results, use
  `noindex` (and let it be crawlable so Google can see the tag), not a
  robots.txt block.
- **Canonicalization is a hint, not a command.** Google picks its own canonical;
  a self-referential canonical, consistent internal linking, and a clean URL all
  help it pick the one you want. Conflicting signals (mixed www/non-www,
  http/https, params) cause the wrong pick.
- **Indexing isn't guaranteed.** For large sites, thin/duplicate/low-value pages
  often get "crawled/discovered — currently not indexed". The fix is quality and
  consolidation, not resubmitting. Per-URL index status is only visible via the
  URL Inspection tool in the GSC UI — not through this MCP.
- **Rendering:** Google renders JS, but content that only appears after user
  interaction, or depends on blocked resources, may not be seen. Server-rendered
  or pre-rendered critical content is safest.
- **Crawl budget** matters mainly for very large sites; for most sites it isn't
  the bottleneck — quality and internal linking are.

## On-page (mechanics that help when the content is right)

- **Title tag:** the strongest on-page relevance/CTR signal you fully control.
  Unique, keyword front-loaded, matches intent and the visible page. Google
  rewrites titles it finds unhelpful. (~60 chars — see `references/on-page.md`.)
- **Meta description:** not a ranking factor; it's SERP ad copy that drives CTR.
- **One H1, clean hierarchy;** headings describe content honestly.
- **URLs:** short, readable, keyword-bearing, hyphenated, lowercase, stable.
  Changing URLs without 301s throws away equity.
- **Internal linking** is underrated: it distributes authority and tells Google
  what a page is about via anchor text. Link new pages from relevant strong
  ones. Orphan pages struggle.
- **Structured data** doesn't boost rankings directly but can earn eligible rich
  results (product price/availability, review stars, breadcrumb) that lift CTR —
  use the type that fits the page. **Note:** Google turned **FAQ rich results off
  on 7 May 2026**, so don't propose `FAQPage` markup as a SERP-feature win (an
  FAQ section is still good for content/clarity; the markup just no longer shows).
  Rich-result support changes — check current Google Search Central docs before
  promising any of it.
- **Alt text** for accessibility and image search; describe the image honestly.

## Content quality & E-E-A-T

- **E-E-A-T** (Experience, Expertise, Authoritativeness, Trust) is how Google's
  guidelines frame quality — not a direct score, but the qualities the systems
  try to reward. Trust is the most important; first-hand *experience* is the
  newest emphasis. Especially critical for **YMYL** (health, finance, safety)
  topics.
- **Show real experience and authorship** where it matters: named authors with
  credentials, first-hand testing, original data/images, citations.
- **Depth that matches intent** — not word count for its own sake. Cover what
  the query needs; padding hurts.
- **Freshness** matters for topics that change (news, prices, "best X 2026"),
  less for evergreen. Update rather than republish-churn.
- **Avoid scaled low-value content**, doorway pages, and thin
  affiliate/aggregation with no added value — these are what "helpful content"
  and spam policies target.
- **Off-topic YMYL content — usually sponsored — is a risk, not a win.** When a
  site ranks for a YMYL term (health, finance, medical) unrelated to its actual
  subject — e.g. a dictionary/word site ranking for `detralex recenzie` (a drug
  review), often a paid/sponsored post — flag it, don't celebrate it. It's exactly
  the site-reputation-abuse / off-topic pattern Google's spam policies target;
  the ranking is fragile and can drag trust on the whole domain. Advise pruning or
  clearly separating such content, not building more of it. This applies to the
  user's own site *and* to competitor analysis: an off-topic YMYL row a rival
  ranks for is not a content gap you should chase.

## Links (off-page)

- **Links still matter**, but relevance and quality beat volume. A few links
  from relevant, trusted sites outweigh many low-quality ones.
- **Earn links with content worth citing;** don't buy them (against Google spam
  policy) or chase spammy directories.
- **Internal links you fully control** — often faster ROI than chasing external
  ones, and this MCP can't measure external links anyway.

## Technical health (the hygiene layer)

- **Mobile-first indexing:** Google indexes the mobile version — it must have
  the same content and structured data as desktop.
- **HTTPS** is a baseline expectation.
- **Core Web Vitals / page experience** is a minor tiebreaker, not a primary
  lever — a fast page won't save weak content, but a painfully slow one loses
  users. (Field CWV data isn't available through this MCP.)
- **Clean status codes & redirects:** 301 for permanent moves, avoid chains and
  loops; return proper 404/410 for gone pages; don't soft-404.
- **XML sitemaps** help discovery on large/new sites; keep them current.
  (`gsc_sitemaps` reads status only.)

## SEO myths to NOT repeat

Don't advise these — they're outdated or never true:
- Keyword density targets / exact-match keyword stuffing.
- A "meta keywords" tag doing anything for Google.
- Duplicate content causing a "penalty" (it causes *filtering/canonical* choice,
  not a penalty).
- Submitting to Google constantly to "boost" a page.
- LSI keywords as a real Google mechanism.
- More pages / more words always = better.
- A magic optimal keyword count in a title.

## When the AI answer might be wrong

SEO changes and has a lot of folklore. If a recommendation depends on a specific
current Google behavior you're not certain about, say it's your best read of
current guidance and, for high-stakes calls, suggest verifying against Google
Search Central docs. Better an honest "this is the current consensus, verify for
your case" than a confident wrong instruction. This honesty is exactly what
justifies replacing a consultant with a tool: it's grounded and it doesn't
bluff.
