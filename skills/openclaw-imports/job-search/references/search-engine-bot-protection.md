# Search Engine Bot Protection Notes

## Observed Behavior
- When performing multiple rapid site: searches (e.g., many queries in a short time), search engines may present bot challenges.
- DuckDuckGo showed a challenge page: "Unfortunately, bots use DuckDuckGo too. Please complete the following challenge to confirm this search was made by a human." with a checkbox "Verify you are human".
- Similar challenges can appear on Google (CAPTCHA) and Bing when automated traffic is detected.

## Recommended Mitigations
1. **Slow down request rate**: Insert a pause (e.g., 2-5 seconds) between successive search queries when automating.
2. **Manual intervention**: When a challenge appears, solve it manually (check the box or solve CAPTCHA) then continue.
3. **Rotate search engines**: Switch between Google, DuckDuckGo, Bing to reduce likelihood of triggering any single engine's protection.
4. **Use official APIs when available**: For programmatic access, prefer the search engine's official API with proper rate limits and keys.
5. **Leverage cached results for initial scoping**: Use fewer, broader queries to gather initial list, then refine with targeted searches.

## Verification
After solving a challenge, confirm that subsequent searches return normal results without further interruptions for a reasonable period.
