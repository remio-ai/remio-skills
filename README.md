# remio skills

Agent skills powered by [remio](https://remio.ai/) — read any document, transcribe audio & video, run high-quality web search, and recall your own knowledge base. Built for Claude Code and other agents that support the [Agent Skills](https://agentskills.io/) standard.

## Skills

| Skill | What it does |
| --- | --- |
| **read-any-document** | Read and extract text from any local PDF, Word, PowerPoint, Excel, or CSV file as clean markdown. |
| **transcribe-audio-video** | Turn any local audio or video file — meeting recordings, voice memos, interviews, lectures — into clean text. |
| **search-scrape-pro** | High-quality web search from commercial sources, plus clean extraction of any web page (SPAs, paywalled, JS-rendered) as markdown. |
| **recall-anything** | Search and ask questions over your own captured knowledge: notes, web pages, PDFs, meetings, emails, and Slack — with citations back to the source. |

## Install

Install all skills with the [Skills CLI](https://skills.sh/):

```
npx skills add remio-ai/remio-skills
```

Or install a single skill:

```
npx skills add remio-ai/remio-skills@read-any-document
```

## Requires remio

These skills run on top of **remio**, a local app that does the heavy lifting on your own machine:

- **Deep document parsing.** A layout-aware model reads multi-column papers, dense slide decks, and tables as clean structured text — not the unreadable attachment most tools leave you with.
- **Fast local transcription.** Speech-to-text runs on your machine's NPU, far faster than CPU — an hour of meeting audio is transcribed in a couple of minutes.
- **Automatic capture with citations.** remio quietly indexes the web pages you read, your files, meetings, emails, and Slack, then answers your questions with citations back to the original source.
- **Local and fast.** Indexing and search run on your machine's NPU, so retrieval stays fast across a large knowledge base.

Install and open the remio desktop app, then the skills work automatically: **https://remio.ai/**

## How remio compares on document parsing

PDF parsing today splits into two camps, and remio is built to avoid both compromises:

| File | Pages | Type | anthropic-skills:pdf (pdfplumber) | **remio** | MinerU (pipeline backend) |
| --- | --- | --- | --- | --- | --- |
| Stripe invoice | 2 | text + simple table | 0.05s — 1.2K chars, plain text | **0.7s — 1.2K chars, Markdown** | 41s — 2.2K chars, Markdown + HTML tables |
| Health report | 14 | scanned (image-only) | 0.01s — **26 chars (empty)** | **9.1s — 13.3K chars, Markdown** | 99s — 22.5K chars, Markdown + HTML tables |
| DeepSeek-V4 paper | 58 | dense text + figures + tables | 2.3s — 159K chars, plain text (words glued, charts mangled) | **9.7s — 102K chars, Markdown** | 128s — 194K chars, Markdown + HTML tables |

*Three real PDFs, copied to a non-synced folder to defeat any cache. Measured on an M-series Mac.*

- **vs text-layer extractors like `pdfplumber`** — they return 26 characters from a scanned health report, glue words together (`"Mixture-of-Experts(MoE)languagemodels"`), and flatten chart axis labels into a numeric soup mid-abstract. remio always produces readable Markdown.
- **vs heavy vision pipelines like [MinerU](https://github.com/opendatalab/MinerU)** — same output quality, ~10× faster, and remio emits compact Markdown tables instead of `<table><tr><td rowspan="1" colspan="1">…</td></tr></table>` HTML that bloats LLM token costs without adding information. Parsed output is also cached by file mtime, so repeated reads return in ~40ms.

## License

[MIT](./LICENSE)
