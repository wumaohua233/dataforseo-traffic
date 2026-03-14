---
name: dataforseo-traffic
description: Analyze website traffic data using DataForSEO APIs. Get traffic estimates for domains or specific pages, compare competitor traffic share for keywords, analyze by country/region. Perfect for SEO competitive analysis and market research.
---

# DataForSEO Traffic Analytics

Analyze website traffic and SEO competitiveness using DataForSEO API.

## Prerequisites

You need a DataForSEO API account:
- Sign up at https://dataforseo.com/
- Get your API credentials (login + password)
- Add credentials to your environment or config

## Configuration

Create `~/.dataforseo/config.yaml`:

```yaml
api:
  login: "your_api_login"      # Your DataForSEO API login
  password: "your_api_password" # Your DataForSEO API password
  
defaults:
  location_code: 2840    # Default: United States
  language_code: "en"    # Default: English
  
output:
  format: "markdown"     # markdown | json
  save_path: "~/Desktop/SEO-Reports"
```

Or set environment variables:
```bash
export DATAFORSEO_LOGIN="your_login"
export DATAFORSEO_PASSWORD="your_password"
```

---

## Understanding the Data

DataForSEO returns **Estimated Traffic Volume (ETV)**:

> `ETV = Sum of (search_volume × CTR_for_ranking_position)` for all keywords

- ✅ Organic search traffic estimate (Google)
- ❌ Direct / Social / Email traffic (not available)
- ❌ Real user visit numbers

**Note**: Small sites (< 5,000 monthly traffic) may have higher margin of error.

---

## API Authentication

```javascript
const AUTH = btoa(`${login}:${password}`);
const HEADERS = {
  "Authorization": `Basic ${AUTH}`,
  "Content-Type": "application/json"
};

async function callDFS(endpoint, payload) {
  const resp = await fetch(`https://api.dataforseo.com/v3/${endpoint}`, {
    method: "POST",
    headers: HEADERS,
    body: JSON.stringify(payload)
  });
  const data = await resp.json();
  const task = data.tasks?.[0];
  if (!task || task.status_code !== 20000) {
    throw new Error(`DataForSEO Error ${task?.status_code}: ${task?.status_message}`);
  }
  return task.result?.[0] ?? null;
}
```

---

## Feature 1: Domain Traffic Analysis

Get estimated traffic for entire domains or specific pages.

**API Endpoint:**
```
POST https://api.dataforseo.com/v3/dataforseo_labs/google/bulk_traffic_estimation/live
```

**Request:**
```json
[{
  "targets": [
    "example.com",
    "competitor.com",
    "https://example.com/pricing"
  ],
  "location_code": 2840,
  "language_code": "en",
  "item_types": ["organic", "paid"]
}]
```

**Target Format Rules:**

| Target Type | Format | Example |
|-------------|--------|---------|
| Domain | No protocol/path | `"example.com"` |
| Subdomain | No protocol | `"blog.example.com"` |
| Specific Page | Full URL with https:// | `"https://example.com/pricing"` |

**Response Fields:**
```json
{
  "items": [{
    "target": "https://example.com/pricing",
    "metrics": {
      "organic": {
        "etv": 12500,    // Estimated monthly traffic
        "count": 234     // Ranking keywords count
      },
      "paid": {
        "etv": 800
      }
    }
  }]
}
```

---

## Feature 2: Competitor Analysis by Keyword

Analyze which competitors get the most traffic from a specific keyword.

**Two-Step Process:**

### Step 1: Get SERP Data
```
POST https://api.dataforseo.com/v3/serp/google/organic/live/advanced
```

```json
[{
  "keyword": "project management software",
  "location_code": 2840,
  "language_code": "en",
  "depth": 30
}]
```

### Step 2: Aggregate by Domain
```javascript
async function keywordTrafficRanking(keyword, targetDomains, locationCode = 2840) {
  const result = await callDFS("serp/google/organic/live/advanced", [{
    keyword,
    location_code: locationCode,
    language_code: "en",
    depth: 30
  }]);

  const items = result?.items ?? [];
  const domainMap = {};

  for (const item of items) {
    if (item.type !== "organic") continue;
    const domain = item.main_domain;
    if (targetDomains?.length && !targetDomains.includes(domain)) continue;

    if (!domainMap[domain]) {
      domainMap[domain] = { etv: 0, bestPosition: 999, pages: [] };
    }
    domainMap[domain].etv += item.etv ?? 0;
    domainMap[domain].bestPosition = Math.min(domainMap[domain].bestPosition, item.rank_absolute);
    domainMap[domain].pages.push({ url: item.url, position: item.rank_absolute, etv: item.etv ?? 0 });
  }

  // Add zero for competitors not ranking
  if (targetDomains) {
    for (const d of targetDomains) {
      if (!domainMap[d]) domainMap[d] = { etv: 0, bestPosition: null, pages: [] };
    }
  }

  return Object.entries(domainMap)
    .sort(([, a], [, b]) => b.etv - a.etv)
    .map(([domain, d], i) => ({
      rank: i + 1,
      domain,
      serpPosition: d.bestPosition ?? "Not Ranking",
      estimatedTraffic: Math.round(d.etv),
      pages: d.pages
    }));
}
```

**Output Example:**
```
Keyword: "project management software"
Country: US | Monthly Searches: 18,100

Rank | Domain         | SERP Position | Traffic/Month
-----|----------------|---------------|--------------
1    | monday.com     | #1            | 5,068
2    | asana.com      | #3            | 1,991
3    | clickup.com    | #4            | 1,448
4    | notion.so      | #7            | 543
5    | trello.com     | Not Ranking   | 0
```

---

## Feature 3: Multi-Keyword Topic Analysis

Analyze competitors across multiple related keywords.

**API Endpoint:**
```
POST https://api.dataforseo.com/v3/dataforseo_labs/google/serp_competitors/live
```

**Request:**
```json
[{
  "keywords": ["project management", "task management", "team collaboration"],
  "location_code": 2840,
  "language_code": "en",
  "limit": 20
}]
```

Returns competing domains and their aggregated ETV traffic share.

---

## Feature 4: Multi-Country Analysis

Analyze the same domains across multiple countries.

```javascript
async function getTrafficByCountries(targets, locationCodes) {
  const results = {};
  for (const code of locationCodes) {
    results[code] = await getTraffic(targets, code);
  }
  return results;
}

// Usage
const countries = [2840, 2826, 2156]; // US, UK, China
const trafficByCountry = await getTrafficByCountries(["example.com"], countries);
```

---

## Common Location Codes

| Country | Code |
|---------|------|
| United States | 2840 |
| United Kingdom | 2826 |
| China | 2156 |
| Japan | 2392 |
| Germany | 2276 |
| France | 2250 |
| Canada | 2124 |
| Australia | 2036 |
| India | 2356 |
| Brazil | 2076 |
| South Korea | 2410 |
| Singapore | 2702 |

Full list: `https://api.dataforseo.com/v3/dataforseo_labs/locations_and_languages`

---

## Output Formats

### Markdown Report
```markdown
# SEO Traffic Analysis Report
Date: 2026-03-14

## Domain Traffic Comparison

| Domain | Organic Traffic/Month | Paid Traffic/Month | Keywords |
|--------|----------------------|-------------------|----------|
| monday.com | 1,500,000 | 5,000 | 54,320 |
| asana.com | 890,000 | 0 | 32,010 |
| notion.so | 234,000 | 12,000 | 8,900 |

## Keyword Competition: "project management software"

| Rank | Domain | Position | Est. Traffic |
|------|--------|----------|--------------|
| 1 | monday.com | #1 | 5,068 |
| 2 | asana.com | #3 | 1,991 |
```

### JSON Output
```json
{
  "analysis_date": "2026-03-14",
  "domains": [...],
  "keywords": [...],
  "competitors": [...]
}
```

---

## Usage Examples

```bash
# Analyze competitor domains
kimi "Analyze traffic for: monday.com, asana.com, notion.so"

# Compare specific pages
kimi "Compare pricing page traffic: https://monday.com/pricing, https://asana.com/pricing"

# Keyword competition analysis
kimi "Who ranks for 'project management software'? Compare monday.com, asana.com, clickup.com"

# Multi-country analysis
kimi "Analyze example.com traffic in US, UK, and Germany"
```

---

## API Limits & Pricing

- **Rate Limit**: Varies by plan (check your DataForSEO dashboard)
- **Cost**: Pay-per-use or monthly subscription
- **Free Trial**: Available for new accounts

---

## Resources

- DataForSEO Docs: https://docs.dataforseo.com/
- API Playground: https://app.dataforseo.com/api-explorer
- Location Codes: https://api.dataforseo.com/v3/dataforseo_labs/locations_and_languages

---

## License

MIT
