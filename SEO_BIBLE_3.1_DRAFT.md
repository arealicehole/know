# The SEO & Agentic Commerce Bible

**Third Edition — TENTATIVE DRAFT 3.1 (Pure Doctrine — Pending Approval)**

**Version:** 3.1-DRAFT  
**Draft assembled:** December 8, 2026  
**Prior locked edition:** 3.0.2 (`SEO_BIBLE_3.0.2.md` — locked November 26, 2026)  
**Status:** **TENTATIVE DRAFT — PENDING APPROVAL.** Until locked, `SEO_BIBLE_3.0.2.md` remains the active ops ruler.  
**Scope:** Pure, client-safe, agency-portable operational doctrine. Internal client specimens, citation scorecards, and private repo logs have been moved to the separate internal companion ledger (`research/tricon-empirical-ledger.md`). No commercial pricing / rate cards / placement guarantees appear in this document.

> **SUPERSEDED 2026-12-08** — locked edition is `SEO_BIBLE_3.1.md`.

### Changelog
| Date | Ver | Change |
|------|-----|--------|
| 2026-06-24 | 2.0 | Second Edition: Information Gain, restaurant Core 30 playbook, UCP/ACO merge |
| 2026-10-14 | 2.1 | **§8** News desks, headline aggregators & legislative trackers (media gate vs Core 30 / full UCP) |
| 2026-10-30 | **3.0 LOCK** | Chat-UI / answer-engine discovery doctrine: multi-engine/edge-200, directories-as-answer-sources, commerce handoff reality, schema-as-entity framing, verification protocol (§9), identity vs transaction surfaces (§1.6), GMC/UCP eligibility doctrine (§1.7), `/llms.txt` honesty (§1.5) |
| 2026-11-16 | **3.0.1 LOCK** | **§1.2.1** two-branch Product/Offer completeness (fixed SKU vs quote/custom; `validFrom`/`validThrough`/`priceValidUntil` classified Recommended not Required; stale end-date suppression warning) |
| 2026-11-26 | **3.0.2 LOCK** | Brave Search + Bing Webmaster as AI-answer **index-membership** paths (**P11**, §1.3 table, §9.2/§9.4 verify + do-not-claim, §10 answer-index column, §11 slots 13–16) |
| 2026-12-08 | **3.1-DRAFT** | **Pure-doctrine refactor + late-2026 audit + 3 blind-spot modules.** Peeled internal client lab logs out to `research/tricon-empirical-ledger.md`. Added: Google late-2026 Core/Spam cadence & Dec 2026 AI Search guidance; `FAQPage` rich-result deprecation (May 2026) & `Speakable` BETA scope; GSC Generative AI Performance Report (clicks/impressions/CTR, Dec 2026) + 3-plane telemetry separation; crawler/WAF precision (`Perplexity-User`, Cloudflare Bot Fight Mode, `Content-Signal`, `Markdown for Agents`, Anthropic 3 subprocessors, 7-member IndexNow registry, `Bingbot`-handles-Copilot); **P12** (offer stack ≠ discovery ranker when place/authority is weak); **§1.8 OpenAI Product Feeds / ACP & ChatGPT Commerce Spec**; **§2.3 Off-Site Consensus, YouTube & Community/UGC Citations**; **§3.4 Multi-Platform Local Feeds & Map-Card Infrastructure** (Apple Business, Bing Places, Foursquare/aggregators); synced §7/§10/§11; added §4/§5/§6 honesty guardrails. Pending approval. |

### Edition rules
- **Complete, pure-doctrine resource** — full universal technical body retained (§1–§11); internal client telemetry lives in `research/tricon-empirical-ledger.md`, not here.
- **No commercial pricing or placement guarantees** — rate cards, SOWs, and sales packages stay outside this Bible.
- **Honesty standard** — distinguish verified vendor mechanics from correlational studies; never claim any single lever guarantees AI recommendation or citation.

---

## The Core Thesis

The search landscape has split into two parallel systems that must be optimized simultaneously:

- **Human Layer:** Rewards first-hand experience, originality, visual proof, and genuine **Information Gain**.
- **Agent Layer:** Rewards clean, structured, machine-readable data (UCP manifests, schema, specs/feeds, SSR HTML) **and** retrieval into big-box **chat UIs** (ChatGPT, Claude, Gemini / AI Overviews / AI Mode, Perplexity, Microsoft Copilot, Grok).

**Golden Rule (2026)**  
> Humans want stories and proof. Agents want structured data. The winners serve both while adding real new information that didn’t exist before.

Google’s December 2025, March 2026, May 2026, and **November 2026** Core Updates — alongside four 2026 spam updates (March, June, August, September), the **December 2026 Spam Update** (launched Dec 8, 2026), and the **preannounced December 2026 Core Update** (posted Nov 24, 2026, targeting longer/more complex questions and personalized results) — have all reinforced this direction. Generic or rephrased content is systematically demoted. Google’s December 2026 AI Search guidance confirms that AI Overviews and AI Mode build on core Search ranking/quality systems, average AI Mode queries are **~3× longer** than classic Search queries, and **~1 in 5 AI Mode searches globally are multimodal** (voice, images, or documents).

### Chat-UI / answer-engine discovery principles

Local businesses and publishers increasingly win **inbound from chat products**, not only classic blue links. Treat chat discovery as first-class doctrine.

**Operator principles (late 2026)** — confidence tags from primary docs and empirical testing, not marketing:

| ID | Principle | Confidence |
|----|-----------|------------|
| P1 | Local answers are **retrieval-first** — if crawlers cannot fetch you, chat cannot cite you | verified |
| P2 | `robots.txt` Allow is necessary but **not sufficient** — answer-engine UAs must get **HTTP 200 at the edge** | verified |
| P3 | **Intent match / Information Gain** correlates more with citation than classic authority proxies alone | likely (correlational studies; not lab causation) |
| P4 | **Entity clarity** (NAP, typed schema, resolving `sameAs`) disambiguates which business is meant | likely |
| P5 | **Reviews, directories & off-site consensus** (GBP, Apple Business, Bing Places, Yelp, Reddit, YouTube) feed recommendations — off-site profiles and communities are **direct answer sources**, not just citation badges | verified / likely |
| P6 | Ship **two surfaces**: **identity / place-authority** (who/where/hours/category/proof) + **transaction / machine-offer** (prices, offers, how to buy/book/call) | verified |
| P7 | Machine manifests (`llms.txt`, UCP, specs/feeds) should be **linked from first-contact** pages agents actually fetch | likely |
| P8 | `/llms.txt` is a useful **convention** and identity cheat-sheet — **not** a documented universal ranking input | verified |
| P9 | Optimize for **multi-engine parity** (ChatGPT, Claude, Perplexity, Gemini/AI Mode, Copilot, Grok) — one-bot stacks are incomplete | likely |
| P10 | Commerce path in chat is mostly **discover / compare / hand off** to the merchant via structured product feeds — not universal in-chat checkout | verified (vendor direction 2026) |
| P11 | **Answer-index membership** is a distinct lever from robots/edge-200. Submission surfaces (Brave submit-url, Bing Webmaster Tools sitemap/URL inspection, optional IndexNow, GSC) tell an engine to *look*; robots/edge-200 tell it it *may fetch*. Ship both. | verified (operator mechanics); citation effect is **not** guaranteed |
| P12 | **Retrieval vs offer reliability:** Machine/offer stacks (`llms.txt`, UCP, specs) act as **offer-reliability insurance once retrieved** — they do not overcome a weak **place/authority graph** (street NAP, ratings, directory density, geo-intent URLs) on open discovery queries. | verified (empirical ablation & autopsy; prod-discovery causation still open) |

**Do not claim:** any single lever guarantees ChatGPT (or any engine) will recommend you. Measure (§9). Correlation ≠ causation. **Submit URL ≠ citation** — Brave re-fetch and Bing/IndexNow are discovery hints only.

### Which section applies?

| Site type | Primary ruler | Do **not** force |
|-----------|---------------|------------------|
| Local service / restaurant | §3 Local SEO + §4 Restaurant playbook | Full news-desk checklist |
| First-party e-com / checkout | §1.1 UCP + §1.2.1 Offers + §1.8 OpenAI Feeds + §6 ACO | Fake media schema if you only sell SKUs |
| **News desk / headline aggregator / legislative tracker** | **§8 (Media & Aggregators)** | Core 30 neighborhood pages, Menu schema, full UCP unless checkout exists |
| Hybrid (media + affiliate directory, no checkout) | **§8** + affiliate rules in §8.8 | Full Product catalog UCP |

---

## 1. Technical Architecture

### 1.1 Universal Commerce Protocol (UCP)

**Status:** Live as a **formal commerce standard** (Google-led UCP line; public spec activity from January 2026 / NRF era) and expanding across merchant and agent surfaces.

**Gate:** Full UCP at `/.well-known/ucp` + checkout/fulfillment specs is **mandatory only when first-party checkout exists**. Media-only and aggregator sites: see **§8.9 UCP gate** — ship `llms.txt`, feeds, and structured indexes; do **not** fail a news node for missing merchant UCP.

Merchants (with checkout **or clear order/handoff paths**) should expose a machine-readable manifest at `/.well-known/ucp` declaring capabilities for discovery, checkout **or handoff**, fulfillment, discounts, and order management where real.

**2026 commerce reality (chat UIs)**
- **Google / Gemini / AI Mode path:** UCP + **Merchant Center** product surfaces power discovery and agent-ready offers. Self-hosted UCP is the on-site half; official merchant feeds are the network half when eligible (§1.7).
- **ChatGPT commerce direction (2026):** OpenAI retired native in-chat Instant Checkout from general chat in spring 2026 and pivoted toward **discovery, comparison, and merchant handoff** backed by **OpenAI Product Feeds / ACP** and **ChatGPT Apps / Plugins** (§1.8). Do **not** write doctrine as “every chat has universal in-chat checkout,” and do **not** write it as “checkout is dead forever.” Merchants still need honest order paths (hosted checkout links, phone, marketplace, booking).
- **Honesty rule:** Never invent cart/Stripe/checkout in UCP. Restaurants may declare pickup/delivery partners and phone; local services may declare payment links, quote forms, and phone; media follows §8.9.

**Requirements (checkout / handoff sites)**
- Real products/services with **real prices** when prices exist
- Real-time or regularly synced inventory/availability when claimed
- Clear order or inquiry URLs (hosted checkout, booking, phone `tel:`, marketplace)
- Support for Agent Payments Protocol (AP2) tokens **only when you actually take agent payments**
- Rate limiting to prevent scraper abuse without blocking verified answer bots (§1.3)

**Self-hosted vs official feeds:** On-site `/.well-known/ucp` and `/api/specs` are **not** substitutes for **Google Merchant Center** (§1.7) or **OpenAI Product Feeds / ACP** (§1.8) when those programs apply. Ship both layers when eligible; never pretend a local JSON route is the network feed.

### 1.2 Schema Strategy

Agents and answer engines use structured data as **identity + quotable facts** (who, where, what, price, hours, actions) — a machine-readable label on real content. Schema is **not** a substitute for Information Gain, and it is **not proven as a chat-citation ranker** by itself.

**Framing**
- **Do:** typed entity (`LocalBusiness` / `Restaurant` / `Organization` / `NewsMediaOrganization`), complete NAP, `openingHours`, `Offer`/`price` when true, `Menu`/`MenuItem` for restaurants, visible Q&A (optional `FAQPage` for agent/LLM clarity — see deprecation note below), resolving `sameAs`, `aggregateRating` only with real reviews.
- **Do not:** treat JSON-LD as a ranking cheat code; ship schema that contradicts visible HTML; invent addresses, ratings, or checkout; promise Google SERP FAQ rich results (deprecated May 2026).

**Recommended schemas by use case:**
- E-commerce / Data sites → `Dataset` + `Product`/`Offer` where true (§1.2.1)
- Restaurants & Local Services → `Restaurant` or `LocalBusiness` + `Menu` + `MenuItem` + `Offer` prices when published
- **News desks / aggregators / legislative trackers → `NewsMediaOrganization` + honest page types (`CollectionPage` / `ItemList` / `Dataset`); see §8.1–§8.2**
- Transactional actions → `potentialAction` (`ReserveAction`, `BuyAction`, `OrderAction`)
- Voice optimization (scoped) → `Speakable` (**BETA** in Google Search Central as of Sep 2026 — scoped to **U.S. English news/article publishers** for Google Assistant topical news TTS, **not** general local-service voice SEO)
- `FAQPage` (**deprecation note**) → Google **ended FAQ rich results** in May 2026 and dropped GSC FAQ reporting / Rich Results Test support (June–August 2026). Keep `FAQPage` JSON-LD only as an **optional machine/LLM Q&A clarity layer** when the page visibly answers real customer questions; never sell it as a Google SERP rich-result win.
- Disambiguation → `sameAs` to **authoritative profiles that resolve** (official social, GBP/Maps URL, Apple Business / Bing Places / major directories). Dead links fail the graph.

### 1.2.1 Product / Offer completeness (merchant listings + fixed-SKU honesty)

**When this applies:** first-party **fixed-price** SKUs/packs marked up as `Product` + `Offer` (or `Offer[]`) — catalog goods with stable `$`, image, and buy/order URL. **Does not** turn every local service into a Product Offer. Aligns with **§1.6** (identity vs transaction) and **§1.7** (SKU-shaped GMC free listings only; no Google UCP checkout for services / personalized / install).

#### Two-branch rule (required shape)

| Branch | When | What to ship | What not to ship |
|--------|------|--------------|------------------|
| **A — Fixed SKU** | Real catalog price exists and matches checkout/HTML/SoT | Complete Product `Offer` (below) | Fake “sale” windows; dual prices; AggregateOffer-only if GSC still wants per-Offer `price` |
| **B — Quote / custom / install** | Empty pricing, “from quote,” labor-only, personalized | `Service` (or `LocalBusiness`) + honest handoff (`potentialAction` Contact/Order, phone, on-site UCP quote path) | Fake `price` on Product Offer; priceless Product theater; GMC feed rows for custom install |

**Do not collapse a local service shop into “everything is a Product Offer.”** Fixed packs → Branch A. Custom/quote/install jobs → Branch B.

#### Branch A — Offer field stack

**Required (Google merchant-listing Offer core — critical)**
- `price` + `priceCurrency` (ISO 4217) matching visible HTML and the single price source of truth (order UI / UCP / specs).
- Prefer discrete `Offer` rows per tier over `AggregateOffer` alone when GSC flags missing `price`.
- `url` to the real product/order page for that offer.

**Recommended (Google docs — not Required; ship when true)**
- `availability` (`InStock` / etc.), `itemCondition` (`NewCondition` for new goods)
- `shippingDetails`, `hasMerchantReturnPolicy` → real `MerchantReturnPolicy` (honor what you publish)
- **Sale-duration / price window** (Google classifies as **Recommended** — **not** a Required set):
  - `validFrom` — start of the (sale) price validity (ISO 8601)
  - `validThrough` and/or `priceValidUntil` — end of validity
  - **Operator rule:** use these when the price is **time-bound** (promo / known horizon). Pair start + end. **Never ship a stale `priceValidUntil` / past end date** — Google warns the listing **may not display**.
  - **For fixed non-promo catalog rates:** these fields are **optional**. If you *do* publish an end date (e.g. catalog horizon), also publish `validFrom` and keep the end **in the future**. GSC may email **non-critical** “missing field: `validFrom`” when an end date exists without a start — fix hygiene, do not rebrand as “Google requires validFrom on every Offer.”

**Hard honesty & surface alignment**
- Schema prices **must match** HTML/SoT. Dual prices = Bible fail.
- Product-page / catalog JSON-LD is the surface merchant-listing structured data reads; on-site UCP/specs must match the exact same dollars and currency.
- Complete Offer schema **≠** GMC free-listing win **≠** AI Mode / Gemini checkout eligibility (**§1.7** still governs).

**Verify:** Live parse every Branch-A Offer for `price` + `priceCurrency` (and paired non-stale validity dates if used); keep Branch-B services free of invented `$`; validate fixes in GSC (recrawl lag is normal; non-critical ≠ ranking emergency).

### 1.3 Crawler Access, WAF Hygiene & Index Membership

Do not accidentally block answer-engine crawlers. Blocking retrieval bots reduces visibility in chat UIs and agentic surfaces.

**Split policy (explicit decision, not an accident)**

| Class | Examples | Default posture |
|-------|----------|-----------------|
| **Answer / browse / citation** | `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Googlebot`, `Bingbot` | **Allow** + prove **edge HTTP 200** (note: `Perplexity-User` is user-triggered and generally ignores `robots.txt`; allowlist published IP JSONs `perplexitybot.json` / `perplexity-user.json` on strict WAFs) |
| **Training / grounding extended** | `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider` | **Allow unless client policy says otherwise** — record the choice |
| **Grok / xAI** | Confirm real UA from **your** logs (`xAI-Bot` / `GrokBot` seen in third-party lists; no verified official xAI crawler spec) | Default-allow if unknown; do **not** claim Grok honors robots blocks without evidence. X/Twitter presence is a **separate channel**, not a robots.txt substitute. |

**Edge acceptance test (HARD)**  
`robots.txt` Allow is **necessary but not sufficient**. Cloudflare and other WAFs can challenge or block AI bots even when `robots.txt` allows them.

- **Cloudflare AI defaults (narrow, not global):** New domains may default Training/Agent classes blocked **on pages that display ads**; Search class tends to stay allowed. Do **not** teach “Cloudflare blocks all AI for everyone.”
- **Cloudflare Bot Fight Mode trap:** Standard Cloudflare **Bot Fight Mode** cannot be bypassed by WAF custom `Skip` rules; if it challenges answer bots, disable it or move to **Super Bot Fight Mode** with explicit skip rules + AI Crawl Control allowlists.
- **Cloudflare `Content-Signal` (`search` / `ai-input` / `ai-train`):** Preference hint only — **not** an enforcement mechanism or universal standard (Google confirmed July 2026 it does not use `Content-Signal` or `llms.txt`).
- **Cloudflare `Markdown for Agents` (`Accept: text/markdown`):** Launched Feb 2026 (Pro/Business/Enterprise, converts HTML → Markdown on-the-fly via HTTP content negotiation on the same URL, returning `Vary: accept` and `x-markdown-tokens`; reduces token weight ~80% for agents that request it, such as coding agents). Treat as **optional agent-consumption hygiene** via strict content negotiation — **never** UA-sniff or serve parallel bot-only pages (Google warns against bot-only parallel versions), and do **not** treat it as a proven ranking boost.
- **Operator rule that always holds:** curl key URLs with answer-engine UAs and require **HTTP 200** on home + money pages. Fix WAF/Bot Fight/custom rules before blaming content.

**Minimum robots posture (answer visibility):** Explicitly allow `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Googlebot`, and `Bingbot` — especially on sites with WAF history.

**Index-membership vs robots posture — distinct levers (P11)**  
`robots`/edge-200 are **necessary** for any crawl path. They do **not** put you in an answer engine's index by themselves.

| Surface | What it is | What it feeds (honest) | Notes |
|---------|------------|------------------------|-------|
| **Brave submit-url** (`search.brave.com/submit-url`) | Public one-URL **re-fetch hint** (no account, no sitemap upload, no webmaster console) | Brave's independent index → **Claude web search** path (Anthropic Trust Center lists **Brave Search**, plus **TurboPuffer** and **Parallel Web Systems**, as web-search subprocessors — **verified**; Bing powers Claude image results) | Brave crawler is **not** UA-differentiated; Brave **follows Googlebot robots posture** — block Googlebot ⇒ block Brave. Re-fetch ≠ guaranteed index or citation. |
| **Bing Webmaster Tools** + optional **IndexNow** | Account + property verify; sitemap + URL Inspection + **AI Performance** report; IndexNow ping (≤10k URLs/POST when used) | Bing index (`Bingbot` handles Search, Copilot, and grounding — **no separate Copilot crawler**) → **Microsoft Copilot** & Bing AI summaries (**verified**); **ChatGPT Search** path is **likely** (dominant public channel; OpenAI does **not** vendor-name Bing as the sole index) | Official IndexNow registry (late 2026, 7 participants): **Bing, Yandex, Naver, Seznam, Yep, Internet Archive, Amazon (`Amazonbot`)**. **IndexNow does NOT reach Google, Gemini, Brave, Claude, OpenAI, or Perplexity.** Bing Webmaster Guidelines warn JS/CSR critical content may be excluded from AI grounding. |
| **Google Search Console** | Sitemap + Request indexing + **Generative AI Performance Report** (AI Overviews & AI Mode clicks/impressions/CTR, Dec 2026) | Google index → **Gemini / AI Overviews / AI Mode** | Not a Brave/Bing substitute |

### 1.4 First HTML / SSR rule (all content products)

**Hard rule for agent and crawler discovery:** Primary listing surfaces (homepage, money pages, section hubs, day archives) must ship core copy, prices, and links in the **first HTML response**. Client-only JS injection from third-party hosts is an **agent fail** even if humans eventually see content. Corroborated by Bing Webmaster Guidelines (2026): *"Content that cannot be reliably rendered may not be indexed or selected for grounding results."* Detail for media nodes: **§8.4**.

### 1.5 `/llms.txt` (identity cheat-sheet)

Ship `/llms.txt` (optional `/llms-full.txt`) as a **hand-authored** identity brief: legal/trading name, NAP, hours, categories/services, phone, key URLs, agent endpoints (`/.well-known/ucp`, feeds, specs), citation/training stance.

| Truth | Doctrine |
|-------|----------|
| Useful convention widely adopted by operator sites | **Yes — ship it** on agent-facing local, restaurant, media, and catalog nodes |
| Documented universal ranking input across major engines | **No** (Google confirmed July 2026 it does not use `llms.txt`) |
| Required to receive chat inbound or forced-URL offer extraction | **No** — empirical testing shows visible HTML prices + core NAP carry extraction when retrieved; prod-discovery causation remains unproven |
| Platform auto-generated stubs (`Shopify Agent Instructions`, `Wix MCP`) = hand-authored shop facts | **No** — platform stubs omit local NAP/pricing facts; always audit hand-authored shop facts separately from platform stubs |
| Replaces schema, SSR content, prices, or edge-200 | **No** |

Media-specific profile requirements remain in **§8.6**.

### 1.6 Two surfaces: identity / place-authority + transaction / machine-offer

Full agent visibility for local businesses is **two axes**. Score and ship them separately.

| Axis | Job | Typical artifacts |
|------|-----|-------------------|
| **Identity / Place-Authority** | Who / where / when / category / proof (drives **retrieval & discovery**) | `/llms.txt`, typed LocalBusiness/Restaurant, **street-level NAP**, hours, `sameAs`, visible Q&A, real `aggregateRating`, real photos, GBP + Apple Business + Bing Places + Yelp density, off-site consensus (§2.3), dedicated geo-intent URLs |
| **Transaction / Machine-Offer** | What it costs / how to act (drives **offer reliability once retrieved**) | `/.well-known/ucp`, visible `$` in HTML, `Offer`/`MenuItem` prices, `/api/specs` or product feeds (§1.7–§1.8), order/book/call URLs |

**Operator rule (P12):** Ship **both axes**, and **do not expect a perfect 6/6 machine-offer stack to compensate for missing place/authority signals** on open discovery queries. Once a page *is* retrieved, visible HTML price chips + core NAP carry offer extraction cleanly.

### 1.7 Google Merchant Center & Google UCP Eligibility Doctrine

Do **not** conflate **on-site** `/.well-known/ucp` with **Google Merchant Center + Google UCP-powered checkout** (AI Mode / Gemini “Buy”).

| Path | Typical local service / custom-goods shop | Rule |
|------|-------------------------------------------|------|
| **On-site UCP** | **Yes** — primary agent transaction layer when you publish prices + honest handoff (payment links, phone, quote) | Ship and keep inventory-honest |
| **Merchant Center free product listings** | **Partial** — only **SKU-shaped** fixed products (stable price, image, product URL, shipping/returns). Custom quote jobs and pure install labor are a poor fit | Optional thin catalog of fixed packs only |
| **Google UCP checkout in AI Mode / Gemini** | **No for core custom/service revenue** | Google’s MC UCP prep marks **services**, **personalized goods**, **installation/setup bundles**, and **special/freight shipping** ineligible for agentic checkout |
| **GBP + directories + on-site identity/transaction** | **Yes** | Still the local discovery backbone; chat recommendations are not “GMC magic” |

**Do say:** “We ship an on-site commerce manifest agents can fetch.” / “Fixed SKU-shaped products *may* qualify for GMC free listings if they meet feed rules.”  
**Do not say:** “Sign up for Merchant Center UCP and chat will check out custom services/installs.” / free-listing placement guarantees.

### 1.8 OpenAI Product Feeds, ACP & ChatGPT Commerce Spec (Late 2026)

For merchants selling **purchasable physical/digital SKUs**, OpenAI’s Commerce Partner Playbook (`developers.openai.com/commerce`) separates **discovery**, **Ads**, and **checkout** into distinct tracks built on top of a single structured **Product Feed**.

**Three separate tracks (do not conflate):**
1. **Product Discovery (default):** Structured catalog feed submitted via **SFTP, file upload, hosted URL, or REST API (`POST /product_feeds`)**. Uses **full-snapshot feeds** (overwrite shard filenames in place as source of truth).
2. **Ads:** Separate eligibility & schema requirements (`developers.openai.com/ads/product-feeds`, `is_ads_eligible`).
3. **Checkout / Plugins:** Native in-chat Instant Checkout was retired from general chat in spring 2026; checkout now requires a separately enabled integration (`is_eligible_checkout=true` + `seller_privacy_policy` + `seller_tos`; search set to `false` overrides checkout) or a **ChatGPT Plugin / App** (`build-a-plugin`, `enable-browser-access`, `accept-payments`).

**Required Discovery Feed Core (11 required fields out of 48 in Stable schema):**
- **Basic product data (9):** `item_id` (stable unique ID per variant — never reuse), `title` (≤150 chars), `description` (plain text, ≤5,000 chars), `url` (stable HTTPS PDP, variant-selected), `brand`, `seller_name`, `image_url` (direct JPEG/PNG), `availability` (`in_stock` | `out_of_stock` | `pre_order` | `backorder` | `unknown` — blank rejects row), `price` (e.g. `79.99 USD`).
- **Geo tagging (2):** `target_countries`, `store_country`.
- **Business profile:** Claim merchant profile via OpenAI’s Commerce Partner Playbook (`create-business-profile`) where available.

**Critical operational gotchas (OpenAI Stable Spec):**
- **No scheduled price/availability flips:** *"Sale-window dates, expiration dates, and availability dates do not schedule price or availability changes in this contract."* Update current prices and availability in your feed whenever they change.
- **No placeholder strings:** Omit unknown optional fields — never emit `"null"`, `"n/a"`, or `"unknown"` (except where `unknown` is explicitly allowed, e.g., `availability`).
- **Local service / quote-only gate:** Just like GMC (§1.7), OpenAI Product Feeds are for **purchasable SKU catalogs**, not custom quote-only services or pure labor. Keep quote-only local services on honest site/UCP/directory handoffs.

---

## 2. Content Strategy

### 2.1 Information Gain (The 2026 Defensive Standard)

Google’s March, May, and **November 2026** Core Updates (plus the preannounced December 2026 Core Update targeting longer, complex questions) made **Information Gain** one of the strongest ranking signals. Content that merely rephrases what already ranks is systematically demoted.

**Chat-UI & conversational-query note:** Large correlational citation studies find **intent match and unique useful facts** associate with citation more than classic authority proxies alone. Treat Information Gain as a **primary chat-discovery content principle** (backed by correlational evidence — not a claim of lab causation or a guaranteed #1 ranker). Because average AI Mode queries are ~3× longer than classic Search queries (Google Dec 2026), pages answering specific multi-constraint buyer questions (turnaround, minimums, materials, service area, real `$`) outperform generic brochure copy.

**Winning content must contain one or more of:**
- Proprietary data or original research
- First-hand experience and case studies
- Unique tests or experiments
- Novel analysis or insights
- **Local operators:** real prices, real turnaround/service-area facts, real portfolio proof, real FAQs customers ask — not brochure adjectives

**Aggregators:** Pure outbound title farms **fail** this bar. Required gain patterns for media desks are in **§8.3**.

### 2.2 The Mattress Land Structure (Human + Agent Optimized)

Every important money page should follow this pattern:
1. Exact-match H1
2. Strong data hook in the first 100 words
3. Comparison tables or pricing (agents love structured data)
4. Visible Q&A answering real user questions (optional `FAQPage` JSON-LD for agent/LLM clarity — **note:** Google deprecated FAQ rich results and GSC FAQ reporting in May–Aug 2026; do not expect Google SERP FAQ accordions)
5. Visual proof (photos/videos of real work)

**Media exception:** Homepage and section hubs may lead with ranked/tallied headlines and methodology instead of pricing; still ship a data hook + visible Q&A where questions are real. See **§8**.

### 2.3 Off-Site Consensus, YouTube & Community/UGC Citations

On-site perfection alone cannot win open discovery queries if **third-party consensus** ignores your brand. Multi-engine 2026 citation studies (30M+ source analyses across Google AI Overviews, AI Mode, Perplexity, and ChatGPT) show **community threads, video, and third-party comparisons** are major retrieval sources — with sharp engine differences:

| Off-site channel | Primary AI surfaces citing it (2026 correlational) | Operator playbook | Hard guardrails |
|------------------|-----------------------------------------------------|-------------------|-----------------|
| **Reddit & vertical forums** | #1 most-cited UGC domain across **Google AI Overviews, AI Mode, and Perplexity**; meaningful share in **ChatGPT** | Answer real niche/local questions transparently under a disclosed brand or expert account; share genuine specs, pricing realities, and before/after proof; earn real customer mentions | **NEVER astroturf, buy aged accounts, or spam links.** Reddit mods + Google’s 2026 Spam Updates aggressively nuke manipulated UGC. |
| **YouTube (video + transcripts)** | Heavily cited in **Google AI Overviews & AI Mode** (rarely cited in ChatGPT) | Publish short, factual proof videos (shop walk-throughs, real jobs, pricing/process explainers, menu prep) with **clear spoken entities**, accurate captions/transcripts, chapter timestamps, and exact NAP/URL in description | Do not upload AI-slop slideshows; real work + clear spoken facts win transcript extraction. |
| **Third-party lists, local press & niche directories** | Cited across **all 5 major engines** for "best X in [City]" prompts | Earn inclusion in real local roundups, chamber/trade directories, and industry guides; keep NAP and specialty phrasing identical to your site | Avoid paid link farms / parasite-SEO spam placements (targeted by Google 2026 spam updates). |

**Honesty rule:** Off-site citation studies are **correlational**, not guaranteed rankers. Never promise a client "3 Reddit posts = ChatGPT #1." Build authentic proof that humans and answer engines both corroborate.

---

## 3. Local SEO

### 3.1 The Core 30 Structure

Build a local knowledge graph node:
- 1 Homepage
- 3–4 Category pages
- 25–30 specific service pages (one per real offering in your Google Business Profile, targeting real geo + service intent)

**Non-goal for pure media:** Core 30 neighborhood/service pages and GBP restaurant photo rules do **not** apply unless the brand actually runs a local service/restaurant. Auditors: use **§8.12 Explicit non-goals**.

### 3.2 Google Business Profile & Directories as Answer Sources

GBP remains mandatory local infrastructure, and major directories now function as **direct answer sources** inside chat UIs — not merely citation badges.

**Google Business Profile**
- Upload **100+ high-quality real photos** and continue adding new ones weekly
- Maintain perfect NAP consistency (site ↔ GBP ↔ Apple Business ↔ Bing Places ↔ Yelp)
- Respond to every review within 24 hours
- Post at least weekly; enable all relevant attributes
- Ensure the **website URL and phone** on GBP match the site agents fetch

**Yelp → ChatGPT (scoped truth)**
- **Yelp ↔ ChatGPT** integrations surface ratings/reviews and, where enabled, actions such as **Request a Quote** (services) and restaurant flows via **Yelp Guest Manager** (US/CA restaurants on that product — not every local business worldwide).
- Optimize **real** profiles you own (accurate categories, photos, hours, review responses). Do **not** paste vendor marketing multiples (e.g. “3.4× mentions”) into client promises.
- List resolving GBP/Maps, Apple, Bing, Yelp, and social URLs in `sameAs`; dead links fail the graph.

### 3.3 Review Velocity

Fresh reviews (last 30–60 days) carry more weight than raw lifetime count. Build consistent, genuine review systems (QR/SMS/email after service) rather than bought reviews. Review freshness and rating quality feed both Map Pack behavior and directory-powered chat recommendations. Treat third-party "exact star threshold" marketing claims as hypotheses to measure, not guarantees.

### 3.4 Multi-Platform Local Feeds & Map-Card Infrastructure

Google Business Profile alone leaves **Apple, Microsoft, and cross-engine map cards** unguarded. For every local business with a physical or service-area footprint, claim and lock NAP parity across the **four-pillar local stack**:

| Pillar | Platform | What it feeds (2026) | Operator action |
|--------|----------|----------------------|-----------------|
| **1. Google** | **Google Business Profile** | Google Search, Map Pack, Google Maps, AI Overviews, AI Mode, Gemini | Primary hub (§3.2); 100+ photos, weekly posts, review velocity |
| **2. Apple** | **Apple Business** *(unified Apple Business Connect, launched Apr 14, 2026)* | **Apple Maps, Safari, Spotlight, Siri, Wallet, Mail**, plus DuckDuckGo / Apple-ecosystem local lookups (local Maps ads available in US/CA) | Claim Place Card (free), verify NAP/hours/categories, upload real photos & Showcases, add action links (Order/Reserve/Book) |
| **3. Microsoft** | **Bing Places for Business** | **Bing Maps, Microsoft Copilot, Edge local cards**, and **likely** ChatGPT local/search grounding | Claim & verify (supports GBP sync, then manually audit categories/hours/URL), pair with Bing Webmaster Tools (§1.3) |
| **4. Aggregators & Verticals** | **Foursquare, Yelp, TripAdvisor, OpenTable / Resy** *(as applicable)* | Upstream POI & rating graphs consumed by Apple Maps, ChatGPT, Perplexity, voice assistants, and mapping apps | Claim primary vertical profiles; lock exact NAP/hours/URL parity; never leave legacy addresses or closed numbers alive |

**Operator rule:** Claiming Apple Business + Bing Places + Foursquare/Yelp is free and takes ~1–2 hours per location. Do **not** promise instant map-card placement — treat it as mandatory multi-engine entity hygiene.

---

## 4. Restaurant Local SEO Playbook (6-Month)

### Objective
Dominate the local Map Pack, Google Lens, AI Overviews, and voice/chat assistants while driving direct reservations and orders.

### 6-Month Playbook

**Phase 1 (Months 1–2): Foundation**
- Fully optimize Google Business Profile, Apple Business, Bing Places, and Yelp (categories, attributes, hours, full menu upload)
- Upload 100+ high-quality, appetizing real photos (*note §5: GBP strips EXIF on upload; treat geo-tagging as asset-library hygiene, not a confirmed GBP ranker*)
- Implement `Restaurant` + full `Menu` + `MenuItem` schema (with real visible `$` prices) + `ReserveAction`
- Lock NAP consistency across all four local pillars (§3.4)

**Phase 2 (Months 2–4): Velocity Engine**
- Deploy table QR codes + automated SMS/email review requests
- Target 8–15 new genuine Google reviews per month (plus Yelp where locally dominant)
- Post to GBP weekly; add new dish/interior photos weekly
- Publish short real-food/kitchen YouTube clips with clean spoken dish + city names (§2.3)

**Phase 3 (Months 4–6): Scale**
- Build neighborhood- and cuisine-specific landing pages
- Maintain accurate booking/ordering handoff links (direct pickup, reservation system, delivery partners)
- Monitor GBP Insights, GSC Generative AI Performance Report, and Bing WMT AI Performance

### Expected Results *(historical case-study target range — not a client guarantee; see §9.1 / §9.4)*
- 3–7× increase in Map Pack visibility and phone calls *(observed upside band on under-optimized baselines; never quote as guaranteed lift)*
- Strong performance in visual/multimodal search (Google Lens, AI Mode)
- Improved presence in AI Overviews and chat discovery
- Greater independence from third-party delivery platforms

---

## 5. Visual Search & Multimodal Optimization

- Use high-resolution, well-lit real images (WebP/AVIF preferred)
- Optional EXIF GPS on internal photo libraries *(**honesty note:** Google Business Profile strips EXIF metadata upon upload and EXIF GPS is not a confirmed GBP ranking factor — use as internal asset hygiene only, never as a promised rank lever)*
- Write descriptive alt text and filenames matching local intent (**accessibility + classical image SEO** — do **not** treat alt text as a proven chat-citation lever)
- Upload real, clear location/product/dish images to GBP, Apple Business, and Bing Places (multimodal queries account for ~1 in 5 AI Mode searches globally per Google Dec 2026 data)
- Prefer **real work / real food** photos over stock on proof pages
- **Media desks:** prefer self-hosted or first-party cached heroes; third-party CDN hotlinks are brittle and rights-risky (**§8.11**)

---

## 6. Agentic Commerce Optimization (ACO)

- Structure product data with utility signals (availability, shipping, returns, ratings, materials/specs)
- Maintain a `specs.json` / `/api/specs` file as the source of truth for product attributes (and link it from `/llms.txt` and `/.well-known/ucp`)
- Use bot-defense / honeypot techniques carefully to trap malicious scrapers while allowing legitimate agents *(**guardrail:** never auto-ban verified answer-engine crawlers/IPs via honeypot rules; re-verify the edge-200 bot matrix after any bot-defense change)*
- Align on-site specs with **official network feeds** when enrolled (GMC §1.7, OpenAI Product Feeds §1.8)
- **Media-only sites:** optional lightweight `specs.json` may declare the **content product** (update frequency, license, ad/affiliate products) **without** fake checkout — **§8.9**. Full merchant ACO applies only with first-party commerce.

---

## 7. Current Checklist (v3.1-DRAFT — Pure Doctrine)

**Universal**
- [ ] Every major page contains genuine Information Gain (or media-specific gain per §8.3)
- [ ] Answer-engine crawlers **Allowed** in `robots.txt` (multi-engine list §1.3, incl. `Perplexity-User` & `Bingbot`)
- [ ] **Edge-200:** home + money pages return HTTP 200 to answer-engine UAs (WAF / Cloudflare Bot Fight Mode verified)
- [ ] **Answer-index membership:** Brave submit-url priority pages + `site:` check; Bing WMT verified + sitemap (+ optional IndexNow); GSC verified + sitemap + Request indexing
- [ ] **AI telemetry (3 separate planes):** GSC Generative AI Performance Report (AI Overviews / AI Mode clicks, impressions, CTR) + Bing WMT AI Performance + crawl/referral logs tracked separately (§9.2)
- [ ] No stock photography on key proof pages (local/service)
- [ ] Primary listings/prices present in **first HTML** (not JS-only corpus inject)
- [ ] `/llms.txt` present on agent-facing nodes (**hand-authored** identity brief — not a generic platform stub or ranking promise)
- [ ] Schema = entity + quotable facts matching visible HTML; Product/Offer nodes follow §1.2.1 two-branch rule for fixed-price SKUs; no false promises on deprecated Google FAQ rich results
- [ ] Off-site consensus hygiene: authentic YouTube/video proof and/or community presence where relevant (§2.3) — zero astroturfing

**Local / restaurant (when applicable)**
- [ ] **Identity / Place-Authority axis:** typed LocalBusiness/Restaurant, street NAP (when public), hours, resolving `sameAs`, visible Q&A / real `aggregateRating`, dedicated geo-intent pages
- [ ] **Four-pillar local stack (§3.4):** GBP + **Apple Business** + **Bing Places** + **Foursquare/Yelp** claimed with identical NAP/hours/URL
- [ ] **Transaction / Machine-Offer axis:** visible prices where published; UCP and/or specs with honest handoff (checkout links, phone, marketplace) — **if** taking orders
- [ ] **Product Offer completeness (§1.2.1):** Branch A fixed SKUs — real `price` + `priceCurrency` matching HTML/SoT; recommended companions when true; any published end date paired with `validFrom` and never stale; Branch B quote/custom — no fake Product price
- [ ] UCP manifest live and inventory-synced **if checkout exists**; else honest non-checkout handoff or §8.9 skip
- [ ] Google Business Profile has 100+ real photos + weekly uploads; review velocity system active
- [ ] Full menu + reservation schema implemented (restaurants)
- [ ] Official network feeds enrolled when eligible (GMC §1.7 / OpenAI Product Feeds §1.8) — **SKU-shaped products only**; no Google UCP checkout for custom services/installs

**News desk / aggregator / legislative tracker (when applicable — §8)**
- [ ] `NewsMediaOrganization` (+ `sameAs`, `publishingPrinciples`) on home
- [ ] Honest page types: no fake `NewsArticle` for link-only roundups
- [ ] Homepage + hubs SSR headlines in first HTML
- [ ] First-party RSS and/or JSON (`/data` or `/api`) for headline + bill corpora
- [ ] `/llms.txt` media profile live
- [ ] Sitemap index retains historical day/section URLs (not “last 2 days only”)
- [ ] About, Contact, Privacy, Terms, corrections/ethics (YMYL-adjacent politics)
- [ ] Affiliate: FTC disclosure + `rel=sponsored` where paid; directory ≠ Product catalog
- [ ] Full UCP **only if** first-party checkout; else do not fake merchant manifests
- [ ] Edge-200 for answer bots on home + key hubs

---

## 8. News desks, headline aggregators & legislative trackers

**Use this section when** the product is primarily: political or vertical **news desk**, **headline aggregator**, **day archives of outbound links**, **Bill Watch / legislative tracker**, and/or **affiliate marketplace alongside media** — **without** (or not primarily) first-party restaurant/local service or checkout.

**Do not audit these sites primarily against** §3 Core 30, §4 restaurant playbooks, or full merchant UCP. Cross-apply §1–2 and §5–6 only where marked.

### 8.1 Entity model

**Required (home / org graph)**
| Property / type | Rule | Pass | Fail |
|-----------------|------|------|------|
| `@type` | `NewsMediaOrganization` (or `NewsMediaOrganization` + `Organization`) | Present on home JSON-LD | Generic `WebSite` only, or restaurant types |
| `name`, `url` | Stable brand identity | Match visible brand + canonical host | Mismatch / missing |
| `sameAs` | Authority graph | Wikipedia, official social, official data partners | Empty |
| `publishingPrinciples` | URL to ethics/corrections/editorial | Live first-party page | Missing on YMYL-adjacent politics |
| `logo` | ImageObject | Self-hosted favicon/logo | None |
| Bylines | `Person` (+ `author`) when named writers exist | Real people, `sameAs` when public | Fake Person nodes or stolen bylines |

**Corpus / tracker extras:** Legislative datasets → `Dataset` (`name`, `description`, `isAccessibleForFree`, distribution URL, temporal coverage). Section hubs → `CollectionPage` with `mainEntity` `ItemList`.

### 8.2 When NOT to use `NewsArticle`

| Content shape | Correct types | Incorrect |
|---------------|---------------|-----------|
| Link-only roundup / headline list you do not own full text for | `CollectionPage` + `ItemList` of `ListItem` (`url`, `name`, `position`); optional `WebPage` | `NewsArticle` with invented `articleBody` |
| Original brief / analysis you publish in full | `NewsArticle` or `Article` with real body, date, author | `ItemList` only with no body URL |
| Bill record / tracker row | `Dataset` item, or structured `ItemList`; cite primary legislative source | `NewsArticle` pretending primary reporting |
| Affiliate directory card | `ItemList` / offer listing with disclosure | `Product` catalog implying you stock/ship SKUs you don’t |

**Honesty rule:** Do not fake full-text articles you don’t own. Aggregators earn trust by labeling curation and adding gain (§8.3), not by laundering third-party copy into `NewsArticle`.

### 8.3 Information Gain bar for aggregators

Pure outbound title farms **fail** 2026 Information Gain. **Minimum gain (ship at least two):**
1. **Original briefs** — 1–3 sentence desk framing, not source lede paste.
2. **Scoring / rewrite methodology** — documented, linked from `/llms.txt` and About.
3. **Proprietary tallies** — counts, streak stats, topic heat, vote-line aggregates you compute.
4. **Legislative / beat datasets** — normalized bill IDs, status, desk tags, first-party JSON/CSV.
5. **Corrections & selection log** — what was added/removed and why (E-E-A-T).

### 8.4 SSR / first-HTML rule (HARD FAIL)

| Surface | Pass | Fail |
|---------|------|------|
| Homepage | Headlines (or top-N) in **first HTML** response; progressive enhance OK | Thin JS shell; corpus loaded only via client JS from Gist/raw third party |
| Day archives | Full link lists in static/SSR HTML | Empty until JS |
| Section hubs | Key items in first HTML | Client-only |

**Pass pattern:** Build pipeline writes day HTML + section HTML + home snapshot at generate time; JS may refresh but must not be the sole carrier.

### 8.5 Feed requirements (HARD FAIL if absent)

| Feed | Requirement |
|------|-------------|
| RSS and/or Atom | First-party path (e.g. `/feed.xml`); items match visible desk |
| JSON corpus | First-party `/data/*.json` or `/api/*` mirrors of headlines + bills |
| Discovery | Linked from home, `/llms.txt`, and optionally `Link` headers |

**Anti-pattern:** Sole source of truth on `gist.github.com` or third-party raw hosts.

### 8.6 `/llms.txt` profile for media

Ship `/llms.txt` (and optional `/llms-full.txt`) including: **Purpose** (mission, beat, non-goals), **Sections** (URL map), **Citation / training stance**, **Contact** (editorial + legal), **Key URLs** (home, feeds, data, about, corrections, sitemap), and **Update cadence**. Missing `/llms.txt` on a 2026 media desk = agent-layer fail (still not a citation-rank promise).

### 8.7 Sitemap policy for daily archives

- **Sitemap index:** `sitemap.xml` indexes day and/or section sitemaps (not a flat file dropping history).
- **Retention:** Historical day URLs remain listed while content is public (never “last 2 days only” while older days return HTTP 200).
- **Consistency:** Every public day/section URL appears in the sitemap set.

### 8.8 Affiliate marketplace (alongside media)

- Clear **FTC disclosure** on marketplace and item pages (not only footer legalese).
- **`rel="sponsored"`** (or `nofollow sponsored`) on paid/affiliate outbound links.
- **Schema honesty:** directory / `ItemList` ≠ first-party `Product` catalog; never imply inventory, cart, or UCP checkout you do not operate.
- Separate navigation IA (“News” vs “Market”) to reduce query confusion.

### 8.9 UCP gate (do not false-fail media)

- **No first-party checkout:** Do **not** require `/.well-known/ucp` merchant checkout. Still require `/llms.txt`, feeds, and schema indexes. Optional lightweight `specs.json` may declare the content product without fake checkout.
- **First-party checkout exists:** Full §1.1 UCP + §6 ACO.
- **Affiliate-only outbound:** Disclosure + sponsored rel; not full UCP.

### 8.10 E-E-A-T / YMYL-adjacent politics (mandatory pages)

Politics, law, and health-adjacent desks are YMYL-adjacent. Ship and link **About** (ownership/funding), **Contact**, **Privacy**, **Terms**, and **Corrections / ethics** (`publishingPrinciples` target). Absence of this cluster = E-E-A-T fail.

### 8.11 Hotlink image policy

Self-host or first-party cache heroes/thumbs you have rights to use (or licensed API cache). Hotlinking third-party publisher CDNs as primary UI is a fail risk (brittle URLs, rights/ToS, weak entity signals).

### 8.12 Explicit non-goals (media)

Unless the brand actually operates a local service/restaurant/e-com store, **do not** require Core 30 neighborhood pages, GBP 100+ photo velocity, `Menu`/`ReserveAction` schema, full merchant UCP/AP2 checkout, or diner review SMS engines.

### 8.13 Normative auditor checklist & minimum viable media node

Minimum viable media bundle before chasing vanity schema:
```text
/                       # SSR headlines in first HTML
/llms.txt
/feed.xml               # and/or feed.json
/data/headlines.json
/data/bills.json        # if legislative tracker
/sitemap.xml            # index → historical days
/about /contact /privacy /terms /corrections
/robots.txt             # Allow AI crawlers
```
*(Optional: `/specs.json` content-product declaration; `/.well-known/ucp` **only** with real checkout.)*

---

## 9. Verification & Measurement (chat discovery)

**Purpose:** Prove or falsify agent-visibility work with measurement — **never** with placement guarantees.

### 9.1 What we promise vs what we measure

| Promise (OK) | Guarantee (NOT OK) |
|--------------|--------------------|
| We ship the stack in this Bible | “ChatGPT will recommend you” |
| We run a citation / referral measurement protocol | Invented % lifts |
| We monitor bot edge-200, index membership, and AI telemetry | “`llms.txt` will create leads” |

### 9.2 Minimum measurement pack

**Three non-interchangeable telemetry planes:** Treat **crawl logs** (Cloudflare AI Crawl Control / server logs: who fetched your HTML), **citation counts** (GSC Generative AI impressions / Bing WMT AI Performance: who named your URL), and **referral clicks** (GSC Generative AI clicks/CTR / GA4 referrers / UTM: who sent human visitors) as three separate dashboards. Never conflate crawl hits with citations or citations with revenue.

1. **Edge-200 bot matrix** — scripted curl with answer-engine UAs on `/`, money pages, `/llms.txt`, `/.well-known/ucp`, feeds.
2. **Referral & conversation logs** — ChatGPT/Claude/Perplexity referrers, UTM (`utm_source=openai` etc. where you control outbound CTAs), and human “how did you hear” attribution (note: native mobile apps often strip `Referer` headers).
3. **Citation battery (protocol)** — fixed prompt set × engines (ChatGPT, Claude, Gemini, Perplexity, Grok); capture cited URLs/names; score hit/miss against a ground-truth fact table. Always label **API-proxy** vs **consumer-app UI** runs separately.
4. **Staged ablation (ethics)** — change **one** surface at a time on staging or short prod windows; never mislead customers during tests; restore quickly.
5. **Search Console + Generative AI Performance Report** — track both classic Search and the dedicated **GSC Generative AI performance report** (AI Overviews & AI Mode **clicks, impressions, and average CTR**, expanded Dec 2026) plus Search Console Insights’ Generative AI features card (impression share).
6. **Index/membership verify (per property)** — (1) Brave: `site:domain.com` on `search.brave.com` after priority-page submit-url; (2) Bing: Webmaster Tools URL Inspection + **AI Performance report** (owner login — grounding queries + page-level citations); (3) IndexNow (optional): submission confirmation in Bing WMT; (4) robots/edge-200 matrix still required. **Do not** claim ChatGPT/Claude citation from any of these without a live citation battery.

### 9.3 Ground-truth fact table

Before any battery: list name, address, phone, hours, top 3 services/dishes + prices, primary CTA URL. Citations that invent facts are **failures** even if the brand is mentioned.

### 9.4 Do-not-claim list (standing)

- `/llms.txt` guarantees or causes chat inbound by itself
- Any single lever → guaranteed citation or placement (including quoting §4’s `3–7×` historical band as guaranteed lift)
- Vendor marketing multiples as causal proof
- Alt text or EXIF GPS as a chat-citation or GBP ranker
- `FAQPage` JSON-LD produces Google SERP rich results (deprecated May 2026)
- Cloudflare `Content-Signal` or `Markdown for Agents` is universally honored or a Google ranking boost
- Grok definitely honors robots Disallow (unverified)
- Brave submit-url or Bing WMT/IndexNow **guarantees** Claude/ChatGPT citation (re-fetch/hint only)
- IndexNow reaches Google, Gemini, Brave, Claude, OpenAI, or Perplexity (7-member IndexNow registry only)
- Brave Search and Bing share an index (they do **not** — Brave is independent and follows Googlebot robots posture)
- Bing is ChatGPT Search's **only** index (Microsoft path is dominant/public; OpenAI has not vendor-confirmed sole-source)
- `robots.txt` Allow alone = visible in chat UIs (need edge-200 **and** index membership)
- Crawl hits (Cloudflare) = citations (Bing/GSC) = human referral clicks
- Invented lift percentages or citation counts without a live battery

---

## 10. Multi-engine agent layer (operator summary)

| Engine family | Retrieval notes | Answer-index submission & telemetry path | Commerce / local-card notes |
|---------------|-----------------|------------------------------------------|-----------------------------|
| **ChatGPT / OpenAI** | `OAI-SearchBot`, `ChatGPT-User`; browsing/citation when enabled | **Bing Webmaster Tools** + optional IndexNow (**likely** path; not vendor-confirmed sole index). Allow OAI bots + edge-200. | **OpenAI Product Feeds / ACP** (§1.8, 11 required fields) for SKU discovery; Ads & Checkout separate tracks; Instant Checkout retired from general chat toward Apps/Plugins; **Bing Places + Yelp** feed local cards |
| **Gemini / AI Overviews / AI Mode (Google)** | `Googlebot` (+ Google extended tokens policy-separate) | **Google Search Console** sitemap + Request indexing + **Generative AI Performance Report** (clicks/impressions/CTR, Dec 2026). **Not** IndexNow. | **UCP + Merchant Center** (§1.7 eligibility limits apply); **GBP + YouTube + Reddit** heavily feed AI Overviews / AI Mode |
| **Claude (Anthropic)** | `Claude-SearchBot`, `Claude-User` (`ClaudeBot` training separate) | **Brave submit-url** (re-fetch hint) + keep Googlebot-crawlable (Brave follows Googlebot robots). Anthropic lists **Brave Search, TurboPuffer, and Parallel Web Systems** as web-search subprocessors (**verified**; Bing for images). | Citation/browse oriented; parity on SSR + visible facts |
| **Perplexity** | `PerplexityBot` + `Perplexity-User` (user-triggered; generally ignores robots.txt); published IP JSONs; own **Photon** index | **No public submit endpoint** — allow bots + IP-match WAF rules (note: Cloudflare Bot Fight Mode cannot be skipped by custom WAF rules) + edge-200 | Aggressive citation UX; heavy **Reddit / forum / clear-fact** retrieval |
| **Copilot (Microsoft)** | `Bingbot` handles Search, Copilot, and grounding (no separate Copilot crawler); SSR required for reliable grounding | **Bing Webmaster Tools** + optional IndexNow (vendor-documented) + **AI Performance** report (grounding queries + page-level citations) | **Bing Places** feeds Microsoft local cards |
| **Apple Intelligence / Siri / Apple Maps** | `Applebot` (`Applebot-Extended` separate) | **Apple Business** (unified Apr 14, 2026) controls Place Cards across Maps, Safari, Spotlight, Siri, Wallet, Mail | Free Place Card + Showcases + action links; local Maps ads in US/CA |
| **Grok / xAI** | Confirm UA via logs; default-allow | No verified official UA/submit path; X/Twitter presence is separate | Do not assume robots compliance; X channel separate |
| **Brave Search (direct)** | Own index (independent of Bing) | `search.brave.com/submit-url` re-fetch; no sitemap console | Human Brave SERP + Claude subprocessor path |

**Universal content stack (all engines):** Information Gain, SSR first HTML, entity schema, visible prices/CTA, identity + transaction manifests, four-pillar local profiles (GBP + Apple Business + Bing Places + Yelp/Foursquare), authentic off-site proof (YouTube/Reddit/press), edge-200, **and** index membership where the engine has a real submit surface.

---

## 11. Technical agent-visibility install checklist (no commercial pricing)

Use when implementing the stack on a client site. **Rates/SOW live in separate commercial materials — not here.**

1. Detect web root; branch from main; one PR.
2. `robots.txt` multi-engine Allows (§1.3, incl. `Perplexity-User` and `Bingbot`).
3. Prove **edge-200** with answer UAs (fix WAF / Cloudflare Bot Fight Mode if not).
4. `/llms.txt` **hand-authored** identity brief (not a generic platform stub).
5. JSON-LD entity + offers/menu matching HTML. Product Offers §1.2.1: real `price` + currency; two-branch (SKU vs quote); sale-duration fields only when time-bound (never stale end date); shipping/returns when true. Never promise deprecated Google FAQ rich results.
6. `/.well-known/ucp` only with honest products/handoff; skip or content-product specs for media (§8.9).
7. `/api/specs` or feeds when products/menu exist.
8. Visible prices + phone/primary CTA in first HTML (primary offer-reliability carrier).
9. `sameAs` + **four-pillar local stack** alignment: GBP + **Apple Business** + **Bing Places** + **Foursquare/Yelp** (§3.4), with street NAP + real `aggregateRating` when eligible.
10. Mattress Land on money pages (§2.2) + authentic YouTube/off-site proof (§2.3).
11. Measurement hooks (§9) — separate crawl logs, citation reports (GSC Gen AI + Bing WMT AI Performance), and referral clicks.
12. Optional network feeds when eligible: **GMC** (§1.7 — SKU free listings only; no Google UCP checkout for custom services/installs) and **OpenAI Product Feeds** (§1.8 — 11 required discovery fields for purchasable SKUs).
13. **Brave submit-url** — submit priority pages (home, money, contact) at `https://search.brave.com/submit-url`; verify with `site:domain.com`. Re-fetch is a **hint**, not a guarantee.
14. **Bing Webmaster Tools** — verify property ownership; submit sitemap; URL Inspection on home + money pages; enable **AI Performance** monitoring; optional IndexNow ping (host key file; ≤10k URLs/POST).
15. **GSC baseline + Gen AI telemetry (Gemini path)** — confirm property verification + sitemap + Request indexing for high-priority pages; monitor **Generative AI Performance Report** (AI Overviews & AI Mode clicks/impressions/CTR).
16. **Verify index membership (§9.2 item 6)** — record Brave `site:` + Bing URL Inspection results in the measurement pack. Do **not** claim citations without a live battery.

**Operator 10-minute path (new/existing local site):** crawlable answer-UAs (edge-200) → Brave submit priority URLs → Bing WMT verify + sitemap (+ optional IndexNow) → GSC baseline + Gen AI report → claim Apple Business + Bing Places → record verifies. Still no citation guarantees.

---

## Final Principle

The winners in 2026 are not the best at “SEO” in the traditional sense.  
They are the best at being **authentically valuable to humans** while being **perfectly readable to machines** — including **big-box chat UIs**.

Build for both. Add real information. Stay consistent across your site, local map cards, and off-site proof. Measure citations and referrals separately from crawl hits.  
**Pick the right ruler:** local, commerce, or media (§8) — and never false-fail a news desk for missing a restaurant menu or a merchant UCP.

---

*This is the **TENTATIVE DRAFT** Third Edition upgrade (**v3.1-DRAFT**, 2026-12-08) built on locked **v3.0.2** (2026-11-26). **Pending approval before lock.** Active locked ops ruler remains `SEO_BIBLE_3.0.2.md` until promoted. Pure-doctrine refactor: internal TriCon client specimens and empirical test runs live separately in `research/tricon-empirical-ledger.md`. Research & change report: `research/seo-bible-3-1-blindspot-research-and-draft-20261208.md`.*
