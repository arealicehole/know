# X → Facebook auto-post for Kanna Krew — what's actually automatable?

- Task: `t_bbf35a57` (Echo → geraldov21, 2026-12-30)
- Scope: ONE pair only — X `kannakrew` (Postiz integration `cmob0x8sb0005k57rrx7fxk62`, X user id `1135039269846700032`) → Facebook Kanna Krew Page (Postiz integration `cmob0gv6b0001of7x1b68hhjw`, page `777039815968152`). Franky personal X excluded (no matching personal FB Page in Postiz).
- No Postiz config changed. Research only.
- **Design intent only (operator clarification, 2026-12-30):** trigger is Frank manually posting on X as he normally does (native X compose, **not** a Postiz-scheduled post); that same post should appear on **one** Facebook Page. Pairing still **TBD** — Frank to confirm which X handle → which FB Page (likely kannakrew X → Kanna Krew FB, or Franky personal X → a specific page). This report evaluates the kannakrew → Kanna Krew pair as the cleanest confirmed pair; the poller design below works unchanged for Franky personal → any one FB Page, only the X user id / FB integration id change. Exclude replies/retweets unless noted — already reflected in the filter rule.

## Verdict

**GO — build a 15-minute poller: `GET /2/users/1135039269846700032/tweets` → repost via Postiz API to the FB Page.**

Not a Postiz-native feature. Postiz can co-post X+FB in one request, but it does **not** listen to X — anything posted directly on x.com / mobile bypasses it. A true autopilot needs a poller (or filtered stream) in front of Postiz. IFTTT is a workable no-code fallback, Zapier/Make have no clean native X trigger any more.

## Plan (executed)

```json
{
  "objective": "Decide if X->FB for kannakrew can be true autopilot, cheapest reliable way",
  "success_criteria": ["Postiz listening? yes/no", "X API cost/rate-limit/auth for polling", "IFTTT/Zapier/Make FB-Page + media support + price", "GO/NO-GO + one-time vs ongoing steps"],
  "tasks": [
    {"task_id": "T1", "title": "Check for existing X API creds locally", "depends_on": [], "status": "done"},
    {"task_id": "T2", "title": "Postiz native / API behaviour", "depends_on": [], "status": "done"},
    {"task_id": "T3", "title": "X API v2 polling vs filtered stream", "depends_on": [], "status": "done"},
    {"task_id": "T4", "title": "IFTTT/Zapier/Make", "depends_on": [], "status": "done"},
    {"task_id": "T5", "title": "Recommendation + report", "depends_on": ["T1","T2","T3","T4"], "status": "done"}
  ]
}
```

## Summary

- **Postiz native: NO autopilot.** Public API is `POST /public/v1/posts` with `type: now|schedule|draft`, plus `GET /integrations`, `POST /upload`. A single request can carry two `posts[]` entries — one for the X integration, one for the FB integration — so composing *in Postiz* cross-posts cleanly. There is no inbound X listener / timeline watcher; webhooks are outgoing (post lifecycle). So X→FB only happens if the post originated in Postiz.
- **Polling X API v2 is cheap and easy.** `GET /2/users/:id/tweets` is 10,000 req/15 min per-app (900 per-user), and with `since_id` + `max_results=5` an idle poll returns nothing and bills nothing. Pay-per-use since 2026-02-06: post read $0.005, **owned reads $0.001** when the authenticated user is kannakrew itself. Even 20 posts/day ≈ $0.02–$0.10/day ($0.60–$3/mo). Filtered stream is real-time but needs an always-on connection (1 connection, 1,000 rules) — overkill vs polling for one account.
- **No reusable X bearer found.** Searched container-visible `/root/.env`, `/home/ice/know`, `/srv/app-data`, profile/config patterns (`x_api`, `twitter`, `bearer`, `POSTIZ_API_KEY`). Only placeholder examples in old know docs (`your-x…-key`) and Postiz-internal OAuth tokens in the Postiz DB (Echo's check). Host-only files (`~/.hermes/profiles/ops/.env`, `/srv/apps/postiz/.env`) are **not mounted in this container** — a usable `POSTIZ_API_KEY` may exist there; verify before building. Either way, a new X Developer app is needed for the poller.
- **IFTTT: only no-code option that still works.** Ready-made applets exist: X→FB Page for text ("Post your new X tweets to your Facebook Page") and X photos→FB Page, plus FB actions `Create a status message` / `Create a link post` / `Upload a photo from URL`. Polling: Free 1 h, Starter $4.99/mo (15 min), Pro $7.99/mo (5 min). Text and photo need separate applets; video handling is weak (no FB video action in the listed set). Still needs X + FB Page OAuth once.
- **Zapier: NO direct.** Native Twitter integration was removed 31 Aug 2023 (X API policy/pricing). Workaround is Buffer/Hootsuite or Webhooks-by-Zapier + X API key — i.e. you still do the X API work. Pro $19.99/mo (annual) / $29.99 monthly, 750 tasks.
- **Make: NO direct.** Native X app removed in 2025; needs HTTP module + X API key. Core $9/mo annual ($12 monthly) for 10,000 credits, 1-min min interval on paid. Same API work as a custom script, just in the cloud.
- **Exclusions: exclude replies and retweets, include top-level originals and quotes.** Filter on `in_reply_to_user_id` / `referenced_tweets[].type` = `replied_to` or `retweeted`. Quote (`quoted`) posts are original content — include, with the X URL appended if desired.
- **Media: doable, photo-first.** Request `expansions=attachments.media_keys,referenced_tweets.id` + `media.fields=url,preview_image_url,type,variants`. Download `pbs.twimg.com` photo, `POST /public/v1/upload` (multipart), then post to FB with the returned `id`/`path`. Videos: download highest-bitrate MP4 variant, upload with `adjust=true`, poll `media status` until `ready`. Test video once before trusting it — FB video via Postiz upload path is the least-documented leg.

## Recommended setup

### One-time (Frank)

1. Create an X Developer app at `console.x.com` under **kannakrew** (not Franky personal), OAuth 2.0, read permission. Generate a bearer token (app-only) — or do one OAuth 2.0 PKCE user flow if the account turns out protected. Top up $10–20 in pay-per-use credits, set a spending cap / auto-recharge.
2. Confirm a usable Postiz API key: host `~/.hermes/profiles/ops/.env` `POSTIZ_API_KEY`, else Postiz UI → Settings → Developers → Public API → Generate. (Postiz is reachable from container at `172.17.0.1:4007`.)
3. Verify kannakrew is public (app-only bearer can read public timelines; if protected, user token is mandatory).

### Ongoing (Echo / cron)

- Cron every 15 min: `GET /2/users/1135039269846700032/tweets?since_id=<last_seen>&max_results=10&expansions=attachments.media_keys,referenced_tweets.id&tweet.fields=created_at,in_reply_to_user_id,referenced_tweets&media.fields=url,preview_image_url,type,variants`.
- Persist `last_seen_id` + a seen-id set (state file on durable volume, e.g. `/srv/app-data/…/x2fb-state.json` — **not** container scratch). Process oldest-first. Advance `last_seen_id` only after a successful FB post; on failure leave it so the next run retries, with the seen-set preventing a double FB post after a partial failure.
- For each new top-level post: strip/handle as above, download media, upload to Postiz, `POST /public/v1/posts` with `type:"now"`, one `posts[]` entry, `integration.id = cmob0gv6b0001of7x1b68hhjw`, `settings:{__type:"facebook"}`. Postiz create-post limit is 90 req/h — irrelevant at this volume.
- Alert on 401 (token), 402/credit exhaustion, 429 (wait `retry-after`), and FB token expiry (Postiz X token-refresh bug #1328 is a warning that refresh isn't fully hands-off).

### Failure modes

- **Credits run out** → X returns error, no new posts appear on FB. Mitigate: spending cap + low-balance alert.
- **Poll misses a burst** → `max_results=10` with `since_id` catches up next run; a >10-post burst in 15 min would need pagination — handle with `pagination_token` if seen.
- **Postiz FB token expired** → FB post fails, X post already live. Cron should alert, not silently retry forever.
- **Video / multi-photo** → first version: photo-only auto, video/multi-photo → post text + X link as fallback, or hold for manual check. Don't block text autopilot on video perfection.
- **Duplicate on retry** → seen-set + advance-after-success prevents most; a crash between FB post and state write can still double-post once — acceptable, log it.

## Claims

| claim_id | statement | evidence_refs | confidence | status |
|---|---|---|---|---|
| C1 | Postiz is publish/schedule only; no X timeline listener; co-post = two `posts[]` entries in one `POST /posts` | E1, E2 | high | supported |
| C2 | No reusable X API bearer / `x_api` cred found in container-visible config; only Postiz-internal OAuth + placeholder examples | E-local | high | supported |
| C3 | X API pay-per-use: $0.005/post read, $0.001 owned reads; `GET /2/users/:id/tweets` 10,000/15 min per-app | E3, E4 | high | supported |
| C4 | Polling with `since_id` makes idle cost ~$0; 20 posts/day ≈ $0.60–$3/mo | E3, E4 (calc) | medium | supported |
| C5 | Filtered stream = 1 connection, 1,000 rules, 250 posts/sec — real-time but needs daemon | E4 | high | supported |
| C6 | Zapier native Twitter removed 2023-08-31; Make native X removed 2025; both need X API / third-party workaround | E5, E6 | high | supported |
| C7 | IFTTT has X→FB Page applets (text and photo separately), FB Page actions incl. status/link/photo-from-URL; polling 1 h Free / 15 min Starter $4.99 / 5 min Pro $7.99 | E7, E8 | high | supported |
| C8 | Postiz media must be uploaded first (`POST /upload`) then referenced by `id`/`path`; FB settings `__type:"facebook"` | E9, E10 | high | supported |
| C9 | X media via `expansions=attachments.media_keys` + `media.fields=url,preview_image_url,type` | E11 | high | supported |
| C10 | Postiz API create-post rate limit 90/h (self-hosted) | E2 | high | supported |

## Evidence index

| evidence_id | source_label | source_url | provenance | excerpt / support note |
|---|---|---|---|---|
| E1 | Postiz API — Create Post | https://docs.postiz.com/public-api/posts/create | web_extract (Firecrawl) | `type: now/schedule/draft`; `posts[]` per integration; FB `__type: facebook` |
| E2 | Postiz API introduction | https://docs.postiz.com/public-api/introduction | web_extract | Auth = API key header; rate limit "90 requests per hour … only the create post endpoint"; example with one integration per `posts[]` entry |
| E3 | X API pay-per-use / pricing (Hyperresearch summary of X docs) | https://hyperresearch.ai/guides/x-api | web_search | Pay-per-use 2026-02-06; $0.005 post read, $0.010 user read, $0.015 create; owned reads $0.001; dedup within 24 h UTC |
| E4 | X API rate limits (official) | https://docs.x.com/x-api/fundamentals/rate-limits | web_extract | `GET /2/users/:id/tweets` 10,000/15 min per-app, 900 per-user; filtered stream 1 connection / 1,000 rules; 429 + `retry-after` |
| E5 | Zapier Twitter removal | https://help.zapier.com/hc/en-us/articles/43554846358541-App-update-Twitter-integration-removal | web_extract | "On August 31, 2023, Zapier's current Twitter integration will stop working"; use Buffer/Hootsuite |
| E6 | Make X removal 2025 | https://flowpaja.com/guides/make-x-twitter-automation/ (via web_search) | web_search | "Make removed its X (Twitter) app in 2025. How to post … with Buffer … X API costs" |
| E7 | IFTTT FB Pages ↔ X connect page | https://ifttt.ai/connect/facebook_pages/twitter | web_extract | Applets: "Post your new X tweets to your Facebook Page", "… photos to Facebook Page"; FB actions: Create link post / status message / Upload photo from URL; polling speeds by plan |
| E8 | IFTTT plans & pricing | https://ifttt.ai/plans | web_search | Free $0 1,000 credits 1 h; Starter $4.99/mo 15 min; Pro $7.99/mo 5 min |
| E9 | Postiz upload file | https://docs.postiz.com/public-api/uploads/upload-file | web_extract | Multipart upload returns `id`/`path`; `adjust` re-encodes video to H.264 MP4, scales images ≤1080/1920 |
| E10 | Postiz media upload (CLI docs) | https://docs.postiz.com/cli/media-upload | web_extract | "You must upload media files to Postiz before using them in posts" |
| E11 | X expansions | https://docs.x.com/x-api/fundamentals/expansions | web_extract | `attachments.media_keys` → media objects with `url`, `alt_text`; combine with `media.fields=url,preview_image_url,type` |
| E-local | Local cred scan (this run) | — | terminal: python scan of `/home/ice/know`, `/srv/app-data`, `/root/.env` | No real `x_api`/`bearer`/`TWITTER_BEARER` value; only placeholder `X_API_KEY=your-x…-key` in old know docs. `/root/.env` has no X/Postiz key. Host `ops/.env` and `/srv/apps/postiz/.env` not mounted in container. |

## Gaps

- **Postiz FB video path not end-to-end tested** — upload + `__type:facebook` assumed from docs; do a 1-video smoke test before enabling video auto-post.
- **kannakrew public vs protected not verified** — if protected, app-only bearer won't read its timeline; need OAuth 2.0 user token. Check in console before building.
- **Usable Postiz API key not confirmed in container** — host `ops/.env` may already have one; don't regenerate blindly.
- **IFTTT X "new post" trigger scope** — ready-made applets exist, but whether the generic trigger includes replies/retweets wasn't documented in the extracted trigger list; IFTTT would need a reply/retweet filter test, another reason to prefer the poller.
- **Postiz multi-integration single-request confirmation** — docs show one integration per `posts[]` entry and a `posts` array; co-posting two entries in one request is standard Postiz behaviour but not explicitly stated in the extracted pages. Low risk; verify on first co-post test if using Postiz-originated posts.

## Confidence

- **Level:** high for the GO / no-listener / Zapier+Make / IFTTT findings; **medium** for the exact $/month estimate (depends on post volume and dedup behaviour).
- **Rationale:** Postiz/X/IFTTT/Zapier facts are from primary docs; pricing/rate-limit numbers cross-checked across official + secondary sources; local cred absence is a container-visible search, so host-only files remain a gap.

## Recommended next actions

1. **Frank (one-time, ~15 min):** confirm pairing (kannakrew → Kanna Krew FB, or Franky personal → specific page), then create X Developer app under that X handle, grab bearer token, add $10–20 credits + spending cap. Confirm public account.
2. **Echo:** confirm Postiz API key from host `ops/.env`; if missing, generate via Postiz UI.
3. **Build:** small poller (Python, 15-min cron) with state file on durable volume; text + single-photo first, video as text+X-link fallback.
4. **Test:** post one kannakrew X post (text, then photo, then video) and confirm FB Page gets exactly one post each, no duplicates on the next poll.
5. **Don't** enable IFTTT/Zapier/Make — only as a fallback if the poller build slips. Do not touch Franky personal X.
