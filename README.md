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

## License

[MIT](./LICENSE)
