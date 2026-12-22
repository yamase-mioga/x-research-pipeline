# X Research Pipeline for a Personal AI Agent

A working pipeline that lets a personal AI agent **read and search X (Twitter), and verify what it read** — each job on the route that fits it, with failure modes written down.

Built and run daily by Takumi, an indie builder in Japan, inside the personal AI agent he uses every day.

Builder on X: [@yamase_mioga](https://x.com/yamase_mioga) — proof post (pinned): https://x.com/yamase_mioga/status/2129874208528478393

## What it does

Input: an X status URL, a search query, or a question about what people are saying on X.
Output: the full text of the post and its author thread, with quoted posts and other people's replies kept separate, plus photos when the substance is in the images — or a dated list of matching posts for search and patrol.

| Job | Route |
|---|---|
| Single post, quick check | FxTwitter detail / x_thread `--mode post` (~0.7s, measured) |
| Whole thread, recursive quotes, replies split | x_thread (default thread mode) |
| Long-form notes / X Articles | x_thread thread mode |
| Photos in a post | x_thread `--media` |
| Videos / GIFs in a post | yt-dlp, verified with ffprobe (duration must read back) |
| Patrol of followed accounts | FxTwitter statuses, cross-covered by a public-list route |
| Exact search (operators: `from:` / `since:` / `min_faves:`) | Operator-search route, read-only and rate-budgeted |
| Discovery by meaning ("what are people saying about…") | **Grok Build CLI `x_search` — the missing leg (see below)** |

## Verified, not promised

Measured on 2026-11-27, in the real environment:

- Single post fetch in about 0.7 seconds
- Recursive quote chains followed 5 levels deep
- An author's self-thread fully reconstructed in order
- A public video post downloaded as mp4 and verified with ffprobe (duration readable)
- Failure modes are written down, not hidden: sensitive-flagged posts fall back to the FxTwitter route, thread fetches take 20–30s, and one-off direct-network mode is deliberately not used

Measured since, in daily operation:

- Public-list patrol route, 2026-12-16 → 12-22: **25 of 27 runs succeeded**; the two failures were both on 12-18. No 429/403 responses; the rate budget was never hit.
- Route separation formalized on 2026-12-15/16: exact search, patrol, and deep reading each have one primary route, with named fallbacks. A blocked or silent route is reported as such, never as absence.
- Known rough edges, measured: requested result counts are approximate (the route can return more than asked, so results are trimmed locally).

## In daily use

This pipeline is not a demo. It runs every day as the reading layer of a personal agent:

- A daily patrol of followed accounts on X, cross-covered by the public-list route when the primary route is down
- Source verification for a curated idea scrapbook (**168 items ledgered** as of 2026-12-22; every investigated item is checked against its original post and official pages through this pipeline)

## The missing leg — why Grok for Builders

Exact search is solved: operator search finds posts when I know the words, the account, or the date. What the pipeline still cannot do is **discover by meaning** — start from a topic or a reaction ("what are people saying about this launch?") and get back dated, real posts with accounts and direct URLs.

That leg is built and documented — a `grok_x_search` skill on Grok Build CLI — but shelved: in the free Grok session, `x_search` was not provided (measured 2026-11-20).

With Ultra, that leg runs as the discovery layer, and everything it finds flows into the reading routes above for full verification. The comparison I want to publish is exact search vs. semantic discovery on the same questions: what each finds, what each misses, and what it costs.

## Limits

- Read-only by design. The pipeline never posts, replies, likes, reposts or follows.
- Search and list routes are read-only by whitelist: search, user posts, and public lists only. Writes are not part of the pipeline.
- Requests are serialized and rate-budgeted; on 429/403 the route stops instead of retrying harder.
- Unofficial routes are used for reading; when a route is blocked or silent, the pipeline switches routes and says why, instead of presenting absence as a fact.
- Replies shown are a floor (what the public page exposes without a login), not a total.

## Build log

- **2026-12-22 — Build log #1.** Added a public-list route to the patrol (25/27 runs, Dec 16–22) and formalized route separation: exact search / patrol / deep reading. Broke: two list failures on Dec 18; result counts are approximate.
- **2026-12-07 — Proof post and application.** Public repo, proof post, Grok for Builders application submitted.

## Give back

- A short build log on X as the pipeline changes: what was built, which route ran, and one thing that broke (started 2026-12-22, before any decision)
- This page kept updated, with limits and failures included
- If accepted: a usage report after the first month — what `x_search` returned, where it failed, and the exact-vs-semantic comparison
