# SEO MCP server for Claude

Ask Claude what is wrong with your website's SEO, and let it check.

This connects Claude, or another app that supports remote MCP servers, to 13 free SEO checks from [Click Tool Suite](https://clicktoolsuite.com/seo-mcp-server). There is no key and no sign-in. Every check only reads public pages.

```
https://clicktoolsuite.com/mcp
```

## Add it

**Claude on web, desktop or mobile.** Open Plugins (Customize, then Connectors in some accounts), choose Add, then Add custom connector, and paste the address above. The Free plan allows one custom connector.

**Claude Code, server only**

```bash
claude mcp add --transport http click-tool-suite https://clicktoolsuite.com/mcp
```

**Claude Code, with the SEO routine in this repo**

```
/plugin marketplace add anupampathak509-hash/seo-mcp
/plugin install seo-checkup@click-tool-suite
```

**Apps that use a JSON config**

```json
{
  "mcpServers": {
    "click-tool-suite": { "type": "http", "url": "https://clicktoolsuite.com/mcp" }
  }
}
```

## Try it

> Do an SEO checkup of https://yoursite.com. Start with pages Google cannot index, then audit my homepage. Give me one list in order of importance and write each fix in full.

> Which of my blog posts should link to my services page? Show me the sentence.

> Read my pricing page and write three better titles for it.

## Tools

| Tool | Takes | Returns |
| --- | --- | --- |
| `audit_page` | page, optional keyword | Score from about 40 checks, with a fix for each problem |
| `check_indexing` | site | Pages with noindex, robots.txt blocks, redirects, errors or wrong canonicals (up to 25) |
| `list_sitemap_pages` | site | Up to 200 page addresses |
| `read_page` | page | Title, headings, tags, schema types and the start of the text |
| `find_broken_links` | page | Dead links, separate from links that only refuse bots |
| `trace_redirects` | page | Every hop with its status code |
| `check_canonical_tags` | page | That page in full, plus up to 20 more |
| `check_image_alt_text` | page | Missing, weak and empty alt text |
| `find_internal_links` | site | Sentences that could link to another page, and pages with no links |
| `research_keyword` | term, optional country | Bing impressions, direction and related terms |
| `build_schema` | page, optional type | JSON-LD made only from facts on the page |
| `build_llms_txt` | site | An llms.txt file from the sitemap |
| `test_page_speed` | page, optional device | Google PageSpeed Insights results |

There is also a prompt, `seo_checkup`, that runs the checks in order.

## Limits

- It cannot change your site. Claude writes the fix. It can only apply it if you also give it access to your code or CMS.
- `check_indexing` finds what would stop indexing. It cannot tell you whether Google has indexed a page. Search Console can.
- Keyword figures come from Bing, not Google.
- The server is free and shared, so it has a daily limit.
- Pages behind a login, and sites that block automated visits, cannot be read.

## Privacy

The server receives the address or search term Claude sends, and nothing else from your conversation. It does not store results. The keyword check passes the term to Microsoft and the speed check passes the address to Google. [Full policy](https://clicktoolsuite.com/privacy).

## What is in this repo

The Claude Code plugin (server address plus a step-by-step SEO skill) and the [documentation site](https://anupampathak509-hash.github.io/seo-mcp/). The server itself runs on clicktoolsuite.com and its code is not here.

Found a wrong result? [Open an issue](https://github.com/anupampathak509-hash/seo-mcp/issues) with the page address and what you expected. MIT licensed.
