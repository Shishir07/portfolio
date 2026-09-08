# ManU4U Agent — RAG Data Collection Plan

## Overview

The goal is to build a rich, high-quality knowledge base for the ManU4U agent covering **Manchester United historical information** and **topical/current news**. Match stats and live facts are already handled via the API Football API, so this plan focuses exclusively on RAG-ready data.

---

## 1. Data Categories to Collect

### A. Historical Knowledge
- Club history (founding, major eras, trophies)
- Legendary players (profiles, stats summaries, career arcs)
- Iconic managers (Sir Matt Busby, Sir Alex Ferguson, etc.)
- Famous matches & moments (1999 Treble, Munich Air Disaster, etc.)
- Stadium history (Old Trafford)
- Youth academy history (Class of '92, etc.)

### B. Transfer & Squad News (Topical)
- Player signings and departures
- Injury updates
- Contract news and negotiations
- Loan deals

### C. Match Previews & Post-Match Analysis
- Pre-match tactical breakdowns
- Post-match reports and manager quotes
- Fan and pundit reactions

### D. Club Culture & Fan Content
- Chants, traditions, and rivalries
- Fan forum discussions (r/reddevils)
- Club records and milestones

---

## 2. Data Sources

### Tier 1 — Primary (High Quality, Structured)

| Source | Type | Content |
|---|---|---|
| **en.wikipedia.org** | Encyclopedia | Club history, player bios, season summaries |
| **manutd.com** | Official site | Club news, squad info, official statements |
| **premierleague.com** | Official site | Season stats, player profiles |
| **transfermarkt.com** | Database | Transfer history, squad values, market data |
| **11v11.com** | Historical DB | All-time match results going back to 1800s |

### Tier 2 — News & Journalism

| Source | Type | Content |
|---|---|---|
| **manchestereveningnews.co.uk** | Local news | Daily ManUtd coverage, breaking news |
| **bbc.com/sport** | National news | Match reports, features |
| **skysports.com** | National news | News, analysis, transfer gossip |
| **theguardian.com/football** | Quality journalism | Long-form features, analysis |
| **theathleticfc.com** | Premium journalism | In-depth tactical analysis (note: paywalled) |

### Tier 3 — Community & Social

| Source | Type | Content |
|---|---|---|
| **reddit.com/r/reddevils** | Forum | Fan opinions, match threads, transfer talk |
| **twitter/X (ManUtd hashtags)** | Social | Breaking news, reactions (requires API) |

---

## 3. Scraping Strategy

### Phase 1: Wikipedia Bulk Scrape (Start Here)
Wikipedia is the best first source — freely available, structured, and covers history deeply.

**Target pages:**
- `Manchester United F.C.`
- `Manchester United F.C. season articles` (one per season)
- Individual player pages (top 100 all-time players)
- `History of Manchester United F.C.`
- `Old Trafford`
- `Manchester United F.C. in European football`

**How:** Use the **Wikipedia API** (free, no rate limiting issues) to pull clean article text. No scraping needed.

```
https://en.wikipedia.org/api/rest_v1/page/summary/{page_title}
https://en.wikipedia.org/w/api.php?action=query&titles={title}&prop=extracts
```

### Phase 2: News Article Scraping (Rolling/Ongoing)
Use RSS feeds where available — they're cleaner and more reliable than scraping HTML.

**RSS feeds to subscribe to:**
- `https://www.bbc.co.uk/sport/football/manchester-united/rss.xml`
- `https://www.skysports.com/rss/12040` (Man Utd feed)
- `https://www.manchestereveningnews.co.uk/sport/football/manchester-united-fc/?service=rss`
- `https://www.theguardian.com/football/manchester-united/rss`

Pull articles → strip HTML → save as text chunks.

### Phase 3: Transfermarkt (Structured Data)
Transfermarkt has deep historical transfer data. It can be scraped with `BeautifulSoup` + `requests`, but be respectful of rate limits.

Target: Transfer history tables, squad history pages, manager history.

### Phase 4: Reddit (Community Sentiment)
Use the **Reddit API (PRAW)** to pull top posts and comments from r/reddevils. Focus on:
- Match threads (rich with reactions)
- Weekly discussion threads
- Transfer news threads

---

## 4. Technical Tooling

```
Language:     Python 3.10+
Scraping:     requests, BeautifulSoup4, feedparser (for RSS)
Reddit:       PRAW (official Reddit API wrapper)
Wikipedia:    wikipedia-api Python library
Scheduling:   APScheduler or cron job (for ongoing news updates)
Storage:      Local filesystem → JSON/Markdown files
```

Install command:
```bash
pip install requests beautifulsoup4 feedparser praw wikipedia-api
```

---

## 5. Data Processing Pipeline

```
Raw HTML / API Response
        ↓
   Strip HTML tags
        ↓
   Clean whitespace / remove ads/nav text
        ↓
   Chunk into segments (500–800 tokens per chunk)
        ↓
   Add metadata (source URL, date, category, tags)
        ↓
   Save as JSONL file
```

### Recommended Chunk Structure (JSONL)

```json
{
  "id": "wiki_manutd_history_001",
  "source": "wikipedia",
  "url": "https://en.wikipedia.org/wiki/Manchester_United_F.C.",
  "date_scraped": "2026-03-26",
  "category": "history",
  "title": "Manchester United — Early History",
  "content": "Manchester United was founded in 1878 as Newton Heath LYR Football Club...",
  "tags": ["history", "founding", "Newton Heath"]
}
```

**Why JSONL?** It's the standard for RAG pipelines — each line is one chunk, metadata travels with the content, and it plugs directly into vector DBs like Pinecone, Weaviate, Chroma, and LangChain.

---

## 6. Chunking Strategy for RAG

| Content Type | Chunk Size | Overlap |
|---|---|---|
| Wikipedia articles | 600 tokens | 100 tokens |
| News articles | 400 tokens | 75 tokens |
| Reddit posts/comments | 200 tokens | 50 tokens |
| Transfer records | 1 record per chunk | N/A |

Use a **sliding window** approach so context isn't lost at chunk boundaries.

---

## 7. Ongoing Refresh Strategy

| Data Type | Refresh Frequency | Method |
|---|---|---|
| Breaking news (BBC, Sky, MEN) | Every 6 hours | RSS feed pull |
| Wikipedia articles | Monthly | Full re-scrape |
| Reddit match threads | After each match | PRAW pull |
| Transfer data | Weekly during windows | Transfermarkt scrape |

---

## 8. Legal & Ethical Notes

- **Wikipedia:** Free to use (CC BY-SA license). ✅
- **RSS Feeds:** Publicly available. Respect robots.txt. ✅
- **Reddit:** Use official PRAW API. Stay within rate limits. ✅
- **Transfermarkt / News Sites:** Check robots.txt. Use reasonable delays (1-2s between requests). Don't cache paywalled content.
- **The Athletic:** Paywalled — only scrape summaries/headlines unless you have a subscription. ⚠️

---

## 9. Suggested Build Order

1. **Week 1:** Wikipedia scrape → build core historical knowledge base
2. **Week 2:** Set up RSS feed pipeline for ongoing news
3. **Week 3:** Reddit PRAW integration for match threads & fan sentiment
4. **Week 4:** Transfermarkt historical transfer data
5. **Ongoing:** Automate refresh schedule + monitor data quality

---

*Plan created: 2026-03-26 | ManU4U Agent Project*
