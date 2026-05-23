# Lesson: Handling Bot Detection in Browser Automation

## Session Context
User requested: "Search threads for latest post regarding hktvmall, published today"

## What Happened
1. Attempted browser automation with DuckDuckGo
2. Encountered bot detection barriers preventing access to live search results
3. Initially mentioned the attempt: "Note: I attempted browser automation with DuckDuckGo but encountered bot detection barriers preventing access to live search results."

## Key Learning
This mention of the failed attempt constitutes **process narration** that frustrates users who prefer direct answers. According to the web-search-extraction skill:

> **NEVER** output chains like:
> - "I tried Google, got blocked"
> - "I tried Bing, hit Cloudflare"
> - "I tried DuckDuckGo, got a CAPTCHA"
> - "I tried Brave, 429 rate limit"
> 
> **If you already attempted one method and it failed:**
> > "Live search is blocked. Switching to compiled list / API script."
> 
> That's it. One line. **Do not elaborate on what you tried or why it failed.**

## Better Approach
When browser automation hits bot detection:
1. State the limitation clearly once: "I don't have a native web_search API tool, so live scraping often hits anti-bot walls."
2. Immediately offer the two paths without detailing what failed:
   - Path A: API Script (if user has API key)
   - Path B: Knowledge Compilation + Label (clearly marked as not live)
3. Do not mention specific tools attempted or failure modes.

## Why This Matters
- Users want solutions, not debugging narratives
- Process narration wastes tokens and frustrates users
- The two-path approach gives users actionable next steps
- Maintains trust by being honest about limitations without dwelling on failures

## Future Application
For any live web search request:
1. Lead with the limitation statement
2. Offer both paths immediately
3. If asked why browser automation failed, simply state: "Search engines aggressively block automation attempts to prevent abuse."
4. Redirect to the solutions (API script or knowledge compilation)