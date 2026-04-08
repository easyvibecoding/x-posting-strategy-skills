# X Posting Strategy — Data Analysis Foundation

> Data from 403 AI/Tech curated posts on the EasyVibeCoding platform (as of 2026-04-08)

## Database Overview

- **Total curated posts**: 403 (100% published)
- **Active**: 109 (27%)
- **Archived**: 294 (73%)
- **Platform**: 100% X/Twitter
- **Unique authors**: 306
- **With AI summary**: 100%
- **With embed code**: 100% (active posts)
- **With audio version**: 30.3%

## Engagement Benchmarks

### Like Count Percentiles

| Percentile | Likes |
|------------|-------|
| P25 | 217 |
| P50 (median) | 721 |
| P75 | 3,045 |
| P90 | 8,773 |
| P99 | 53,869 |

### Heat Level vs Engagement

| Heat | Posts | Avg Likes | Avg Views | Avg Retweets |
|------|-------|-----------|-----------|--------------|
| 1 | 336 | 2,354 | 870K | 232 |
| 2 | 27 | 6,673 | 2.42M | 736 |
| 3 | 23 | 11,570 | 3.45M | 1,023 |
| 4 | 11 | 26,769 | 11.4M | 3,191 |
| 5 | 6 | 21,678 | 19.4M | 3,026 |

## Top Authors

### Highest Engagement

| Handle | Posts | Avg Likes | Avg Views | Type |
|--------|-------|-----------|-----------|------|
| @claudeai | 9 | 50,819 | 18.5M | Official product |
| @karpathy | 2 | 40,456 | 42.3M | KOL |
| @AnthropicAI | 8 | — | — | Official company |
| @stitchbygoogle | 2 | 21,100 | 9.25M | Google product |
| @bcherny | 4 | 11,931 | — | Individual dev |

### Most Curated

| Handle | Posts |
|--------|-------|
| @claudeai | 9 |
| @AnthropicAI | 8 |
| @noahzweben | 6 |
| @OpenAIDevs | 6 |
| @_philschmid | 5 |

## Tag Analysis

### Top 10 Topic Tags

| Tag | Count | Avg Heat |
|-----|-------|----------|
| Feature Update | 41 | 2.2 |
| Agent | 40 | — |
| Open Source | 32 | — |
| New Product | 32 | — |
| Claude Code | 21 | — |
| CLI | 20 | — |
| Industry Trends | 19 | — |
| LLM | 19 | 2.7 |
| AIGC | 14 | — |
| Security | 12 | — |

### Highest Heat Tags

| Tag | Avg Heat | Avg Likes |
|-----|----------|-----------|
| IDE | 3.0 | 3,017 |
| ComputerUse | 2.8 | 60,762 |
| Claude | 2.7 | 41,744 |
| LLM | 2.7 | 9,170 |
| Research Paper | 2.5 | 8,814 |

### Top 5 Company Tags

| Company | Count |
|---------|-------|
| Anthropic | 31 |
| Claude | 19 |
| Google | 12 |
| OpenAI | 7 |
| Gemma | 3 |

## Timing Patterns

### Day of Week Ranking

| Day | Avg Likes | Avg Views | Rating |
|-----|-----------|-----------|--------|
| Monday | 7,449 | 2.94M | Best |
| Tuesday | 5,110 | 3.07M | Best |
| Saturday | 5,022 | 1.67M | Good |
| Thursday | 3,975 | 1.10M | OK |
| Wednesday | 3,332 | 1.13M | OK |
| Friday | 1,885 | 610K | Poor |
| Sunday | 830 | 200K | Worst |

### Time of Day Ranking (UTC → US Eastern)

| UTC | US Eastern | Avg Likes |
|-----|------------|-----------|
| 20:00 | 4:00 PM | 12,833 |
| 02:00 | 10:00 PM | 8,097 |
| 21:00 | 5:00 PM | 9,096 |
| 18:00–19:00 | 2–3 PM | 6,226–6,383 |

### Curation Delay

| Delay | Share | Avg Heat |
|-------|-------|----------|
| < 1 day | 69.6% | 1.4 |
| 1–3 days | 22.9% | 1.3 |
| 3–7 days | 4.7% | 1.0 |
| 7+ days | 2.9% | 1.0 |

## oEmbed Truncation Analysis

- **Truncation rate**: 31.2% (34/109 active posts)
- **Average missing characters**: 1,051
- **oEmbed truncation point**: ~280 characters
- **Worst case**: 329 chars shown vs 10,136 full (97% missing)
- **Thread breakage**: 1 post had inaccessible thread URLs

## External Link Performance

| Type | Count | Avg Heat |
|------|-------|----------|
| Anthropic | 9 | 3.4 |
| Blog/Media | 17 | 2.5 |
| OpenAI | 4 | 2.5 |
| arXiv | 2 | 2.5 |
| Google | 5 | 2.0 |
| GitHub | 16 | 1.7 |
| No link | 22 | 2.1 |

## Heat Assessment System

### Composite Model Formula

```
composite = weighted(
  Gemini_LLM_score,    // Gemini 3.1 Flash-Lite
  Claude_LLM_score,    // Claude Haiku 4.5
  engagement_score,    // Social metrics
  freshness_score      // Time decay
)
```

- ~100 posts per batch
- ~80% of posts re-scored per batch
- Overall trend: slight downward drift (natural time decay)
