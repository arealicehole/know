# SEO Bible v3.0.2 Audit & Tentative v3.0.3-DRAFT Change Report

**Date:** 2026-12-08  
**Audited artifact:** `/home/ice/know/SEO_BIBLE_3.0.2.md` (locked 2026-11-26, commit `640cfce`, repo `arealicehole/know`)  
**Tentative draft artifact:** `/home/ice/know/SEO_BIBLE_3.0.3_DRAFT.md` (pending Frank approval; locked `3.0.2` untouched)  
**Prepared by:** Geraldo v2.2  
**Status:** Ready for Frank review / approve-to-lock

---

## objective

Audit the most current locked SEO Bible in GitHub (`arealicehole/know/SEO_BIBLE_3.0.2.md`) against:
1. **External search & AI-platform truth** as of December 8, 2026 (Google Core/Spam updates, Google Search Console reporting, structured data deprecations, crawler/WAF docs, IndexNow registry, Anthropic/Perplexity/Bing/Cloudflare documentation).
2. **Completed internal TriCon empirical research** already archived in `arealicehole/know/research/` (Wave 1A Tier-1 35/35 citation battery `t_d08327bc`, Wave 1B PJ miss autopsy `t_f1118fbb`, Wave 1C dual-stack rescore `t_4237e704`, Wave 2A V0–V3 preview ablation `t_6e47f5ab`).
3. **Internal consistency & Edition Rules hygiene** (no deletions, no AVP pricing, no placement guarantees, checklist/section alignment, changelog order).

Produce a strictly additive tentative draft (`SEO_BIBLE_3.0.3_DRAFT.md`) and a detailed, auditable change report for approval.

---

## summary

`SEO_BIBLE_3.0.2.md` is structurally sound and disciplined on honesty/no-guarantee framing, **but it has drifted on 12 concrete points** across external late-2026 platform changes (5 findings), unmerged internal TriCon research from Wave 1 & Wave 2 (2 major findings), and internal structural/consistency defects (5 findings).

**Headline audit verdict:** **UPDATE NEEDED (additive `3.0.3-DRAFT` created; 0 sections deleted).**

**Highest-impact fixes in `SEO_BIBLE_3.0.3_DRAFT.md`:**
1. **Google `FAQPage` rich results permanently deprecated (May 2026):** `3.0.2` still prescribed `FAQPage` schema in §2.2 without warning that Google ended FAQ rich results in May 2026 and dropped GSC FAQ reporting in June–Aug 2026. Reframed as optional agent/LLM Q&A clarity only.
2. **Google Search Console Generative AI Performance Report (Dec 2026 clicks/CTR expansion):** `3.0.2` omitted GSC’s dedicated Generative AI Performance Report (AI Overviews & AI Mode impressions, clicks, and average CTR). Added to §1.3, §9.2, §10, §11 alongside a **3-plane telemetry rule** (crawl logs ≠ citation counts ≠ referral clicks).
3. **Google late-2026 ranking timeline:** `3.0.2` stopped at May 2026 Core Update. Added the **November 2026 Core Update** (Nov 10–24), four 2026 spam updates + **December 8, 2026 Spam Update**, the **preannounced December 2026 Core Update** (Nov 24), and Google’s Dec 2026 AI Search guidance (3× longer AI Mode queries; 1 in 5 multimodal).
4. **Unmerged internal Wave 1 & Wave 2 research:** `3.0.2` §9.2 still displayed the obsolete Oct 29/30 partial baseline (`PJ P1 1/4 Claude-only`), missing the completed **35/35 Tier-1 battery** (`Maza 11/15`, `PJ 4/20`, `PJ P1 3/5`), the **PJ miss autopsy** (offer stack vs place/authority graph), the **dual-stack rescore** (hand-authored vs platform `llms.txt` stubs), and the **V0–V3 preview ablation** (visible HTML `$` + core NAP carried forced-URL extraction without `llms.txt`/UCP). Absorbed into **P12**, §1.5, §1.6, and §9.2 with strict preview/API-proxy caveats.
5. **Crawler & WAF precision + §7 Checklist sync:** Added `Perplexity-User` (ignores `robots.txt`; published IP JSONs), Cloudflare **Bot Fight Mode** cannot be bypassed by WAF custom Skip rules, Cloudflare `Content-Signal` honesty (Google does not use it), Anthropic’s 3 web-search subprocessors (Brave, TurboPuffer, Parallel Web Systems), 7-member IndexNow registry (+ Internet Archive, Amazon), `Bingbot` handling Copilot/grounding, **§7 Checklist** synced with v3.0.2/3.0.3 index-membership & telemetry checks, changelog chronology fixed, and honesty guardrails added to §4 (`3–7×`), §5 (EXIF GPS stripped by GBP), and §6 (honeypot bot-trap risk).

---

## Detailed Change Ledger (`SEO_BIBLE_3.0.2.md` → `SEO_BIBLE_3.0.3_DRAFT.md`)

| # | Section | Change type | What was in `3.0.2` | What changed in `3.0.3-DRAFT` | Evidence refs |
|---|---------|-------------|---------------------|-------------------------------|---------------|
| 1 | Header & Changelog | Hygiene + version bump | Locked `3.0.2` header; changelog inverted (`2026-11-26` placed *above* `2026-11-16`). | Marked `3.0.3-DRAFT` (pending Frank approval); fixed chronological order (oldest → newest); added `3.0.3-DRAFT` row and Wave 1–2 research inputs. | E1, E8–E11 |
| 2 | Core Thesis & §2.1 | External update | Only listed Dec 2025, Mar 2026, May 2026 Core Updates. | Added Nov 2026 Core Update (Nov 10–24), Jun/Aug/Sep/Dec 8 2026 Spam Updates, preannounced Dec 2026 Core Update (longer/complex queries + personalization), and Google Dec 2026 AI Search guidance (~3× longer AI Mode queries, 1 in 5 multimodal). | E2, E3 |
| 3 | Operator Principles (P12) | Internal research merge | P1–P11 only. | Added **P12**: machine/offer stacks = offer-reliability insurance once retrieved; they do not overcome weak place/authority graphs (street NAP, ratings, directories, geo-intent URLs) on open discovery. | E9, E10, E11 |
| 4 | §1.2 & §2.2 Schema | External deprecation fix | Prescribed `FAQPage` in Mattress Land without deprecation note; listed `Speakable` broadly for voice SEO. | Added **May 2026 Google `FAQPage` rich-result deprecation** (dropped from SERP & GSC Jun–Aug 2026; retain only as optional LLM/agent Q&A clarity); scoped `Speakable` to **BETA / U.S. English news publishers** per Google docs (Sep 2026). | E4, E5 |
| 5 | §1.3 Crawler Access & Index Table | External crawler/WAF precision | Mentioned `PerplexityBot` (+ vague user variants), omitted `Bingbot` in minimum list, omitted Cloudflare Bot Fight Mode limitation & `Content-Signal`, listed 5 IndexNow members, listed only Brave for Claude. | Added `Perplexity-User` (ignores `robots.txt`, published IP JSONs), Cloudflare **Bot Fight Mode** non-skippability trap, `Content-Signal` honesty (Google ignores), Anthropic’s 3 web-search subprocessors (Brave, TurboPuffer, Parallel Web Systems + Bing images), 7-member IndexNow registry (+ Internet Archive, Amazon), `Bingbot` handles Copilot/grounding (no separate Copilot crawler) + Bing SSR grounding warning, and GSC Generative AI Performance Report. | E3, E6, E7, E12, E13, E14 |
| 6 | §1.5 `/llms.txt` | Internal + external honesty | Noted `/llms.txt` is not a universal ranker. | Added Google’s July 2026 explicit confirmation (does not use `llms.txt`), Wave 2A preview ablation finding (V1 no-llms impact = `0.00` on forced-URL OpenAI/Gemini), and Wave 1C distinction between **hand-authored shop-facts** vs **platform auto-generated stubs** (Shopify/Wix MCP). | E10, E11, E14 |
| 7 | §1.6 Identity vs Transaction | Internal research merge | Referenced Oct 29 skew only. | Expanded axis labels to **Identity / Place-Authority** vs **Transaction / Machine-Offer**; added Wave 1B/1C rescore & autopsy evidence (Maza 10/11 [6/6 Place] → 11/15 citations vs PJ 9/11 [6/6 Offer, 4/6 Place] → 4/20 citations). | E8, E9, E10 |
| 8 | §4 Restaurant Playbook & §5 Visual Search | Honesty guardrails (additive) | §4 listed `3–7× increase` under Expected Results without disclaimer; §4/§5 recommended EXIF GPS geo-tagging on GBP photos. | Retained full §4 playbook (no deletions), labeled `3–7×` as historical upside band (not a client guarantee — see §9.1/§9.4); added honesty note that GBP strips EXIF on upload (asset hygiene only, not a GBP ranker); added 1-in-5 multimodal AI Mode stat. | E1, E3 |
| 9 | §6 ACO | Operational guardrail | Recommended honeypots for scrapers without warning. | Added guardrail: never auto-ban verified answer-engine crawlers/IPs via honeypot traps; re-verify edge-200 bot matrix after bot-defense edits. | E6 |
| 10 | §7 Current Checklist | Sync bug fix | Header claimed `(v3.0.2 — 3.0.1 + answer-index membership)` but body had **zero** index-membership checkboxes. | Synced §7 Universal checklist with Brave/Bing/GSC index-membership checks, 3-plane AI telemetry check, `Perplexity-User`/`Bingbot`, hand-authored `llms.txt`, and `FAQPage` deprecation honesty. | E1, E3, E4, E6 |
| 11 | §9.2 & §9.4 Verification & Do-Not-Claim | Major empirical + telemetry upgrade | §9.2 showed obsolete Oct 29/30 partial baseline (`PJ P1 1/4`); generic GSC line; missing 3-plane telemetry distinction. | Added **3-plane telemetry separation** (crawl ≠ citations ≠ referrals), **GSC Generative AI Performance Report** (clicks/impressions/CTR), full **Wave 1A 35/35 Tier-1 baseline**, **Wave 2A V0–V3 preview ablation** summary (with strict preview-only caveats), and new standing **Do-not-claim** rows (`FAQPage` rich results, `Content-Signal`, EXIF GPS, crawl=citation=clicks, §4 `3–7×` guarantees). | E3, E4, E7, E8, E11, E12, E14 |
| 12 | §10 & §11 Multi-Engine & Install Checklist | Parity & telemetry sync | Omitted GSC Gen AI report, `Perplexity-User`/Bot Fight Mode, Anthropic’s full subprocessor set, and `Bingbot` Copilot note. | Updated §10 table and §11 slots 2–5, 8–9, 11, 14–15, and 10-minute operator path to match §1.3 & §9.2. | E3, E6, E7, E12, E13 |

---

## claims

| claim_id | statement | evidence_refs | confidence | status |
|----------|-----------|---------------|------------|--------|
| C1 | Google completed the November 2026 Core Update (Nov 10–24, 2026), shipped 4 spam updates (Mar, Jun, Aug, Sep) plus the December 2026 Spam Update (Dec 8, 2026), and preannounced the December 2026 Core Update (Nov 24, 2026). | E2 | high | supported |
| C2 | Google Search Console’s Generative AI Performance Report tracks AI Overviews and AI Mode impressions and, as of December 2026, adds clicks and average CTR (plus a Generative AI features card in Search Console Insights). | E3 | high | supported |
| C3 | Google ended FAQ rich results in May 2026 and dropped GSC FAQ reporting and Rich Results Test support in June–August 2026; `FAQPage` markup no longer yields Google SERP rich results. | E4 | high | supported |
| C4 | Google’s `Speakable` structured data remains in BETA (doc updated Sep 8, 2026) and is scoped to U.S. English Google Home/Assistant topical news playback, not general local SEO. | E5 | high | supported |
| C5 | Perplexity officially documents both `PerplexityBot` and `Perplexity-User` with separate IP JSON endpoints, notes `Perplexity-User` generally ignores `robots.txt`, and warns Cloudflare Bot Fight Mode cannot be bypassed by WAF custom Skip rules. | E6 | high | supported |
| C6 | Bing Webmaster Tools AI Performance (previewed Feb 2026) reports aggregated citations, cited pages, and grounding queries across Copilot/Bing AI/select partners; `Bingbot` handles Copilot/grounding (no separate Copilot crawler), and Bing warns client-side-rendered critical content may be excluded from grounding. | E7, E12 | high | supported |
| C7 | Official IndexNow registry (late 2026) lists 7 participants (Bing, Yandex, Naver, Seznam, Yep, Internet Archive, Amazon) and excludes Google, OpenAI, Anthropic, Brave, and Perplexity. | E12 | high | supported |
| C8 | Anthropic’s Trust Center lists Brave Search, TurboPuffer, and Parallel Web Systems as web-search subprocessors (and Bing for image results), alongside Anthropic’s own `Claude-SearchBot` / `Claude-User` / `ClaudeBot`. | E13 | medium-high | supported |
| C9 | Google confirmed (John Mueller, July 2026) that Google does not use `llms.txt` or Cloudflare’s `Content-Signal` directive. | E14 | medium-high | supported |
| C10 | Completed internal Wave 1A Tier-1 API-proxy battery (`t_d08327bc`, 35/35 cells) supersedes `3.0.2`’s partial Oct 29/30 baseline: Maza scored 11/15 (P3 5/5), PJ scored 4/20 (P1 3/5, P5 1/5, P2/P7 0/5), with 24/24 edge HTTP 200. | E8 | high | supported |
| C11 | Completed Wave 1B autopsy (`t_f1118fbb`), Wave 1C rescore (`t_4237e704`), and Wave 2A preview ablation (`t_6e47f5ab`) show PJ wins machine/offer parsing (6/6) while chains win open discovery via place/authority signals; on preview hosts under URL-forced prompts, visible HTML `$` + core NAP carried extraction even without `llms.txt` (impact 0.00) or UCP (impact 0.20). | E9, E10, E11 | high (within API/preview scope) | supported |
| C12 | `SEO_BIBLE_3.0.2.md` had internal consistency defects: inverted changelog ordering (lines 19–21), §7 header promising answer-index membership checks absent from §7’s body, and unscoped `3–7×` / EXIF GPS claims in §4–§5. | E1 | high | supported |

---

## evidence_index

| evidence_id | source_label | source_url / path | provenance | excerpt / support note |
|-------------|--------------|-------------------|------------|------------------------|
| E1 | Locked SEO Bible v3.0.2 | `/home/ice/know/SEO_BIBLE_3.0.2.md` | Local repo `read_file` | 746 lines; commit `640cfce` (2026-11-26). Confirmed inverted changelog (lines 19–21), missing §7 index checks (line 396+), stale May 2026 update cutoff (line 49), obsolete §9.2 baseline (line 661). |
| E2 | Google Search Status Dashboard — Ranking History & Incident Pages | `https://status.search.google.com/products/rGHU1u87FJnkP6W2GwMi/history` (+ incidents `heo3hA3QQ3rnMjqxFW5z`, `AXrqxXXdtSjj3672ux7X`) | `web_extract` (2026-12-08) | Confirmed Nov 10–24 2026 Core Update (13d 20h), Jun/Aug/Sep 2026 Spam Updates, Nov 24 preannounced Dec 2026 Core Update, and Dec 8 2026 Spam Update (00:29 PST). |
| E3 | Google Search Central Blog (Dec 2026) | `https://developers.google.com/search/blog/feed.xml` → `2026/12/the-ai-search-conversation` & `2026/12/search-generative-ai-insights` | `web_extract` (2026-12-08) | Confirmed GSC Generative AI performance report added clicks & average CTR for AI Overviews & AI Mode, Insights card added impression share, AI Mode queries ~3× longer, 1 in 5 multimodal globally. |
| E4 | Search Engine Land — Google drops FAQ rich results | `https://searchengineland.com/google-to-no-longer-support-faq-rich-results-476957` | `web_extract` (2026-12-08) | Quotes Google Search Central docs: FAQ rich results ended May 7, 2026; GSC FAQ report & Rich Results Test dropped June 2026; API removed Aug 2026. |
| E5 | Google Search Central — Speakable (BETA) | `https://developers.google.com/search/docs/appearance/structured-data/speakable` | `web_extract` (2026-12-08) | Last updated 2026-09-08 UTC; remains BETA; U.S. English Google Home / Assistant topical news articles only. |
| E6 | Perplexity Official Crawler Docs | `https://docs.perplexity.ai/docs/resources/perplexity-crawlers` | `web_extract` (2026-12-08) | Documents `PerplexityBot` + `Perplexity-User`, IP JSONs (`perplexitybot.json`, `perplexity-user.json`), `Perplexity-User` ignoring `robots.txt`, and Cloudflare Bot Fight Mode non-skippability. |
| E7 | Bing Webmaster Tools — AI Performance Help & Launch Blog | `https://www2.bing.com/webmasters/help/ai-performance-9f8e7d6c` & `https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/` | `web_search` (Exa snippet, 2026-12-08) | Documents Copilot/Bing AI/select partner citation counts, grounding queries, page mapping, daily refresh, and observational/non-ranking disclaimer. |
| E8 | Internal Wave 1A Tier-1 Battery | `/home/ice/know/research/citation-battery-tier1-p1-p7-expansion-t_d08327bc.md` | Local repo `read_file` | 35/35 API-proxy cells (2026-10-30): Maza 11/15 (P3 5/5), PJ 4/20 (P1 3/5, P5 1/5, P2/P7 0/5), Edge 24/24 = 200. |
| E9 | Internal Wave 1B PJ Miss Autopsy | `/home/ice/know/research/pj-chat-discovery-miss-autopsy-20261030.md` | Local repo `read_file` | Separates PJ machine/offer strength from chain/local place/authority advantages (street NAP, `aggregateRating`, directory density, geo-intent URLs). |
| E10 | Internal Wave 1C Dual-Stack Rescore | `/home/ice/know/research/ai-readable-dual-stack-rescore-20261030.md` | Local repo `read_file` | Maza 10/11 (6/6 Place, 4/6 Offer); PJ 9/11 (6/6 Offer, 4/6 Place); identifies `platform_mcp` stubs (Shopify/Wix) vs hand-authored `llms.txt`. |
| E11 | Internal Wave 2A V0–V3 Preview Ablation | `/home/ice/know/research/pj-ablation-battery-v0-v3-20261030.md` | Local repo `read_file` | 50/50 preview cells: 0 open-discovery preview hits; URL-forced V1 (no-llms) impact 0.00, V2 (no-UCP) 0.20, V3 (no-PostalAddress) 0.20; visible `$` + core NAP carried extraction. |
| E12 | IndexNow & Bing Guidelines synthesis | `https://eseospace.com/blog/bing-webmaster-tools-indexnow-ai-search/` & `https://aivisibilitytrackingtool.com/guides/indexnow-ai-search` | `web_search` (Exa snippet, 2026-12-08) | Confirms 7-member IndexNow registry (Bing, Yandex, Naver, Seznam, Yep, Internet Archive, Amazon), no separate Copilot crawler (`Bingbot`), and Bing SSR grounding warning. |
| E13 | Anthropic Claude Web Search Subprocessors | `web_search` results (TofuBofu / Velut / Danu Agentic, Oct–Dec 2026) | `web_search` (2026-12-08) | Cites Anthropic Trust Center listing Brave Search, TurboPuffer, and Parallel Web Systems for web search, plus Bing for image results, alongside `Claude-SearchBot`. |
| E14 | Cloudflare `Content-Signal` & Google `llms.txt` stance | `https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/`, `https://contentsignals.org/`, `https://www.tryvizup.com/blog/cloudflare-content-signals-what-google-actually-said` | `web_search` (2026-12-08) | Confirms Cloudflare `Content-Signal` directives (`search`, `ai-input`, `ai-train`) are preference hints; John Mueller (July 2026) confirmed Google does not use `llms.txt` or `Content-Signal`. |

---

## gaps

1. **Consumer-app UI parity (R2) still unexecuted:** All internal citation batteries in §9.2 remain **API-proxy** (OpenRouter native web plugins). Consumer ChatGPT/Claude/Gemini app parity is still open.
2. **Prod-apex discovery causation (R1/V3b/V4) still open:** Wave 2A ablation ran on `*.vercel.app` preview hosts only; prod-domain discovery causation for `llms.txt`/UCP/schema remains untested.
3. **xAI / Grok official crawler spec:** Third-party bot directories list `xAI-Bot` / `GrokBot`, but no official first-party xAI crawler robots.txt specification was verified in this pass — retained conservative "confirm via your logs; do not assume robots compliance" posture.
4. **Anthropic Trust Center direct page fetch:** Subprocessor additions (TurboPuffer, Parallel Web Systems) were corroborated across multiple independent late-2026 reports citing Anthropic’s Trust Center, not directly extracted from `trust.anthropic.com` in this pass (Brave Search was already directly verified in `t_4f390570`).
5. **December 2026 Core Update rollout status:** Preannounced Nov 24, 2026 and scheduled for December 2026; as of Dec 8, 2026 it had not yet started rolling out on the Google Search Status Dashboard (whereas the December 2026 Spam Update began Dec 8, 2026).

---

## confidence

- **level:** `high`
- **rationale:** All major external updates (Google Status Dashboard, Google Search Central Dec 2026 blog, FAQ rich-result deprecation, Speakable BETA docs, Perplexity crawler docs, Bing AI Performance) were verified directly against primary or corroborated late-2026 sources, and all internal doctrine upgrades come verbatim from completed TriCon research files in `arealicehole/know/research/`. Unverified items (consumer-app parity, prod ablation, xAI official spec) are explicitly labeled as gaps rather than overstated.

---

## recommended_next_actions

1. **Frank review & lock decision:** Review the 12-item Change Ledger above and inspect `/home/ice/know/SEO_BIBLE_3.0.3_DRAFT.md`.
   - If approved as-is: promote `SEO_BIBLE_3.0.3_DRAFT.md` → `SEO_BIBLE_3.0.3.md` (locked) and mark `SEO_BIBLE_3.0.3_DRAFT.md` superseded (matching the `3.0.1` lock workflow).
   - If nits/edits requested: patch `3.0.3_DRAFT` before locking.
2. **Post-rollout check (late Dec 2026):** Re-check the Google Search Status Dashboard once the preannounced December 2026 Core Update and December 2026 Spam Update finish rolling out, and capture any material local/AI-Mode ranking shifts.
3. **Optional Wave 3 execution:** When ready to close the remaining empirical gaps, run consumer-app spot checks (R2) and verify Print Junkie / Maza in the newly expanded **GSC Generative AI Performance Report** (clicks/CTR) and **Bing WMT AI Performance Report**.
