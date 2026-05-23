# User Job Search Format Preference

## Context
User is seeking **AI Product Manager** job opportunities. Location: Hong Kong (primary), open to remote, willing to consider Tokyo. Interested in design-focused, innovative tech companies (e.g., Notion, IDEO culture).

## Preferred Output Format

For any job-related listing, use **concise rows** — not verbose explanations:

```
Title | Company | Location | Link | Date
```

Or as a clean CSV with those exact headers.

## What NOT to Include
- Do not narrate the search process
- Do not list "obstacles encountered" (e.g. "Google blocked me, then Bing...")
- Do not include meta-commentary about API limitations mid-list
- Do not preface with more than one sentence of context

## If Search Is Not Possible
If live data cannot be retrieved, state it in ONE sentence, then offer:
1. A script using a search API (SerpAPI, Brave, Bing)
2. A compiled list labeled as "based on current knowledge, not live"

No process narration. No retry chains.
