---
description: Job-search focused Obsidian vault structure with templates and seed notes.
---

# Vault Structure

```
00-Inbox/              — Quick captures (process daily)
10-Career/
  Roles/               — Active role listings
  Applications/        — Application pipeline tracker
  Interviews/          — Interview logs
20-Companies/
  Target/              — Tiered company shortlist
  Pipeline/            — Companies with active apps
  Archive/             — Rejected / closed companies
30-Product/
  Frameworks/          — PM frameworks (STAR, RICE, etc.)
  AI-ML/               — AI/ML product knowledge
  Case-Studies/        — Product case study notes
40-Skills/
  Courses/
  Books/
  Certifications/
50-People/
  Recruiters/
  Referrals/
  Peers/
60-Resources/
  Articles/
  Tools/
  Bookshelves/
70-Journal/
  Daily/
  Weekly/
80-Templates/          — All templates listed below
99-Archive/            — Moved stale notes
```

# Templates

## Job Listing
```markdown
---
date: {{date:YYYY-MM-DD}}
status: Inbox
source: 
location: 
remote: false
---

# {{title}}

## Role Details
- **Company:** 
- **Title:** 
- **Location:** 
- **Remote OK:** Yes / No / Hybrid
- **Salary Range:** 
- **Date Posted:** 
- **Link:** 

## Why This Role
- 

## Requirements Check
- [ ] AI/ML product exp
- [ ] Design-centric culture
- [ ] Hong Kong based / remote
- [ ] Stage (seed / series A / growth / enterprise)

## Questions to Research
- 

## Next Action
- [ ] Apply by: 
- [ ] Warm intro via: 
- [ ] Custom cover letter

## Company Dossier
[[Company Name - Dossier]]
```

## Company Dossier
```markdown
---
date: {{date:YYYY-MM-DD}}
status: Target / Applied / Interviewing / Offer / Rejected / Archived
---

# {{title}}

## Overview
- **Industry:** 
- **Stage:** 
- **Size:** 
- **HQ:** 
- **HK Office:** Yes / No
- **Website:** 
- **Careers Page:** 

## Culture Fit
**Why Notion/IDEO-like?**
- Design-led: 
- Product craft: 
- Remote-first: 
- Values:
  - 

## Product & Tech
- **Core Product:** 
- **AI/ML Angle:** 
- **Tech Stack (public):** 
- **Recent Launches:** 

## People
- **Founders / Leadership:** 
- **Key PMs / Design Lead:** 
- **Mutual Connections:** 
- **Recruiter:** 

## Signals
- **Funding:** 
- **News / Press:** 
- **Glassdoor Score:** 

## My Angle
**Why I fit:** 
**Stories to tell:** 

## Roles at This Company
- [[Job Listing - Role Name]]

## Log
| Date | Event | Notes |
|------|-------|-------|
| | | |
```

## Interview Prep
```markdown
---
date: {{date:YYYY-MM-DD}}
role: 
company: 
interview_date: 
---

# Interview Prep: {{title}}

## Role & Company
- [[Job Listing - Role Name]]
- [[Company Name - Dossier]]

## My Narrative (30 sec)

## Key Stories (STAR)
| Story | Situation | Tag |
|-------|-----------|-----|
| 1 | | |
| 2 | | |
| 3 | | |

## Predicted Questions
### Product Sense
- 
### Execution
- 
### Leadership
- 
### AI/ML Deep Dive
- 
### Culture Fit
- 

## Questions for Them
1. 
2. 
3. 

## Technical Prep
- [ ] Review company's product
- [ ] Mock metrics question
- [ ] Brush up on relevant AI concept

## Follow-Up Notes
[[Interview Log - {{title}}]]
```

## Interview Log
```markdown
---
date: {{date:YYYY-MM-DD}}
role: 
company: 
interviewer: 
round: Phone / HM / Panel / Final
---

# Interview Log: {{title}}

## Setup
- **Date:** 
- **Format:** Video / In-person
- **Duration:** 
- **Interviewer(s):** 

## Questions Asked
1. 
2. 
3. 

## My Performance
**What went well:** 
**What I fumbled:** 

## Signals
- Culture: 
- Team: 
- Growth: 

## Next Steps
- [ ] Thank-you email by: 
- [ ] Follow up on: 
- [ ] Prep for next round: 

## Connection
[[Person Name - Contact]]
```

## Networking Touch
```markdown
---
date: {{date:YYYY-MM-DD}}
name: 
company: 
role: 
source: LinkedIn / Meetup / Referral / Cold
---

# {{title}}

## Contact
- **LinkedIn:** 
- **Email:** 
- **Location:** 
- **Common Ground:** 

## Interaction Log
| Date | Type | Notes | Follow-Up |
|------|------|-------|-----------|
| | | | |

## Value Exchange
**How I can help them:** 
**How they can help me:** 

## Related
- [[Company Name - Dossier]]
```

## Weekly Review
```markdown
---
week: {{date:YYYY-[W]WW}}
---

# Weekly Review: {{title}}

## Pipeline Snapshot
| Stage | Count | Roles |
|-------|-------|-------|
| Inbox | | |
| Applied | | |
| Interviewing | | |
| Offer | | |
| Rejected | | |

## This Week's Wins
1. 
2. 
3. 

## What I Learned

## What Blocked Me

## Next Week's Focus
- [ ] 
- [ ] 
- [ ] 

## Mood & Energy

## Key Links
[[Daily Log - {{date}}]]
```

## Skill Note
```markdown
---
date: {{date:YYYY-MM-DD}}
status: In Progress / Done / Archived
type: Book / Course / Article / Video / Tool
---

# {{title}}

## Source
- **Type:** 
- **Author / Instructor:** 
- **Link:** 
- **Time Invested:** 

## Key Takeaways
1. 
2. 
3. 

## How This Applies to AI PM

## Action Items
- [ ] 
- [ ] 

## Related
- [[Framework - Framework Name]]
- [[Company Name - Dossier]]
```

## Daily Log
```markdown
---
date: {{date:YYYY-MM-DD}}
---

# {{title}}

## Actions
- [ ] 
- [ ] 

## New Contacts
- 

## Insights
- 

## Mood

## Links
[[Weekly Review - {{date:YYYY-[W]WW}}]]
```

# Seed Notes

## Target Company List
15+ companies with Notion/IDEO DNA (design-led, craft-obsessed, high-autonomy), tiered by ideal fit. Use to prioritize outreach and research weeklies.

## HK AI PM Job Sources
Curated channels: LinkedIn, JobsDB/JobStreet, Wellfound, YC, recruiter agencies, local meetups, Tokyo relocation boards.

## AI PM Knowledge Map
Learning roadmap: core PM fundamentals, AI/ML-specific knowledge, product patterns, industry landscape, case studies, frameworks.

## Interview Story Bank
STAR-format story template + coverage matrix.

## Applications Pipeline
Tracker table with pipeline stages and weekly targets.
