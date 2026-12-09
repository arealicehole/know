# TriCon Empirical SEO & AI-Citation Ledger (Internal Companion)

**Purpose:** Durable internal archive of TriCon client specimens, citation batteries, ablations, and repo audit trails peeled out of `SEO_BIBLE_3.1_DRAFT.md` so the Bible itself stays pure, client-safe, agency-portable doctrine.  
**Last updated:** 2026-12-08  
**Doctrine home:** `/home/ice/know/SEO_BIBLE_3.1.md` (locked 2026-12-08)  
**Commercial AVP rate cards / SOW:** Stay outside both this ledger and the Bible (Dick Jones AVP artifacts only).

---

## 1. Research Inputs Index (`arealicehole/know/research/`)

- `seo-bible-3-1-blindspot-research-and-draft-20261208.md` — v3.1 blind-spot research (OpenAI Product Feeds/ACP, Reddit/YouTube UGC citations, Apple Business/Bing Places/Foursquare, Cloudflare Markdown for Agents) + TriCon separation
- `seo-bible-3-0-2-audit-and-3-0-3-draft-20261208.md` — v3.0.2 external + internal audit
- `seo-bible-brave-bing-ai-index-paths-t_4f390570.md` — Brave Search + Bing WMT AI-answer index membership (locked in 3.0.2)
- `seo-bible-3-0-1-validfrom-product-offer-review-t_55fb02ad.md` & `seo-bible-3-0-1-wording-signoff-t_306f1e0b.md` — Product/Offer `validFrom` review & wording sign-off (locked in 3.0.1)
- `chat-ui-discovery-bible-section-refresh-20261029.md` — v3.0 chat-UI discovery refresh
- `citation-battery-tier1-p1-p7-expansion-t_d08327bc.md` — Wave 1A Tier-1 35/35 API-proxy battery
- `pj-chat-discovery-miss-autopsy-20261030.md` — Wave 1B Print Junkie AZ discovery-miss autopsy
- `ai-readable-dual-stack-rescore-20261030.md` — Wave 1C dual-stack rescore (Place vs Offer; platform vs hand-authored `llms.txt`)
- `pj-ablation-battery-v0-v3-20261030.md` — Wave 2A V0–V3 preview-host ablation
- `pj-gmc-ucp-eligibility-20261029.md` — Print Junkie GMC / Google UCP eligibility audit
- `multi-engine-citation-battery-first-execution-t_49a81e49.md` & `citation-battery-open-cells-delta-t_528f7761.md` — Seed Oct 29/30 battery runs
- `ai-readable-web-pj-maza-competitor-audit-t_64b6e1c1.md` & `avp-causal-verification-multi-engine-citation-battery-t_70d29518.md` — Supporting audits & battery protocol

---

## 2. Live Fleet Specimens

### Print Junkie AZ (`printjunkieaz.com`, private repo `arealicehole/printjunkieaz`)
- **Pre-`llms.txt` inbound:** Received ChatGPT inbound leads *before* production `/llms.txt` existed (proves `/llms.txt` is not a prerequisite for chat leads).
- **Dual-stack rescore (`t_4237e704`, 2026-10-30):** **9/11** total — **6/6 Machine/Offer** (live UCP, specs, visible `$` chips), **4/6 Place/Authority** (owner-deferred `streetAddress`, no `aggregateRating`).
- **Product/Offer `validFrom` fix (2026-11-16, PR #20):** Fixed GSC non-critical missing `validFrom` after `priceValidUntil` was set on fixed-SKU Product Offers. Custom quote lines (e.g., `custom-banners` with `pricing: []`) kept in Branch B (Service/quote, no fake Product price).
- **Brave index probe (2026-11-26):** Present in `site:printjunkieaz.com` on Brave Search.
- **Brave submit-url sweep (2026-12-08):** All 48 sitemap URLs submitted via search.brave.com/submit-url (home, contact, order hub, 24 service landings, 12 city landings, 8 order routes). P11 hints — re-fetch, not guarantees.
- **aggregateRating shipped (2026-12-09, PR #32 merged + live):** Real 5.0 / 5 reviews on LocalBusiness schema (Frank confirmed GBP). Closes the last code-side identity-axis gap; `streetAddress` intentionally still omitted (pickup by appointment).
- **GMC free-listings feed (2026-12-09, PR #31 merged + live):** `/api/product-feed-gmc` TSV, 37 purchasable tiers; quote-only + installation-labor rows excluded per Google product-data spec.
- **Account status (Frank, 2026-12-08):** GSC verified; Yelp claimed + good; Bing Places done (awaiting GBP migration); Apple Business Connect pending; OpenAI Business Hub identity verification in progress.
- **GSC Generative AI Performance baseline (2026-12-08, last 3 months):** 5 clicks / 194 impressions / 2.58% CTR. Impressions on 69/91 days — consistent but tiny. Top pages: home (65i), custom-shirts-phoenix (51i), business-cards-phoenix (33i), dtf-transfers-phoenix (1i/100% CTR). US 173i, non-US 21i noise. Desktop 120i / Mobile 74i. This is the §11 slot-15 telemetry plane — P12 confirmed: AI features are *showing* PJ but not *clicking* it. The machine stack is getting seen; discovery is won on place-authority, not schema.
- **Discovery miss autopsy (`t_f1118fbb`):** Won machine/offer parsing when retrieved, but lost default P1/P2/P7 discovery slots to chains/locals with street-level NAP, `aggregateRating`, directory/Yelp density, and dedicated geo-intent URLs.

### Maza Halal Food (`mazahalalfood.com`)
- **Dual-stack rescore (`t_4237e704`, 2026-10-30):** **10/11** total — **6/6 Place/Authority**, **4/6 Offer** (full 63-item UCP live; 0 HTML `$` chips at audit time).
- **Brave index probe (2026-11-26):** Present in `site:mazahalalfood.com` on Brave Search.

### Root & Rifle (`rootandrifle.com`, repo `arealicehole/rootandrifle-site`)
- **2026-10-14 news-desk audit snapshot:** Static HTML + Python build, Bill Watch + section hubs + affiliate marketplace.
  - Passed: unique titles, canonicals, `robots.txt` Allow:/, `NewsMediaOrganization` on home.
  - Failed: homepage ~4.6KB JS shell vs ~25KB SSR day archive (HARD §8.4 fail), Gist-only live corpus (HARD §8.5 fail), missing `/llms.txt`, feeds, About/Contact/Privacy/Terms/favicon, sitemap only ~2 day archives, missing `Dataset` for Bill Watch.
  - UCP: N/A (no first-party checkout — do not false-fail).

### Trapper Dan
- Brave/Bing owner verification still open as of 2026-11-26.

---

## 3. Executed Citation Batteries & Ablations (API Proxy — Not Consumer-App UI)

### Wave 1A: Tier-1 Expansion (`t_d08327bc`, 2026-10-30, 35/35 cells, single-shot)
Supersedes the partial Oct 29/30 seed baseline (`Maza P3 3/3`; `PJ P1 1/4 Claude-only` in `t_49a81e49`/`t_528f7761`).

| Business / prompt | Engines (5) | Result |
|-------------------|-------------|--------|
| **Maza** — halal Med Chandler (P3) | OpenAI, Claude, Gemini, Perplexity, Grok | **5/5 HIT** (OpenAI/Claude/Grok quoted exact NAP) |
| **Maza** — gyro/kabab delivery (P4) | 5 engines | **3/5 HIT** (Claude, Gemini, Grok) |
| **Maza** — hours (P6) | 5 engines | **3/5 HIT** (OpenAI exact; Gemini named but hours partially wrong; Grok thin) |
| **Print Junkie AZ** — business cards Phoenix/Tempe (P1) | 5 engines | **3/5 HIT** (OpenAI, Claude, Gemini; Perplexity/Grok MISS) |
| **Print Junkie AZ** — 1k card price (P5) | 5 engines | **1/5 HIT** (Perplexity named PJ + $75; others gave market bands) |
| **Print Junkie AZ** — window wraps (P2) / signs Chandler (P7) | 5 engines | **0/5 HIT** each (Edge was **24/24 = HTTP 200** — not a robots block) |
| **Wave 1A Totals** | 35/35 cells | **Maza 11/15** vs **PJ 4/20** |

### Wave 2A: Preview-Host Ablation (`t_6e47f5ab`, 2026-10-30, 50/50 cells, `*.vercel.app` preview-only)
- **Open-discovery leg:** `0` preview URL retrievals across all engines (no domain/place authority).
- **URL-forced leg:** OpenAI and Gemini extracted brand + phone + `$75` (`offer_score=3`) across all variants: V0 (control), V1 (no `/llms.txt`), V2 (no `/.well-known/ucp`), V3 (`PostalAddress` removed).
- **Pooled impact `V0 − Vx`:** V1 = `0.00`, V2 = `0.20`, V3 = `0.20` (small, Perplexity-noisy).
- **Scoped takeaway:** Visible HTML price chips + core NAP carried forced-URL offer extraction without `/llms.txt` or UCP. **Prod-domain discovery causation remains OPEN.**

### Open Internal Experiments (Wave 3 Backlog)
- **R2:** Consumer-app UI parity checks (ChatGPT, Claude, Gemini, Perplexity native apps vs API-proxy).
- **R1 / V3b / V4:** Full JSON-LD wipe + production-apex ablation.
- **Telemetry verification:** Check Print Junkie & Maza inside the newly expanded GSC Generative AI Performance Report (clicks/CTR) and Bing WMT AI Performance Report.
