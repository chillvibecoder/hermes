---\ntitle: Threads Sentiment Monitor for HKTVmall/HKTV
name: threads-sentiment-monitor
description: Automated workflow to monitor Threads for HKTVmall/HKTV posts, analyze sentiment, and update Google Sheet. Includes Executor, Evaluator, and Summarizer roles.
version: 1.0.0
---

# Threads Sentiment Monitor for HKTVmall/HKTV

This skill automates monitoring Threads for posts about HKTVmall and HKTV, performs sentiment analysis, and updates a Google Sheet with results.

## Roles & Responsibilities

### 【Executor】 - Actual Task Execution
1. **Login to Threads**
   - Navigate to threads.net
   - Input login ID and password (provided via environment variables or secure storage)
   - Handle any 2FA if required

2. **Search for Keywords**
   - Search for: "HKTVmall" and "HKTV" (separate searches or combined)
   - Sort results by most recent (critical for recency filtering)
   - Scroll to load sufficient posts, then **filter strictly by timestamp** to only include posts from the last 24 hours
   - **Recency filtering process**:
     - Extract timestamp from each post (look for time elements or text like "2h ago", "3 days ago", "Yesterday", or DD/MM/YYYY format)
     - Convert relative times to absolute dates/times using current time in Hong Kong timezone (UTC+8)
     - Only keep posts where timestamp is within last 24 hours
     - Discard any posts older than 24 hours regardless of content
   - If insufficient recent posts after filtering, note this in results rather than expanding time window
   - **IMPORTANT**: Verify post date extraction - if a post shows "24/04/2026", this is DD/MM/YYYY format (24 April 2026), not MM/DD/YYYY

### Filter Posts
   - Keep only posts highly relevant to keywords (must contain HKTVmall or HKTV)
   - **Enhanced sentiment detection** - look for these patterns:
     - **Positive indicators** (exact matches OR natural language):
       - Exact: 正評, 讚賞, 表揚, 價錢平, 性價比高, 快速, 好用, 推薦, 值得買
       - Natural language: 感謝, 多謝, 謝謝, 讚, 好, 喜歡, 讚讚, 棒, 讚爆, 真係好, 不錯, 不賴, 性價比好, CP值高, 物超所值
       - Emojis: 👍, 😊, 😄, 🙏, 💯, ✨, ⭐ (when combined with positive context)
       - Cantonese positive: 真係得, 好緊要, 有用, 方便, 好評, 推介, 唔該, 多謝, 讚爆, 好用, 性價比響
     - **Negative indicators** (exact matches OR natural language):
       - Exact: 投訴, 差評, 問題, 不滿, 失望, 價錢貴, 性價比低, 壞, 不推薦
       - Natural language: 失望, 生氣, 罵, 差, 唔好, 唔值得, 浪費時間, 等好耐, 啲閪時間, 啲撚on9 (Cantonese: very annoying), 無言, 失望透底
       - Emojis: 😠, 😡, 😞, 😔, 👎, 💩 (when combined with negative context)
       - Cantonese negative: 好撚, 無講, 垃圾, 爛, 驚呀, 塞爆, 陣亡, 求勸退, 屎, 搞到, 夾埋, 洗左, 唔到, 投降, 陣亡
   - Remove duplicates and spam
   - **Important**: If a post contains both positive and negative indicators, weigh the overall sentiment based on context and tone
   - **Tip**: For Cantonese posts, pay attention to particles like 嘅, 咗, 啦, 喇, 先, 嘛 which can indicate sentiment when combined with other words

4. **Update Google Sheet**
   - Open target Google Sheet (URL provided via config)
   - Append new rows with format:
     - Search Date (today's date in YYYY-MM-DD)
     - Post Date (extracted from post timestamp)
     - Sentiment: 「正面」 or 「負面」
     - Post Link (direct URL to the Threads post)
   - Ensure no duplicate entries based on post link

### 【Evaluator】 - Strict Review of Executor's Results
1. **Google Sheet Format Check**
   - Verify columns: Search Date | Post Date | Sentiment | Post Link
   - Check date formats are consistent (YYYY-MM-DD)
   - Ensure sentiment values are exactly 「正面」 or 「負面」
   - Confirm all post links are valid Threads URLs

2. **Sentiment Judgment Accuracy**
   - Random sample 20% of flagged posts
   - Manually verify sentiment classification matches content
   - Check for false positives/negatives

3. **Keyword Relevance Verification**
   - Ensure all posts contain clear relevance to HKTVmall or HKTV
   - Flag and report any off-topic posts for removal

4. **Issue Reporting & Correction Request**
   - If any issues found, clearly specify:
     - Which rows have problems
     - What the problem is (format, sentiment, relevance)
     - Required correction
   - Demand Executor make immediate fixes

### Summarizer Results Summary
When reporting results, the Summarizer should include:
- Count of positive posts found
- Count of negative posts found  
- Total new posts attempted to be added to sheet
- Google Sheet update status (success/failed with reason)
- If zero posts found due to strict filtering, note this explicitly and suggest reviewing sentiment indicators, checking credentials, or improving timestamp parsing
- Any unusual patterns observed (e.g., many posts but none matching sentiment criteria)
- Suggested improvements for next run based on actual results

### 【Summarizer】 - Results Summary
1. **Quantitative Results**
   - Count of positive posts found
   - Count of negative posts found
   - Total new posts attempted to be added to sheet

2. **Google Sheet Update Status**
   - Confirm successful append of X new rows
   - Note any failed attempts with reason (see references/google-sheets-setup.md for troubleshooting)

3. **Quality Notes**
   - Any unusual patterns observed (e.g., many posts found but zero matching sentiment criteria)
   - Suggested improvements for next run based on actual results
   - Issues that required manual intervention

## Setup Instructions

### Prerequisites
1. **Threads Account**
   - Valid Threads login credentials
   - Consider using a dedicated account for automation

2. **Google Sheet**
   - Create a sheet with headers: Search Date, Post Date, Sentiment, Post Link
   - Share with service account OR make accessible via API
   - Note the Sheet ID from the URL
   - See `references/google-sheets-setup.md`, `references/google-sheets-troubleshooting.md`, and `references/google-sheets-credentials-troubleshooting.md` for detailed setup and troubleshooting

3. **Environment Variables**
   Set these in your Hermes config or cron job environment:
   - `THREADS_USERNAME`: Your Threads login ID/email
   - `THREADS_PASSWORD`: Your Threads password
   - `GOOGLE_SHEETS_CREDENTIALS`: Path to service account JSON key
   - `TARGET_SHEET_ID`: The Google Sheet ID to update
   - `SEARCH_KEYWORDS`: Comma-separated list (default: "HKTVmall,HKTV")

### Tool Requirements
- Browser automation capabilities
- Google Sheets API access
- Secure credential storage
- See `references/credential-handling.md` for details on configuring credentials for cron jobs
- See `references/google-sheets-setup.md` for Google Sheets API setup and troubleshooting
- See `references/threads-extraction-troubleshooting.md` for troubleshooting Threads data extraction issues
- See `references/credential-handling.md` for details on configuring credentials for cron jobs
- See `references/google-sheets-credentials-troubleshooting.md` for troubleshooting credential issues (e.g., Firebase vs service account confusion)

## Cron Job Configuration

To schedule this job:

```bash
hermes cronjob create \
  --name "threads-sentiment-monitor" \
  --prompt "Execute the threads-sentiment-monitor skill: Login to Threads, search for HKTVmall/HKTV, analyze sentiment, update Google Sheet" \
  --schedule "0 */2 * * *" \
  --skills threads-sentiment-monitor \
  --deliver telegram \
  --env THREADS_USERNAME="your_username" \
  --env THREADS_PASSWORD="your_password" \
  --env GOOGLE_SHEETS_CREDENTIALS="~/.hermes/credentials/google-sheets.json" \
  --env TARGET_SHEET_ID="your_sheet_id_here" \
  --workdir "/Users/ochanomizu/.hermes"
```

**Important Notes on Credentials:**
- Hermes uses a protected credential store at `~/.hermes/.env` that cannot be read directly for security reasons
- When setting up cron jobs, use the `--env` flag with `hermes cron create` or `hermes cron edit` to inject environment variables
- The system securely injects these variables into the job's environment at runtime
- Never attempt to read `~/.hermes/.env` directly - use the provided tools instead

### Implementation Notes

### Browser Automation Steps
1. Navigate to https://threads.net
2. Wait for login form, fill credentials
3. Submit and wait for feed to load
4. Handle any "Save login info?" prompt by clicking "Not now" or "Save info" as preferred
5. **Instagram Authentication**: After submitting credentials, you may encounter an Instagram authentication prompt. Click the "Continue with Instagram" button to proceed. If prompted, enter your Instagram credentials (which may be the same as your Threads login). This step is required before accessing the Threads feed.
6. Use search bar for each keyword
7. Sort by "Latest" (look for sorting options - may appear as "Most Recent" or similar)
8. Scroll to load posts from last 24h (may require multiple scrolls)
9. Extract post elements: timestamp, content, link
   - Posts are typically in regions with role="region" and tabindex
   - **Timestamp format observed**: Dates may appear in DD/MM/YYYY format (e.g., "24/04/2026") or as relative times like "2h ago", "3 days ago", "1d", "X hours ago", etc.
   - **Post link**: Look for links that contain the username (e.g., links to "/@username") - these are often found near the timestamp
   - **Content**: Text content is usually in divs with dir="auto" within the post container
10. Apply sentiment filters
11. Deduplicate by post link

### Handling Dynamic Content
- Threads uses infinite scroll; scroll down multiple times to load more posts
- After each scroll, wait briefly for content to load (2-3 seconds)
- Some search results may show profiles first; look for the "Recent" or "Top" tabs to filter to posts only
- **Post timestamps**: May be in various formats:
  - Absolute dates: DD/MM/YYYY (e.g., "24/04/2026") 
  - Relative times: 
    - "Xh ago", "X hours ago" (e.g., "2h ago", "3 hours ago")
    - "Xd", "X days ago" (e.g., "1d", "2 days ago") 
    - "Yesterday", "昨天"
    - "今天" (today)
  - Convert all to absolute dates for filtering
- To filter by recency, parse timestamps and compare to current time - only keep posts from last 24 hours
- If using relative times, convert: 
  - "Xh ago" or "Xh" = subtract X hours from now
  - "X days ago" or "Xd" = subtract X days from now
  - "Yesterday" or "昨天" = subtract 1 day from now
  - "今天" = today's date
- **Important**: After parsing, verify the extracted timestamp looks reasonable (e.g., not in the future, not too far in past) before applying filters

### Selector Tips for Data Extraction
- **Post container**: elements with role="region"[tabindex]
- **Timestamp**: time elements within post container OR text nodes that look like dates/times
- **Post link**: Look for links that are near the timestamp - often these are profile links like "/@username"
- **Content**: divs with dir="auto" within post container (may be multiple, combine text)
- **Alternative extraction approach**: 
  - Find all text nodes containing your keywords (HKTVmall, HKTV)
  - For each match, traverse up to find the nearest ancestor with role="region" and tabindex
  - From that ancestor, extract timestamp, content, and post link
- When using browser_console for extraction, test selectors carefully as DOM structure may change
### Google Sheet Update
- Use gws CLI or Google Sheets API via Python
- Append rows with current date as Search Date (YYYY-MM-DD format)
- Extract Post Date from Threads timestamp and convert to YYYY-MM-DD format:
  - For DD/MM/YYYY: rearrange to YYYY-MM-DD
  - For relative times: calculate the date and format as YYYY-MM-DD
- Include full post link for verification

### Important Observations from Practice
- The search results page shows a "Log in for more threads about this topic" message when not logged in - ensure login is complete before searching
- After login, the Threads interface may load different content - be prepared for dynamic loading
- Some posts may contain the keyword in usernames or profile names, not just post content - verify relevance by checking the actual post text
- Date format in observed posts was DD/MM/YYYY (day/month/year), not MM/DD/YYYY
- **Login Flow**: After submitting Threads credentials, you may encounter an Instagram authentication prompt. Click the "Continue with Instagram" button to proceed. If prompted, enter your Instagram credentials (which may be the same as your Threads login).
- **Content Loading**: Threads uses infinite scroll; scroll down multiple times and wait 2-3 seconds after each scroll to load more posts.
- **Timestamp Format**: Observed formats in search results include DD/MM/YYYY (e.g., "24/04/2026"), relative times like "Xh ago", "X hours ago", "Xd", "X days ago".
- If extraction returns empty results, consult references/threads-extraction-troubleshooting.md for debugging steps

## Error Handling
- Login failures: Retry 2x then alert
- Search blocking: Wait 5min between attempts
- **Google Sheet permission errors (403):**
  - **This indicates the service account does not have access to the Google Sheet**
  - Verify service account email is added as **Editor** to the Google Sheet (not just Viewer)
  - Ensure Google Sheets API is enabled in Google Cloud Console for the project
  - Check that the service account has proper scope (spreadsheets)
  - See `references/google-sheets-setup.md` for detailed troubleshooting
  - See `references/google-sheets-credentials-troubleshooting.md` for Firebase vs service account issues
- **Threads data extraction issues:**
  - If getting empty results or difficulty extracting posts, see `references/threads-extraction-troubleshooting.md`
  - Common issues: waiting for content to load, handling timestamp formats (DD/MM/YYYY observed, also Xd, Xh ago formats), extracting post links
  - Recommendation: Add wait times after scrolling, try multiple selector strategies
- Sheet update failures: Queue for retry
- Rate limiting: Respect Threads' request limits
- Element not found: Wait for dynamic content to load, verify selectors

## Safety & Ethics
- Use only for monitoring public posts
- Do not engage or interact with users
- Respect privacy: only collect public post data
- Store credentials securely
- Consider adding delay between actions to appear human-like

## Verification Steps
After each run, the Summarizer should:
1. Check sheet for new entries
2. Validate sentiment against sample posts (check both auto-classification and manual review)
3. Confirm no duplicate links
4. Report counts and any anomalies
5. If Google Sheet access failed, verify permissions using the troubleshooting guide in references/google-sheets-setup.md or references/google-sheets-credentials-troubleshooting.md
6. If Threads data extraction failed (no posts found despite posts being visible), consult references/threads-extraction-troubleshooting.md for debugging steps

## Customization
To monitor different keywords:
- Update `SEARCH_KEYWORDS` environment variable
- Adjust sentiment keyword lists as needed
- Modify search logic in Executor steps

---