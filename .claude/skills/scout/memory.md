---
status: emergent
scope: company
description: "Learnings and rejected patches for scout"
last-reviewed: 2026-11-22
tags: [skills, memory, learning]
related: []
---

# scout, memory

Third leg of the skill folder. Read at stop 0 of every run, written only on one of the three triggers: an operator correction, a STOP record, or a lesson the skill did not carry before. A run that produces none of them writes nothing.

## Tool ledger

Which tool answered which kind of page, and what failed to render. Read at stop 0 and written at stop 5, so a run does not rediscover it.

| Date | Variant | Page kind | Tool that answered | Failed renders |
|---|---|---|---|---|
| 2026-11-27 | company | home, pricing, platform, services, sectors, partnership, case studies, about, team, author pages in three languages | curl -sL raw HTML: a Framer site, server-rendered, full text, no scraper credit | none |
| 2026-11-27 | company | the Trust Center subdomain | Firecrawl scrape | none |
| 2026-11-27 | company | founders' profiles, the LinkedIn company page, the press | Exa search and fetch | none |
| 2026-11-27 | competitors | competitors' homes, pricing and about pages, consultancy price guides | curl -sL raw HTML, 29 reads; Exa search for the field | ISOPILOT /confronto empty from Firecrawl, read on raw HTML; GlobalSuite counter unrendered |
| 2026-11-27 | audience | case studies, sector and rule pages, Trustpilot, job boards mirroring LinkedIn ads | curl -sL raw HTML, 28 reads; Exa | LinkedIn job pages need a login, read through job boards |
| 2026-11-27 | voice | home stylesheet, press kit zips, company and founders' posts | curl -sL raw HTML and downloads; Firecrawl branding | the brand-guidelines PDF button has no link |
| 2026-11-27 | narrative | Meta and LinkedIn ad libraries | Chrome, Playwright held by another chat | the free tools' result steps render client-side |
| 2026-11-27 | audience, deeper pass | Reddit threads | Firecrawl search with includeDomains reddit.com, excerpts only | Firecrawl scrape refused Reddit three times |

## Learnings

_(empty)_

## Rejected patches

_(empty)_

## STOP records

_(empty)_
