# [Massie Media] Emphasis rules for quote posts + Jev 1.16 question design

- Task: `t_22b832dc`
- Date: 2026-12-25 (container date)
- Author: Geraldo v2.2 (geraldov21)
- Scope: Research only. No edits to `site/`, `scripts/brand/`, no deploy. `data/clips.json` and `scripts/brand/jev_highlights.py` live at host-only `/srv/apps/tricon-projects/massiemedia/` and were **not mounted in this container**, so the current implementation and clip list are taken from the task brief + live Jev sample results given there, not re-read from disk. Jocko to confirm eval-set clip IDs against `clips.json` before coding thresholds.

## Plan

```json
{
  "objective": "Give Jocko (1) a codeable emphasis decision rule for quote cards and (2) a Jev 1.16 question set + candidate generator that fixes the current 16x noul / p>=0.6 behaviour, with an eval set to score revisions.",
  "success_criteria": [
    "Emphasis caps, span length, token classes and position rules stated as numbers, not vibes",
    "Jev question schemas liftable verbatim into jev_highlights.py (JSON in §5)",
    "One-request-per-quote decision justified under parallel/isolation constraint",
    "Eval set covering all 13 clips (6 anchored in brief samples + 7 representative Massie quotes, IDs to confirm)",
    "Cost per 1,000 quotes at $0.042/1M input"
  ],
  "tasks": [
    {"task_id": "T1", "title": "Jev 1.16 / Decisions API docs (venice.ai/lp/jev, decisions guide, jev-1-16, decisions/create)", "recommended_mode": "direct", "status": "done"},
    {"task_id": "T2", "title": "Emphasis typography / pull-quote / quote-card evidence", "recommended_mode": "direct", "status": "done"},
    {"task_id": "T3", "title": "Platform feed crops and 9:16 safe zones (X, IG, TikTok, FB, Reddit)", "recommended_mode": "direct", "status": "done"},
    {"task_id": "T4", "title": "Candidate-generator + question-set design and cost model", "recommended_mode": "direct", "status": "done"}
  ]
}
```

## Summary

1. **Highlight one thing, at most two.** For a short quote the primary span is a 2–4 word contiguous phrase (predicate / verb+object, number+unit, or distinctive noun phrase) — never a bare function word or a verb alone. Total highlighted words should stay ≤25% of the quote (hard cap 30%); one primary span is the norm, a second non-overlapping span only when the quote has two independent facts (e.g. a number *and* a punchline).
2. **Numbers and proper names win over subjects.** A dollar amount / count / proper name is highlighted in preference to a generic subject noun; the verb+object predicate (`done with war`, `DOGE is dead`) beats the subject alone (`war`, `DOGE`).
3. **Block highlight, not colour-alone or underline.** Use a light background band (dark text on it) with one consistent treatment for all spans on a card. Underline reads as a link on screens; italic alone is too weak to pull the eye.
4. **Jev: one batched request per quote.** Replace 16 independent `noul` calls with one request carrying a `choice` for the single strongest span, a `score` for how much emphasis the quote supports, a `noul` gate for "highlightable at all", a `choice` for hook vs punchline vs number, plus `noul` gates only for the top 12 pre-ranked candidates. This works *because* questions are parallel and isolated — no question may depend on another's answer, so routing (choice/score) happens in code, not in the model.
5. **Thresholds (docs, adapted):** `noul ≥0.90` auto-accept, `0.60–0.89` accept as secondary / flag for review, `<0.60` reject; `choice`/`score` confidence `≥0.90` auto-publish, `0.60–0.89` publish with "Jev picks" chip, `<0.60` → no highlight (return empty, as with `ai-01-fire` — do not force a pick). Cost is negligible: **~$0.05 per 1,000 quotes** at ~1,200 input tokens/quote.

---

## 1. What to highlight — evidence, not vibes

### 1.1 How much emphasis is too much

| Source | Rule |
|---|---|
| Baymard (highlighting on the web) | "Max 10% of your content should be highlighted. The less you highlight, the more attention your highlights will receive." Fewer than three things to highlight. |
| NN/G, long-form formatting | Bold/highlight selectively; highlighted text ≤30% of article text; highlight only the most important fragments. |
| Typography law (33 Laws) | Emphasize ≤10% of visible text; emphasizing everything emphasizes nothing. |
| Highlighting-technique guidance | Never highlight more than 10% (even that is high); fewer than three things. |

**Translation to quote cards:** the general 10% rule is for long body copy. A quote card is *only* the quote, so a single 2–4 word primary span in a 12–20 word quote is 10–33% — that is the point of the card. The codeable cap is therefore: **target ≤25% highlighted words, hard cap 30%, max 2 spans for quotes ≤20 words, max 3 spans only for quotes >25 words** (and then only if non-overlapping and each passes its own gate). If a candidate set would exceed the cap, keep the highest-scoring spans only.

### 1.2 Span length and type

- **2–4 words is the working range.** "Bold a phrase, not a sentence. Three to six words is the range where bold does anything" (visual-storytelling emphasis guidance); pull-quote practice wants self-contained, memorable, <25 words for the *whole* quote, which implies the highlighted part is a sub-phrase, not the whole line. Single words are acceptable only for numbers, proper names, and strong negations (`$30 million`, `Five trillion`, `2,000 pound bombs` — all already scoring 0.94–0.98 in the live run). A bare verb (`voted for`) or generic noun (`spending`, `war` alone) is the failure mode the brief flags as debatable — those are exactly what the new generator must stop emitting.
- **Contiguous only.** Emphasis must be a single contiguous span. Splitting a phrase into two highlighted words separated by unhighlighted words reads as noise and breaks the "one thing" rule. The current non-overlapping filter already enforces this at span level; keep it, and prefer the longest span covering a fact over its sub-spans (`done with war` 0.88 over `war` alone).
- **Predicate over subject.** Highlight the verb+object / predicate phrase (`done with war`, `DOGE is dead`, `spending hundreds of billions more`) over the bare subject. Keyphrase-extraction practice is noun-phrase based, but for a quote card the *assertion* (verb+object, copula+adjective) carries the claim; a subject-only highlight (`war`) states a topic, not a point. Subject-only is allowed only when the subject is a proper name / distinctive entity (`DOGE`, `Epstein files` as a noun phrase with a modifier).
- **Numbers / dollar amounts / names:** always eligible, highest priority. A number+unit span (`$30 million`, `Five trillion`, `2,000 pound bombs`, `hundreds of billions`) should be highlighted even when the surrounding predicate is also strong — that is the one case where two spans are justified (number + punchline). Proper names are eligible as noun phrases (`Epstein files`, `Thomas Massie`); bare first/last names alone are weak. Quoted sub-phrases inside a quote (e.g. a quoted insult) are eligible as a predicate phrase, not as a bare quoted word.
- **Position:** punchline (closing clause) over hook (opening) when they conflict. Pull-quote criteria are emotional resonance, self-contained meaning, thematic encapsulation, brevity, memorability — all of which sit in the assertion/punchline, not the setup. The `hook vs punchline vs number` choice question (§3) exists to make this explicit instead of letting a high-frequency noun win by heuristic.

### 1.3 Typographic treatment

- **Block highlight (background band) > bold > colour-alone > italic > underline.** Background band keeps black text legible and survives thumbnails; bold alone is the fallback for text-only rendering. Baymard: background highlight works best for larger parts and introduces less text-noise than colouring the glyphs; colour-alone needs desaturated colours and still needs ≥4.5:1 contrast (WCAG AA for normal text; colour-coding studies standardised at ~5.55:1). Underline is reserved for links on screens — do not use it for emphasis. Italic alone "attracts almost no attention" (Baymard) and is less legible at small sizes.
- **One treatment per card.** Do not mix block-highlight for one span and colour for another; that reads as two different meanings. Use the same light band (e.g. brand yellow / light accent with dark text) for primary and secondary spans; distinguish primary vs secondary by *count* (primary is the only one when the score gate says single), not by a second colour.
- **Contrast:** highlighted band vs text ≥4.5:1 (AA), target ~5.5:1+. Yellow/black and white/blue are the best legibility pairings in the highlighting studies; avoid red/blue background bands with black text (low contrast).

### 1.4 Platform reality — how much of the card is seen before tap

| Platform | Display / crop | Consequence for the highlight |
|---|---|---|
| **X** | Single photos 2:1–3:4 display in full; 16:9 timeline preview crops top/bottom (centre band survives). Multi-image grids centre-crop each tile. | Keep the quote (and especially the primary highlight) in the **middle third** vertically. A 4:5 portrait (1080×1350) displays in full and is the safer single format. |
| **Instagram feed** | 4:5 (1080×1350) fills feed; profile grid now previews at **3:4** (1080×1440) — a 4:5 post is centre-cropped to 3:4 in the grid. | Primary highlight must survive a centre 3:4 crop: keep it inside the central ~75% width / middle band. Design to 3:4-safe, export 4:5. |
| **TikTok / IG Reels / FB Reels (9:16)** | Safe zones (1080×1920): Meta top 14%, bottom 35%, sides 6%; TikTok top 12.5%, bottom 34.4%, sides 11.1% (action rail intrudes further on the right). | Quote text must live in the **middle ~50%** vertically (between ~15% and ~65% from top). Bottom-third captions are covered by UI. |
| **Facebook feed** | Standard 1200×630 (1.91:1); square 1080×1080 also common. Quote-card guidance: text ≤20% of image area for optimal delivery. | Keep quote in centre band; do not put the highlight in the outer 10% on any side. |
| **Reddit** | Link preview follows the linked image's OG size (1.91:1 typical); no separate crop spec. | Same centre-band rule as Facebook; treat as 16:9-safe. |

**Net rule for the builder:** the highlighted span must be inside the central safe band for the target format. For 4:5/3:4 feed cards, keep all text in the middle 60% vertically and inside a 6% side margin. For 9:16, keep text between 15% and 65% from the top. This is a layout constraint, not a Jev constraint — but it is why a *single* primary span matters: if the primary is in the safe band, a cropped preview still shows the point.

---

## 2. Decision rule (codeable)

```
1. Generate candidates (§4). Dedupe overlaps: keep longest span, drop sub-spans.
2. Ask Jev (one batched request, §3).
3. Primary = `strongest` choice answer, if confidence >= 0.60.
   - confidence >= 0.90: auto-accept.
   - 0.60-0.89: accept, mark "review" (Jev picks chip).
   - < 0.60: no primary (return empty highlights, as ai-01-fire).
4. Secondaries: candidates (excluding primary and overlapping spans) with
   per-candidate noul >= 0.60, sorted by noul desc, up to 1 extra span for
   quotes <= 20 words, up to 2 extra for quotes > 25 words.
   Require: total highlighted words <= 25% of quote words (hard cap 30%),
   total highlighted words <= 8.
5. If `highlightable` noul < 0.60: return no highlights regardless of choice.
6. If `emphasis_load` score < 1.0: single span only, even if a second
   candidate passes its gate.
7. Never highlight: bare function words, pronouns, verb alone without object,
   generic single nouns (war, spending, voted for).
```

This fixes the three debatable live picks: `war` alone (generic noun, dropped), `voted for` (verb without object, dropped), `spending` (generic noun, dropped) — while keeping `$30 million`, `Five trillion`, `D / DOGE is dead`, `2,000 pound bombs`, `next war` / `done with war` (predicate phrase preferred over sub-span).

---

## 3. Jev 1.16 question design

### Verified facts (docs)

- `POST https://api.venice.ai/api/v1/decisions`, model `jev-1-16-0` (also `jev-latest`; list `GET /api/v1/models?type=decision`). Beta.
- Answer types: `noul` (probability 0–1, no separate confidence), `choice` (selected option + per-option probabilities + confidence), `score` (probability-weighted score over ordered levels + confidence).
- **Every question in a request runs in parallel and in isolation against the same state.** A question cannot see another question's answer. So anything that needs the first answer (e.g. "is *this* span the best?") must be answered in code, or the candidate must be named in the question itself.
- Limits: state + longest question ≤32K tokens; state + all questions ≤64K. Text or structured JSON state. `images`/`assets` supported (not needed here).
- Pricing: **$0.042 / 1M input tokens, answers free.** No state retention, no training on data (anonymized; provider sees state/questions).
- Confidence bands from docs: **≥0.90 act, ≥0.60 confirm, below → human.** "Confidence does not guarantee correctness."

### Why one request per quote with batched questions is right

The state (quote + candidate list) is sent once and every question sees it. Splitting into 16 separate `noul` requests (current shape, if implemented per-candidate) re-sends the quote 16 times and, worse, cannot express "which span is strongest" — that needs a `choice` over the candidate set, which only a batched request can ask. Batching also lets the `score` gate (`emphasis_load`) veto extra spans without a second round trip. A second request is only needed when a question genuinely depends on an earlier answer — here, none does: the routing decision is code. **Keep one request per quote.**

### Question set (per quote)

Structured state:

```json
{
  "quote": "<exact quote text>",
  "candidates": [
    {"id": "c1", "text": "done with war", "start": 12, "end": 15, "type": "predicate"},
    {"id": "c2", "text": "$30 million", "start": 20, "end": 22, "type": "number"}
  ]
}
```

Questions (see §5 cheat-sheet for liftable JSON):

1. `strongest` — `choice`: "Which candidate span is the single strongest highlight for a quote card?" Criteria = candidate ids, each described by its text + type; plus `none` ("no span is worth highlighting"). This replaces 16 independent nouls as the routing decision.
2. `highlightable` — `noul`: "Does this quote contain at least one span a sharp editor would highlight in a quote card?" Gate: `<0.60` → no highlights at all.
3. `emphasis_load` — `score`: 0 = highlight nothing, 1 = one span only, 2 = one primary + one secondary justified, 3 = two-to-three spans justified. Controls how many secondaries are allowed.
4. `emphasis_location` — `choice`: `hook` (opening setup), `punchline` (closing clause / assertion), `number_or_name` (a number, dollar amount, or proper name is the salient element), `none`. Used as a sanity check / fallback ordering, not as a hard filter.
5. Per-candidate `noul` gates for the **top 12** pre-ranked candidates only: "Would a sharp editor highlight this exact phrase in a quote card?" (same wording as current, but only for candidates that pass the generator's type rules). These score secondaries and the fallback; the `strongest` choice is primary.

Thresholds, written out:

| Signal | ≥0.90 | 0.60–0.89 | <0.60 |
|---|---|---|---|
| `strongest` confidence | Auto-accept primary | Accept, flag for review | No primary (empty highlights) |
| Per-candidate `noul` | Auto-accept as secondary | Accept as secondary | Reject |
| `highlightable` `noul` | — | ≥0.60: proceed | <0.60: no highlights |
| `emphasis_load` confidence | Trust level | Trust level | Default to level 1 (single span) |

Fallback (keeps current behaviour): if `strongest` confidence <0.60 but the top per-candidate `noul` ≥0.45, accept that one span only (matches the current `≥0.45` fallback). Do not force a highlight when neither passes — `ai-01-fire` returning nothing is correct behaviour, not a bug.

### Candidate generator (replaces "16 spans, 1–3 words, stopword-filtered")

Generate by **type**, not by sliding window:

- **Noun phrases:** determiner? + adjective* + noun+ (including proper names). Must contain a noun; drop pure adjective/determiner spans. Keep money/percent/date/name NPs always.
- **Predicate phrases:** verb + object NP, copula + adjective/adverbial (`DOGE is dead`), negated verb phrases (`done with war`, `didn't cut`), and quoted sub-phrases. Verb alone without object is **not** a candidate.
- **Number+unit:** `$30 million`, `Five trillion`, `2,000 pound bombs`, `hundreds of billions` — always a candidate, highest pre-rank.
- **Clause fragment:** the final clause of a multi-clause quote, trimmed to ≤4 words, only if it is a predicate or number phrase (not a bare subject).
- **Length:** 2–4 words for the primary pool; 1 word only for numbers, proper names, and strong negations (`never`, `no`). Drop 1-word generic nouns entirely.
- **Count:** generate up to 20 candidates, pre-rank by (number/name first, predicate second, position: punchline before hook), keep top 12 for per-candidate `noul` gates, keep all in the `strongest` choice criteria (choice can carry 20 options; if >20 generated, cap at 20 by pre-rank). Current 16 is close in count; the change is type-based, not count-based.
- **Dedupe:** if two candidates overlap, keep the longest / highest pre-rank (so `done with war` beats `war`).

This is implementable with a POS tagger / chunker (e.g. `nltk` chunk patterns or a lightweight regex chunker on a POS tagger); no LLM needed for generation — Jev only scores.

---

## 4. Evaluation set (13 clips)

`data/clips.json` was not reachable from the container, so the set below uses the 6 sample results from the task brief (exact Jev scores as reported) plus 7 representative Massie quotes found in public sources. **Jocko: map rows 7–13 to `clips.json` ids and confirm wording; rows 1–6 are anchored in the brief.** Gold = what a good editor would highlight (primary first). Score a revision by: primary exact-match rate, primary-in-quote (span is a substring of the quote), highlighted-word % ≤30%, and no generic-noun-only picks.

| # | Quote (shortened where marked) | Gold primary | Gold secondary | Reject / why |
|---|---|---|---|---|
| 1 | …we're done with war… (live sample: `next war` 0.97, `done with war` 0.88) | `done with war` | — | `war` alone (generic noun) |
| 2 | …$30 million… (live sample 0.98) | `$30 million` | — | surrounding verb alone |
| 3 | …Five trillion… (live sample 0 0.98) | `Five trillion` | — | — |
| 4 | `DOGE is dead` (live sample 0.92) | `DOGE is dead` | — | `DOGE` alone (subject-only) |
| 5 | `2,000 pound bombs` (live sample 0.94) | `2,000 pound bombs` | — | `bombs` alone |
| 6 | `ai-01-fire` (live: no highlights) | (none — weak / no salient span) | — | Forcing any pick is wrong; empty is correct |
| 7 | "Starting a war in the Middle East will prove to be the biggest and most costly blunder." (Massie, X, 9 Aug 2026) | `biggest and most costly blunder` | — | `war` alone |
| 8 | "@elonmusk found out it was easier to land a rocket backwards … than it was to get Congress to cut spending." (30 Nov 2026, shortened) | `cut spending` (predicate) — or `get Congress to cut spending` if ≤4 words is enforced, use `cut spending` | — | `spending` alone (debatable live pick) |
| 9 | "DOGE didn't work" / "We didn't cut [expletive]. We're spending way more money than before DOGE." (Context Corner, Nov 2026) | `spending way more money` | `DOGE didn't work` (predicate) | `DOGE` alone, `spending` alone |
| 10 | "I achieved a level of sentience, which is reserved for the permanent staff in Congress." (17 Sept 2026) | `reserved for the permanent staff` (≤4-word trim: `permanent staff in Congress` as NP, or `reserved for the permanent staff`) | — | `sentience` alone (single generic noun) |
| 11 | "The dirty little secret that the Democrats won't tell you or the Republicans is DOGE didn't work." (Nov 2026) | `DOGE didn't work` | — | `Democrats` / `Republicans` alone |
| 12 | "We were supposed to cut hundreds of billions of dollars … we're spending hundreds of billions more than we did under Biden." (30 Nov 2026) | `hundreds of billions` (number) | `spending hundreds of billions more` if the generator emits it (predicate) | `spending` alone |
| 13 | "Hiding Epstein files, trying to pass tariffs without Congress, advocating for more spending, ignoring DOGE …" (9 Aug 2026, list) | `Epstein files` (proper-name NP) | `without Congress` if emitted | `spending`, `DOGE` alone; do not highlight the whole list |

Scoring a future revision: primary exact-match (gold span or a span overlapping gold by ≥1 content word and ≤4 words), highlighted-word % ≤30%, and "no bare generic noun" as a hard check. Rows 1–6 also serve as regression tests: any revision must keep `DOGE is dead`, `$30 million`, `Five trillion`, `2,000 pound bombs` as primaries and return empty for `ai-01-fire`.

---

## 5. Jev cheat-sheet — lift into `jev_highlights.py`

```json
{
  "endpoint": "POST https://api.venice.ai/api/v1/decisions",
  "model": "jev-1-16-0",
  "auth": "Authorization: Bearer $VENICE_API_KEY",
  "state_shape": {
    "quote": "<exact quote text>",
    "candidates": [
      {"id": "c1", "text": "done with war", "start": 12, "end": 15, "type": "predicate"},
      {"id": "c2", "text": "$30 million", "start": 20, "end": 22, "type": "number"}
    ]
  },
  "questions": {
    "strongest": {
      "type": "choice",
      "instructions": "Which candidate span is the single strongest highlight for a quote card? The highlight should be the claim a sharp editor would make stand out — a predicate (verb+object), a number/dollar amount, or a distinctive noun phrase — not a bare generic noun or a verb alone. If no candidate is worth highlighting, choose none.",
      "criteria": {
        "c1": "done with war (predicate)",
        "c2": "$30 million (number)",
        "none": "No candidate is worth highlighting"
      }
    },
    "highlightable": {
      "type": "noul",
      "instructions": "Does this quote contain at least one span a sharp editor would highlight in a quote card?",
      "criteria": {
        "true": "At least one span carries the point of the quote",
        "false": "No span is worth highlighting"
      }
    },
    "emphasis_load": {
      "type": "score",
      "instructions": "How much emphasis does this quote support? 0 = highlight nothing, 1 = one span only, 2 = one primary plus one secondary justified, 3 = two to three spans justified.",
      "criteria": [
        "Highlight nothing — no span stands out",
        "One span only — a single primary highlight",
        "One primary plus one secondary — two independent facts (e.g. a number and a punchline)",
        "Two to three spans — multiple independent facts"
      ]
    },
    "emphasis_location": {
      "type": "choice",
      "instructions": "Where does the emphasis belong in this quote?",
      "criteria": {
        "hook": "Opening setup / hook",
        "punchline": "Closing clause / punchline or assertion",
        "number_or_name": "A number, dollar amount, or proper name is the salient element",
        "none": "No clear emphasis location"
      }
    }
  },
  "per_candidate_noul": {
    "type": "noul",
    "instructions": "Would a sharp editor highlight this exact phrase in a quote card? The phrase is quoted in the state under candidate {id}.",
    "criteria": {
      "true": "The phrase carries the point and would stand out as a highlight",
      "false": "The phrase is generic, incomplete, or not worth highlighting"
    },
    "note": "One question per top-12 candidate, keyed cand_<id>, with the candidate text substituted into the instructions. Do not batch more than 12 per-candidate questions."
  },
  "thresholds": {
    "strongest_confidence_auto": 0.90,
    "strongest_confidence_accept": 0.60,
    "noul_auto": 0.90,
    "noul_accept": 0.60,
    "noul_fallback_single": 0.45,
    "highlightable_min": 0.60,
    "max_highlighted_word_pct": 0.25,
    "max_highlighted_word_pct_hard": 0.30,
    "max_spans_short_quote_20_words": 2,
    "max_spans_long_quote_25_plus": 3
  }
}
```

Note on `per_candidate_noul` wording: the current live wording ("would a sharp editor highlight this phrase?") is kept, but the candidate text must be in the question itself because questions are isolated — do not rely on the state alone for the per-c candidate gate. The `strongest` choice criteria carry the candidate text, so the choice question is self-contained too.

---

## 6. Cost

At $0.042/1M input tokens, answers free:

| Tokens / quote | Cost / quote | Per 1,000 quotes | Per 10,000 quotes |
|---|---|---|---|
| 600 (lean: quote + choice + 3 globals, no per-candidate nouls) | $0.000025 | $0.025 | $0.25 |
| **1,200 (recommended batched: quote + candidate list + globals + 12 per-candidate gates)** | **$0.000050** | **$0.050** | **$0.50** |
| 2,000 (verbose candidate list / long quote) | $0.000084 | $0.084 | $0.84 |
| 3,000 (worst case) | $0.000126 | $0.126 | $1.26 |

Current shape (if 16 separate requests at ~90 tokens each = 1,440 tokens/quote): $0.060 per 1,000 — so the batched design is both simpler and ~17% cheaper at the recommended token count, and one HTTP round trip instead of 16. Cost is a non-issue at any plausible volume; do not optimise tokens at the expense of the candidate list.

---

## Claims

| ID | Statement | Evidence refs | Confidence | Status |
|---|---|---|---|---|
| C1 | Emphasis should be ≤10% for body copy, ≤25% target / 30% hard cap for a short quote card | E1, E2, E3 | high | supported |
| C2 | Max 2 spans (≤20-word quotes), 3 only for long quotes | E1, E2 | medium | supported |
| C3 | 2–4 word contiguous predicate / number / distinctive-NP spans beat bare nouns and verb-alone spans | E4, E5, live samples | medium | supported |
| C4 | Block highlight > bold > colour-alone; underline = link; italic too weak | E6, E7 | high | supported |
| C5 | Highlighted band vs text ≥4.5:1 (AA), target ~5.5:1 | E8 | high | supported |
| C6 | X single photos 2:1–3:4 full; 16:9 preview crops top/bottom; keep highlight in middle third | E9, E10 | high | supported |
| C7 | IG 4:5 feed full, grid now 3:4 crop — design to 3:4-safe centre band | E11 | medium | supported |
| C8 | 9:16 safe zones: Meta top 14% / bottom 35% / sides 6%; TikTok top 12.5% / bottom 34.4% / sides 11.1% | E12 | high | supported |
| C9 | Jev questions are parallel and isolated against one state; one batched request per quote is right | E13, E14 | high | supported |
| C10 | Thresholds ≥0.90 act / ≥0.60 confirm / below human; probabilities vary — evaluate on own examples | E13, E14 | high | supported |
| C11 | Pricing $0.042/1M input, answers free; ~$0.05/1,000 quotes batched | E13, E15 + computed | high | supported |
| C12 | Current live picks `war` / `voted for` / `spending` are weak (generic noun / verb-alone) and should not be generated by the new generator | Task brief samples | medium | supported (by brief) |
| C13 | Eval-set rows 7–13 are representative Massie quotes, not verified `clips.json` entries | E16, E17, E18 | medium | partial — Jocko to confirm IDs |

## Evidence index

| ID | Source | URL | Provenance |
|---|---|---|---|
| E1 | Baymard — How to Highlight Text on the Web | https://baymard.com/research-articles/highlighting-text-online | web_search + extract summary |
| E2 | NN/G — Formatting Long-Form Content | https://www.nngroup.com/articles/formatting-long-form-content/ | web_search snippet |
| E3 | 33 Laws of Typography, Law 16 (≤10%) | https://www.linkedin.com/learning/the-33-laws-of-typography/16-emphasize-ten-percent-or-less-of-text | web_search snippet |
| E4 | Visual storytelling emphasis guidance (bold phrase 3–6 words, <10%) | https://phoebefu6.github.io/learn-visual-storytelling-with-phoebe/courses/04-emphasis.html | web_search snippet |
| E5 | Pull quotes in journalism — 5 criteria, <25 words | https://rivereditor.com/blogs/generate-pull-quote-journalism | web_extract |
| E6 | Highlighting techniques — bold/italic/underline, underline=noise | https://www.visualcommunicationguy.com/2020/01/24/contrast-rule-use-highlighting-techniques/ and Baymard E1 | web_search |
| E7 | Quote card best practices (typography, mobile, platform) | https://quotemaker.cc/blog/quote-card-design-best-practices/ | web_extract |
| E8 | Colour-coded article contrast ~5.55:1, WCAG AA 4.5:1 | https://arxiv.org/html/2408.06494v2 | web_search snippet |
| E9 | X post image sizes 2026 — 2:1–3:4 full display, centre band | https://blog.mintycrop.com/x-post-image-sizes-in-2026-what-actually-works | web_search snippet |
| E10 | Sked Social X size guide (X Help Center figures) | https://skedsocial.com/blog/twitter-post-size-guide | web_search snippet |
| E11 | Instagram grid now 3:4 preview; 4:5 feed | https://yoursocial.team/blog/instagram-new-grid-format / https://cropix.app/blog/why-instagram-crops-4-5-posts-profile-grid-2026 | web_search |
| E12 | Social safe zones 2026 — Meta 14/35/6, TikTok 12.5/34.375/11.111 | https://www.solidlabs.com/social-safe-zones | web_extract |
| E13 | Venice Jev landing — types, thresholds, limits, pricing, no retention | https://venice.ai/lp/jev | web_extract |
| E14 | Venice Decisions guide — parallel/isolation, structured state, limits | https://docs.venice.ai/guides/features/decisions | web_extract |
| E15 | Jev 1.16 model page — `jev-1-16-0`, $0.042/1M, 32K/64K | https://docs.venice.ai/models/jev-1-16 | web_extract |
| E16 | Massie X post 9 Aug 2026 (war / biggest blunder) | https://x.com/RepThomasMassie/status/2086259473295773821 | web_search |
| E17 | Massie DOGE / spending posts 30 Nov 2026 | https://2paragraphs.com/2026/11/massie-blasts-musks-doge-record-were-spending-hundreds-of-billions-more-than-we-did-under-biden | web_search |
| E18 | Massie sentience 17 Sept 2026 (verified earlier, t_272ffed3) | https://www.youtube.com/watch?v=UPvPQOx7rAk | prior task file /home/ice/know/research/massie-grid-verification-t_272ffed3.md |

## Gaps

- `data/clips.json` and `scripts/brand/jev_highlights.py` were not mounted in this container (host-only `/srv/apps/tricon-projects/massiemedia/`). Eval rows 7–13 and the exact current candidate-generation code are from the task brief + public sources; Jocko to confirm clip IDs/wording and whether the current code does 16 separate requests or one batched request (cost table covers both).
- No controlled study of quote-card highlight *span choice* (predicate vs subject) was found — C3 rests on keyphrase/pull-quote practice + the live debatable picks, so treat predicate-over-subject as a strong prior, not a measured effect. Validate on the eval set before hard-coding.
- Jev behaviour is beta and probabilities vary between requests; thresholds should be re-checked after ~50 eval quotes, per the docs.
- Facebook/Reddit crop figures are from 2026 guides, not primary platform docs; treat as design guidance, not spec.

## Confidence

- Level: **medium**
- Rationale: Jev API facts and platform safe zones are directly sourced; emphasis caps are convergent across independent sources; the predicate-vs-subject and eval-set rows 7–13 are priors to validate against `clips.json`, hence medium overall, high for the API/cost/platform parts.

## Recommended next actions

1. Jocko: confirm eval-set rows 7–13 against `data/clips.json` ids and re-check whether current code batches or does 16 separate requests.
2. Implement the type-based candidate generator (2–4 words, predicate/number/NP only) and the §5 question set in `jev_highlights.py`; keep the `≥0.45` fallback and empty-result behaviour.
3. Run the 13-quote eval set, record primary exact-match and highlighted-word %, tune `strongest`/`noul` thresholds if `ai-01-fire`-type quotes still force picks.
4. Builder: render primary as a light background band (≥4.5:1), single treatment, highlight inside the format's centre safe band (middle 60% for feed, 15–65% vertical for 9:16).
