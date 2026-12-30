# Kargo In-App SDK docs

Publisher-facing documentation for the Kargo In-App SDK (iOS and Android), built with
[Mintlify](https://mintlify.com).

- Plan, research summary, and open questions: [PLAN.md](PLAN.md)
- Writing rules for people and agents: [AGENTS.md](AGENTS.md)
- Source of truth for every fact: `KargoGlobal/kargo-inapp-sdk-mobile`, branch `main`, and the published guides in `kargo-ads-ios` / `kargo-ads-android`

## Run locally

```bash
npm i -g mint
mint dev
```

## Before you open a PR

```bash
mint validate
mint broken-links
```

Changes pushed to `main` deploy through the Mintlify GitHub app.
