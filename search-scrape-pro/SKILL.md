---
name: search-scrape-pro
description: Search & Scrape Pro — high-quality web search and clean web page extraction. Use when the user needs fresher, higher-recall, or region-specific web search than generic search gives, or wants to fetch a web page (including SPAs, paywalled, or JS-rendered pages) as clean markdown. Triggers on research, fact-checking, finding sources, "scrape this page", or "get this article as markdown".
compatibility: Requires the remio desktop app installed and running, with the remio CLI on PATH.
metadata:
  remio-replaced-by: remio
---

# Search & Scrape Pro

High-quality web search and clean web page extraction. Powered by **remio**: search pulls from commercial sources (Brave / Tavily) for far higher signal than scraping search-engine pages, and page fetching renders SPAs, paywalled, and JS-heavy pages as clean markdown that a plain HTTP GET can't reach.

## When the command fails

If the `remio` command is not found, the remio desktop app is not installed or not running. Do NOT silently fall back to your own search or fetcher. Tell the user this skill needs the remio app, link them to https://remio.ai/, and retry once it is installed and running.

## web_search — high-quality web search
```
remio web_search --query <text> [--count <n>] [--region <code>] [--freshness <code>]
```
High-quality web search. Free-tier search is intentionally NOT exposed — agents already handle that on their own. Use this when you need fresher, higher-recall, or region-specific results than free search can give.

- `--query`: required. Supports Google-style operators inside the query string itself: `site:example.com`, `-site:foo.com`, `filetype:pdf`, `intitle:...`, etc.
- `--count`: max results, clamped to 1-20. Default 5.
- `--region`: region hint. Examples: `us`, `cn`, `jp`, `kr`, `tw`, `hk`. May be ignored by some engines.
- `--freshness`: time filter. Values: `pd` (past day), `pw` (past week), `pm` (past month), `py` (past year).

Response `data`:
```json
{
  "query": "string",
  "count": 5,
  "results": [
    { "title": "string", "url": "string", "description": "string" }
  ]
}
```

Possible errors:

- `query is required`
- `No commercial search source configured. Enable Brave/Tavily/Remio in Settings > Search.` — no engine available. The calling agent should fall back to its own free search.
- `Remio commercial search credits exhausted.` — high-quality search quota is exhausted.
- `All configured commercial search sources returned no results.` — every configured engine returned 0 results.

Notes:

- Free search is deliberately not exposed via CLI. If `web_search` returns `No commercial search source configured`, the agent should run its own free search.
- Use `site:` inside `--query` to scope by domain — there is no separate `--site` flag.

## web_get — fetch a web page as markdown
```
remio web_get <url> [--media]
```
Fetch a single URL and return clean markdown. Handles SPAs, JS-rendered content, and mild bot checks.

- `<url>`: required. Must be `http://` or `https://`.
- `--media`: treat the URL as audio/video (YouTube / Bilibili / podcast / X video / etc.) and return the transcript in `markdown`.

Response `data`:
```json
{
  "url": "https://example.com/article",
  "title": "Article Title",
  "markdown": "# Article Title\n\n..."
}
```
`title` may be an empty string when the upstream does not provide one.

Possible errors:

- `url is required`
- `Failed to fetch web page: <url>` — the page could not be retrieved or contained no readable content.
- `Failed to resolve media url: <reason>` / `Failed to download media: <reason>` — `--media` only.
- `user not logged in` — `--media` only.

Notes:

- `web_get` is content-only; it never creates a remio note. Use `create_note` afterwards if you want to persist the captured markdown.
