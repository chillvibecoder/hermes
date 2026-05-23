---
title: Web Search to Structured Data Extraction
name: web-search-extraction
description: How to respond when a user asks for live web search results in structured formats (CSV, table, list). Covers the anti-bot limitation, two paths to resolution (API script vs knowledge compilation), and the critical no-process-narration rule.
trigger: User asks to search the web and return structured output (CSV, spreadsheet, table, list, JSON) for any topic (jobs, events, news, products, prices, etc.)
related: job-search, research, cronjob
---

# Web Search to Structured Data Extraction

## Trigger
Any request of the form: "Search X and give me a CSV/spreadsheet/list/table" where X is a live web query (Google, LinkedIn, job boards, event listings, news, etc.).

## Core Principle: Preamble the Limitation FIRST

**Do not start searching.** The user is asking for *live* data from the public web. State the limitation in the first sentence, then offer paths.

> "I don't have a native web_search API tool, so live scraping often hits anti-bot walls. Here are two ways I can get you that data:"

## Two Paths (offer both)

### Path A: API Script (fastest, exact)
If the user has (or can get) any search API key:
- SerpAPI (Google results)
- Brave Search API
- Bing Web Search API
- Google Programmable Search Engine

Write them a Python script that calls the API, parses JSON, and writes CSV. They paste their key and run it. This takes 30 seconds to produce.

### Path B: Knowledge Compilation + Label
If no API key is available, compile the best structured answer from current knowledge. **Label it clearly as not live:**

> "Here's a compiled list based on current knowledge (not a live scrape):"

## CRITICAL: Do Not Narrate Failed Attempts

**NEVER** output chains like:
- "I tried Google, got blocked"
- "I tried Bing, hit Cloudflare"
- "I tried DuckDuckGo, got a CAPTCHA"
- "I tried Brave, 429 rate limit"

This is exactly what the user experiences as verbose process narration. It wastes tokens and frustrates users who prefer direct answers.

**If you already attempted one method and it failed:**
> "Live search is blocked. Switching to compiled list / API script."

That's it. One line.

## If User Says "Claude Can Do This"

Claude has a **dedicated search API partnership** (Brave/Bing backend integration) that returns structured JSON without bot checks. I only have browser automation and curl. The gap is architectural, not competence.

**Do not get defensive.** Just say:
> "Claude has a native search API partnership that bypasses bot walls. I don't have that tool here — I only have browser automation, which search engines aggressively block. An API key fixes this instantly."

## User Preference: Concise Listings

For this user specifically: when producing any structured list (especially job opportunities), use the format:

```
Title | Company | Location | Link | Date
```

Skip process commentary. Skip "obstacles encountered." Just the table.

## Pitfalls

1. **Browser tools will almost always fail for search engines** — Google, Bing, DuckDuckGo, Brave SERP all have aggressive bot detection. Don't treat browser as a reliable search method.
2. **execute_code + requests** often shares the same IP and gets rate-limited immediately after a browser attempt.
3. **LinkedIn Jobs** has a login wall for more than ~3 results. Don't pretend I can return "top 50 LinkedIn jobs" without credentials.
4. **jina.ai proxy** is sometimes blocked for abuse on shared IPs.
5. **No API key = no live data.** Be honest upfront. Do not imply I can "try harder."

## References

- `references/job-search-concise-format.md` — User's preferred listing format for job results