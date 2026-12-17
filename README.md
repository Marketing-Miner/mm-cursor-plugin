# Marketing Miner for Cursor

Marketing Miner connects Cursor to search data and to your own SEO data from Google Search Console. Research
keywords, analyze the organic traffic of any domain and its competitors, track your
rankings and your brand's visibility in AI search, and bring in your Google Search
Console and Google Analytics data. Cursor combines market estimates with your
measured data and turns them into clear answers, priorities and reports within one
conversation.

Built for marketers, SEO specialists, content teams, e-commerce managers and
agencies.

## What you can do

- **Keyword research** (`keyword_*`): search volumes, CPC, seasonality,
  year-over-year trend and keyword difficulty, plus related phrases, question
  keywords and trending keywords, in 94 markets. `market_langs` lists the markets.
- **Competitor analysis** (`website_*`): estimated organic traffic of any domain and
  its monthly trend, the keywords it ranks for, its top pages, content gaps against
  up to three competitors and the domains it competes with in search results.
- **Rank tracking** (`serp_*`): measured positions of the keywords you track in
  Marketing Miner, their history, landing pages and competitor rankings, on Google
  and on Seznam for Czech projects.
- **AI visibility tracking** (`ai_tracking_*`): how AI assistants and AI search answer the
  prompts you track, whether they mention your brand, which sources they cite and
  your share against competitors.
- **Your own Google data** (`gsc_*`, `analytics_*`): Search Console queries and
  pages, trends, period comparisons, queries just outside the top results and
  keyword cannibalization, and Google Analytics pages with their sessions.

## SEO consultant skill

The plugin also includes an SEO consultant skill (`marketing-miner-seo-skill`). It
writes and fixes meta titles, meta descriptions and H1s, prepares keyword research
and content briefs, plans what to write next, resolves cannibalization, audits pages
and diagnoses traffic drops. It reads the actual pages before advising, takes every
figure from a tool call, names where each number comes from and replies in your
language.

## Setup

1. Install the plugin in Cursor.
2. Open the MCP settings in Cursor and connect the `marketing-miner` server
   (`https://mm-mcp.marketingminer.com/mcp`).
3. Sign in with your Marketing Miner account in the browser window that opens.

No API key is stored in the plugin.

## Example prompts

- "What is the monthly search volume of `running shoes` in the US?"
- "Compare my domain with these competitors, find keywords they rank for and I
  don't, and tell me which to target first."
- "How often do AI assistants mention my brand versus my competitors, and which
  sources do they cite?"
- "Which of my Search Console queries rank just outside the top positions, and
  which should I work on first?"
- "Write an SEO meta title and meta description for a UK blog post about how to
  choose running shoes."

## Good to know

All 39 tools are read-only, so the plugin never changes your website, your Google
settings or your Marketing Miner projects. Traffic and rankings of other domains are
Marketing Miner estimates; Search Console, Analytics and tracking figures are
measured. Rank tracking and AI visibility data are available only for projects set
up in your Marketing Miner account.

## Requirements

A Marketing Miner account is required, and some tools use credits from it. Your own
Google data requires Google to be connected in your Marketing Miner account.

## Data and privacy

When you ask for your own data, the plugin returns it into your Cursor conversation:
Search Console queries, pages, clicks, impressions, CTR and positions (`gsc_*`);
Google Analytics pages and sessions (`analytics_*`); the Google Sheets column you
name (`sheets_values`); and the rankings, prompts and AI answers of your Marketing
Miner projects (`serp_*`, `ai_tracking_*`). That data is then processed by Cursor
and by the model provider you use in Cursor, under their own terms and privacy
policies. Your data is only retrieved when you ask for it. Details are in the
Marketing Miner privacy policy: https://www.marketingminer.com/en/privacy-policy

## Support

https://www.marketingminer.com/en/contacts

## License

The contents of this repository (the plugin manifest, the MCP configuration and
the skill) are released under the MIT License. Use of the Marketing Miner
service itself is governed by the Marketing Miner terms and conditions:
https://www.marketingminer.com/en/terms-and-conditions
