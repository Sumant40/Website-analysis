# Portfolio Website Analytics — GA4 Behavioural Analysis
### Tracking Recruiter Behaviour on sumantj.xyz using Google Analytics 4

![GA4](https://img.shields.io/badge/Google%20Analytics-4-orange?logo=googleanalytics)
![Python](https://img.shields.io/badge/Python-3.13-blue?logo=python)
![Status](https://img.shields.io/badge/Tracking-Live-green)

---

## Business Question

> *Which projects attract the most recruiter attention, where do visitors come from, and what percentage of visitors engage deeply enough to click GitHub repos or the live app?*

I instrumented my own portfolio site (sumantj.xyz) with GA4, tracked real visitor behaviour using custom events, extracted the data via the GA4 Data API, and built a full behavioural analysis — giving me data-driven insights into what recruiters do on my site.

---

## Performance Dashboard (Last 30 Days)

| Metric | Value |
|---|---|
| Total Sessions | 132 |
| New Users | 95 |
| Active Users | 96 |
| Page Views | 282 |
| Engagement Rate | 49.2% |
| Avg Session Duration | 3m 55s |
| Avg Scroll Rate | 16.3% |
| Top Traffic Channel | Direct |

---

## Visualisations

### KPI Dashboard
![KPI Dashboard](analysis/kpi_dashboard.png)

### Traffic Sources — Sessions & Engagement Rate
![Traffic Sources](analysis/traffic_sources.png)

### Daily Sessions — New vs Returning Users
![Sessions Over Time](analysis/sessions_over_time.png)

### Daily Engagement Trends
![Engagement Trends](analysis/engagement_trends.png)

### Key Recruiter Actions
![Key Events](analysis/key_events.png)

### GitHub Repo Clicks
![GitHub Clicks](analysis/github_clicks.png)

### Device & Geography
![Device & Geo](analysis/device_geo.png)

---

## Key Findings

### 1. Traffic Sources
- **Direct traffic dominates** with 114 sessions (86% of total) — visitors are typing the URL directly or clicking bookmarked links, suggesting strong word-of-mouth referrals
- **Organic Social drives 14 sessions** (LinkedIn posts) with a high engagement rate of ~57% — social visitors are genuinely interested
- **Referral traffic (4 sessions)** has the highest engagement rate (~75%) — referred visitors are the most qualified
- Insight: LinkedIn sharing is working — social visitors engage more deeply than direct visitors

### 2. Session Trends — New vs Returning Users
- Peak traffic on **May 6** with 54 sessions — likely from a LinkedIn post or share
- Consistent returning users across all days — the teal segments show people coming back
- 7-day rolling average declining after May 6 spike — traffic needs a new trigger (another LinkedIn post or share)
- Insight: A single LinkedIn post drove a 4x traffic spike — repeat posting strategy would sustain traffic

### 3. Engagement & Scroll Depth
- Average engagement rate of **49.2%** — nearly half of all visitors are genuinely engaged (10s+ on page or multiple interactions)
- Scroll rate peaked at **40% on May 9** — 40% of visitors reached 90% page depth on that day
- 7-day scroll rate average declining — suggests newer visitors are less engaged than early ones
- Insight: The portfolio is engaging for motivated visitors but may need a stronger above-the-fold hook to improve first-impression scroll rate

### 4. Key Recruiter Actions
- **GitHub clicks: 8** — most popular recruiter action
- **LinkedIn profile clicks: 5** — second most common action
- **Live App clicks: 1** — Streamlit app is underutilised
- Wednesday drives the most GitHub clicks (5 out of 8) — weekday traffic is more recruiter-focused
- **NLP Sentiment Analysis** repo received 100% of GitHub clicks — the top project by recruiter interest
- Insight: Prioritise improving the NLP Sentiment Analysis project since it gets the most attention. Add a more visible CTA for the Live App.

### 5. Device & Geography
- **Desktop dominates at 61.9%** of sessions — recruiter browsing is primarily on desktop
- **Mobile at 38.1%** — worth ensuring mobile experience is optimised
- **Pune = 56.3% of sessions (71)** — local network driving majority of traffic
- **Mumbai = 12.7%** and **US visitors = ~20%** across multiple cities — international reach is growing
- Engagement rate is nearly equal across desktop (51%) and mobile (49%) — mobile experience is solid

---

## Business Recommendations

1. **Post on LinkedIn weekly** — the May 6 spike proves social sharing is the most effective traffic driver. One post = 4x normal traffic.
2. **Highlight the Live App more visibly** — only 1 click in 30 days suggests it's hard to find. Add a prominent "Live Demo" button on each project card.
3. **NLP Sentiment Analysis is your hero project** — 100% of GitHub clicks went there. Make it your first project card and improve its README and documentation.
4. **Add a strong above-the-fold CTA** — 16.3% average scroll rate means most visitors aren't reaching the Projects section. A "See My Projects ↓" button at the top would help.
5. **Target Mumbai and US audiences** — they represent 20%+ of traffic with high new user rates. Tailor LinkedIn posts to data analyst roles in those markets.

---

## Technical Setup

### Tracking Architecture
```
sumantj.xyz (Google Sites)
       ↓
Google Analytics 4 (Measurement ID: G-3SQXGH0XJS)
       ↓  Enhanced Measurement (auto)    ↓  Custom Events
  scroll, file_download,            click_github
  outbound clicks, page_view        click_linkedin
                                    click_live_app
       ↓
GA4 Data API v1beta
       ↓
Python (google-analytics-data)
       ↓
Jupyter Notebook Analysis
```

### Custom Events Tracked
| Event | Trigger | Purpose |
|---|---|---|
| `click_github` | Click on github.com link | Track project interest |
| `click_linkedin` | Click on linkedin.com link | Track profile visits |
| `click_live_app` | Click on streamlit.app link | Track app engagement |
| `file_download` | PDF download (resume) | Track resume downloads |
| `scroll` | 90% page depth reached | Track deep engagement |

### Authentication
- GA4 Data API authenticated via **OAuth 2.0 (Desktop app flow)**
- Personal Google account added as Viewer in GA4 Property Access Management
- No service account required — uses `google_auth_oauthlib.flow.InstalledAppFlow`

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Google Analytics 4 | Data collection & event tracking |
| GA4 Data API v1beta | Programmatic data extraction |
| Python 3.13 | Analysis language |
| google-analytics-data | GA4 API client library |
| google-auth-oauthlib | OAuth 2.0 authentication |
| pandas | Data manipulation |
| matplotlib + seaborn | Visualisations |

---

## Project Structure

```
Website analytics/
├── analysis/
│   ├── portfolio_analytics.ipynb   ← full analysis notebook
│   ├── kpi_dashboard.png
│   ├── traffic_sources.png
│   ├── sessions_over_time.png
│   ├── engagement_trends.png
│   ├── key_events.png
│   ├── github_clicks.png
│   └── device_geo.png
├── oauth_credentials.json          ← gitignored
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/portfolio-website-analytics.git
cd portfolio-website-analytics

# 2. Create virtual environment
python -m venv .venv
.venv/Scripts/activate        # Windows
source .venv/bin/activate     # Mac/Linux

# 3. Install dependencies
pip install -r requirements.txt

# 4. Add your OAuth credentials
# Download OAuth 2.0 Client ID JSON from GCP Console
# Save as oauth_credentials.json in project root

# 5. Open and run the notebook
jupyter notebook analysis/portfolio_analytics.ipynb
# A browser window will open for Google authentication on first run
```

---

## Requirements

```
google-analytics-data
google-auth-oauthlib
google-auth-httplib2
pandas
matplotlib
seaborn
jupyter
```

---

## What I Learned

- Setting up GA4 event tracking with Enhanced Measurement and custom events
- Authenticating with the GA4 Data API using OAuth 2.0 desktop flow
- Extracting multi-dimensional reports programmatically using the GA4 Data API
- Analysing real user behaviour data to derive actionable portfolio improvement recommendations
- Tracking recruiter-specific conversion events (GitHub clicks, resume downloads, live app visits)

---

*Tracking period: May 2026 | Property: sumantj.xyz | Region: Global*
