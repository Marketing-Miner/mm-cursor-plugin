# E-commerce: product pages, category pages, bulk, local

This is where most marketers using this skill live: an e-shop with product and
category pages, often hundreds of them, often with copy from the supplier. The
principles from `references/on-page.md` and `references/keyword-research.md` all
apply — this file is the e-commerce-specific layer on top.

## Product pages

A product page's job is to rank for and convert the buyer who wants *this
product*. Intent is transactional — this is a product page, never a blog post.

**Writing a product description (data-first, then copy):**
1. **Crawl the page** (WebFetch) — see what's there now and what the current
   title/H1/copy say. If the user gave no URL, ask for it or work from the
   product details they provide.
2. **Find how people search for this product**: `keyword_suggestions` on the
   product/type as seed (`limit=20-30`; `difficulty` and `serp_features` come with every row, see
   `references/keyword-research.md`). Combine diacritic/spelling
   variants (see `references/on-page.md`). Note the primary
   phrase people actually type — often "brand + model", "type + attribute"
   ("dámske bežecké tenisky"), not the exact SKU name.
3. **For the user's own product page**, cross-check `gsc_top_queries` filtered
   by that URL — what it already gets impressions for.
4. **Title:** `Primary keyword (brand + model / type), key attribute | Brand`,
   ≤ ~60 chars, separator a pipe `|` or comma — not an em dash. E.g.
   `Nike Pegasus 41 dámske bežecké tenisky | Shop`.
5. **Meta description:** the buying reasons — price/availability/delivery/USP —
   with the keyword, ~155 chars, earns the click.
6. **H1:** the product name as a buyer would recognise it.
7. **Description copy:** write something the manufacturer text doesn't (see
   duplicate-content below): who it's for, real use, key specs in readable
   prose + a scannable spec list, what's in the box, sizing/fit notes, answers
   to the obvious pre-purchase questions. Natural keyword use, no stuffing.

**Structured data:** Product schema (name, image, description, brand, price,
availability, and `AggregateRating`/`Review` if you genuinely have reviews) can
earn rich results (price, stars) that lift CTR. Only mark up what's really on
the page and true — fake review markup violates Google's policy.

## The duplicate-description problem (the #1 e-shop SEO issue)

Hundreds of products carrying the **manufacturer's stock text** — identical to
every other shop selling the same item — is the most common e-commerce SEO
weakness. Google has no reason to rank your copy over the original. It's not a
"penalty"; it's that there's nothing unique to reward.

**What to advise:**
- **Rewrite the descriptions that matter first** — you can't do 2 000 at once,
  so prioritize (see bulk section). Unique, genuinely useful copy: real usage,
  comparisons, sizing, FAQs, first-hand notes.
- **Don't leave category/product pages thin.** A page that's just specs +
  gallery with no words gives Google little to rank.
- **For near-identical variants** (same product, different colour/size),
  consolidate to one product page with variants rather than many thin duplicate
  URLs; canonical the variants to the main product page.
- Manufacturer text as a *supplement* under your own unique intro is fine; as
  the *whole* page it's the problem.

## Category / listing pages (often the biggest traffic driver)

Category pages usually target the highest-volume commercial terms ("zimné
bundy", "bežecké tenisky") and frequently out-earn any single product. Treat
them as first-class SEO pages.

**Watch the fetch size.** A category/listing page renders the whole product grid
plus filters, so a single WebFetch can come back at ~15 000 tokens even though
you only need the intro copy, H1, and heading structure. It can crowd the turn.
Fetch one category as the template, pull just the on-page bits you're judging,
and don't fetch a dozen listing pages in one go — sample the template, then
reason about the rest.

- **Target the head commercial keyword** for the category (look it up; combine
  diacritic variants). Title + H1 built on it.
- **The SEO text block:** a short, genuinely useful intro or a block (often
  below the listing) — buying guidance, what to look for, key sub-types,
  answers to common questions. 150–300 words of *useful* text, not keyword
  filler Google and users both ignore. Link to key sub-categories and guides.
- **Internal linking & structure:** link from category → key products and →
  related guides/blog; link sub-categories sensibly. This is how ranking
  authority flows to product pages.
- **Faceted navigation / filters** (colour, size, price): powerful but a common
  technical trap. Filter URLs can generate thousands of thin, near-duplicate,
  crawlable pages that waste crawl budget and cause duplication.
  - Keep valuable, demand-backed filter combinations indexable (e.g. "dámske
    bežecké tenisky" if people search it and you want to rank).
  - Keep low-value combinations out of the index (canonical to the parent
    category, or `noindex`, or block crawling of pure sort/param URLs).
  - This is a technical decision — if it's beyond the marketer, say so and
    recommend a developer/technical SEO set it up; don't hand-wave it.
- **Pagination:** page 2+ of a listing should stay crawlable so products are
  discoverable; don't `noindex` them into invisibility, but the category root is
  the page you optimize to rank.

## Doing it at scale (bulk) — prioritize, don't boil the ocean

**First, the risk to name out loud: mass AI-rewriting is itself a trap.** Pointing
an AI at 800 products and asking for "unique" descriptions in one go typically
produces 800 *similar-sounding* texts — same structure, same adjectives, same
rhythm. That's **scaled/spammy content** under Google's guidelines, and worse, it
creates a **new duplication problem between your own products** (every page reads
the same) on top of the supplier-text one you were trying to fix. So the honest
advice is usually *not* "rewrite all 800 now": prioritize hard (below), rewrite
the pages that matter with genuinely different content, and templatize structure
— never output. If the user really wants the whole batch, deliver it, but warn
about the sameness risk and make the texts actually differ (see the batch rules).

A marketer with 500–5 000 products can't optimize everything. Sequence it by
impact:

1. **Start where demand and potential already exist.**
   - `gsc_top_pages` / `gsc_striking_distance` → pages already getting
     impressions or sitting at position 8–20 (one push from page 1). Fix these
     first — fastest ROI.
   - `website_top_pages` (MM) if no GSC → estimated top earners to protect and
     improve.
2. **Then the high-volume categories** — a handful of category pages usually
   drive the majority of category traffic; unique, well-optimized category copy
   here beats rewriting 1 000 obscure products.
3. **Then best-selling / high-margin products** — commercial priority meets SEO.
4. **Templatize, don't clone.** A good description *structure* (intro → who
   it's for → specs prose → FAQ) applied per product with genuinely different
   content. A template that outputs near-identical text recreates the duplicate
   problem — the words must actually differ per product.
5. **Leave the long tail of dead SKUs.** Discontinued/zero-demand products don't
   need artisan copy; sometimes they should be pruned/redirected instead.

Give the marketer a ranked worklist with the "why" (this page already gets
impressions / this category is high-volume), not "rewrite everything".

### When you actually write the batch — deliver all of it

If the user asks you to write the N descriptions/titles/metas (not just plan),
the discipline that matters (see also `references/writing.md`):
- **State the scope up front:** number of unique items, and — because
  `keyword_search_volume` is one phrase per call — how many calls / passes that
  means. The binding limit here is response size and context, not credits.
- **Deliver the whole batch, never a template.** No "zvyšok analogicky" / "the
  rest is done the same way" — that laborious part is exactly what was delegated.
  If it doesn't fit one pass, do several and say at the END of each what's done
  and what remains, so the next turn resumes cleanly.
- **The texts must differ from each other.** A hundred descriptions opening with
  the same sentence are worse than none — repetition is the first thing a
  reviewer notices.
- **"No change" is a valid row.** Whoever rewrites all 180 rows didn't read them;
  give a one-line reason per unchanged row.
- **Never invent a spec.** A row missing input data goes in a "cannot — missing
  X" column; keep one `[TO FILL IN]` list at the end, don't scatter placeholders.
  A made-up product parameter is a returned order.
- **Order by value, not volume.** Most product names have no measurable demand —
  that's normal, record it as "checked, no data", not a reason to swap the
  phrase. `cpc` is the value proxy; start with rows that already have impressions
  or a ranking position (from GSC).

## Out-of-stock / discontinued products

- **Temporarily out of stock:** keep the page live (don't 404 it) — you keep the
  rankings for when it returns.
- **Permanently discontinued:** 301-redirect to the closest alternative or the
  parent category, so the equity and the visitor land somewhere useful. Only
  return 404/410 if there's genuinely no relevant successor.
- **Expired campaign / promo URLs** (e.g. `…-akce-do-31-5-2022`, `…-vyprodej`)
  left live keep ranking and cannibalize the evergreen product/category. Point
  them with a 301 to the permanent page and stop minting dated URLs for
  recurring promos — reuse one stable URL.

## Local SEO (e-shop with a physical shop)

If the e-shop also serves a place ("predajňa v Bratislave", a service area),
that's a separate channel (Google Business Profile, map pack, NAP, location
pages) with its own mechanics — see `references/local.md` for the full playbook.
