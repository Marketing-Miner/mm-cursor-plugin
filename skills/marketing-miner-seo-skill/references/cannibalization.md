# Keyword cannibalization: merge, redirect, or differentiate

Cannibalization = two or more pages on the same site competing for the same
query, so Google keeps swapping which one it shows and neither ranks as well as
one strong page would. This is a flagship use case: crawl the pages, look at the
data, and give the fix.

## Confirm it's real first — with data, then eyes

Don't diagnose cannibalization from a hunch. Use the measured signal, then your eyes:

1. **Measured (the user's own site) — `gsc_cannibalization`.** Shows queries
   where multiple pages of the property get impressions, with `page_count`,
   `best_page`, and per-URL `items` (impressions, clicks, position). This is
   what Google *actually served*. Higher `page_count` and a more even
   impression split = worse. This is the strongest evidence.
2. **The crawl.** Fetch the competing pages and compare their intent and
   content (see below). Marketing Miner has no cannibalization tool, so for a
   site that isn't the user's own there is no measured signal; say so.

**When GSC and the crawl agree, the case to consolidate is strong.** If GSC
shows one page cleanly winning, it may be benign — say so.

### First, strip the false positives (this is critical with `gsc_cannibalization`)

A high `page_count` is often NOT real cannibalization. Before diagnosing,
collapse the `items` list:
- **Anchor fragments are the same page.** GSC lists `…/analyza-klicovych-slov`
  and `…/analyza-klicovych-slov#section-3-sber-dat` as separate rows. They are
  one URL. Ignore everything after `#`. A `page_count: 12` that's one article
  plus 11 of its own `#section` anchors is **not** cannibalization — say so
  plainly and don't recommend redirects.
  - **Cut the anchors at the source to keep the response small.**
    `gsc_cannibalization` can return a huge payload even at `limit=8` because each
    query drags its full anchor list. Instead pull `gsc_search_analytics` with
    `dimensions=["query","page"]` and a **page filter `excludingRegex` `#`**
    (a standard GSC filter operator), then detect multi-page queries yourself —
    the `#section` rows never enter the response in the first place.
- **A query that contains an embedded URL is not real demand.** GSC sometimes
  lists "queries" like `návrhy kľúčových slov https //help.collabim.cz/...` — a
  pasted URL, not something people search. It's not cannibalization and not a
  keyword; skip it (same family as `site:`/operator queries below).
- **Different language / country versions are hreflang variants, not rivals.**
  `/cs/...`, `/en/...`, `/sk/...`, `/ro/...`, or `example.cz` vs `example.com`
  ranking for the same string is localization, not cannibalization. The fix (if
  any) is correct `hreflang` annotation so Google serves the right locale — NOT
  merging or redirecting them into each other. Only compare URLs in the **same
  language** for real cannibalization.
  - **On a multi-language site, call `gsc_cannibalization` with the `country`
    filter** (ISO alpha-3 — `svk`, `cze`…; see `references/mcp-tools.md`). Scoping
    to one market strips out most of the cross-language/cross-market noise before
    you even start filtering — often half the apparent cases disappear at once.
- **Brand queries spread across homepages** (`/`, `/cs`, `/sk`, `/pricing`) are
  usually the site's own localized entry points, all ranking fine — benign.
- **Operator queries aren't real demand.** A "query" like `site:example.com`
  (or other `operator:` searches) matches the whole site and shows a huge
  `page_count` — it's someone inspecting the index, not cannibalization. Skip it.
- **Tag / author / pagination archives are index bloat, not cannibalization.**
  `/tag/…`, `/author/…`, `/page/2/`, `?filter=` archive URLs showing up
  alongside a real article are thin auto-generated pages. The fix is to stop
  them cluttering the index (`noindex` the thin archives, or canonical), NOT to
  merge them with the article. Flag it as an archive-indexing cleanup instead.
- **http vs https / trailing-slash duplicates of the SAME path** (`http://…/x`
  and `https://…/x`) are a canonicalization problem — pick one, 301/canonical
  the rest — not two competing pages to merge.

Real cannibalization = **two or more distinct, same-language URLs with the same
intent**, none clearly winning, ideally flagged by BOTH tools. That's the case
worth acting on; everything above is noise to filter out first.

Then **crawl the surviving competing URLs** (WebFetch each). You cannot
recommend merge-vs-differentiate without reading what's actually on the pages:
their titles, H1s, intent, overlap, and which is genuinely better/more complete.

## The decision tree

For each cannibalized query, look at the crawled pages and the data:

**A. Same intent, largely duplicate content → CONSOLIDATE.**
Two pages answering the same need. Keep the stronger one (use `best_page` from
GSC as the starting nomination, but confirm by
what you read: better content, more links, already the higher ranker, better
URL). Then:
- Move any unique/valuable content from the loser into the winner.
- **301-redirect** the loser to the winner (permanent).
- Update internal links that pointed to the loser to point to the winner.
- Consolidate to one strong page rather than two weak ones.

Before finalizing a 301, run this quick sanity checklist on the page you're
about to redirect — it's a **checklist, not a gate**. Make the call and deliver
the recommendation regardless; these just flag the rare case to pause on, and
you note any you couldn't check rather than stalling into "it depends":
- **Other-channel traffic** — does the loser get meaningful direct, email,
  social, or paid traffic? A 301 is fine (the URL still resolves), but warn the
  team so they update links in campaigns/newsletters.
- **Conversions** — is the loser a page that actually converts (a money page),
  even if it ranks worse? If so, keep its converting elements in the winner and
  double-check the redirect target matches intent.
- **Backlinks** — does the loser have external links worth preserving? A 301
  passes most of that value to the winner — another reason to redirect rather
  than delete. If it has strong unique links, make sure the winner is the right
  target.
GSC/MM don't show conversions or off-site links, so say which of these you could
verify and which the user should confirm on their side — then still give the
recommendation.

**B. Genuinely different intents that happen to share a query → DIFFERENTIATE.**
E.g. an informational guide and a transactional category both catching one term.
Keep both, but pull them apart:
- Retarget each to its own primary keyword (per `references/keyword-research.md`)
  and rewrite title/H1 so each clearly owns a distinct intent.
- Fix internal anchor text so each page is linked for its own term.
- Add a clear link between them (guide → category, category → guide) so Google
  understands the relationship.

**C. One page should clearly win, the other is thin/legacy → PRUNE or NOINDEX.**
If the weaker page has no independent value and few/no links, redirect it (A) or
let it go. Don't keep dead weight competing.

**D. Borderline / low stakes → leave it.** If the query is low-volume and one
page already wins cleanly in GSC, consolidating may cost more than it returns.
Say when *not* to act — a good consultant also says "leave this one."

**E. Google ranks the WRONG page type for a commercial query → don't redirect,
re-point authority.** A common e-shop case: for "kúpiť X" Google shows the
*help article* or *blog post* about X instead of the product/category page that
should convert. Both pages are legitimate and serve different intents, so this is
**not** a merge-or-301 situation — killing the article loses its own informational
rankings. Instead push Google toward the money page:
- **Internal links:** link from the article/help page to the product/category
  with the commercial anchor ("kúpiť X" / the category name), and from other
  relevant pages too. Make the money page the obvious internal destination for
  that intent.
- **Strengthen the money page** on the commercial query — title/H1, on-page copy,
  and demand-matched content — so it's the stronger candidate.
- **Differentiate the article** toward its informational intent (title/H1 clearly
  "ako/čo/prečo"), so it stops competing for the transactional term.
- Re-check in GSC after it re-crawls; this shifts over weeks, not instantly.
Redirecting the article onto the product page here would be a mistake — you'd
throw away real informational traffic to fix a linking/authority problem.

## Ground the "which to keep" decision

Nominate the survivor with data, not vibes:
- GSC `items` — which URL has the most clicks/impressions and best position for
  the query.
- Links — which page carries more authority.
- The crawl — which page is actually more complete and better matches intent.
When these disagree, say which signal you're weighting and why.

## Present it as an action plan

For each affected query give the marketer a one-line action:
> **"kúpiť X"** — 2 stránky si konkurujú (GSC: obe majú impresie, Google strieda
> /produkt/x a /blog/x). Ponechať */produkt/x* (viac klikov, lepšia pozícia),
> obsah z blogu presunúť do produktovej stránky a */blog/x* 301-redirectnúť.

Then the redirect list, the internal-link updates, and any title/H1 rewrites.
Attribute every number to GSC or Marketing Miner.

## Bonus: flag intent mismatches you spot in the same data

You're already looking at per-query, per-page GSC rows — so surface the obvious
**intent mismatch** even when it isn't cannibalization. The tell: a query with
**lots of impressions but ~0 clicks** ranking (often mid-page-1, position ~8–12)
on a page whose intent doesn't match the query. Real example: `seo katalógy`
(listing/where-to-submit intent) picking up **4 253 impressions, 0 clicks at
position ~10.5** on an article **"čo je SEO"** (definition intent). Google is
ranking the wrong page, so it earns impressions but no clicks. That's not a bug
to redirect — it's a signal to **build/optimise the page that actually matches
the query's intent** (here, a page about SEO catalogues/directories) and let the
definition article go back to its own job. Even if it's outside the exact
question, mentioning it in one line is the kind of catch that makes the skill
feel like a consultant.

## If data is missing

- No GSC → you lose the only measured signal. Use the crawl and your reasoning
  about intent/overlap, and say the recommendation would be firmer with the
  user's own Search Console data.
- No Marketing Miner at all → you can still crawl the pages and reason about
  intent/overlap, but you can't confirm which query Google conflates them on or
  the volume at stake. Give the qualitative call and the connect link (see
  `references/data-sources.md`).
