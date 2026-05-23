---
name: job-search
description: Structured approach to finding job opportunities while overcoming common obstacles like bot detection on job sites.
---

# Job Search Skill

## Trigger Conditions
- User wants to find new job opportunities
- User is looking for roles in specific fields (e.g., AI Product Manager)
- User wants to search job boards like JobsDB, LinkedIn, etc.
- User needs help with job search strategy or workflow

## Overview
This skill provides a structured approach to searching for jobs while dealing with common obstacles like bot detection on job sites and search engines. It emphasizes using search engines effectively and focusing on delivering direct results to the user.

## Workflow
1. **Clarify requirements**: Ask for location preferences, remote options, relocation willingness, seniority level, and specific keywords beyond the initial query.
2. **Use search engines strategically**: Instead of relying solely on job site search (which often has bot detection), use search engines with site-specific operators:
   - `site:hk.jobsdb.com "AI Product Manager" Hong Kong`
   - `site:linkedin.com/jobs "AI Product Manager" remote`
   - `site:indeed.com "Machine Learning Product Manager" Tokyo`
3. **Check multiple sources**: Search across different job boards and company career pages directly when possible.
4. **Filter and verify**: Look for recent postings (check dates), verify legitimacy, and note application deadlines.
5. **Present results clearly**: Provide a concise list of opportunities with key details (title, company, location, link, date posted) rather than excessive explanation.
6. **Offer follow-up**: Suggest setting up job alerts, refining searches, or preparing application materials.

## Pitfalls and Solutions
- **Bot detection (Cloudflare, etc.)**: Major job sites like JobsDB and LinkedIn often show security challenges (Cloudflare, etc.) to automated tools, making direct scraping difficult.
  - Solution: Use search engines (Google, DuckDuckGo, Bing) with site: operators to bypass direct site scraping:
    - `site:hk.jobsdb.com "AI Product Manager" Hong Kong`
    - `site:linkedin.com/jobs "AI Product Manager" remote`
    - `site:indeed.com "Machine Learning Product Manager" Tokyo`
  - Alternative approaches: 
    - Check if sites offer RSS feeds for job searches
    - Look for company career pages directly (often less bot-protected)
    - Use job aggregator sites that may have different protection levels

- **Search engine bot protection**: When using search engines heavily in automated fashion (e.g., many rapid site: searches), you may encounter bot challenges from the search engines themselves (e.g., DuckDuckGo's "Unfortunately, bots use DuckDuckGo too" challenge, Bing Cloudflare, or Google CAPTCHA).
  - Solution: 
    - Slow down your search rate (wait a few seconds between searches)
    - Solve the challenge manually when it appears, then continue
    - Consider using different search engines (Google, DuckDuckGo, Bing) in rotation
    - Use text-only proxies (e.g., r.jina.ai, textise dot iitty) to fetch raw HTML without JavaScript challenges
    - For critical searches, perform them manually in a regular browser

- **Outdated postings**: Search results may include old job listings or cached pages.
  - Solution: 
    - Look for date indicators in search result snippets
    - Prioritize results from the past week/month
    - Always verify the actual posting date on the job site before investing time
    - Consider sorting by date when the job site allows it

- **Too many/few results**: Search queries may be too broad or too specific, especially with site: operators.
  - Solution: 
    - Iterate on keywords (try variations like "Artificial Intelligence Product Manager", "AI PM", "ML Product Manager", "Generative AI Product Manager")
    - Use location flexibility: try broader regions (e.g., "Asia-Pacific") then narrow
    - For too few results, remove location filter initially then add back
    - For too many results, add company names, specific technologies, or seniority terms

## User Preferences (Learned)
- Prefer direct listings of opportunities over verbose explanations
- Open to multiple locations (e.g., Hong Kong, remote, Tokyo)
- Interested in specific company types (e.g., Notion-like, IDEO-type firms)
- Value efficiency in presenting search results

## Best Practices
- Start with broad searches, then refine based on results
- Keep track of searched terms and sources to avoid duplication
- Consider setting up automated alerts for recurring searches
- When possible, check company career pages directly for the most up-to-date listings
- Network on professional platforms (like LinkedIn) in addition to formal job applications

## Related Skills
- For tracking applications: Consider using productivity skills like notion or airtable
- For preparing materials: copywriting or email-sequence skills may be helpful
- For researching companies: openclaw-imports skills like competitor-alternatives or content-strategy

## References
- See `references/jobsdb-linkedin-bot-detection.md` for detailed notes on bot detection patterns and workarounds observed during this session.
- See `references/search-engine-bot-protection.md` for observations on search engine bot protection challenges and mitigation strategies.
- See `references/bing-duckduckgo-bot-challenges-2026-05-16.md` for session-specific notes from 2026-05-16 detailing encountered bot detection challenges on Bing, DuckDuckGo, and Google, along with demonstrated workarounds.
- See `references/job-search-session-2026-05-16.md` for session-specific notes from 2026-05-16 detailing encountered bot detection challenges and demonstrated workarounds.