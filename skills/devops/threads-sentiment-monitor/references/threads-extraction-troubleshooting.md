# Threads Data Extraction Troubleshooting

## Common Issues and Solutions

### 1. Empty Results Despite Visible Posts
**Symptom**: The search results page shows posts containing your keywords, but your extraction script returns empty.

**Possible Causes**:
- Content not fully loaded due to infinite scroll
- Timestamp format not parsed correctly
- Post link extraction targeting wrong elements

**Solutions**:
- **Wait for content**: After scrolling, wait 2-3 seconds for new content to load before extracting.
- **Multiple scrolls**: Scroll down 3-5 times to ensure sufficient posts are loaded.
- **Check timestamp format**: Observed format is DD/MM/YYYY (day/month/year). Do not confuse with MM/DD/YYYY.
- **Use multiple selector strategies**:
  - Try finding posts by `[role="region"][tabindex]`
  - Alternatively, find text nodes containing keywords and traverse up to the post container
  - Extract time from `time` elements within the post container
  - Extract post link from anchors (`a`) that are not to Instagram/Facebook/API

### 2. Difficulty Extracting Post Links
**Symptom**: Unable to get the direct URL to the Threads post.

**Solutions**:
- Look for links near the timestamp that contain the username (e.g., `/@username`)
- Avoid links that contain `/api/`, `instagram.com`, or `facebook.com`
- The post link is often the same as the user profile link in the post header

### 3. Timestamp Parsing Errors
**Symptom**: Incorrectly parsing relative times or absolute dates.

**Solutions**:
- **Relative times**: 
  - "Xh ago" → subtract X hours from current time
  - "X days ago" → subtract X days from current time
  - "Yesterday" → subtract 1 day
- **Absolute dates**: Observed as DD/MM/YYYY. Split by '/' and rearrange to YYYY-MM-DD.
- **Timezone**: All times are in the user's local time (likely Hong Kong, UTC+8). Use this for comparison.

### 4. Login Flow Complications
**Symptom**: After entering credentials, redirected to Instagram login or see a "Continue" button.

**Solutions**:
- After submitting Threads credentials, you may see an Instagram authentication prompt.
- Click the "Continue with Instagram" button (or similar).
- If prompted, enter your Instagram credentials (same as Threads if linked).
- Look for a "Save login info?" prompt and click "Not now" to avoid saving.

### 5. Dynamic Content Changes
**Symptom**: Selectors that worked initially stop working after some time.

**Solutions**:
- Threads frequently updates its DOM structure.
- Use more generic selectors (e.g., by text content) and traverse the DOM.
- Consider using alternative extraction methods like finding all text with keywords and then navigating to parent post containers.

## Debugging Steps

1. **Verify Login**: After login, check if you see your profile picture and the "New thread" button.
2. **Check Search Results**: After searching, look for the search bar showing your keyword and the "Recent" tab.
3. **Scroll and Wait**: Scroll down 3 times, waiting 2 seconds after each scroll.
4. **Snapshot Insight**: Use `browser_snapshot` to see if posts are present in the accessibility tree.
5. **Console Test**: Use `browser_console` to test simple selectors like `document.querySelectorAll('time').length`.
6. **Extract Sample**: Try to extract one post's timestamp, content, and link manually to verify your logic.

## Example Working Selector (from observed DOM)
```javascript
// Find all post containers
const containers = document.querySelectorAll('[role="region"][tabindex]');
// Filter for those containing your keyword
const posts = Array.from(containers).filter(c => 
  c.textContent && (c.textContent.includes('HKTVmall') || c.textContent.includes('HKTV'))
);
// For each post, extract time, content, and link
posts.forEach(post => {
  const timeEl = post.querySelector('time');
  const timeStr = timeEl ? (timeEl.getAttribute('title') || timeEl.textContent) : '';
  // ... parse timeStr ...
  const links = Array.from(post.querySelectorAll('a'));
  let postLink = null;
  for (const link of links) {
    const href = link.getAttribute('href');
    if (href && href.startsWith('/') && !href.includes('/api/') && !href.includes('instagram.com') && !href.includes('facebook.com')) {
      postLink = href;
      break;
    }
  }
  // ... use postLink ...
});
```