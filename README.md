# TinyFeed — ETHGlobal New York 2026

**An agent turns your transcripts into a feed of AI artifacts you own, stored in TinyCloud.**

TinyFeed is a user-owned AI content pipeline. Your meeting transcripts live in your own
TinyCloud space — not a SaaS silo. You sign into the feed, delegate a narrow, revocable
permission to an agent, and that agent reads your transcripts, distills them into publishable
artifacts (a tweet, an article with a hero image, and more), and writes the results straight
back into your space. A pure-client feed then renders those artifacts directly from your
storage — no backend ever holds your data. Every step runs under a scoped UCAN delegation tied
to your wallet identity, so the agent can only touch what you granted, and you can revoke it at
any time. The result is an AI content pipeline where the user, not the platform, owns both the
inputs and the outputs.

> ⚠️ **Note on the repos below:** all three component repositories are **public**, but we ran
> into issues connecting them to the ETHGlobal submission individually — they could not be
> attached/selected in the project form despite being public. To make sure the judges can reach
> every part of the project, we've gathered them here in one place. The actual code lives in the
> linked repos below.

## Repositories

| Repo | Role |
|------|------|
| [TinyCloudLabs/tinycloud-agents](https://github.com/TinyCloudLabs/tinycloud-agents) | The agent layer. An ElizaOS "Distillery Operator" triggers a Smithers workflow that runs composable "distillery" skills — listen-read → generate → adversarial critic + quote-verification → publish — and writes artifacts to the user's TinyCloud space under a scoped, validated delegation. |
| [TinyCloudLabs/feed](https://github.com/TinyCloudLabs/feed) | **TinyFeed** — a pure-client React 19 + Vite SPA. Signs in via an OpenKey passkey, reads published artifacts directly from TinyCloud (SQL `feed` table + KV media), renders tweet/article cards, and writes reader interactions back. Deploys as a static bundle to Cloudflare Pages. |
| [TinyCloudLabs/tinychat](https://github.com/TinyCloudLabs/tinychat) | **TinyChat** — a Bun/React/assistant-ui chat app on TinyCloud. |

## How it's made

The system is built around user-owned data in TinyCloud — a decentralized, encrypted personal
datastore addressed by your `did:pkh` wallet identity. Transcripts are read from the user's
TinyCloud Listen space; outputs are written to an `xyz.tinycloud.artifacts` space split across
SQL (a `feed` table) and KV (hero images/audio keyed by sha256), so the data layer enforces the
agent/reader privilege split structurally. The agent never holds the user's keys: the feed front
end calls `delegateTo(agentDid, scopes)` to mint a scoped UCAN delegation, POSTed to a Bun agent
backend. The backend validates that delegation before activating it (audience, chain, expiry, and
capability-subset checks to block scope escalation), then runs the pipeline under it in a
sandboxed profile — the skills operate as the user, on the user's space, with zero changes to the
skills. Generation is driven by an ElizaOS "Distillery Operator" agent that triggers a Smithers
workflow (a TSX-authored DAG with a human approval gate for outward artifacts). Everything is
TypeScript on Bun; the feed talks to TinyCloud directly from the browser via the web-sdk. Proven
this weekend: a real transcript → tweet + article published under delegation, with a
byte-identical hero-image round-trip through KV, read back by the live feed.

## Demo

- **Video:** _coming soon (≤ 4 min)_
- **Live feed:** _link coming soon_

## Tracks

AI agents · User-owned data / identity · Best overall
