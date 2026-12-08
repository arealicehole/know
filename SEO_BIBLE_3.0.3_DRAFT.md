# The SEO & Agentic Commerce Bible

**Third Edition — TENTATIVE DRAFT 3.0.3 (pending approval)**

**Version:** 3.0.3-DRAFT  
**Draft assembled:** December 8, 2026  
**Prior locked edition:** 3.0.2 (`SEO_BIBLE_3.0.2.md` — locked November 26, 2026)  
**Status:** **TENTATIVE DRAFT — PENDING FRANK APPROVAL.** Until locked, `SEO_BIBLE_3.0.2.md` remains the active ops ruler. Additive only on 3.0.2 (no section deletions; no AVP commercial pricing or placement guarantees).

> **SUPERSEDED 2026-12-08** — locked edition is `SEO_BIBLE_3.1.md`.


### Changelog
| Date | Ver | Change |
|------|-----|--------|
| 2026-06-24 | 2.0 | Second Edition: Information Gain, restaurant Core 30 case study, UCP/ACO merge |
| 2026-10-14 | 2.1 | **§8** News desks, headline aggregators & legislative trackers (media gate vs Core 30 / full UCP). Reference specimen: Root & Rifle (`rootandrifle.com`, repo `arealicehole/rootandrifle-site`) |
| 2026-10-29 | 3.0-DRAFT | **Additive chat-UI / answer-engine discovery refresh** from Geraldo research `chat-ui-discovery-bible-section-refresh-20261029.md` (+ independent review corrections). **No deletions** of §1–§8 body. Adds multi-engine/edge-200, directories-as-answer-sources, commerce handoff reality (UCP standard + ACP/feeds), schema-as-entity framing, verification protocol, identity vs transaction surfaces, llms.txt honesty. **No AVP commercial pricing.** Independent review notes applied: Information Gain re-prioritization is correlational (not proven causal #1); Cloudflare AI defaults are **narrow** (new domains / ad-display pages), not a global “blocks all AI” rule; KEEP/UPDATE arithmetic from research B-table = KEEP 5 / UPDATE 11 / REPLACE 0. |
| 2026-10-30 | **3.0 LOCK** | Frank lock. Optional polish: **§1.7 GMC eligibility doctrine** (SKU free listings partial; Google UCP checkout excludes services/personalized/install); **§9.2 citation-battery baseline footnote** (API runs 2026-10-29/30 — Maza 3/3, PJ P1 1/4 Claude-only; no causation claims). Research mirrors under `research-sources/`. |
| 2026-11-16 | 3.0.1-DRAFT | Frank → Geraldo review (`t_55fb02ad`): additive **§1.2.1** two-branch Product/Offer completeness. **Correction vs first draft:** Google merchant-listing docs classify `validFrom`/`validThrough`/`priceValidUntil` as **Recommended** sale-duration (not Required); required Offer core is `price`+`priceCurrency`; never ship stale `priceValidUntil` (suppression risk). GSC non-critical missing-`validFrom` is hygiene when an end date is already set. Preserves §1.6/§1.7. Specimen PJ PR #20. Research: `research-sources/seo-bible-3-0-1-validfrom-product-offer-review-t_55fb02ad.md`. **No deletions.** Geraldo wording sign-off `t_306f1e0b` **PASS-WITH-NITS** (N1–N3 applied 2026-11-16). |
| 2026-11-16 | **3.0.1 LOCK** | Frank lock (“Ship it”). Geraldo substance `t_55fb02ad` + wording `t_306f1e0b` PASS-WITH-NITS applied. Additive **§1.2.1** Product/Offer completeness; validFrom/price window = Recommended not Required; stale end-date suppression warning; preserves §1.6/§1.7. No AVP pricing / placement guarantees. Research under `research-sources/` (know: `research/`). |
| 2026-11-26 | **3.0.2 LOCK** | Frank accept (“Accept the patch”). Geraldo research `t_4f390570` — Brave Search + Bing Webmaster as AI-answer **index-membership** paths. Additive: **P11** index-membership ≠ robots/edge-200; **§1.3** Brave-follows-Googlebot + IndexNow scope; **§9.2** index/membership verify; **§9.4** do-not-claim rows; **§10** answer-index path column; **§11** slots 13–16 (Brave submit, Bing WMT, GSC baseline, verify). No AVP pricing / placement guarantees. Research: `research/seo-bible-brave-bing-ai-index-paths-t_4f390570.md`. |
| 2026-12-08 | **3.0.3-DRAFT** | **Tentative audit & refresh** (`research/seo-bible-3-0-2-audit-and-3-0-3-draft-20261208.md`). Additive only (no deletions). Fixes changelog chronology; updates Google 2026 update cadence (Nov 2026 Core, preannounced Dec 2026 Core, Dec 8 Spam, Jun/Aug/Sep Spam) + Dec 2026 Google AI Search guidance; adds **Google `FAQPage` rich-result deprecation (May 2026)** + **`Speakable` BETA scope** (§1.2, §2.2); adds **GSC Generative AI Performance Report** (clicks/impressions/CTR for AI Overviews & AI Mode, Dec 2026) and **3-plane telemetry separation** (crawl ≠ citations ≠ referrals) to §9.2/§10/§11; refines crawler/index precision (`Perplexity-User` + Cloudflare Bot Fight Mode limit, Anthropic subprocessors, 7-member IndexNow registry, Bingbot-handles-Copilot + SSR grounding warning, Cloudflare `Content-Signal` honesty); absorbs completed **Wave 1/2 internal TriCon research** (Tier-1 35/35 citation battery `t_d08327bc`, PJ miss autopsy `t_f1118fbb`, dual-stack rescore `t_4237e704`, preview-scoped V0–V3 ablation `t_6e47f5ab`, platform vs hand-authored `llms.txt`); syncs **§7 Checklist** with v3.0.2/3.0.3 index-membership & telemetry checks; adds honesty guardrails to §4 expected results, §5 EXIF GPS, and §6 honeypots. Pending Frank approval. |

### Research inputs (doctrine, not commercial)
- Primary (3.0.3 audit): `arealicehole/know` → `research/seo-bible-3-0-2-audit-and-3-0-3-draft-20261208.md` (Dec 8, 2026 external + internal audit & change report)
- Internal Wave 1–2 empirical packs (absorbed in 3.0.3-DRAFT): `research/citation-battery-tier1-p1-p7-expansion-t_d08327bc.md`, `research/pj-chat-discovery-miss-autopsy-20261030.md`, `research/ai-readable-dual-stack-rescore-20261030.md`, `research/pj-ablation-battery-v0-v3-20261030.md`
- Primary (3.0.2): `arealicehole/know` → `research/seo-bible-brave-bing-ai-index-paths-t_4f390570.md` (Brave + Bing AI-answer index paths; workspace mirror under `research-sources/` when synced)
- Primary (3.0 chat-UI): `research/chat-ui-discovery-bible-section-refresh-20261029.md` (workspace mirror: `research-sources/chat-ui-discovery-bible-section-refresh-20261029.md`)
- Supporting: `ai-readable-web-pj-maza-competitor-audit-t_64b6e1c1.md`, `avp-causal-verification-multi-engine-citation-battery-t_70d29518.md`
- Measurement companions (not doctrine substitutes): `multi-engine-citation-battery-first-execution-t_49a81e49.md`, `citation-battery-open-cells-delta-t_528f7761.md`, `pj-gmc-ucp-eligibility-20261029.md`
- Live specimens (2026-10-29/30 probes + 2026-11-26 Brave `site:`): printjunkieaz.com, mazahalalfood.com (Trapper Dan Brave/Bing ownership still open)
- Commercial Agent Visibility Pack (SKU/$) stays **outside** this Bible: Dick Jones AVP pack under dick-jones artifacts only

### Edition rules
- **Complete resource tool** — full prior technical body retained.
- **Additive only** — no silent cuts of restaurant, news/media, Core 30, UCP gates, Information Gain, Mattress Land, or checklists.
- **6-month restaurant playbook** retained in §4 until Frank explicitly peels it to a separate playbook.
- **Do not claim** placement guarantees, invented citation battery numbers, or “llms.txt caused Print Junkie ChatGPT leads” (PJ inbound existed before prod `/llms.txt`).

---

## The Core Thesis

The SEO landscape has split into two parallel systems that must be optimized simultaneously:

- **Human Layer**: Rewards first-hand experience, originality, and genuine "Information Gain."
- **Agent Layer**: Rewards clean, structured, machine-readable data (UCP manifests, schema, specs.json, first-party feeds) **and** retrieval into big-box **chat UIs** (ChatGPT, Claude, Gemini / AI Overviews, Perplexity, Grok, peers).

**Golden Rule (2026)**  
> Humans want stories and proof. Agents want structured data. The winners serve both while adding real new information that didn’t exist before.

The December 2025, March 2026, May 2026, and **November 2026** Core Updates — alongside four 2026 spam updates (March, June, August, September) plus the **December 2026 Spam Update** (launched Dec 8, 2026) and the **preannounced December 2026 Core Update** (posted Nov 24, 2026, targeting longer/more complex questions and personalized results) — have all reinforced this direction. Generic or rephrased content is being systematically demoted. Google’s December 2026 AI Search guidance further confirms that AI Overviews and AI Mode build on core Search ranking/quality systems, average AI Mode queries are ~3× longer than classic Search queries, and ~1 in 5 AI Mode searches globally are multimodal (voice, images, or documents).

### Chat-UI / answer-engine discovery (3.0 add + 3.0.3 empirical refinement)

Local businesses increasingly win **inbound from chat products**, not only classic blue links. Treat chat discovery as first-class doctrine.

**Operator principles (late 2026)** — confidence tags from field research, not marketing:

| ID | Principle | Confidence |
|----|-----------|------------|
| P1 | Local answers are **retrieval-first** — if crawlers cannot fetch you, chat cannot cite you | verified |
| P2 | `robots.txt` Allow is necessary but **not sufficient** — answer-engine UAs must get **HTTP 200 at the edge** | verified |
| P3 | **Intent match / Information Gain** correlates more with citation than classic authority proxies alone | likely (correlational studies; not lab causation) |
| P4 | **Entity clarity** (NAP, typed schema, resolving `sameAs`) disambiguates which business is meant | likely |
| P5 | **Reviews and directories** (GBP + Yelp and peers) feed recommendations — directories can be **answer sources**, not only citation badges | likely |
| P6 | Ship **two surfaces**: **identity** (who/where/hours/category) + **transaction** (prices, offers, how to buy/book/call) | verified (live PJ + Maza) |
| P7 | Machine manifests (`llms.txt`, UCP, specs/feeds) should be **linked from first-contact** pages agents actually fetch | likely |
| P8 | `/llms.txt` is a useful **convention** and identity cheat-sheet — **not** a documented universal ranking input | verified |
| P9 | Optimize for **multi-engine parity** (ChatGPT, Claude, Perplexity, Gemini/AI Overviews, Grok) — one-bot stacks are incomplete | likely |
| P10 | Commerce path in chat is mostly **discover / compare / hand off** to the merchant — not universal in-chat checkout | verified (vendor direction 2026) |
| P11 | **Answer-index membership** is a distinct lever from robots/edge-200. Submission surfaces (Brave re-fetch form, Bing Webmaster Tools sitemap/URL inspection, optional IndexNow) tell an engine to *look*; robots/edge-200 tell it it *may fetch*. Ship both. | verified (operator mechanics); citation effect is **not** guaranteed |
| P12 | **Retrieval vs offer reliability (3.0.3):** Machine/offer stacks (`llms.txt`, UCP, specs) act as **offer-reliability insurance once retrieved** — they do not overcome a weak **place/authority graph** (street NAP, ratings, directory density, geo-intent URLs) on discovery queries. | verified (Wave 1B autopsy `t_f1118fbb` + Wave 1C rescore `t_4237e704` + preview ablation `t_6e47f5ab`; prod-discovery causation still open) |

**Do not claim:** any single lever guarantees ChatGPT (or any engine) will recommend you. Measure (§9). Correlation ≠ causation. **Submit URL ≠ citation** — Brave re-fetch and Bing/IndexNow are discovery hints only.

### Which section applies?

| Site type | Primary ruler | Do **not** force |
|-----------|---------------|------------------|
| Local service / restaurant | §3 Local SEO + §4 Restaurant case study | Full news-desk checklist |
| First-party e-com / checkout | §1.1 UCP + §6 ACO | Fake media schema if you only sell SKUs |
| **News desk / headline aggregator / Bill Watch / legislative tracker** | **§8 (this edition)** | Core 30 neighborhood pages, Menu schema, full UCP unless checkout exists |
| Hybrid (media + affiliate directory, no checkout) | **§8** + affiliate rules in §8.8 | Full Product catalog UCP |

---

## 1. Technical Architecture

### 1.1 Universal Commerce Protocol (UCP)

**Status:** Live as a **formal commerce standard** (Google-led UCP line; public spec activity from **January 2026** / NRF era) — not merely a TriCon house file shape. Still expanding across merchant and agent surfaces.

**Gate:** Full UCP at `/.well-known/ucp` + checkout/fulfillment specs is **mandatory only when first-party checkout exists**. Media-only and aggregator sites: see **§8.9 UCP gate** — ship `llms.txt`, feeds, and structured indexes; do **not** fail a news node for missing merchant UCP.

Merchants (with checkout **or clear order/handoff paths**) should expose a machine-readable manifest at `/.well-known/ucp` that declares capabilities for discovery, checkout **or handoff**, fulfillment, discounts, and order management where real.

**2026 commerce reality (chat UIs)**
- **Google / Gemini / AI Mode path:** UCP + **Merchant Center** product surfaces matter for discovery and agent-ready offers. Self-hosted UCP is the on-site half; official merchant feeds are the network half when eligible.
- **ChatGPT commerce direction (2026):** emphasis shifted toward **discovery, comparison, and handoff** to the merchant (including **ACP / product feed** style paths). Instant Checkout was **deprioritized / retired from general chat in spring 2026 toward ChatGPT Apps-style experiences** — do **not** write doctrine as “every chat has universal in-chat checkout,” and do **not** write it as “checkout is dead forever.” Merchants still need honest order paths (hosted checkout links, phone, marketplace, booking).
- **Honesty rule (TriCon):** Never invent cart/Stripe/checkout in UCP. Restaurants may declare SkyTab pickup, Slice/DoorDash delivery, phone. Local services may declare Stripe payment links, quote forms, phone. Media: see §8.9.

**Requirements (checkout / handoff sites)**
- Real products/services with **real prices** when prices exist
- Real-time or regularly synced inventory/availability when you claim it
- Clear order or inquiry URLs (hosted checkout, booking, phone `tel:`, marketplace)
- Support for Agent Payments Protocol (AP2) tokens **when you actually take agent payments**
- Rate limiting to prevent agent abuse (token-aware where possible)

**Self-hosted vs official feeds:** On-site `/.well-known/ucp` and `/api/specs` are **not** substitutes for **OpenAI ACP / Google Merchant Center** enrollment when those programs apply. Ship both layers when the business is eligible; never pretend a local JSON route is the network feed.

### 1.2 Schema Strategy

Agents and answer engines use structured data as **identity + quotable facts** (who, where, what, price, hours, actions) — a machine-readable label on real content. Schema is **not** a substitute for Information Gain, and it is **not proven as a chat-citation ranker** by itself.

**Framing (3.0 + 3.0.3 Google deprecations)**  
- **Do:** typed entity (`LocalBusiness` / `Restaurant` / `Organization` / `NewsMediaOrganization`), complete NAP, `openingHours`, `Offer`/`price` when true, `Menu`/`MenuItem` for restaurants, visible Q&A (optional `FAQPage` for agent/LLM clarity — see deprecation note below), resolving `sameAs`, `aggregateRating` only with real reviews.  
- **Do not:** treat JSON-LD as a ranking cheat code; ship schema that contradicts the HTML; invent addresses, ratings, or checkout; promise Google SERP FAQ rich results (deprecated May 2026).

**Recommended schemas by use case:**
- E-commerce / Data sites → `Dataset` + `Product`/`Offer` where true
- Restaurants & Local Services → `Restaurant` or `LocalBusiness` + `Menu` + `MenuItem` + `Offer` prices when published
- **News desks / aggregators / legislative trackers → `NewsMediaOrganization` + honest page types (`CollectionPage` / `ItemList` / `Dataset`); see §8.1–§8.2**
- Transactional actions → `potentialAction` (`ReserveAction`, `BuyAction`, `OrderAction`)
- Voice optimization (scoped, **3.0.3**) → `Speakable` (**BETA** in Google Search Central as of Sep 2026 — scoped to **U.S. English news/article publishers** for Google Assistant topical news TTS, **not** general local-service voice SEO)
- `FAQPage` (**3.0.3 deprecation note**) → Google **ended FAQ rich results** in May 2026 and dropped GSC FAQ reporting / Rich Results Test support (June–August 2026). Keep `FAQPage` JSON-LD only as an **optional machine/LLM Q&A clarity layer** when the page visibly answers real customer questions; do **not** sell it as a Google SERP rich-result win.
- Disambiguation → `sameAs` to **authoritative profiles that resolve** (official social, GBP/Maps URL, major directories). Dead links fail the graph.


### 1.2.1 Product / Offer completeness (merchant listings + fixed-SKU honesty)

**When this applies:** first-party **fixed-price** SKUs/packs marked up as `Product` + `Offer` (or `Offer[]`) — print packs, merch kits, retail catalog goods with stable `$`, image, and buy/order URL. **Does not** turn every local service into a Product Offer. Aligns with **§1.6** (identity vs transaction) and **§1.7** (SKU-shaped GMC free listings only; no Google UCP checkout for services / personalized / install).

#### Two-branch rule (required shape)

| Branch | When | What to ship | What not to ship |
|--------|------|--------------|------------------|
| **A — Fixed SKU** | Real catalog price exists and matches checkout/HTML/SoT | Complete Product `Offer` (below) | Fake “sale” windows; dual prices; AggregateOffer-only if GSC still wants per-Offer `price` |
| **B — Quote / custom / install** | `pricing: []`, “from quote,” labor-only, personalized | Service (or LocalBusiness) + honest handoff (`potentialAction` Contact/Order, phone, on-site UCP quote path) | Fake `price` on Product Offer; priceless Product theater; GMC feed rows for custom install |

**Do not collapse “local print shop” into “everything is a Product Offer.”** Fixed packs → branch A. Custom banners/wraps/install → branch B.

#### Branch A — Offer field stack

**Required (Google merchant-listing Offer core — critical)**
- `price` + `priceCurrency` (ISO 4217) matching visible HTML and the single price source of truth (order UI / UCP / specs).
- Prefer discrete `Offer` rows per tier over `AggregateOffer` alone when GSC flags missing `price`.
- `url` to the real product/order page for that offer.

**Recommended (Google docs — not Required; ship when true)**
- `availability` (`InStock` / etc.), `itemCondition` (`NewCondition` for new packs)
- `shippingDetails`, `hasMerchantReturnPolicy` → real `MerchantReturnPolicy` (honor what you publish)
- **Sale-duration / price window** (Google classifies as **Recommended**, added as capability ~2026-07 — **not** a new Required set):
  - `validFrom` — start of the (sale) price validity (ISO 8601)
  - `validThrough` and/or `priceValidUntil` — end of validity
  - **Operator rule:** use these when the price is **time-bound** (promo / known horizon). Pair start + end. **Never ship a stale `priceValidUntil` / past end date** — Google warns the listing **may not display**.
  - **For fixed non-promo catalog rates:** these fields are **optional**. If you *do* publish an end date (e.g. catalog horizon), also publish `validFrom` and keep the end **in the future**. GSC may email **non-critical** “missing field: `validFrom`” when an end date exists without a start — fix hygiene, do not rebrand as “Google requires validFrom on every Offer.”

**Hard honesty**
- Schema prices **must match** HTML/SoT. Dual prices = Bible fail.
- Quote-only lines stay off Product merchant markup (branch B).
- Complete Offer schema **≠** GMC free-listing win **≠** AI Mode / Gemini checkout eligibility (**§1.7** still governs).

#### Surfaces that must stay consistent

- **Product-page / catalog JSON-LD** is the surface merchant-listing structured data reads — this is where complete Offers live.
- **On-site UCP / specs** are the agent-transaction surface (may use `priceRange` / `tiers`). Same dollars and currency as JSON-LD even if shape differs.
- Landing `LocalBusiness`/`Service` `makesOffer` is discovery markup — not a substitute for branch-A Product Offers on catalog nodes GSC reports.

#### Verify
1. Live parse: every branch-A Product `Offer` has `price` + `priceCurrency`; if a validity end exists, start exists and end is not past.
2. GSC merchant-listing / product-snippet emails: patch → PR → merge → apex probe → Validate fix (recrawl lag normal). Non-critical ≠ ranking emergency.
3. Branch-B specs stay empty-price / quote without invented `$`.

#### Specimen (2026-11-16)
`printjunkieaz.com` — GSC non-critical missing `validFrom` after `priceValidUntil` was set on Product Offers. Fixed in PR #20 (`arealicehole/printjunkieaz`, private repo — citation kept for internal audit trail; verify against repo history at lock time). Live Offers emit paired window dates; fixed SKUs remain Product-shaped; quote lines (e.g. custom-banners `pricing: []`) stay branch B. Research pack: `research-sources/seo-bible-3-0-1-validfrom-product-offer-review-t_55fb02ad.md` (know: `research/seo-bible-3-0-1-validfrom-product-offer-review-t_55fb02ad.md`) (Geraldo `t_55fb02ad`; wording sign-off `t_306f1e0b`).

#### Primary Google refs (operator)
- Search gallery: *Merchant listing* structured data (`developers.google.com/search/docs/appearance/structured-data/merchant-listing`) — Offer **Required** vs **Recommended** tables
- Merchant Center product data / 2026 sale-duration notes
- Treat vendor tables as source of truth when labels move

#### Do-not-claim (standing)
- “`validFrom` is required on every Offer”
- “Complete schema gets you into AI Mode / free listings / chat checkout”
- Any AVP rate card or placement guarantee in this section

### 1.3 Crawler Access

**(3.0) Multi-engine + edge-200 (+ 3.0.3 crawler & WAF precision)**

Do not accidentally block answer-engine crawlers. Blocking retrieval bots reduces visibility in chat UIs and agentic surfaces.

**Split policy (explicit decision, not an accident)**

| Class | Examples | Default TriCon posture |
|-------|----------|------------------------|
| **Answer / browse / citation** | `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, keep `Googlebot` and `Bingbot` unblocked | **Allow** + prove **edge HTTP 200** (note: `Perplexity-User` is user-triggered and generally ignores `robots.txt`; publish IP-allow WAF rules via `perplexitybot.json` / `perplexity-user.json` when using strict WAFs) |
| **Training / grounding extended** | `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider` | **Allow unless Frank/client policy says otherwise** — record the choice |
| **Grok / xAI** | Identify real UA from **your** logs when possible (`xAI-Bot` / `GrokBot` family seen in third-party docs; no official xAI crawler spec verified) | Default-allow if unknown; do **not** claim Grok honors robots blocks without evidence. X/Twitter presence is a **separate channel**, not a robots.txt substitute. |

**Edge acceptance test (HARD)**  
`robots.txt` Allow is **necessary but not sufficient**. Cloudflare and other WAFs can challenge or block AI bots even when robots allows them.

- Cloudflare note (vendor 2026-09-15 era defaults — **narrow, not global**): **new domains** may default Training/Agent classes blocked **on pages that display ads**; **Search** class tends to stay allowed. Do **not** teach “Cloudflare blocks all AI for everyone.”
- **Cloudflare Bot Fight Mode trap (3.0.3):** Standard Cloudflare **Bot Fight Mode** cannot be bypassed by WAF custom `Skip` rules (documented by Perplexity/Cloudflare); if Bot Fight Mode challenges answer bots, disable it or move to **Super Bot Fight Mode** with explicit skip rules + AI Crawl Control allowlists.
- **Cloudflare `Content-Signal` (`search` / `ai-input` / `ai-train`) note (3.0.3):** Cloudflare’s managed `robots.txt` can emit `Content-Signal` directives. Treat as a preference hint only — **not** an enforcement mechanism or universal standard (Google confirmed in July 2026 it does not use `Content-Signal` or `llms.txt`).
- Operator rule that always holds: curl key URLs with answer-engine UAs and require **200** on home + money pages. Fix WAF/Bot Fight/custom rules before blaming content.

**Minimum robots posture (answer visibility):** Allow `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`; do not block `Googlebot` or `Bingbot`. Prefer explicit Allow stanzas over silence when you have had WAF incidents.

**Index-membership vs robots posture — distinct levers (3.0.2 + 3.0.3 precision)**  
`robots`/edge-200 are **necessary** for any crawl path. They do **not** put you in an answer engine's index by themselves.

| Surface | What it is | What it feeds (honest) | Notes |
|---------|------------|------------------------|-------|
| **Brave submit-url** (`search.brave.com/submit-url`) | Public one-URL **re-fetch hint** (no account, no sitemap upload, no webmaster console) | Brave's own index → **Claude web search** path (Anthropic Trust Center lists **Brave Search**, plus **TurboPuffer** and **Parallel Web Systems**, as web-search subprocessors — **verified**; Bing powers Claude image results) | Brave crawler is **not** UA-differentiated; Brave **follows Googlebot robots posture** — block Googlebot ⇒ block Brave. Re-fetch ≠ guaranteed index or citation. |
| **Bing Webmaster Tools** + optional **IndexNow** | Account + property verify; sitemap + URL Inspection + **AI Performance** report; IndexNow ping (≤10k URLs/POST when used) | Bing index (`Bingbot` handles Search, Copilot, and grounding — **no separate Copilot crawler**) → **Microsoft Copilot** & Bing AI summaries (**verified**); **ChatGPT Search** path is **likely** (dominant public channel; OpenAI does **not** vendor-name Bing as the sole index) | Official IndexNow registry (late 2026, 7 participants): **Bing, Yandex, Naver, Seznam, Yep, Internet Archive, Amazon (`Amazonbot`)**. **IndexNow does NOT reach Google, Gemini, Brave, Claude, OpenAI, or Perplexity.** Bing Webmaster Guidelines explicitly warn that JS/client-side-rendered critical content may be excluded from AI grounding. |
| **Google Search Console** | Sitemap + Request indexing + **Generative AI Performance Report** (AI Overviews & AI Mode clicks/impressions/CTR, Dec 2026) | Google index → **Gemini / AI Overviews / AI Mode** | Not a Brave/Bing substitute |

Prefer explicit answer-bot Allow stanzas (not only `User-agent: *`) on sites with WAF history. Live fleet note (2026-11-26): printjunkieaz.com and mazahalalfood.com were **present** in Brave `site:` probes; Bing membership requires **owner** Bing WMT checks (public scrape is unreliable).

### 1.4 First HTML / SSR rule (all content products)

**Hard rule for agent and crawler discovery:** Primary listing surfaces (homepage, section hubs, day archives) must ship the **headlines / items in the first HTML response**. Client-only injection of the corpus from a third-party host (GitHub Gist, raw CDN, etc.) is an **agent fail** even if humans eventually see content. Day archives with full link HTML are the **pass pattern**. Detail: **§8.4**. (Corroborated by Bing Webmaster Guidelines 2026: *"Content that cannot be reliably rendered may not be indexed or selected for grounding results."*)

### 1.5 `/llms.txt` (identity cheat-sheet)

Ship `/llms.txt` (optional `/llms-full.txt`) as a **hand-authored** identity brief: legal/trading name, NAP, hours, categories/services, phone, key URLs, agent endpoints (`/.well-known/ucp`, feeds, specs), citation/training stance.

| Truth | Doctrine |
|-------|----------|
| Useful convention widely adopted by operator sites | **Yes — ship it** on agent-facing local, restaurant, media, and catalog nodes |
| Documented universal ranking input across ChatGPT/Claude/Gemini/Perplexity/Grok | **No** (Google confirmed July 2026 it does not use `llms.txt`) |
| Required to receive chat inbound | **No** — Print Junkie AZ received ChatGPT leads **before** production `/llms.txt` existed |
| Required for forced-URL offer extraction on preview hosts (3.0.3) | **No** — Wave 2A preview ablation (`t_6e47f5ab`, V1 no-llms impact = `0.00` on OpenAI/Gemini) showed visible HTML prices + core NAP carried extraction without `/llms.txt`; prod-discovery causation remains untested |
| Platform auto-generated stubs (`Shopify Agent Instructions`, `Wix MCP`) = hand-authored shop facts (3.0.3) | **No** — Wave 1C rescore (`t_4237e704`) showed platform stubs omit local NAP/pricing facts; score `hand-authored shop facts` separately from `platform_mcp` stubs |
| Replaces schema, SSR content, prices, or edge-200 | **No** |

Media-specific profile requirements remain in **§8.6**.

### 1.6 Two surfaces: identity + transaction

Full agent-visibility for local businesses is **two axes**. Score and ship them separately.

| Axis | Job | Typical artifacts |
|------|-----|-------------------|
| **Identity / Place-Authority** | Who / where / when / category / proof | `/llms.txt`, typed LocalBusiness/Restaurant, **street-level NAP**, hours, `sameAs`, FAQ, `aggregateRating`, photos, directory/Yelp density, dedicated geo-intent URLs |
| **Transaction / Machine-Offer** | What it costs / how to act | `/.well-known/ucp`, visible `$` in HTML, `Offer`/`MenuItem` prices, `/api/specs` or feeds, order/book/call URLs |

**Live pattern (TriCon specimens, 2026-10-29 → 2026-10-30 Wave 1B/1C/2A):**
- **Rescore (`t_4237e704`):** Maza scored **10/11** (**6/6 Place**, 4/6 Offer — full 63-item UCP live, still 0 HTML `$` chips) and earned **11/15** Tier-1 citations (5/5 on P3 discovery). Print Junkie scored **9/11** (**6/6 Offer**, 4/6 Place — owner-deferred `streetAddress`, no `aggregateRating`) and earned **4/20** Tier-1 citations (3/5 on P1, 0/5 on P2/P7 specialty).
- **Autopsy (`t_f1118fbb`):** PJ wins machine/offer parsing when retrieved, while franchise/multi-decade chains win default "best overall" narrative slots via **street NAP, review/rating graphs, directory density, and geo-intent pages** — not superior UCP.
- **Operator rule:** Ship **both axes**, and **do not expect a 6/6 offer stack to compensate for missing place/authority signals** on open discovery queries.

### 1.7 Official network feeds ≠ self-hosted specs

| Surface | Role |
|---------|------|
| `/api/specs`, `/specs.json`, on-site UCP | First-party machine cards agents can fetch from your host |
| Google Merchant Center / free product listings | Network distribution into Google surfaces / AI Mode paths when eligible |
| OpenAI ACP (or successor product feeds) | Network distribution into ChatGPT commerce/discovery when eligible |

Enroll when the business qualifies. Document eligibility gaps honestly.

**GMC / Google UCP eligibility (operator doctrine — local print/signage/service class, 2026-10)**

Do **not** conflate **on-site** `/.well-known/ucp` with **Google Merchant Center + Google UCP-powered checkout** (AI Mode / Gemini “Buy”).

| Path | Typical local print / signage / custom-service shop | Rule |
|------|-----------------------------------------------------|------|
| **On-site UCP** | **Yes** — primary agent transaction layer when you publish prices + honest handoff (Stripe links, phone, quote) | Ship and keep inventory-honest |
| **Merchant Center free product listings** | **Partial** — only **SKU-shaped** fixed products (stable price, image, product URL, shipping/returns). Custom quote jobs and pure install labor are a poor fit | Optional thin catalog of fixed packs only |
| **Google UCP checkout in AI Mode / Gemini** | **No for core custom/service revenue** | Google’s MC UCP prep marks **services**, **personalized goods**, **installation/setup bundles**, and **special/freight shipping** ineligible for agentic checkout |
| **GBP + directories + on-site identity/transaction** | **Yes** | Still the local discovery backbone; chat recs are not “GMC magic” |

**Do say:** “We ship an on-site commerce manifest agents can fetch.” / “SKU-like products *may* go to free listings if they meet feed rules.”  
**Do not say:** “Sign up for Merchant Center UCP and chat will check out your wraps.” / “Every local service is GMC/UCP-checkout eligible.” / free-listing placement guarantees.

Companion research: `research-sources/pj-gmc-ucp-eligibility-20261029.md` (know: `pj-gmc-ucp-eligibility-20261029.md`). Primary Google docs: Merchant Center UCP help, product data spec, free listings; developer guide *Prepare your Merchant Center account* (service/personalized/install restrictions).

---

## 2. Content Strategy

### 2.1 Information Gain (The 2026 Defensive Standard)

**(3.0 + 3.0.3) Chat citation & conversational-query note**

The March, May, and **November 2026** Core Updates (plus the preannounced December 2026 Core Update focusing on longer, complex questions) made “Information Gain” one of the strongest ranking signals. Content that merely rephrases what already ranks well is now heavily penalized.

**Chat-UI note (3.0 + 3.0.3):** Multi-engine citation studies (e.g. large vendor correlational analyses of near-me / local prompts) find **intent match and unique useful facts** associate with citation more than classic authority proxies alone. Treat Information Gain as a **primary chat-discovery content principle** — re-prioritization backed by **correlational** evidence, **not** a claim of proven lab causation or a guaranteed #1 ranker. Still ship structured data; do not swap IG for schema theater. Because conversational AI Mode queries average ~3× the length of classic keyword queries (Google Dec 2026), pages that answer specific multi-constraint buyer questions (turnaround, minimums, materials, service area, real `$`) outperform generic brochure copy.

**Winning content must contain one or more of the following:**
- Proprietary data or original research
- First-hand experience and case studies
- Unique tests or experiments
- Novel analysis or insights
- **Local operators:** real prices, real turnaround/service area facts, real portfolio proof, real FAQs customers ask — not brochure adjectives

**Aggregators:** Pure outbound title farms **fail** this bar. Required gain patterns for media desks are in **§8.3** (original briefs, scoring/rewrite methodology, proprietary tallies, Bill Watch / legislative datasets).

### 2.2 The Mattress Land Structure (Human + Agent Optimized)

Every important page should follow this pattern:
1. Exact-match H1
2. Strong data hook in the first 100 words
3. Comparison tables or pricing (agents love structured data)
4. Visible Q&A answering real user questions (optional `FAQPage` JSON-LD for agent/LLM clarity — **note 3.0.3:** Google deprecated FAQ rich results and GSC FAQ reporting in May–Aug 2026; do not expect Google SERP FAQ accordions)
5. Visual proof (photos/videos of real work)

**Media exception:** Homepage and section hubs may lead with ranked/tallied headlines and methodology instead of “pricing”; still ship data hook + FAQ where questions are real (e.g., how Bill Watch scores bills). See **§8**.

---

## 3. Local SEO

### 3.1 The Core 30 Structure

Build a knowledge graph node:
- 1 Homepage
- 3–4 Category pages
- 25–30 specific service pages (one per real offering in your Google Business Profile)

**Non-goal for pure media:** Core 30 neighborhood/service pages and GBP restaurant photo rules do **not** apply unless the brand actually runs local service/restaurant. Auditors: use **§8.12 Explicit non-goals**.

### 3.2 Google Business Profile Optimization

**(3.0) Directories as answer sources**

GBP remains mandatory local infrastructure. **3.0 add:** major directories are no longer only “citation badges” — some are **direct answer sources** inside chat UIs.

**Google Business Profile**
- Upload **100+ high-quality photos** and continue adding new ones weekly
- Maintain perfect NAP consistency (site ↔ GBP ↔ directories)
- Respond to every review within 24 hours
- Post at least weekly
- Enable all relevant attributes
- Ensure the **website URL and phone** on GBP match the site the agents fetch

**Directories → chat (scoped truth)**
- **Yelp ↔ ChatGPT** integrations surface ratings/reviews and, where enabled, actions such as **Request a Quote** (services) and restaurant flows via **Yelp Guest Manager** (Reservations/Waitlist — **US/CA restaurants on that product**, not every local business worldwide).
- Optimize **real** profiles you own: accurate categories, photos, hours, response hygiene.
- Do **not** paste third-party marketing multiples (e.g. “3.4× mentions”) into client promises — those are vendor claims, not TriCon causal proof.
- `sameAs` may list Yelp/GBP/Maps/Facebook/Instagram **when URLs resolve**; empty or broken sameAs is a graph defect.

### 3.3 Review Velocity

Fresh reviews (last 30–60 days) now carry more weight than total review count. Build systems that generate consistent, genuine reviews.

**Chat-UI note:** Review freshness and rating quality feed both Map Pack behavior and **directory-powered chat recommendations**. Prefer genuine velocity systems (QR/SMS/email after service) over bought reviews. Star-threshold marketing claims from agencies are **not** Bible proof — treat as hypotheses to measure.

---

## 4. Restaurant Local SEO Case Study (2026)

### Objective
Dominate the local Map Pack, Google Lens, AI Overviews, and voice assistants while driving direct reservations.

### 6-Month Playbook

**Phase 1 (Months 1–2): Foundation**
- Fully optimize Google Business Profile (categories, attributes, hours, menu upload)
- Upload 100+ high-quality, appetizing photos (many geo-tagged — *note §5: GBP strips EXIF on upload; treat geo-tagging as asset-library hygiene, not a confirmed GBP ranker*)
- Implement `Restaurant` + full `Menu` schema + `ReserveAction`
- Fix NAP consistency across all directories

**Phase 2 (Months 2–4): Velocity Engine**
- Deploy table QR codes + automated SMS review requests
- Target 8–15 new Google reviews per month
- Post to GBP weekly
- Add new photos every week

**Phase 3 (Months 4–6): Scale**
- Build neighborhood-specific landing pages
- Add voice-action schema for reservations
- Monitor GBP Insights and AI Overview appearances

### Expected Results *(historical case-study target range — not a client guarantee; see §9.1 / §9.4)*
- 3–7× increase in Map Pack visibility and phone calls *(observed upside band on under-optimized baselines; never quote as guaranteed lift)*
- Strong performance in visual search (Google Lens)
- Improved presence in AI Overviews and voice queries
- Greater independence from third-party delivery platforms

---

## 5. Visual Search & Multimodal Optimization

- Use high-resolution, well-lit images (WebP/AVIF preferred)
- Enable EXIF GPS on business photos when appropriate *(**3.0.3 honesty note:** Google Business Profile strips EXIF metadata upon upload and EXIF GPS is not a confirmed GBP ranking factor — use as internal asset hygiene only, not a promised rank lever)*
- Write descriptive alt text and filenames that match local intent (**accessibility + classical image SEO** — do **not** treat alt text as a proven chat-citation lever)
- Upload real, clear location/product/dish images to Google Business Profile (multimodal search accounts for ~1 in 5 AI Mode searches globally per Google Q3/Dec 2026 data)
- Prefer **real work / real food** photos over stock on proof pages
- **Media desks:** prefer self-hosted or first-party cached heroes; third-party CDN hotlinks are brittle and rights-risky (**§8.11**)

---

## 6. Agentic Commerce Optimization (ACO)

- Structure product data with utility signals (availability, shipping, returns, ratings, sustainability)
- Maintain a `specs.json` / `/api/specs` file as the source of truth for product attributes (and link it from `llms.txt` / UCP)
- Use honeypot techniques to trap malicious scrapers while allowing legitimate agents *(**3.0.3 guardrail:** never auto-ban verified answer-engine crawlers/IPs via honeypot rules; re-verify the edge-200 bot matrix after any bot-defense change)*
- Align on-site specs with **official network feeds** when enrolled (§1.7)
- **Media-only sites:** optional lightweight `specs.json` may declare the **content product** (update frequency, license, ad/affiliate products) **without** fake checkout — **§8.9**. Full merchant ACO applies only with first-party commerce.

---

## 7. Current Checklist (v3.0.3-DRAFT — synced with answer-index membership & AI telemetry)

**Universal**
- [ ] Every major page contains genuine Information Gain (or media-specific gain per §8.3)
- [ ] Answer-engine crawlers **Allowed** in robots.txt (multi-engine list §1.3, incl. `Perplexity-User` & `Bingbot`)
- [ ] **Edge-200:** home + money pages return HTTP 200 to answer-engine UAs (WAF / Bot Fight Mode verified)
- [ ] **Answer-index membership (3.0.2/3.0.3):** Brave submit-url priority pages + `site:` check; Bing WMT verified + sitemap (+ optional IndexNow); GSC verified + sitemap + Request indexing
- [ ] **AI telemetry (3.0.3):** GSC Generative AI Performance Report (AI Overviews / AI Mode clicks & impressions) + Bing WMT AI Performance + crawl/referral logs tracked as **three separate planes** (§9.2)
- [ ] No stock photography on key proof pages (local/service)
- [ ] Primary listings present in **first HTML** (not JS-only corpus inject)
- [ ] `/llms.txt` present on agent-facing nodes (hand-authored identity brief — not a platform stub or ranking promise)
- [ ] Schema = entity + quotable facts matching visible HTML (not schema-only theater); Product/Offer nodes follow §1.2.1 two-branch rule when you sell fixed-price SKUs; no false promises on deprecated Google FAQ rich results

**Local / restaurant (when applicable)**
- [ ] **Identity / Place-Authority axis:** typed LocalBusiness/Restaurant, street NAP (when public), hours, resolving `sameAs`, visible Q&A / real `aggregateRating`, dedicated geo-intent pages
- [ ] **Transaction / Machine-Offer axis:** visible prices where you have them; UCP and/or specs with honest handoff (checkout links, phone, marketplace) — **if** you take orders
- [ ] **Product Offer completeness (§1.2.1):** branch A fixed SKUs — real `price` + `priceCurrency` matching HTML/SoT; recommended companions when true; any published end date (`validThrough`/`priceValidUntil`) must be paired with a start (`validFrom`) and never stale; branch B quote/custom — no fake Product price (honest Service/handoff instead)
- [ ] UCP manifest live and inventory-synced **if checkout exists**; else honest non-checkout handoff or §8.9 skip
- [ ] Google Business Profile has 100+ photos + weekly uploads; site URL/phone match
- [ ] Major directory profiles you claim (e.g. Yelp) are accurate — directories can feed chat answers
- [ ] Review velocity system is active and consistent
- [ ] Full menu + reservation schema implemented (restaurants)
- [ ] Official network feeds enrolled when eligible (GMC / ACP-class) — tracked separately from on-site specs; **GMC free listings = SKU-shaped products only**; **Google UCP checkout excludes services / personalized / install** (§1.7) — do not enroll custom quote lines as if they were retail SKUs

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

**Do not audit these sites primarily against** §3 Core 30, §4 restaurant GBP/menu playbooks, or full merchant UCP. Cross-apply §1–2 and §5–6 only where marked.

**Reference specimen (2026-10-14):** Root & Rifle — `https://rootandrifle.com/` — static news desk + Bill Watch + affiliate marketplace; code truth on GitHub `arealicehole/rootandrifle-site` (`main`). Useful as a worked gap list, not as a pass model.

### 8.1 Entity model

**Required (home / org graph)**
| Property / type | Rule | Pass | Fail |
|-----------------|------|------|------|
| `@type` | `NewsMediaOrganization` (or `NewsMediaOrganization` + `Organization`) | Present on home JSON-LD | Generic `WebSite` only, or restaurant types |
| `name`, `url` | Stable brand identity | Match visible brand + canonical host | Mismatch / missing |
| `sameAs` | Authority graph | Wikipedia, official social, Congress/data partners as relevant | Empty |
| `publishingPrinciples` | URL to ethics/corrections/editorial | Live first-party page | Missing on YMYL-adjacent politics |
| `logo` | ImageObject | Self-hosted favicon/logo | None |
| Bylines | `Person` (+ `author`) when named writers exist | Real people, sameAs when public | Fake Person nodes or stolen bylines |

**Corpus / tracker extras**
- Bill Watch / legislative datasets → `Dataset` (name, description, `isAccessibleForFree`, distribution URL, temporal coverage).
- Section hubs → `CollectionPage` with `mainEntity` `ItemList`.

### 8.2 When NOT to use `NewsArticle`

| Content shape | Correct types | Incorrect |
|---------------|---------------|-----------|
| Link-only roundup / headline list you do not own full text for | `CollectionPage` + `ItemList` of `ListItem` (url, name, position); optional `WebPage` | `NewsArticle` with invented `articleBody` |
| Original brief / analysis you publish in full | `NewsArticle` or `Article` with real body, date, author | `ItemList` only with no body URL |
| Bill record / tracker row | `Dataset` item, or structured custom + clear `ItemList`; cite Congress.gov etc. | `NewsArticle` pretending primary reporting |
| Affiliate directory card | `ItemList` / offer listing with disclosure | `Product` catalog implying you stock/ship SKUs you don’t |

**Honesty rule:** Do not fake full-text articles you don’t own. Aggregators earn trust by labeling curation and adding gain (§8.3), not by laundering third-party copy into `NewsArticle`.

### 8.3 Information Gain bar for aggregators

Pure outbound title farms **fail** 2026 Information Gain.

**Minimum gain (ship at least two):**
1. **Original briefs** — 1–3 sentence desk framing, not source lede paste.
2. **Scoring / rewrite methodology** — documented, linked from `/llms.txt` and About (why this headline rank, what “NEW BILL” means).
3. **Proprietary tallies** — counts, streak stats, topic heat, vote-line aggregates you compute.
4. **Bill Watch / legislative datasets** — normalized bill IDs, status, desk tags, first-party JSON/CSV.
5. **Corrections & selection log** — what was added/removed and why (E-E-A-T).

| Pattern | Verdict |
|---------|---------|
| Titles + outbound links only, no method, no tallies | **FAIL** |
| SSR lists + methodology page + Dataset for bills + original section briefs | **PASS** direction |
| Full original reporting + schema Article | **PASS** (still keep feeds/SSR) |

### 8.4 SSR / first-HTML rule (HARD FAIL)

| Surface | Pass | Fail |
|---------|------|------|
| Homepage | Headlines (or top-N) in **first HTML** response; progressive enhance OK | ~empty shell; corpus loaded only via client JS from Gist/raw third party |
| Day archives | Full link lists in static/SSR HTML | Empty until JS |
| Section hubs | Key items in first HTML | Client-only |

**Why hard:** Agents and many crawlers do not execute your Gist inject. Humans may “see” a working site while answer-engines and auditors score a thin shell.

**Pass pattern:** Build pipeline writes day HTML + section HTML + home snapshot at generate time; JS may refresh but must not be the sole carrier.

### 8.5 Feed requirements (HARD FAIL if absent)

| Feed | Requirement |
|------|-------------|
| RSS and/or Atom | First-party path (e.g. `/feed.xml`); items match visible desk |
| JSON corpus | First-party `/data/*.json` or `/api/*` mirrors of headlines + bills |
| Discovery | Linked from home, `llms.txt`, and optionally `Link` headers |

**Anti-pattern:** Sole source of truth on `gist.github.com` / third-party raw hosts. Third-party mirrors may exist as backup; **agent discovery must not depend on them**.

### 8.6 `/llms.txt` profile for media

Ship `/llms.txt` (and optional `/llms-full.txt`) including:
- **Purpose** — desk mission, beat, non-goals
- **Sections** — URL map (war, surveillance, bill-watch, marketplace…)
- **Citation / training stance** — what agents may quote; licensing
- **Contact** — editorial + legal
- **Key URLs** — home, feeds, data, about, corrections, sitemap
- **Update cadence** — how often home/day archives rebuild

Missing `/llms.txt` on a 2026 media/agent-facing desk = **fail** for agent layer (even if humans browse fine). Same honesty as §1.5: required operator artifact for media nodes — **not** a promise of citation rank.

### 8.7 Sitemap policy for daily archives

| Rule | Pass | Fail |
|------|------|------|
| Sitemap index | `sitemap.xml` indexes day and/or section sitemaps | Single flat file that drops history |
| Retention | Historical day URLs remain listed while content is public | “Last 2 days only” while older days still HTTP 200 |
| Consistency | Every public day/section URL reachable appears in sitemap set | Orphan archives |

Daily news products are temporal graphs — agents need durable URLs, not a sliding window that erases the corpus from discovery.

### 8.8 Affiliate marketplace (alongside media)

- **FTC disclosure** clear on marketplace and item pages (not only footer legalese).
- **`rel="sponsored"`** (or `nofollow sponsored`) on paid/affiliate outbound links where applicable.
- **Schema honesty:** directory / `ItemList` ≠ first-party `Product` catalog with offers you fulfill.
- Do not imply inventory, cart, or UCP checkout you do not operate.
- Separate navigation IA: “News” vs “Market” reduces query confusion.

### 8.9 UCP gate (do not false-fail media)

| Condition | UCP / ACO expectation |
|-----------|------------------------|
| **No** first-party checkout | **Do not require** `/.well-known/ucp` merchant checkout capabilities. Still require `llms.txt`, feeds, schema indexes. Optional lightweight `specs.json`: content product, update frequency, license, ad/affiliate products — **no fake checkout**. |
| First-party checkout exists | Full §1.1 UCP + §6 ACO; inventory-synced; AP2 as applicable. |
| Affiliate-only outbound | Disclosure + sponsored rel; not full UCP. |

Auditors who fail every news node for missing UCP are mis-applying the e-com ruler.

### 8.10 E-E-A-T / YMYL-adjacent politics (mandatory pages)

Politics, law, health-adjacent desks are YMYL-adjacent. Ship and link:
- **About** — who runs the desk, funding, affiliation
- **Contact** — reachable editorial/legal
- **Privacy** / **Terms**
- **Corrections / ethics** (`publishingPrinciples` target)
- Prefer visible ownership over anonymous “news skin”

Absence of this cluster = **E-E-A-T fail**, independent of SSR.

### 8.11 Hotlink image policy

| Practice | Verdict |
|----------|---------|
| Self-host or first-party image cache of heroes/thumbs you have rights to use | **Pass** |
| Hotlink random third-party CDN heroes (publisher CNNs, etc.) as primary UI | **Fail risk** — brittle URLs, ToS/rights, layout breakage, weak brand entity signals |
| Source outlet thumb via formal API/license + cache | **Pass** if licensed and cached |

### 8.12 Explicit non-goals

Unless the brand **actually** operates these businesses, **do not** require:
- Core 30 neighborhood / local service pages (§3.1)
- GBP 100+ restaurant photo velocity (§3.2 / §4)
- `Menu` / `MenuItem` / `ReserveAction` schema
- Full merchant UCP + AP2 checkout (§1.1) for media-only
- Review-velocity SMS engines aimed at diners

Mis-applying restaurant/e-com checklists produces false fails and wasted engineering.

### 8.13 Normative auditor checklist (media)

Copy into audit tickets:

1. [ ] Site type gated as media/aggregator (not restaurant/e-com-primary)
2. [ ] `NewsMediaOrganization` + `sameAs` + `publishingPrinciples`
3. [ ] No fake `NewsArticle` on link-only roundups (`CollectionPage`/`ItemList`)
4. [ ] Information Gain: briefs / method / tallies / Dataset — not title farm
5. [ ] **HARD:** Homepage headlines in first HTML
6. [ ] **HARD:** First-party RSS/JSON data paths (not Gist-only)
7. [ ] `/llms.txt` media profile
8. [ ] Sitemap retains historical day/section URLs
9. [ ] About, Contact, Privacy, Terms, corrections
10. [ ] Affiliate disclosure + `rel=sponsored` as needed; directory honesty
11. [ ] UCP only if checkout; else no false fail
12. [ ] Image policy: prefer cache/self-host
13. [ ] Favicon/logo; unique titles; canonicals; robots Allow for AI bots

### 8.14 Worked example pattern — R&R-style desk (2026-10-14 snapshot)

**Specimen:** Root & Rifle (`rootandrifle.com`), static HTML + Python build, Bill Watch + section hubs + affiliate marketplace. Live code: `arealicehole/rootandrifle-site` on `main`.

| Signal (audit date 2026-10-14) | Result | Bible mapping |
|--------------------------------|--------|---------------|
| Unique titles + canonicals; `robots` Allow:/ | Pass | Universal hygiene |
| `NewsMediaOrganization` on home | Pass direction | §8.1 |
| Homepage ~4.6KB JS shell vs day archive ~25KB full links | **Fail** homepage SSR | §8.4 HARD |
| No `/llms.txt`, feeds, about/privacy/contact/terms, favicon | **Fail** | §8.5–8.6, §8.10 |
| Sitemap only ~2 day archives | **Fail** retention | §8.7 |
| Schema thin; no Dataset for corpus/Bill Watch; no FAQPage | **Fail** / partial | §8.1–8.3 |
| Corpus via third-party Gist headlines/bills as live path | **Fail** if sole source | §8.5 HARD |
| No first-party checkout | UCP **N/A** — do not false-fail | §8.9 |

**Target architecture (pass pattern for this class):**
1. Build job materializes `index.html`, `/day/YYYY-MM-DD.html`, section HTML with full `ItemList` markup.
2. Emit `/data/headlines.json`, `/data/bills.json`, `/feed.xml` from the same corpus.
3. Expand sitemap index for all retained days + sections.
4. Add `/llms.txt`, ethics/about/contact/privacy/terms, favicon, richer JSON-LD (`NewsMediaOrganization`, `Dataset`, visible Q&A / optional FAQPage only for real questions).
5. Cache images first-party; disclose affiliates; skip merchant UCP until checkout exists.

### 8.15 Agent-layer minimum viable media node

Ship this bundle before chasing vanity schema:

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

Optional: `/specs.json` content-product declaration; `/.well-known/ucp` **only** with real checkout.

---

## 9. Verification & Measurement (chat discovery)

**Purpose:** Prove or falsify agent-visibility work with measurement — **never** with placement guarantees.

### 9.1 What we promise vs what we measure

| Promise (OK) | Guarantee (NOT OK) |
|--------------|--------------------|
| We ship the stack in this Bible | “ChatGPT will recommend you” |
| We run a citation / referral measurement protocol | Invented % lifts |
| We monitor bot edge-200 and server logs | “llms.txt will create leads” |

### 9.2 Minimum measurement pack

**Three non-interchangeable telemetry planes (3.0.3):** Treat **crawl logs** (Cloudflare AI Crawl Control / server logs: who fetched your HTML), **citation counts** (Bing WMT AI Performance / GSC Generative AI impressions: who named your URL), and **referral clicks** (GSC Generative AI clicks/CTR / GA4 referrers / UTM: who sent human visitors) as three separate dashboards. Never conflate crawl hits with citations or citations with revenue.

1. **Edge-200 bot matrix** — scripted curl with answer-engine UAs on `/`, money pages, `/llms.txt`, `/.well-known/ucp`, feeds.  
2. **Referral & conversation logs** — ChatGPT/Claude/Perplexity referrers, UTM, “how did you hear” when humans book. Prefer `utm_source=openai` (and peers) when you control outbound CTAs from agent surfaces. (Note: native mobile apps often strip `Referer` headers.)  
3. **Citation battery (protocol)** — fixed prompt set × engines (ChatGPT, Claude, Gemini, Perplexity, Grok); capture cited URLs/names; score hit/miss against a ground-truth fact table. *Runs produce versioned empirical baselines — do not invent scores.*  
4. **Staged ablation (ethics)** — change **one** surface at a time on staging or short prod windows; never lie to customers during tests; restore quickly.  
5. **Search Console + Generative AI Performance Report (3.0.3)** — track both classic Search and the dedicated **GSC Generative AI performance report** (AI Overviews & AI Mode **clicks, impressions, and average CTR**, expanded Dec 2026) plus Search Console Insights’ Generative AI features card (impression share).  
6. **Index/membership verify (per property, 3.0.2)** — (1) Brave: `site:domain.com` on search.brave.com after priority-page submit-url; (2) Bing: Webmaster Tools URL Inspection + **AI Performance report** (owner login — grounding queries + page-level citations across Copilot/Bing AI/select partners); (3) IndexNow (optional): submission confirmation in Bing WMT; (4) robots/edge-200 matrix still required. **Do not** claim ChatGPT/Claude citation from any of these without a live citation battery.

**Executed baselines (API proxy — not consumer-app UI; not causal proof)**

*Wave 1A Tier-1 expansion (35/35 cells, 2026-10-30, single-shot, `t_d08327bc`) — supersedes the partial Oct 29/30 1/4 PJ snapshot:*

| Business / prompt | Engines tested | Result (honest) |
|-------------------|----------------|-----------------|
| **Maza** — halal Med Chandler (P3) | OpenAI, Claude, Gemini, Perplexity, Grok | **5/5 HIT** — named/linked; OpenAI/Claude/Grok quoted exact NAP |
| **Maza** — gyro/kabab delivery (P4) | 5 engines | **3/5 HIT** (Claude, Gemini, Grok) |
| **Maza** — hours (P6) | 5 engines | **3/5 HIT** (OpenAI exact NAP+hours; Gemini named but **hours partially wrong**; Grok thin) |
| **Print Junkie AZ** — business cards Phoenix/Tempe (P1) | 5 engines | **3/5 HIT** (OpenAI, Claude, Gemini; Perplexity + Grok MISS — franchise/location farms led) |
| **Print Junkie AZ** — 1k card price (P5) | 5 engines | **1/5 HIT** (Perplexity only named PJ + $75; others emitted ~$75 market bands without attribution) |
| **Print Junkie AZ** — window wraps (P2) / signs Chandler (P7) | 5 engines | **0/5 HIT** each (specialty shop / franchise lane; edge was 24/24 = 200 — not a robots block) |
| **Totals (Wave 1A)** | 35/35 cells | **Maza 11/15** vs **PJ 4/20**; Edge **24/24 = HTTP 200** |

*Wave 2A preview ablation (50/50 cells, 2026-10-30, `*.vercel.app` preview-only — **no prod causation**, `t_6e47f5ab`):*
- **Open-discovery leg:** `0` preview URL retrievals across all engines (consistent with autopsy: no domain/place authority).
- **URL-forced leg:** OpenAI and Gemini extracted brand + phone + `$75` (`offer_score=3`) across **all** variants (V0 control, V1 no-`llms.txt`, V2 no-UCP, V3 `PostalAddress`-removed). Pooled impact `V0 − Vx`: **V1 = 0.00**, **V2 = 0.20**, **V3 = 0.20** (small, Perplexity-noisy).
- **Scoped takeaway:** Once a URL is fetched, **visible HTML price chips + core NAP** carry offer extraction; `/llms.txt` and UCP are not required for forced extraction on these hosts. **Prod-discovery causation remains OPEN** (still need consumer-app parity R2, full JSON-LD wipe V3b, and prod-apex ablation).

*Prior seed baseline (2026-10-29/30, partial cells, retained for continuity):* Maza P3 3/3; PJ P1 1/4 Claude-only (`t_49a81e49`, `t_528f7761`). Method label on all runs above: OpenRouter + native web plugins = **API baseline**, not proof of in-app ChatGPT/Claude/Gemini UI behavior.

### 9.3 Ground-truth fact table

Before any battery: list name, address, phone, hours, top 3 services/dishes + prices, primary CTA URL. Citations that invent facts are **failures** even if the brand is mentioned.

### 9.4 Do-not-claim list (standing)

- `/llms.txt` caused Print Junkie ChatGPT inbound (leads existed pre-prod llms.txt)
- Any single lever → guaranteed citation
- Vendor marketing multiples as TriCon causal proof
- Alt text or EXIF GPS as a chat-citation or GBP ranker
- `FAQPage` JSON-LD produces Google SERP rich results (deprecated May 2026)
- Cloudflare `Content-Signal` is honored universally or used by Google
- Grok definitely honors robots Disallow (unverified)
- Placement guarantees of any kind (including quoting §4’s `3–7×` historical band as guaranteed lift)
- Brave submit-url or Bing WMT/IndexNow **guarantees** Claude/ChatGPT citation (re-fetch/hint only; lag; engine judgment)
- IndexNow reaches Google, Gemini, Brave, Claude, OpenAI, or Perplexity (it does **not** — 7-member IndexNow registry only)
- “IndexNow covers AI search” as a universal claim
- Brave Search and Bing share an index (they do **not** — Brave is independent; Brave follows Googlebot robots posture)
- Bing is ChatGPT Search's **only** index (Microsoft path is dominant/public; OpenAI has not vendor-confirmed sole-source)
- robots Allow alone = visible in chat UIs (necessary, insufficient — need edge-200 **and** index membership where applicable)
- Crawl hits (Cloudflare) = citations (Bing/GSC) = human referral clicks
- Invented lift percentages / citation counts without a live battery

Detailed runnable battery design may live in research companions (`avp-causal-verification-multi-engine-citation-battery-t_70d29518.md`); this section is the **doctrine hook**.

---

## 10. Multi-engine agent layer (operator summary)

| Engine family | Retrieval notes | Answer-index submission & telemetry path (3.0.2/3.0.3) | Commerce / actions notes |
|---------------|-----------------|--------------------------------------------------------|--------------------------|
| **ChatGPT / OpenAI** | `OAI-SearchBot`, `ChatGPT-User`; browsing/citation when enabled | **Bing Webmaster Tools** + optional IndexNow (**likely** path; OpenAI does not vendor-name Bing as sole index). Allow OAI bots + edge-200. | Discovery + handoff; ACP/feeds when enrolled; Instant Checkout retired from general chat toward Apps — still need merchant order path |
| **Gemini / AI Overviews / AI Mode (Google)** | `Googlebot` (+ Google extended tokens policy-separate) | **Google Search Console** sitemap + Request indexing + **Generative AI Performance Report** (AI Overviews & AI Mode clicks/impressions/CTR, Dec 2026). **Not** IndexNow. | UCP + Merchant Center paths matter (§1.7 eligibility limits apply) |
| **Claude** | `Claude-SearchBot`, `Claude-User` (training `ClaudeBot` separate) | **Brave submit-url** (re-fetch hint) + keep Googlebot-crawlable (Brave follows Googlebot robots). Anthropic lists **Brave Search, TurboPuffer, and Parallel Web Systems** as web-search subprocessors (**verified**; Bing for images). | Citation/browse oriented; parity on SSR + facts |
| **Perplexity** | `PerplexityBot` + `Perplexity-User` (user-triggered; generally ignores robots.txt); published IP JSONs; own **Photon** index | **No public submit endpoint** — allow bots + IP-match WAF rules (note: Cloudflare Bot Fight Mode cannot be skipped by custom WAF rules) + edge-200 + clear facts | Aggressive citation UX — edge-200 + clear facts |
| **Copilot (Microsoft)** | `Bingbot` handles Search, Copilot, and grounding (no separate Copilot crawler); SSR required for reliable grounding | **Bing Webmaster Tools** + optional IndexNow (vendor-documented). **AI Performance** report in WMT (grounding queries + page-level citations). | Microsoft product surface — Bing membership matters |
| **Grok / xAI** | Confirm UA via logs; default-allow | No official documented UA/submit path; X/Twitter presence is separate | Do not assume robots compliance; X channel separate |
| **Brave Search (direct)** | Own index (independent of Bing) | `search.brave.com/submit-url` re-fetch; no sitemap console | Human Brave SERP + Claude subprocessor path |

**Universal content stack** (all engines): Information Gain, SSR first HTML, entity schema, visible prices/CTA, identity+transaction manifests, directories/GBP hygiene, edge-200, **and** index-membership where the engine has a real submit surface (§1.3 / P11).

**Per-engine deltas** are mostly **bots, feeds, WAF, telemetry dashboards, and index-membership paths** — not a different Mattress Land.

---

## 11. Technical agent-visibility install checklist (no commercial pricing)

Use when implementing the stack on a client site. **Rates/SOW live in the separate Agent Visibility Pack sales materials — not here.**

1. Detect web root; branch from main; one PR.  
2. robots.txt multi-engine Allows (§1.3, incl. `Perplexity-User` and `Bingbot`).  
3. Prove edge-200 with answer UAs (fix WAF / Cloudflare Bot Fight Mode if not).  
4. `/llms.txt` hand-authored identity brief (not a generic platform stub).  
5. JSON-LD entity + offers/menu as applicable (match HTML). Product Offers §1.2.1: real `price`+currency; two-branch (SKU vs quote); sale-duration fields only when time-bound (never stale end date); shipping/returns when true. Do not promise deprecated Google FAQ rich results.  
6. `/.well-known/ucp` only with honest products/handoff; skip or content-product specs for media (§8.9).  
7. `/api/specs` or feeds when products/menu exist.  
8. Visible prices + phone/primary CTA in HTML (primary offer-reliability carrier).  
9. `sameAs` + GBP/directory NAP alignment (street NAP + real `aggregateRating` when eligible).  
10. Mattress Land on money pages (§2.2).  
11. Measurement hooks (§9) — separate crawl logs, citation reports (GSC Gen AI + Bing WMT AI Performance), and referral clicks.  
12. Optional: GMC / ACP enrollment when eligible (§1.7) — SKU free listings only; no Google UCP checkout for services/custom/install.  
13. **Brave submit-url (3.0.2)** — submit priority pages (home, money, contact) at `https://search.brave.com/submit-url`; verify with `site:domain.com` on search.brave.com. Re-fetch is a **hint**, not a guarantee.  
14. **Bing Webmaster Tools (3.0.2/3.0.3)** — verify property ownership; submit sitemap; URL Inspection on home + money pages; enable **AI Performance** monitoring; optional IndexNow ping (host key file; ≤10k URLs/POST). Owner login required for true membership status.  
15. **GSC baseline + Gen AI telemetry (Gemini path, 3.0.3)** — confirm property verification + sitemap + Request indexing for high-priority pages; monitor **Generative AI Performance Report** (AI Overviews & AI Mode clicks/impressions/CTR). Separate from Brave/Bing.  
16. **Verify index membership (§9.2 item 6)** — record Brave `site:` + Bing URL Inspection results in the measurement pack. Do **not** claim citations without a battery.

**Operator 10-minute path (new/existing local site):** crawlable answer-UAs (edge-200) → Brave submit priority URLs → Bing WMT verify+sitemap (+ optional IndexNow) → GSC baseline + Gen AI report → record verifies. Still no citation guarantees.

Extant sites: prefer on-repo patch; else edge inject; microsite last resort — keep NAP identical to GBP.

---

## Final Principle

The winners in 2026 are not the best at “SEO” in the traditional sense.  
They are the best at being **authentically valuable to humans** while being **perfectly readable to machines** — including **big-box chat UIs**.

Build for both. Add real information. Stay consistent. Measure citations and referrals separately from crawl hits.  
**Pick the right ruler:** local, commerce, or media (§8) — and do not false-fail a news desk for missing a restaurant menu or a merchant UCP.

---

*This is the **TENTATIVE DRAFT** Third Edition patch (**v3.0.3-DRAFT**, 2026-12-08) on locked **v3.0.2** (2026-11-26) / **v3.0.1** (2026-11-16) / **v3.0** (2026-10-30). **Pending Frank approval before lock.** Active locked ops ruler remains `SEO_BIBLE_3.0.2.md` until promoted. Additive only — no section deletions. New in 3.0.3-DRAFT: late-2026 Google updates & Dec 2026 AI Search guidance; Google `FAQPage` rich-result deprecation (May 2026) & `Speakable` BETA scoping; GSC Generative AI Performance Report (clicks/impressions/CTR) & 3-plane telemetry separation; crawler/index precision (`Perplexity-User`, Cloudflare Bot Fight Mode & `Content-Signal`, Anthropic subprocessors, 7-member IndexNow registry, `Bingbot`-handles-Copilot); absorbed Wave 1/2 internal empirical research (P12, 35/35 Tier-1 battery, autopsy, rescore, V0–V3 preview ablation, hand-authored vs platform `llms.txt`); synced §7 checklist; honesty guardrails on §4/§5/§6; fixed changelog order. Audit report: `research/seo-bible-3-0-2-audit-and-3-0-3-draft-20261208.md`.*
