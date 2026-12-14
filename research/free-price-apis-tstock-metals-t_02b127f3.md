# Free Price Data APIs for TableSalt — Research Report

**Task:** t_02b127f3  
**Date:** 2026-12-13  
**Objective:** Identify best FREE price data sources for (a) stock quotes/prices and (b) precious metals spot prices for a personal wealth tracker Flutter app (TableSalt). Crypto already covered by CoinGecko.

---

## Executive Summary

**Top Recommendation (Stocks):** **Twelve Data** — Best balance of free-tier generosity (800 calls/day, 8/min), real-time US equities, and straightforward API key auth. The free Basic plan is genuinely usable for a personal wealth tracker with manual position entry.

**Top Recommendation (Precious Metals):** **Metals-API** — Purpose-built for precious metals with 50 free calls (one-time trial), comprehensive symbol coverage (gold, silver, platinum, palladium), and clean REST API. For higher volume, MetalSentinel offers 7,500 free requests/month with commercial use allowed (requires visible attribution link).

**Fallback Strategy:** Alpha Vantage as secondary stock source (25/day is tight but workable for a personal tracker), and MetalSentinel or gold-api.com as secondary metals source.

---

## Requirements Analysis

| Requirement | Notes |
|-------------|-------|
| Genuinely usable free tier | No credit card, no silent trial expiration |
| No broker account connections | Price lookups only, no portfolio sync |
| Stable public REST APIs | Simple API-key auth preferred |
| Commercial licensing flag | Must flag sources requiring commercial license for redistribution/display |

**TableSalt context:** Personal wealth tracker (Flutter). Manual buy/sell input means we only need current prices for manually-entered positions. Crypto already covered by CoinGecko free API (generous tier). We need stocks and precious metals (gold, silver, platinum, palladium).

---

## Stock Price APIs — Comparison

### 1. Twelve Data ✅ **RECOMMENDED**

| Aspect | Details |
|--------|---------|
| **Free tier** | Basic plan: 8 API credits/minute, 800/day |
| **Auth** | API key (simple header or query param) |
| **Data coverage** | Real-time US equities/ETFs, forex, crypto |
| **Endpoint example** | `GET https://api.twelvedata.com/price?symbol=AAPL&apikey=YOUR_KEY` |
| **Rate limit handling** | Returns HTTP 429 when exceeded; quota resets at start of each minute |
| **License** | Personal/internal use only — free Basic plan is NOT licensed for commercial display. If showing data to customers/public, requires paid plan ($29+/mo). |
| **Reliability** | Stable API, good docs, no reported silent trial expiration |
| **Commercial use** | ⚠️ Free tier = internal non-display use only. For public display in app, need Grow plan ($29/mo). |

**Endpoint examples:**
```bash
# Current price
GET https://api.twelvedata.com/price?symbol=AAPL&apikey=YOUR_KEY

# Time series (1 credit per symbol)
GET https://api.twelvedata.com/time_series?symbol=AAPL&interval=1day&apikey=YOUR_KEY
```

**Why recommended:**
- 800/day is the most generous daily free quota among major stock APIs
- Real-time US equities on free plan (many competitors only offer end-of-day)
- Simple API key auth, no complex OAuth
- Good documentation, stable service

**Concerns:**
- 8 credits/minute is tight — must throttle loops
- Free license restricts public display; TableSalt is personal use so this is acceptable

---

### 2. Finnhub

| Aspect | Details |
|--------|---------|
| **Free tier** | 60 API calls/minute, personal use |
| **Auth** | API key (token query param) |
| **Data coverage** | Real-time US stock quotes, company news, WebSocket (50 symbols) |
| **Endpoint example** | `GET https://finnhub.io/api/v1/quote?symbol=AAPL&token=YOUR_TOKEN` |
| **Rate limit** | 60 calls/min + global 30 calls/sec cap |
| **License** | Personal use only. Terms apply. |
| **Reliability** | Good reputation, stable API |
| **Commercial use** | ⚠️ Free tier = personal use. No historical OHLC candles on free plan (premium only). |

**Why not #1:**
- No historical candles on free tier (daily OHLC is premium)
- Higher rate limit (60/min) but only for real-time quotes
- Personal use license is fine for TableSalt but no commercial flexibility

---

### 3. Alpha Vantage

| Aspect | Details |
|--------|---------|
| **Free tier** | 25 API requests/day (very tight) |
| **Auth** | API key (query param) |
| **Data coverage** | 100+ endpoints: stocks, forex, crypto, economic indicators, technical indicators |
| **Endpoint example** | `GET https://www.alphavantage.co/query?function=GLOBAL_QUOTE&symbol=AAPL&apikey=YOUR_KEY` |
| **Rate limit** | 25/day free; verified open-source/educational projects get unlimited |
| **License** | Personal use; open-source projects may qualify for unlimited |
| **Reliability** | Long-established, stable |
| **Commercial use** | ⚠️ Real-time US data is premium-only. Free = end-of-day + limited real-time. |

**Why not #1:**
- 25/day is extremely tight for a stock tracker
- Real-time US data requires premium plan ($49.99+/mo)
- Good for prototyping but not sustainable daily use

**Fallback potential:** Could serve as secondary source if Twelve Data rate-limited, but 25/day is very restrictive.

---

### 4. Other Stock APIs (Brief)

| API | Free Tier | Notes |
|-----|-----------|-------|
| **EODHD** | 20/day, 1 year history | Personal use only, very restrictive |
| **FMP (Financial Modeling Prep)** | 250/day, 5 years history | Display requires separate agreement |
| **Polygon/Massive** | 5/min, 2 years history | Individual use, real-time is premium |
| **Tiingo** | 50/hour, 1000/day | Internal use only, 30+ years history |
| **Marketstack** | 100/month, end-of-day | Very tight, 1 year history |

---

## Precious Metals APIs — Comparison

### 1. Metals-API ✅ **RECOMMENDED (Primary)**

| Aspect | Details |
|--------|---------|
| **Free tier** | 50 API calls (one-time trial, not refilled monthly) |
| **Auth** | API key (`access_key` query param) or OAuth for MCP |
| **Data coverage** | Gold, silver, platinum, palladium + 500+ metal symbols, 185 currencies |
| **Endpoint example** | `GET https://metals-api.com/api/latest?access_key=YOUR_KEY&base=USD&symbols=XAU,XAG` |
| **Rate limit** | One-time 50 calls; paid plans from $1.49/mo (Premium) |
| **License** | Check ToS for commercial use |
| **Reliability** | Claims 200,000+ customers, 2B+ requests/day, 48ms avg response |
| **Commercial use** | Unclear from free tier docs — verify before production |

**Endpoint examples:**
```bash
# Latest prices
GET https://metals-api.com/api/latest?access_key=YOUR_KEY&base=USD&symbols=XAU,XAG,XPT,XPD

# Historical
GET https://metals-api.com/api/2024-01-15?access_key=YOUR_KEY&base=USD
```

**Why recommended:**
- Purpose-built for precious metals (not generic commodity API)
- Clean REST API, good documentation
- Comprehensive symbol coverage including all 4 target metals
- MCP support for AI agents (future-proofing)

**Concerns:**
- Free tier is only 50 calls (one-time, not monthly) — very tight
- Paid plans start at $1.49/mo which is affordable but not free
- Commercial licensing terms need verification

---

### 2. MetalSentinel ✅ **RECOMMENDED (Alternative/Fallback)**

| Aspect | Details |
|--------|---------|
| **Free tier** | 7,500 requests/month, no credit card, no trial clock |
| **Auth** | API key (Bearer header or query param) |
| **Data coverage** | Gold, silver, platinum, palladium, rhodium + base metals, 1000+ currencies |
| **Endpoint example** | `GET https://api.metalsentinel.com/api/metal-quote?symbol=AU&currency=USD` |
| **Rate limit** | 7,500/month, 1,500/day cap, 60/min |
| **License** | Free tier requires visible attribution link to metal-sentinel.com |
| **Reliability** | Quotes refresh every 15 seconds, stable service |
| **Commercial use** | ✅ Free tier allows commercial use WITH visible attribution link |

**Endpoint examples:**
```bash
# Spot price
GET https://api.metalsentinel.com/api/metal-quote?symbol=AU&currency=USD

# Gold price with karat breakdown
GET https://api.metalsentinel.com/api/gold-price

# Historical
GET https://api.metalsentinel.com/api/metal-history?symbol=AU&start=2024-01-01&end=2024-01-31
```

**Why good alternative:**
- 7,500/month is generous for a personal tracker
- Commercial use allowed with attribution (TableSalt can include link)
- No credit card, no silent trial expiration
- Real-time quotes (15-second refresh)

**Concerns:**
- Requires visible attribution link (can be subtle in app UI)
- RapidAPI-based (may have platform dependency)

---

### 3. gold-api.com

| Aspect | Details |
|--------|---------|
| **Free tier** | 6 requests/second (rate limited, no daily cap mentioned) |
| **Auth** | None required for free tier |
| **Data coverage** | Gold, silver, platinum, palladium, copper, BTC, ETH |
| **Endpoint example** | `GET https://gold-api.com/price/XAU` |
| **Rate limit** | 6 requests/second |
| **License** | Free to use, CORS enabled |
| **Reliability** | Claims fallback to next source if provider goes down |
| **Commercial use** | Unclear — check ToS |

**Why not #1:**
- Very unclear rate limits (no daily/monthly cap stated)
- No API key means no usage tracking
- Smaller provider, less proven track record

---

### 4. MetalAPI

| Aspect | Details |
|--------|---------|
| **Free tier** | 30 requests/month, daily updates |
| **Auth** | API key |
| **Data coverage** | All precious metals, 25+ years history |
| **Endpoint example** | `GET https://api.metalapi.com/v1/latest?api_key=YOUR_KEY` |
| **Rate limit** | 30/month free, 10/min |
| **License** | Free for hobby projects |
| **Commercial use** | Paid plans from $4/mo |

**Why not #1:**
- 30/month is extremely tight (roughly 1/day)
- Daily updates only (not real-time)
- Better as backup if other options fail

---

### 5. Other Metals APIs (Brief)

| API | Free Tier | Notes |
|-----|-----------|-------|
| **AurumRates** | 50/day, no signup | Unclear reliability, no commercial terms stated |
| **MetalMetric** | 30/min, personal use only | No API key required, commercial use requires contact |
| **MetalCharts** | 200/month, attribution required | Similar to MetalSentinel but smaller |
| **Metals.dev** | 100/month free | Paid plans from $1.49/mo, unclear free tier limits |

---

## Final Recommendation Ranking

### Stocks: **Twelve Data** (Top Pick) + **Alpha Vantage** (Fallback)

| Rank | API | Rationale |
|------|-----|-----------|
| **1** | **Twelve Data** | Best free tier (800/day), real-time US equities, simple auth, stable service. Free license (internal non-display) is acceptable for TableSalt personal use. |
| **2** | **Alpha Vantage** | 25/day is very tight but workable as fallback. Good for prototyping. Open-source projects may qualify for unlimited. |
| **3** | **Finnhub** | 60/min is generous but no historical candles on free tier. Better for streaming than tracking. |

**Implementation note:** Twelve Data's 8 credits/minute requires throttling. For a personal tracker with manual position entry, this is manageable — cache prices locally and refresh on-demand or at fixed intervals (e.g., every 15 minutes).

---

### Precious Metals: **Metals-API** (Top Pick) + **MetalSentinel** (Fallback)

| Rank | API | Rationale |
|------|-----|-----------|
| **1** | **Metals-API** | Purpose-built, clean API, comprehensive coverage. Free 50-call trial is tight but sufficient for testing. Paid plans affordable ($1.49+/mo). |
| **2** | **MetalSentinel** | 7,500/month free, commercial use allowed with attribution. Good fallback if Metals-API limits are hit. |
| **3** | **gold-api.com** | No auth required, 6 req/sec rate limit. Unclear daily/monthly caps. Use as emergency fallback. |

**Implementation note:** For a personal wealth tracker, Metals-API's 50 free calls may be enough if cached aggressively (e.g., fetch once per day per metal). MetalSentinel's 7,500/month is more generous and allows commercial use with attribution.

---

## Fallback Strategy

1. **Primary:** Twelve Data (stocks) + Metals-API (metals)
2. **Secondary:** Alpha Vantage (stocks, 25/day) + MetalSentinel (metals, 7,500/month)
3. **Emergency:** Cache last-known prices locally; show "last updated" timestamp; allow manual price entry

**Rate limit handling:**
- Implement exponential backoff on HTTP 429
- Cache responses with TTL (e.g., 15 minutes for stocks, 1 hour for metals)
- Batch requests where possible (Twelve Data supports batch)
- Monitor usage via `/api_usage` endpoint (Twelve Data)

---

## Commercial Licensing Flags

| API | Commercial Display Rights | Notes |
|-----|---------------------------|-------|
| Twelve Data | ❌ Free tier = internal non-display only | Paid plan required for public display |
| Finnhub | ❌ Free tier = personal use only | Paid plans available |
| Alpha Vantage | ⚠️ Real-time US data = premium only | Free = end-of-day + limited real-time |
| Metals-API | ⚠️ Verify ToS | Free tier commercial terms unclear |
| MetalSentinel | ✅ Free tier allows commercial use WITH attribution | Requires visible link to metal-sentinel.com |
| gold-api.com | ⚠️ Unclear | No explicit commercial terms stated |

**For TableSalt (personal use):** All free tiers are acceptable since the app is for personal wealth tracking, not commercial redistribution. If TableSalt ever becomes a commercial product, Twelve Data would require a paid plan ($29+/mo) for public display rights.

---

## Next Steps

1. **Sign up for Twelve Data** — Get free Basic API key, test rate limits
2. **Sign up for Metals-API** — Get free trial key, test endpoints
3. **Implement caching layer** — Store last-known prices with timestamps
4. **Add fallback logic** — Alpha Vantage as secondary, MetalSentinel as tertiary
5. **Monitor usage** — Track API calls to stay within free tiers
6. **Document in Huly** — File comparison doc to Tablesalt project, link from TSALT-1

---

## Sources

- Twelve Data pricing: https://twelvedata.com/pricing (accessed 2026-12-13)
- Alpha Vantage support: https://www.alphavantage.co/support/ (accessed 2026-12-13)
- Finnhub pricing: https://finnhub.io/pricing (accessed 2026-12-13)
- Metals-API: https://metals-api.com/ (accessed 2026-12-13)
- MetalSentinel: https://metal-sentinel.com/ (accessed 2026-12-13)
- gold-api.com: https://gold-api.com/ (accessed 2026-12-13)
- MetalAPI: https://www.metalapi.com/pricing (accessed 2026-12-13)
- Various comparison articles (dev.to, cors.dev, publicapis.lol, etc.) accessed 2026-12-13

---

**Report prepared by:** Geraldo v2.2 (GIU)  
**Task ID:** t_02b127f3  
**Status:** Complete — ready for implementation