# SEO Bible v3.1-DRAFT: Pure-Doctrine Refactor & Blind-Spot Research Report

**Date:** 2026-12-08  
**Deliverables produced:**
1. `/home/ice/know/SEO_BIBLE_3.1_DRAFT.md` — Pure-doctrine, client-safe tentative v3.1 draft (pending Frank approval; locked `SEO_BIBLE_3.0.2.md` untouched)
2. `/home/ice/know/research/tricon-empirical-ledger.md` — Internal companion archive holding all peeled-out TriCon client specimens, Wave 1–2 scorecards, and private repo logs
3. `/home/ice/know/research/seo-bible-3-1-blindspot-research-and-draft-20261208.md` — This report

---

## objective

Execute both user-approved upgrades on top of the December 8, 2026 `SEO_BIBLE_3.0.2.md` audit:
1. **Peel TriCon lab logs & client specimens out of the Bible** into a dedicated internal ledger (`research/tricon-empirical-ledger.md`) so the Bible becomes clean, pure, shareable doctrine without losing any audit trail.
2. **Research and integrate the top late-2026 blind spots** into a tentative **`SEO_BIBLE_3.1_DRAFT.md`**:
   - OpenAI Product Feeds / ACP & ChatGPT Commerce Spec (Dec 2026)
   - Off-site consensus, Reddit & YouTube as AI-citation sources
   - Multi-platform local map-card feeds beyond GBP/Yelp (Apple Business, Bing Places, Foursquare/verticals)
   - Cloudflare `Markdown for Agents` (`Accept: text/markdown`)

---

## summary

`SEO_BIBLE_3.1_DRAFT.md` merges every verified late-2026 correction from the `3.0.3-DRAFT` audit with **three new primary-source-backed doctrine sections (§1.8, §2.3, §3.4)** and a **pure-doctrine refactor** that moves all private client names/scorecards (`Print Junkie AZ`, `Maza`, `Root & Rifle`, `PR #20`, Wave 1A/2A tables, task IDs) into `research/tricon-empirical-ledger.md`.

**Key verified findings folded into `3.1-DRAFT`:**
1. **OpenAI Product Feeds / ACP (§1.8):** Directly verified from `developers.openai.com/commerce/specs/file-upload/products`. Stable schema requires **11 fields** (9 basic product data + `target_countries` + `store_country` out of 48 total), delivered via SFTP, file upload, hosted URL, or REST (`POST /product_feeds`) as full snapshots. Separates **Discovery**, **Ads**, and **Checkout** (checkout requires a separately enabled integration + `seller_privacy_policy` + `seller_tos`; search=`false` overrides checkout). Critical gotcha: **sale-window / expiration dates do NOT schedule price or availability flips** — feeds must be updated live.
2. **Apple Business & Four-Pillar Local Stack (§3.4):** Directly verified from Apple Newsroom (Mar 24, 2026) — **Apple Business Connect** unified into **Apple Business** on **April 14, 2026**, controlling place cards across **Apple Maps, Safari, Spotlight, Siri, Mail, and Wallet** (plus US/CA Maps local ads). Paired with GBP, **Bing Places for Business**, and **Foursquare/Yelp** as the mandatory four-pillar local map-card stack.
3. **Reddit, YouTube & Off-Site Consensus (§2.3):** Multi-engine 2026 studies (Peec AI 30M-source study, Profound, Agenzy) show **Reddit** is the #1 cited UGC domain across Google AI Overviews, AI Mode, and Perplexity, while **YouTube** is heavily cited in **Google AI Overviews / AI Mode** (rarely in ChatGPT). Added honest correlational framing + strict anti-astroturfing / anti-parasite-SEO guardrails.
4. **Cloudflare `Markdown for Agents` (§1.3, §9.4):** Directly verified from Cloudflare Docs & Blog (Feb 12, 2026). Converts HTML → Markdown on-the-fly via HTTP content negotiation (`Accept: text/markdown`, `Vary: accept`, `x-markdown-tokens`, default `Content-Signal: ai-train=yes, search=yes, ai-input=yes`), cutting token weight ~80% for requesting agents (e.g., Claude Code, OpenCode). Framed as optional content-negotiation hygiene (never UA-sniffing/cloaking; not a proven Google ranking boost).

---

## claims

| claim_id | statement | evidence_refs | confidence | status |
|----------|-----------|---------------|------------|--------|
| C1 | OpenAI’s Stable Product Feed schema (`developers.openai.com/commerce/specs/file-upload/products`) requires 11 discovery fields (`item_id`, `title`, `description`, `url`, `brand`, `seller_name`, `image_url`, `availability`, `price`, `target_countries`, `store_country`), supports SFTP/upload/hosted URL/REST (`POST /product_feeds`), and separates Discovery, Ads, and Checkout tracks. | E1, E2 | high | supported |
| C2 | OpenAI’s Stable Product Feed contract explicitly states that sale-window, expiration, and availability dates do NOT schedule price or availability changes — merchants must update live feed values. | E2 | high | supported |
| C3 | Apple unified Apple Business Connect into **Apple Business** on April 14, 2026 (200+ countries/regions), controlling business presence across Apple Maps, Mail, Wallet, Siri, Safari, and Spotlight, with local Maps ads in US/CA. | E3, E4 | high | supported |
| C4 | Multi-engine 2026 citation studies (Peec AI, Profound, Agenzy) show Reddit is the top-cited UGC domain across Google AI Overviews and Perplexity, while YouTube is heavily cited in Google AI Overviews/AI Mode and rarely in ChatGPT. | E5 | medium-high (correlational) | supported |
| C5 | Cloudflare’s `Markdown for Agents` (launched Feb 12, 2026, Pro/Business/Enterprise) converts HTML to Markdown via `Accept: text/markdown` content negotiation (`Vary: accept`, `x-markdown-tokens`, `Content-Signal` header); Google’s John Mueller criticized parallel bot-only markdown versions as unnecessary. | E6, E7 | high | supported |
| C6 | All internal TriCon specimens, Wave 1–2 scorecards, and private repo references were preserved in `research/tricon-empirical-ledger.md` and cleanly removed from `SEO_BIBLE_3.1_DRAFT.md`. | E8, E9 | high | supported |

---

## evidence_index

| evidence_id | source_label | source_url / path | provenance | excerpt / support note |
|-------------|--------------|-------------------|------------|------------------------|
| E1 | OpenAI Commerce Partner Playbook — Product Feeds | `https://developers.openai.com/commerce/specs` | `web_extract` (2026-12-08) | Confirms Commerce Partner Playbook tracks: Submit product feeds, Cloud browser access, Accept payments, Build a plugin, Sign in with ChatGPT, Claim your business. |
| E2 | OpenAI Product Feed Schema (Stable) | `https://developers.openai.com/commerce/specs/file-upload/products` | `web_extract` (2026-12-08) | Confirms 11 required discovery fields (of 48 total), separate Ads & Checkout requirements (`is_eligible_checkout`, `seller_privacy_policy`, `seller_tos`), no placeholder strings, and no date-scheduled price/availability flips. |
| E3 | Apple Newsroom — Introducing Apple Business | `https://www.apple.com/newsroom/2026/03/introducing-apple-business-a-new-all-in-one-platform-for-businesses-of-all-sizes/` | `web_extract` (2026-12-08) | Confirms April 14, 2026 launch across 200+ countries/regions covering Apple Maps, Mail, Wallet, Siri, plus US/CA Maps local ads. |
| E4 | Local Map Listings Stack Guides (2026) | `https://www.creativewebworks.ca/blog/bing-places-apple-business-connect`, `https://scoutrival.com/blog/local-listings-stack-ai/` | `web_search` (2026-12-08) | Confirms Apple Business Connect → Apple Business rebrand and four-pillar local stack (Google, Apple, Bing Places, Foursquare). |
| E5 | 2026 AI Citation Studies (Peec AI, Profound, Agenzy) | `web_search` results (Aug–Nov 2026) | `web_search` (2026-12-08) | Corroborates Reddit #1 UGC citation share across AI Overviews & Perplexity and YouTube concentration in Google AI Overviews vs near-zero in ChatGPT. |
| E6 | Cloudflare Docs & Blog — Markdown for Agents | `https://developers.cloudflare.com/fundamentals/reference/markdown-for-agents/`, `https://blog.cloudflare.com/markdown-for-agents/` | `web_search` (Exa extract, 2026-12-08) | Confirms Feb 12, 2026 launch, `Accept: text/markdown` content negotiation, `x-markdown-tokens`, default `Content-Signal` header, ~80% token reduction, Pro/Business/Enterprise availability. |
| E7 | Search Engine Journal & InfoQ — Cloudflare Markdown & Mueller response | `https://www.searchenginejournal.com/cloudflares-new-markdown-for-ai-bots-what-you-need-to-know/567339/`, `https://www.infoq.com/news/2026/03/cloudflare-crawler/` | `web_search` (Exa extract, 2026-12-08) | Documents content negotiation vs UA-sniffing distinction and John Mueller’s skepticism of parallel markdown-for-bots. |
| E8 | Internal Empirical Ledger | `/home/ice/know/research/tricon-empirical-ledger.md` | Local `write_file` (2026-12-08) | Preserves all TriCon specimens, Wave 1A/1B/1C/2A tables, PR #20, and task IDs. |
| E9 | Pure-Doctrine Bible Draft v3.1 | `/home/ice/know/SEO_BIBLE_3.1_DRAFT.md` | Local `write_file` (2026-12-08) | 0 private client scorecards or internal task IDs; retains all universal §1–§11 doctrine + §1.8, §2.3, §3.4. |

---

## gaps

1. **Google December 2026 Core & Spam Updates:** Spam update launched Dec 8, 2026; preannounced Core Update has not begun rolling out yet — re-verify in late Dec / early Jan 2027.
2. **OpenAI Business Profile (`create-business-profile`) rollout scope:** Linked in OpenAI’s Commerce Partner Playbook nav, but merchant eligibility/region gating should be verified when onboarding a live retail client.
3. **Consumer-app UI parity (R2) & prod-apex ablation:** Tracked in `research/tricon-empirical-ledger.md` as optional internal Wave 3 experiments.

---

## confidence

- **level:** `high`
- **rationale:** Every new technical spec in `SEO_BIBLE_3.1_DRAFT.md` (OpenAI 11-field product feed schema, Apple Business unification, Cloudflare Markdown for Agents) is backed by direct primary-source extraction, and correlational UGC/citation findings (§2.3) are explicitly framed as correlational with anti-spam guardrails.

---

## recommended_next_actions

1. **Frank review & lock:** Inspect `SEO_BIBLE_3.1_DRAFT.md` and `research/tricon-empirical-ledger.md`.
   - Reply **"lock 3.1"** to promote `SEO_BIBLE_3.1_DRAFT.md` → locked `SEO_BIBLE_3.1.md` (and supersede `3.0.3_DRAFT` + `3.1_DRAFT`).
2. **Post-rollout delta (late Dec 2026):** Check Google Search Status Dashboard once the Dec 2026 Core & Spam updates complete.
