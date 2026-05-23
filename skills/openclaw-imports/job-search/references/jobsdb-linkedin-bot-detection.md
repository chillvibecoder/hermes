# JobsDB and LinkedIn Bot Detection Notes

## Observed Behavior
- JobsDB (hk.jobsdb.com): Shows Cloudflare challenge page with "Just a moment..." title and security verification message
- LinkedIn: Presents security challenges that prevent automated browsing/searching
- Both sites actively block automated access patterns typical of scraping tools

## Recommended Workarounds
1. **Search Engine Site Search**: Use Google/DuckDuckGo/Bing with site: operators
   - Example: `site:hk.jobsdb.com "AI Product Manager" Hong Kong`
   - Example: `site:linkedin.com/jobs "AI Product Manager" remote`
   
2. **Alternative Job Boards**: Consider sites with less aggressive bot protection:
   - Indeed, Glassdoor, AngelList (for startups)
   - Tech-specific boards like Stack Overflow Jobs, GitHub Jobs
   - Local Hong Kong job sites (JobsCentral, Monster Hong Kong)

3. **Direct Company Approach**: For target companies (Notion-type, IDEO-type):
   - Check company career pages directly
   - Use LinkedIn to find recruiters/hiring managers at target companies
   - Consider networking and informational interviews

4. **Timing and Patterns**: 
   - Some sites show less aggressive protection during off-hours
   - Rotating user agents and adding delays can sometimes help (but not guaranteed)

## Verification
When using search engine results:
- Always click through to verify the job exists and is current
- Check the actual posting date on the job site
- Be wary of results that seem too good to be true or link to suspicious domains