# KannaKickback 7 — Modern Holiday Event Site Design Brief

**Task:** t_9d1b6f1a · **Date:** 2026-12-01 · **Profile:** geraldov21
**Decision context:** Draft A (citrus/violet) vs Draft B (evergreen/gold) — Frank wants a quick basis to pick.

---

## Objective
Research modern holiday-event/toy-drive website design patterns (color, type, layout, subtle animation vs tacky pastiche) and deliver an opinionated brief with 3 reference sites — tuned for a 21+ charity kickback event (Green Elephant gift-swap + Sojourner Center toy drive, Dec 1–21 2026).

## Draft A vs Draft B (verified from live previews, 2026-12-01)
Both drafts are **byte-identical HTML/CSS content except the palette block**. The structural/layout system is shared.

| | Draft A (citrus/violet) | Draft B (evergreen/gold) |
|---|---|---|
| Base | deep plum `#0d0a14` / `#171126` | deep evergreen `#0a1612` / `#142420` |
| Surface | glass `rgba(255,255,255,0.055)` | same glass, slightly dimmer |
| Text | `#f4f1fa` / muted `#b3a9c7` | `#f6f2ea` / muted `#aebdb0` |
| Accent | neon citrus `#b7f34a` + tangerine `#ff9a3d` + violet `#c084fc` | warm gold `#ffd166` + festive red `#ff5d5d` + frost green `#7fd6a0` |
| Primary button | gradient citrus→`#7ee081`, near-black text | gradient gold→`#ffb347`, near-black text |
| Hero glow | citrus+violet radial gradients | gold+red radial gradients |
| Animation | none extra | `frost-drift` — subtle 2px white/gold/green speckles drifting down, 7s infinite |
| Type | Sora 400–800 display + Inter 400–700 body | identical |

**Reading:** Draft B is "A + evergreen palette + snowfall accent." The two are genuinely the same system with a different accent story.

## What works for this event (21+ charity kickback)
Tension to respect: the page serves **two audiences** — (a) donors/members supporting a children's charity, and (b) adults attending a 21+ cannabis kickback party. The design must not let the party vibe overwhelm the mission, and must not make the mission feel saccharine-corporate.

Strongly supported patterns:
- **Single-page, dark, glass-card layout** — anchor nav, sticky RSVP button, mission → donation → hosts → party → RSVP → community fold. Both drafts already do this well.
- **One loud accent, used sparingly** — the neon citrus (A) or gold (B) must read as a festival mark, not a second theme. Violet/red accents should be secondary and low-opacity.
- **Glass surfaces + radial glows** over flat gradients — both drafts use this successfully; it reads modern/premium without being flashy.
- **Subtle season animation, not overlays** — the `frost-drift` speckles in Draft B are a good taste level; anything heavier (snowflake DOM storms, falling emoji, candy-stripe frames) is pastiche.
- **Mission-first hierarchy** — Sojourner Center story, track record, and donation path should lead. Party/RSVP is a callout, not the hero job. Hero already carries this.

## What to avoid (tacky pastiche)
- ❌ Emoji proliferation (🎄❄️🎁 in the headline, section markers, buttons)
- ❌ Candy-stripe / gingerbread / Santa-lit CSS decorations
- ❌ Full-bleed Christmas photo collage as the hero
- ❌ Cheesy "Merry Christmas" typographic proclamations in display type
- ❌ Heavy snow/confetti DOM animation on every section
- ❌ Clashing Christmas palettes (red+green+gold+silver as four full-saturation colors) — keep one primary festival accent + one secondary
- ❌ Gradient-text vomit on every heading; use it once (logo/hero)

## Recommendation (decision basis)
**Go with Draft A's palette and story, not Draft B's.** Concrete hybrid:

1. Keep A's deep plum base + neon citrus `#b7f34a` primary + violet `#c084fc` secondary. It matches the 21+ party identity and avoids the "corporate Christmas" risk of an all-red/green/gold combo.
2. **Borrow Draft B's subtle snowfall animation** (`frost-drift`, ~7s infinite, ~0.5 opacity, small speckles) — it is a tasteful season cue with no emoji. Add it only to the hero.
3. Add **one gold accent** (`#ffd166`) as a "season/holiday" chip or kicker — small amounts, e.g. the December 1–21 host-window badge — to give the season presence without a full Christmas re-skin.
4. Keep Sora display + Inter body; use gradient-text only on hero/logo; keep glass surfaces.
5. Do NOT migrate to the all-evergreen palette — it reads "seasonal re-theme" more than "modern event site," and it doubles the risk of feeling like a stock holiday template, which is the exact failure mode Frank wants to avoid.

If Frank wants a strict holiday/evergreen/gold option for the board before choosing: Draft B is a legitimate alternative, but it should be treated as "A with a Christmas skin," not a different system. Either is defensible; the hybrid above is the strongest.

## 3 Reference sites
1. **Christmas Is Not Cancelled** (christmasisnotcancelled.com) — modern one-page toy/book drive by Jen Lilley. One loud CTA ("Give a Christmas"), mission headline, gift-drive mechanic, share/give/win loop. Strong "mission-first, participation-second" hierarchy; nothing saccharine, nothing cluttered.
2. **Great Ormond Street Hospital Charity — Stocking Appeal** (via FunRaisin holiday-edition writeup) — playful, illustrated, personal. Donation hangs a personal stocking on a tree; supporters can search/share/download. Lesson: make the donation mechanism feel like a keepsake, not a transaction. Worth borrowing the "personal" framing (e.g. donation = a toy for a specific kid, or a keepsake/thank-you artifact).
3. **BC Children's Hospital Foundation — Festival of Trees** (via FunRaisin writeup) — community/team-building feel. People decorate a tree; donations hang baubles; interactive tree + leaderboard. Lesson: even a 21+ event can borrow the "one gift, many reasons" participation model — e.g. "drop a toy, hang a tag" or a "decorate your host location" micro-moment.

## Claims
- C1 (Drafts A/B share layout/type system; differ only in palette + snowfall): **supported** — verified by direct HTML/CSS diff from live Netlify deployments.
- C2 (Draft B's snowfall animation is subtle, ~2px speckles, 7s, low opacity): **supported** — read from style.css source.
- C3 (Recommended hybrid is: A palette + B snowfall + small gold kicker): **partial** — inference, not live-tested; needs a build/deploy pass to verify visually.
- C4 (Reference sites chosen are directionally apt for a 21+ charity kickback): **partial** — directionally supported by pattern match; no direct 21+ audiences verified.

## Gaps
- No live visual/screenshot render of the drafts (browser tool returned empty output; curl/CSS analysis used instead).
- No repo access (`/workspace/kk6-prod` not present in this container) — only live Netlify output reviewed.
- No screenshot-based AA/contrast audit of the palettes.
- Reference sites 2 and 3 were assessed via article summaries, not by direct site review.

## Confidence
- **Level:** medium
- **Rationale:** Palette/layout facts are verified by direct source diff; the recommendation is a reasoned design call, not a re-tested render. Empirical verification would need a deployed hybrid build.

## Recommended next actions
1. Frank picks Draft A as base, or hybrid A+gold+snowfall.
2. Build the hybrid on `redesign/kk7-modern` branch; deploy as a Netlify preview.
3. Screenshot/contrast-audit the hybrid; confirm snowfall still feels subtle at full-page scale.
4. If Board wants a strict all-season variant, keep Draft B as the fallback.

## Evidence index
- E1: Draft A live preview HTML/CSS — https://6b0faf5611ea35a70decc747--kannakickback.netlify.app
- E2: Draft B live preview HTML/CSS — https://6b0fb0279575e987666a7ba1--kannakickback.netlify.app
- E3: FunRaisin — Three magical holiday appeals (GOSH Stocking Appeal, BC Children's Festival of Trees, Sydney Children's Hospitals Christmas Appeal) — https://www.funraisin.co/blog/sotm-holiday-edition-2026
- E4: Christmas Is Not Cancelled — https://christmasisnotcancelled.com/
- E5: 99designs — Holiday websites — https://99designs.com/inspiration/websites/holiday
- E6: Torchbox — Action for Children Secret Santa — https://torchbox.com/work/action-for-children-secret-santa/
