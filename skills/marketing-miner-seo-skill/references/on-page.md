# On-page: titles, meta descriptions, H1, headings

This is the most-requested job: "write me a title / meta / heading." Do it
data-first — the phrase you put in a title is a keyword decision, not a copy
decision.

## The core move: highest-demand variant, then fit the format

When the user asks for a title (or H1, or meta) for a page/topic:

1. **Crawl the page** if a URL exists (WebFetch) — you need the real current
   title, H1, and what the page is actually about. Don't title a page you
   haven't read.
2. **Find the real keyword variants.** Take the topic as a seed and call
   `keyword_suggestions` (`limit=20-30`; `difficulty` and `serp_features` come with
   every row — see `references/keyword-research.md`). This returns the exact phrases people type
   with real `search_volume`. Never invent variants — "kúpiť práčku" vs "práčka
   cena" vs "najlepšia práčka" have very different demand and you cannot guess
   which.
3. **For the user's own page, cross-check GSC.** `gsc_top_queries` filtered by
   that page shows what it *already* gets impressions for. If Google already
   associates the page with a strong query, respect that — don't retitle away
   from a term you're already ranking for.
4. **Pick the primary keyword:** highest search volume among the variants that
   genuinely match the page's intent (don't chase a big-volume term the page
   doesn't actually answer). Note the exact phrase and its volume.
5. **Write the tag to fit the format**, primary keyword toward the front, in
   natural language.

Always state the volume and source for the phrase you chose:
"Zvolil som *najlepšia práčka* (~3 600 hľadaní/mes., Marketing Miner) namiesto
*práčka test* (~880) — vyšší dopyt a sedí na obsah stránky."

### SK/CZ reality: diacritics split the volume — three layers, never one number

Marketing Miner reports diacritic and non-diacritic spellings of the SAME phrase
as separate rows with separate figures: e.g. `kompostér` 4 900 and `komposter`
3 400, or `bežecké tenisky` 1 500 and `bezecke tenisky` 860. Google normalises
diacritics, so they usually share one result page and one intent. Keep three
layers separate and never collapse them into one demand number:

**With `keyword_search_volume` you must ask for BOTH spellings yourself** — it
returns one exact phrase, so a single call shows only one side of the split
(`kaderníctvo žilina` 120 vs `kadernictvo zilina` 1 300 — 10× apart). `keyword_
suggestions` lists both rows for you; a one-phrase volume check does not. Always
run the two calls before judging demand for a SK/CZ phrase.
- **Data:** keep BOTH rows and both figures, each with its source. Don't discard
  the smaller one.
- **Targeting:** one shared SERP = one cluster and one target page. Write the
  visible title/H1/copy in the **correct spelling** — Google ranks you for both
  anyway. Never ship a misspelled title because the no-diacritics row looked
  easier.
- **Topic size:** you may state a sum ONLY as exactly that — "sum of reported
  spelling variants: 8 300" — **never** as unique searchers, real monthly demand,
  or incremental potential. Presenting the sum as the keyword's search volume
  inflates the number you show the user. When in doubt, show the individual
  figures, not a total.

**`lang=sk` also returns Czech-worded rows** (`domácí kompostér`, `kompostér do
kuchyně`) — real demand, but Czech spelling. Never drop that wording into a
Slovak title/H1; keep the signal, write the Slovak form (`domáci`, `do kuchyne`).
See `references/markets-cz-sk.md`.

**Word order and plural/singular are DIFFERENT phrases, not spelling variants.**
`kompostér na balkón` vs `balkonový kompostér` are different jobs with different
demand — check each, don't sum. Only pure diacritic/spelling variants of the
identical words get the three-layer treatment above.

**But "different phrases" is a DATA rule, not a page rule.** Don't read it as
"build two pages" or as licence for an unnatural name. **A category is one page,
named in the plural** ("Kompostéry", "Bežecké tenisky") — that's how a listing
reads and Google ranks the single page for the singular too. So even when
`kompostér` (singular) shows more volume than `kompostéry`, the category title/H1
stays plural; use the singular figure as insight, not as a reason to rename the
category or spin up a second page. (A genuinely different *intent* — a buying
guide vs the category — is a different page; a singular/plural of the same intent
is not.)

### Difficulty is a rough, often unreliable estimate

Treat `difficulty` as a rough band (easy / medium / hard), not a precise score,
and never build a priority order on it alone. Traps:
- **`difficulty: null` means the keyword has not been analysed.** Never rank it
  as an easy win.
- **`difficulty: 0` also usually means "not measured", and it's worse than null**
  because it sorts to the top and looks like the easiest opportunity. Don't read
  0 as "nobody is competing / open market".
- It's noisy — the same phrase with/without diacritics can read 3 vs 29. Sanity-
  check a suspiciously low number against the variant family and the live SERP,
  not against the single figure.

## Meta title (title tag) — format rules

- **Length: ~50–60 characters is a display heuristic, not a ranking rule.**
  Google truncates by pixel width (~575–600px), not character count — ~50 chars
  in wide type, 60+ in narrow; report the count as an approximation and say so.
  **There is no minimum** — a 30-char title is fine, and padding to "fill" a
  range is one of the most common reasons Google rewrites a title. Don't pad.
- **Primary keyword near the front.** Front-loading the term the page targets
  helps both relevance and click-through when it matches the query.
- **One title per page, unique across the site.** Duplicate titles are a
  classic self-inflicted wound; if two pages share one, that's often a
  cannibalization smell (see `references/cannibalization.md`).
- **Brand at the end**, usually after a separator: `Primary keyword | Brand`
  (a pipe `|`, or a plain hyphen `-`; **not an em dash `—`** — that's the default
  AI tell `references/writing.md` tells you to avoid). Drop the brand if you need
  the space and the brand isn't the draw.
- **Match search intent and the visible page.** Google rewrites titles it finds
  unhelpful; a title that matches the H1 and the query is far less likely to be
  overwritten.
- **No keyword stuffing, no clickbait the page doesn't deliver.** Write for the
  human who'll click.

Give the user 2–3 options when the choice is genuinely close, and mark which one
you'd ship and why.

**"This is already good — leave it" is a valid verdict.** If the crawled title/
meta/H1 already targets the right phrase, fits the format, and matches intent,
say so and stop — don't rewrite solid copy just to produce an edit. Name the one
thing that would make it better only if there genuinely is one. A consultant who
confirms the current version is fine is more useful than one who churns it.

## Meta description — format rules

- **Length: ~150–160 characters** (again pixel-limited, ~920px). Beyond that it
  truncates with an ellipsis.
- **Not a ranking factor**, but it's your ad copy in the SERP — it drives CTR.
  Write it to earn the click: what the page delivers + a reason to choose it.
- **Include the primary keyword** naturally (Google bolds matching terms).
- **Every page unique**; a missing or duplicate description lets Google
  auto-generate one from the page, usually worse.
- **One clear action or value prop.** For commercial pages: price/range,
  delivery, USP. For content: the concrete answer or benefit.
- **Never invent the selling points.** Price, "doprava zdarma", delivery times,
  guarantees, USPs and any concrete claim must come from the **crawl** or from
  the **user** — not from you. Without a URL to crawl or a stated fact, don't
  write "doprava zdarma" or a price; leave a `[DOPLŇ]` placeholder (e.g.
  `[DOPLŇ: doprava/cena]`) for the user to fill. A meta description that promises
  free shipping the shop doesn't offer is a returned order, not a win.

## H1 and headings

- **Exactly one H1 per page**, describing the page's single main topic. It can
  echo the title tag but is often slightly longer/more natural.
- **Logical hierarchy:** H1 → H2 → H3, no skipped levels used purely for
  styling. Subheadings structure the content for readers and for Google.
- **Use real question/subtopic phrases in H2/H3.** `keyword_questions` gives
  the actual "how/what/why" phrasings
  people search — ideal for H2s and FAQ blocks, and for `people_also_ask` /
  `featured_snippet` targeting when those SERP features show up in the data.
- Headings describe content honestly — don't stuff keywords into headings that
  don't match the section.

## SERP features change the play

`keyword_suggestions` returns `serp_features` per keyword. Let them steer:
- `featured_snippet` → add a concise, directly-answering paragraph or list near
  the top under a question H2; that's what gets pulled.
- `people_also_ask` → an FAQ section with those exact questions.
- `ai_overviews` present → the query increasingly gets answered on the SERP;
  clarify with the user that clicks may be lower and lean toward
  depth/uniqueness a generative answer can't replace.
- `paid` → paid ads sit on this SERP: it's a commercial, competitive query.
  Expect ads above the fold and factor that into click-through expectations.
- `images` / `knowledge_graph` / `shopping` / `local_pack` → the SERP is
  visual/entity/product/local-driven; a plain text page may not be enough —
  strong images, product markup, or a Google Business Profile may matter more
  than another paragraph.

**Trap — empty `serp_features` does NOT mean "clean organic SERP, easy to win".**
An empty list means the SERP was **not measured**, not that no features are
present. Never tell the user a query is easier because `serp_features: []`, and
never claim a feature is unoccupied or a spot is free from a blank field. To
know what's really on the SERP, look at the live results (see
`references/serp-research.md`). Iterate over whatever features DO come back and
read them as "what kind of SERP is this and what wins on it" — but treat empty
as unknown.

## Quick self-check before you hand over a title/meta set

- [ ] Primary keyword is a real phrase with looked-up volume (not invented)
- [ ] Title ≤ ~60 chars, keyword front-loaded, unique, brand at end
- [ ] Description ~155 chars, keyword present, earns the click, unique
- [ ] One H1, matches intent and title, clean heading hierarchy
- [ ] Matches what the crawled page actually delivers
- [ ] Source named for every number used
