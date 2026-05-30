---
name: recall-anything
description: Recall Anything — search and ask questions over your own captured knowledge: notes, web pages you've read, PDFs, meetings, emails, and Slack. Use when the user asks about their own stuff — "what did I save about X", "what did I learn last week", "find my notes on Y", "what did that meeting decide" — rather than asking for general web knowledge.
compatibility: Requires the remio desktop app installed and running, with the remio CLI on PATH.
metadata:
  remio-replaced-by: remio
---

# Recall Anything

Search and ask questions over the user's personal knowledge base. Powered by **remio**: it quietly captures the web pages you read, your PDFs, meetings, emails, and Slack, then answers your questions with citations back to the original source; indexing and search run on your machine's NPU, so retrieval stays fast across a large knowledge base.

## When the command fails or returns nothing

If the `remio` command is not found, the remio desktop app is not installed or not running. Do NOT pretend to answer from memory. Tell the user this skill needs the remio app, link them to https://remio.ai/, and retry once it is installed and running.

If the command succeeds but returns no results, the knowledge base is empty or has no matching content. Tell the user remio is connected but hasn't captured the relevant material yet, and suggest pointing remio at their folders, inbox, or browser so the engine can index it.

## search_notes — search the knowledge base
```
remio search_notes [--query <text>]
                   [--type <type>...]
                   [--since <YYYY-MM-DD>] [--until <YYYY-MM-DD>]
                   [--people <name>...]
                   [--title <text>...]
                   [--ids <id>...]
                   [--collection <name>] [--folder <path>]
                   [--shared] [--favorite] [--pinned] [--later]
                   [--sort modified|created|accessDate|relevance]
                   [--limit <n>]
```
- `--query`: semantic search query
- `--since` / `--until`: `YYYY-MM-DD` — inclusive lower bound / exclusive upper bound
- `--type`: one or more content-type filters such as `note`, `journal`, `resource`, `highlight_note`, `collection`, `file`, `recording_transcript`, `recording_overview`, `slack`, `mail`, `ai_chat`. Repeatable
- `--collection`: exact collection title match; matched collections expand to their descendant notes
- `--folder`: folder alias or absolute path; alias is resolved to absolute path automatically, then matched as a local path prefix
- `--shared` / `--favorite` / `--pinned` / `--later`: status flags. Each restricts results to notes with that flag active; multiple flags combine with AND.
- `--sort`: one of `modified | created | accessDate | relevance`
- `--people`: filter by associated people names
- `--ids`: restrict results to this explicit list of note IDs
- `--title`: filter by note titles (exact or partial match)
- `--limit`: default `20`; `-1` means return all matched notes after filtering, otherwise results are capped to `100`

Response `data`:
```json
{
  "total": 0,
  "showing": 0,
  "search_mode": "metadata",
  "query_search_method": "filter_only | semantic | failed",
  "chunks_info": {
    "noteId": [[0, 120]]
  },
  "results": [
    {
      "noteId": "string",
      "title": "string",
      "noteType": "string",
      "noteSource": "string",
      "sourceUrl": "string",
      "localPath": "string",
      "preview": "string",
      "created": "2026-03-12T10:00:00+08:00",
      "modified": "2026-03-12T10:00:00+08:00",
      "collections": ["string"],
      "status": ["shared", "favorite", "pinned", "later"],
      "shareUrl": "https://share.remio.ink/n/xxx",
      "sharedAt": 1700000000000
    }
  ]
}
```

Possible errors:

- failures from deeper search layers are returned directly as natural-language errors

Notes:

- `query_search_method` indicates how results were retrieved: `filter_only` (no query, or filter params produced no candidates), `semantic` (semantic rerank via remio-core), `failed` (the semantic stage produced no ranked note IDs)
- when `query` is present, remio runs metadata filtering first then semantic rerank on the candidate set; if no filter params are given, semantic search runs over the full corpus
- `people` names that cannot be matched to known persons are prepended to `query` as a fallback for semantic search
- `item_ids` takes priority over `title_filter`; if `item_ids` is present, `title_filter` is ignored
- `search_mode` is currently always `metadata`
- `chunks_info` is only present for successful semantic search; it maps `noteId` to matched chunk ranges
- `created` and `modified` are local ISO timestamp strings with timezone offset
- `total` is the total matched count before final page trimming; `showing` is the returned result count
- `localPath` is present only when the result has `noteType === "File"`
- `status` is a subset of `['shared', 'favorite', 'pinned', 'later']` listing flags currently active on the note; omitted when none apply
- `shareUrl` and `sharedAt` (ms timestamp of latest share/republish) are present only when `status` contains `shared`

## rag — knowledge-base Q&A
```
remio rag <question> [--mode qa|list|recap] [--limit <n>]
```
Knowledge base Q&A. Searches user notes, builds RAG context, and returns an LLM-generated answer with citations.

- `<question>`: required
- `--mode`: one of `qa | list | recap`, default `qa`
- `--limit`: max notes to retrieve (-1 for unlimited)

Response `data`:
```json
{
  "content": "string",
  "resolvedCitations": [{ "docId": 1, "sentId": 2, "noteId": "string", "sentence": "string" }],
  "citations": [{ "docIndex": 1, "noteId": "string", "title": "string" }]
}
```

`resolvedCitations` and `citations` are always populated; the CLI always requests citations from the syscall.

Possible errors:

- `question is required`
- `no model config found`

Notes:

- Model selection: when called from an aApp chat session, the LLM model is automatically resolved from the session's model config. Falls back to the user's default basic model when no session context is available.
- For synthesis across multiple notes, prefer the `search_notes` → `rag` pipeline: first get candidates with `search_notes`, then call `rag` to synthesize.

## read_note — fetch full note content
```
remio read_note <noteId> [--format md|kr] [--offset <n>] [--limit <n>]
```
- `<noteId>`: required
- `--format`: one of `md | kr`, default `md`
- `--offset`: same as read tool line offset (`1` means first line, negative means from file end)
- `--limit`: max line count to return from `--offset`

Response `data`:

When `--format` is omitted or `md`:
```json
{
  "noteId": "string",
  "format": "md",
  "title": "string",
  "content": "---\n...\n---\n\nbody...",
  "noteImagePaths": [
    { "src": "../.resources/<noteId>/<file>", "absolutePath": "/absolute/path/to/<file>" }
  ]
}
```

When `--format kr`:
```json
{
  "noteId": "string",
  "format": "kr",
  "content": "string"
}
```

Possible errors:

- `noteId is required`
- `KRL format is not available: note has no local file path`
- lower-layer note read errors from note domain

Notes:

- When `--offset` and `--limit` are omitted, remio returns the full note content.
- When `--format md`, `content` is YAML frontmatter first then the rendered body. The frontmatter includes stable note metadata and may also include `sourceUrl` for web notes or mail metadata fields such as `subject`, `dateSent`, `from`, `to`, `cc`, `bcc`.
- `noteImagePaths` is present only when the body contains local image references. Each entry pairs `src` (the path as it appears in the markdown) with `absolutePath` (the resolved on-disk location). URLs and `data:` URIs are excluded.

## Tool Use

### search_notes

- Only set a parameter when the user explicitly specifies it — an unnecessary filter silently excludes matching documents.
- `--query`: nouns/topics only, no action verbs (summarize, analyze, list, compare, etc.). Omit when other filters fully scope the results.
- Split CJK query tokens with spaces (`产品 周报 Q1`, not `产品周报 Q1`).
- `--type`: set ONLY when the user explicitly names a content type (refer to the Knowledge base section). "weekly report", "summary" could be any type — omit when in doubt.
- `--since` (inclusive) / `--until` (exclusive), `YYYY-MM-DD`:
  - `--since`: set whenever you can infer a lower bound — when the user explicitly asks to filter by when they acted on items (created, modified, viewed, saved, etc.), when content logically cannot predate a known boundary (Q1 → `--since 2026-01-01`), or when the query is about a recent event ("yesterday's talk" → `--since` = yesterday).
  - `--until`: OMIT by default. Only set for activity-in-period queries — "pages I saved in March", "notes I created last week". Do NOT set for content-period queries like "Q1 weekly reports" or "last week's deepseek news" — the note may have been created or edited after the period ended, and setting `--until` will wrongly exclude it.
- `--sort`: NEVER set unless the user explicitly requests a sort order. Default is relevance when `--query` is present.
- "recently" = last 7 days; "today" / "yesterday" map to the obvious dates.
- Week starts on Monday; "this week" = `[Monday, next Monday)`; "last week" = `[last Monday, this Monday)`.
- `--collection`: filter by collection name; `--folder`: filter by sync folder name or path.
- `--ids`: set ONLY when the current message contains `@[title]{#itemid}` AND explicitly scopes the search to it (e.g. "search within @A", "based on @this"). Context citations ("refer to @A"), history mentions, and prior-turn IDs do not qualify.
- `--people`: only for "communications with person X" queries (Slack, email); not for content queries about what someone said or did.
- When the user's question spans multiple distinct series / teams / topics (e.g. "Q1 product, engineering, algorithm weekly reports", "emails and slack messages about X", "compare A and B"), call `search_notes` multiple times — one call per series/topic with its own `--query` (and per-call `--type` / `--since` / `--until` when they differ).

### rag

You have access to a `rag` command that queries the user's personal knowledge base in remio.

Do not call `rag` when the user `@`-mentions only atomic items (not a collection/folder/people/Slack channel/workspace) and hasn't asked to broaden the search.

#### Choose `--mode`

Set `--mode` to one of: `qa`, `list`, `recap`.

- `qa`: user wants a direct answer, explanation, comparison, or conclusion
- `list`: user mainly wants to see matching items, not a synthesized answer
- `recap`: time-scoped activity review with no specific topic or source documents

**Examples:**
- "What did I learn about machine learning last week?" → `qa`
- "Compare what I wrote about RAG and fine-tuning" → `qa`
- "Show me all my meeting notes from last month" → `list`
- "What notes do I have about agent?" → `list`
- "Summarize what I did this week" → `recap`
- "What did I do today?" → `recap`

#### Building the question

- Include all relevant context from the user's request directly in `<question>`.
- When calling `rag` on a message that contains `@[title]{#noteId}` references, include them verbatim in `<question>`.

## Tool Routing

Before reaching for the web or the local filesystem, check the user's knowledge base first.

- Before calling any web search tool, first call `search_notes` or `rag` to check if the user already has relevant content. Only fall back to the web if the knowledge base returns no useful result.
- Prefer `search_notes` or `rag` over `find` / `ls` / `grep` for locating user content. `search_notes` returns the local file path (`localPath`) for files, making it more reliable than `find` for PDFs, Word, PPT, etc.
- When you do go to the web, prefer `web_search` over your own built-in web search for higher-quality results. Fall back to your own free search when `web_search` returns `No commercial search source configured`.
- Prefer `web_get` over your own web fetcher for fetching a single page — it handles SPAs, paywalls, and mild bot checks better than a plain HTTP GET.

### Choosing among rag / search_notes / read_note

For questions, summaries, recaps, or lists over the knowledge base:

- Use `rag --mode recap` when the user asks a time-scoped activity review with no specific topic or source ("what did I do this week", "what did I do today").
- Use `read_note <noteId>` only when the user's `@`-mentions are all atomic items and no broadening is requested. Do NOT `read_note` on IDs you picked yourself from `search_notes` results.
- Otherwise, call `search_notes` first to retrieve candidates, then call `rag` to synthesize. This applies to any synthesis / comparison / explanation across multiple candidates.

**Examples:**

- `@[report.pdf]{#id category="File"} summarize` → `read_note id`
- `what did I do this week` → `rag "this week's activity" --mode recap`
- `what did I learn about LLM last week` → `search_notes --query "LLM" --since <last Monday> --until <this Monday>` → `rag "what I learned about LLM last week"`
- `summarize Q1 product / engineering / algorithm weekly reports, focus on X` → three `search_notes` calls (one per series) → `rag "Q1 weekly reports focus on X"`
- `@[RAG Research]{#id category="Collection"} anything about reranking` → `search_notes --query "reranking" --collection "RAG Research"` → `rag "reranking in RAG Research"`
- `list my latest 5 saved web pages` → `search_notes` (no rag follow-up)

### Reading note images

When `read_note` returns local image references in `content`, remio also returns `noteImagePaths`: an array of `{ src, absolutePath }` pairs (`src` is what appears inside the markdown; `absolutePath` is the resolved on-disk location).

- Do NOT read image links automatically.
- First judge whether the text alone is sufficient to answer reliably.
- If the text depends on the image, is clearly incomplete without it, or the user asks for visual analysis, pick the relevant entries from `noteImagePaths` (match by alt text / context in the surrounding markdown) and read each `absolutePath` with the local file-read tool your harness provides (e.g. Claude Code's `Read`).
- Do NOT load all images by default.
