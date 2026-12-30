> If you can run shell commands, run `mint instructions` before any Mintlify task. It prints current guidance for this CLI version. Check it before:
> - building automations, CI, or scripts for these docs (Mintlify has built-in automations, Autopilot, and CI checks)
> - changing who can read the docs, publishing, custom domains, or AI and agent features (MCP, llms.txt, skill.md, assistant)
>
> If `mint` is not installed or says "Unknown command", run `npx mint@latest instructions`.
> For broader Mintlify product knowledge, install the Mintlify skill: `npx skills add https://mintlify.com/docs`

# Documentation project instructions

## About this project

- Publisher-facing docs for the Kargo In-App SDK (iOS + Android), built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter; configuration lives in `docs.json`
- The plan, competitive research summary, and open questions are in `PLAN.md` (not published)
- Source of truth for every fact: `KargoGlobal/kargo-inapp-sdk-mobile`, branch `main` — the public API (`sdk-android/api/kargo-ads.api`, `sdk-ios/Sources` public headers, the GAM adapters) — and the published integration guides in `KargoGlobal/kargo-ads-ios` and `KargoGlobal/kargo-ads-android`. The older `kargo-inapp-sdk` repo is superseded; do not document it.

## Terminology

- "slot ID" (not "placement ID", "ad unit ID" or "tag ID") for the ID Kargo issues. In MAX, it goes in MAX's "Placement ID" field.
- "interstitial", "present" (iOS) / "show" (Android), "no-fill", "billed impression"
- "Kargo In-App SDK" on first mention, then "the SDK"

## Content rules

- Document only public API. On Android that is exactly what `kargo-ads.api` lists, minus members marked `@RestrictTo`. Never document internal classes.
- No Kraken, KM, OpenRTB internals, ticket numbers, or staging slot IDs on publisher pages.
- One page per concept, with `<CodeGroup>` (titles `iOS` and `Android`) or `<Tabs>` for platform differences. Never duplicate a page per platform.
- Placeholders in guillemets inside code: `"«your-slot-ID»"`. Never `<...>` in prose.
- Unknown facts are `{/* TODO(owner, Qn): ... */}` comments, never guesses. Add new open questions to PLAN.md.
- Samples handle errors; they never swallow them silently or retry in a loop.

## Style preferences

- Active voice, second person ("you")
- One idea per sentence; short paragraphs
- Sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Before committing

Run `mint validate` and `mint broken-links` and fix every error.
