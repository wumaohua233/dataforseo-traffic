# DataForSEO Traffic Analytics

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Analyze website traffic and SEO competitiveness using DataForSEO API.

## Features

- 📊 **Domain Traffic Analysis** - Get estimated organic/paid traffic for any domain
- 📄 **Page-Level Analysis** - Analyze specific page URLs
- 🏆 **Competitor Analysis** - See who gets the most traffic from specific keywords
- 🌍 **Multi-Country Support** - Analyze traffic across different countries
- 📈 **Topic-Level Analysis** - Compare competitors across multiple related keywords

## Use Cases

- SEO competitive analysis
- Market research
- Content strategy planning
- Traffic estimation
- Keyword opportunity analysis

## Quick Start

### 1. Get DataForSEO API Access

1. Sign up at [DataForSEO](https://dataforseo.com/)
2. Get your API credentials (login + password)
3. Set up authentication (see below)

### 2. Configuration

Create `~/.dataforseo/config.yaml`:

```yaml
api:
  login: "your_api_login"
  password: "your_api_password"

defaults:
  location_code: 2840  # US
  language_code: "en"
```

Or use environment variables:
```bash
export DATAFORSEO_LOGIN="your_login"
export DATAFORSEO_PASSWORD="your_password"
```

### 3. Usage

```bash
# Analyze competitor domains
kimi "Analyze traffic for: monday.com, asana.com, notion.so"

# Compare pricing pages
kimi "Compare: https://monday.com/pricing vs https://asana.com/pricing"

# Keyword competition
kimi "Who ranks for 'project management software'?"

# Multi-country analysis
kimi "Analyze example.com in US, UK, and Germany"
```

## What You Get

### Domain Traffic Report

| Domain | Organic Traffic/Month | Paid Traffic/Month | Keywords |
|--------|----------------------|-------------------|----------|
| monday.com | 1,500,000 | 5,000 | 54,320 |
| asana.com | 890,000 | 0 | 32,010 |
| notion.so | 234,000 | 12,000 | 8,900 |

### Keyword Competition Report

```
Keyword: "project management software"
Country: US | Monthly Searches: 18,100

Rank | Domain         | Position | Traffic/Month
-----|----------------|---------------|--------------
1    | monday.com     | #1            | 5,068
2    | asana.com      | #3            | 1,991
3    | clickup.com    | #4            | 1,448
```

## Data Understanding

**ETV (Estimated Traffic Volume)**:
- Sum of (search_volume × CTR_for_position) for all ranking keywords
- Represents organic Google traffic only
- Does NOT include: direct traffic, social, email, referrals

**Accuracy**:
- Large sites (> 10K traffic/month): Good accuracy
- Small sites (< 5K traffic/month): Higher margin of error
- Best for competitive analysis and trends

## Supported Countries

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

Full list available via API.

## Pricing

DataForSEO operates on a pay-per-use or subscription model:
- Free trial available for new accounts
- Check [DataForSEO Pricing](https://dataforseo.com/pricing) for current rates
- This Skill is free to use (you pay DataForSEO directly for API usage)

## Resources

- [DataForSEO Documentation](https://docs.dataforseo.com/)
- [API Explorer](https://app.dataforseo.com/api-explorer)
- [Location Codes Reference](https://api.dataforseo.com/v3/dataforseo_labs/locations_and_languages)

## License

MIT

## Disclaimer

This Skill requires a paid DataForSEO API account. The author is not affiliated with DataForSEO and does not provide API access.
