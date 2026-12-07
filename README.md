# X Research Pipeline for a Personal AI Agent

A working pipeline that lets a personal AI agent **read X (Twitter) without a login, an API key, or a browser** — and verify what it read.

Built and run daily by Takumi, an indie builder in Japan, inside the personal AI agent he uses every day.

Builder on X: [@yamase_mioga](https://x.com/yamase_mioga) — proof post (pinned): https://x.com/yamase_mioga/status/2129874208528478393

## What it does

Input: an X status URL, or a question about what people are saying on X.
Output: the full text of the post and its author thread, with quoted posts and other people's replies kept separate, plus photos when the substance is in the images.

| Job | Route |
|---|---|
| Single post, quick check | FxTwitter detail / x_thread `--mode post` (~0.7s, measured) |
| Whole thread, recursive quotes, replies split | x_thread (default thread mode) |
| Long-form notes / X Articles | x_thread thread mode |
| Photos in a post | x_thread `--media` |
| Videos / GIFs in a post | yt-dlp, verified with ffprobe (duration must read back) |
| An account's recent posts | FxTwitter feed |
| Search by meaning | **Grok Build CLI `x_search` — the missing leg (see below)** |

## Verified, not promised

Measured on 2026-11-27, in the real environment:

- Single post fetch in about 0.7 seconds
- Recursive quote chains followed 5 levels deep
- An author's self-thread fully reconstructed in order
- A public video post downloaded as mp4 and verified with ffprobe (duration readable)
- Failure modes are written down, not hidden: sensitive-flagged posts fall back to the FxTwitter route, thread fetches take 20–30s, and one-off direct-network mode is deliberately not used

## In daily use

This pipeline is not a demo. It runs every day as the reading layer of a personal agent:

- A daily patrol of followed accounts on X
- Source verification for a curated idea scrapbook (120+ items ledgered; every investigated item is checked against its original post and official pages through this pipeline)

## The missing leg — why Grok for Builders

The pipeline can *read* any post it is given, but it cannot *search by meaning*. Keyword search through the fallback route is unstable, and the dedicated search leg — a `grok_x_search` skill built on Grok Build CLI — is installed and documented, but shelved: in the free Grok session, `x_search` was not provided (measured 2026-11-20).

With Ultra, that leg runs: one question in, a dated list of real posts with accounts, summaries and direct URLs out — which then flows into the reading routes above for full verification.

## Limits

- Read-only by design. The pipeline never posts, replies, likes, reposts or follows.
- Unofficial public endpoints are used for reading; when a route is blocked or silent, the pipeline switches routes and says why, instead of presenting absence as a fact.
- Replies shown are a floor (what the public page exposes without a login), not a total.

## Give back, if accepted

- A short weekly build log on X: what was built, which route ran, and one thing that broke
- This page kept updated, with limits and failures included
- A usage report after the first month: what `x_search` returned, where it failed, and what changed because of it
