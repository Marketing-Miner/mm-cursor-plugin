# Marketing Miner for Cursor

This plugin connects Cursor to Marketing Miner and adds an SEO consultant skill
that uses it.

## What is inside

- **Marketing Miner MCP server** (`https://mm-mcp.marketingminer.com/mcp`). After you
  install the plugin, open the MCP settings in Cursor, connect the
  `marketing-miner` server and sign in with your Marketing Miner account in the
  browser window that opens. No API key is stored in the plugin.
  All 39 tools are read-only:
  - `keyword_*` and `website_*`: Marketing Miner market data in 94 markets. Search
    volumes, keyword suggestions, questions and trends, ranking keywords, traffic
    estimates, top pages, content gaps and SERP competitors for any domain,
    competitors included. `market_langs` lists the markets.
  - `gsc_*`: your own measured Google Search Console data for the properties your
    connected Google account can access.
  - `analytics_*` and `sheets_values`: your own Google Analytics pages and Google
    Sheets columns.
  - `serp_*` and `ai_tracking_*`: your own SERP tracking and AI tracking projects
    in Marketing Miner.
- **SEO consultant skill** (`marketing-miner-seo-skill`). It writes and fixes meta
  titles, descriptions and H1s, does keyword research and content briefs, solves
  keyword cannibalization, plans content, diagnoses traffic drops and audits pages.
  It reads the real pages before advising and never invents numbers: every figure
  comes from a tool call and names its source.

## Example prompts

- "What is the monthly search volume of `running shoes` in the US?"
- "Which keywords does competitor.com rank for that we do not?"
- "Write a meta title and description for this page and check the keywords first."
- "Why did our Search Console clicks drop last month?"

## Requirements

A Marketing Miner account. Search Console, Analytics and Sheets data need
Google connected in your Marketing Miner account.

## Data and privacy

When you ask for your own data, the tools return it into your conversation in
Cursor: Search Console queries, pages, clicks, impressions, CTR and average
positions (`gsc_*`), Google Analytics pages and sessions (`analytics_*`), the
spreadsheet column you name (`sheets_values`), and the rankings, prompts and AI
answers of your Marketing Miner projects (`serp_*`, `ai_tracking_*`). That data
is then processed by Cursor and by the model provider you use in Cursor, under
their own terms and privacy policies. Your data is only retrieved when you ask
for it. Details are in the Marketing Miner privacy policy:
https://www.marketingminer.com/en/privacy-policy

## Support

https://www.marketingminer.com/en/contacts

## License

The contents of this repository (the plugin manifest, the MCP configuration and
the skill) are released under the MIT License. Use of the Marketing Miner
service itself is governed by the Marketing Miner terms and conditions:
https://www.marketingminer.com/en/terms-and-conditions
