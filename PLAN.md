# Kargo In-App SDK docs — plan

Ticket: APP-389 (related: APP-86). Source of truth for content: `KargoGlobal/kargo-inapp-sdk`
`dev` (snapshot `be97344`, 2026-12-03) — the public API in `sdk-ios/Sources/KargoAds`,
`sdk-android/src/main/kotlin/com/kargo/ads`, the GAM/MAX adapters, and
`docs/publisher-integration.md`. This file is excluded from the published site (`.mintignore`).

## What we learned from three competitors

Full notes: `~/Projects/sdk-docs-research/{liftoff,mintegral,applovin}/FINDINGS.md`.

| Take | From | Why |
|---|---|---|
| Same section tree for every platform (Overview / Ad formats / Testing / Changelog) | AppLovin MAX | Someone who knows the iOS docs knows the Android docs |
| Identical per-format template: what → load → show → clean up → every callback → test → sample | Liftoff | Predictable pages; nothing is "see the reference" |
| Code tabs on every snippet (Swift / Kotlin first) | Liftoff, AppLovin | Mintegral's ObjC/Java-only is the counter-example |
| Full working class with retry and preload, not fragments | AppLovin | Copying the sample gives correct behavior |
| Error table with load-vs-show phase, cause, and fix | AppLovin | Errors become actionable |
| "Which callback is the impression" table | Mintegral | Pre-empts the #1 discrepancy ticket |
| Public test credentials | Mintegral | Instant first ad without a dashboard |
| Store privacy answers (App Store + Play Data Safety) | Liftoff, Mintegral | Unblocks app review |
| Mediation pages with exact dashboard values | AppLovin (custom network guide) | Most publishers buy through a mediator |
| Real per-page dates, specific release notes | none of them | All three fail here |
| Generated API reference | none of them | All three fail here — cheapest way to be visibly better |

Failure modes to design out: stale APIs in current pages (Liftoff v6 calls), samples that do not
compile (Mintegral), placeholders eaten by HTML (Liftoff `<YOUR_ID>`), duplicated per-platform
pages that drift (Liftoff Advanced Settings), fake freshness (AppLovin).

## Writing rules for this repo

1. **Only document what is public on `dev`.** No `internal`/`@_spi` API (`KargoTesting`, `devLogging`,
   `KargoAdView`, `AdFormat`), no Kraken/KM internals, no staging slot IDs.
2. **One page per concept, platform tabs inside it** — never an iOS page and an Android page that
   say the same thing.
3. **Placeholders in guillemets inside code**: `"«your-slot-ID»"`. Never `<...>` in prose.
4. **Snippets must compile.** Target: pull them from `examples/ios-host` / `examples/android-host`
   via a snippet sync, so CI fails when the API moves (see Phase 3).
5. **Unknowns are `{/* TODO(owner): ... */}` comments**, never guesses, and are listed below.
6. Style: second person, active voice, sentence-case headings, one idea per sentence.

## Page tree (Phase 1 = this PR)

```
Get started
  index                       What the SDK is, formats today, how it fits with mediation
  get-started/how-it-works    Load → present → bill lifecycle, what Kargo issues you
  get-started/quickstart      Shortest path to a first ad (tabs: iOS / Android)
Integrate
  integrate/install           SwiftPM / Gradle, requirements, transitive deps
  integrate/initialize        initialize() parameters, AppInfo, PrivacyConfig, timeout
  integrate/platform-setup    iOS: ATT, SKAdNetwork; Android: permissions, AD_ID, R8, AndroidX
Ad formats
  ad-formats/interstitial     The per-format template, full example + listener
  ad-formats/friendly-obstructions  Views over the ad; config-file option
  ad-formats/roadmap          Inline, rewarded: status (no promises)
Mediation
  mediation/overview          Direct vs mediated; passback by catch
  mediation/google-ad-manager Custom event setup, line parameter JSON
  mediation/applovin-max      Custom SDK network setup, class names, parameters
Privacy & compliance
  privacy/consent             COPPA, GPP, what the SDK never does (no prompts)
  privacy/data-disclosure     App Store privacy + Play Data Safety (needs legal sign-off)
  privacy/app-ads-txt         Lines to add
Testing & debugging
  testing/test-ads            How to get a test ad (needs decision)
  testing/debug-logging       debugLogging, log format, reading the funnel
  testing/remote-diagnostics  What is uploaded, how to turn it off
  testing/errors              Every load error, no-bid reasons, fixes
  testing/impressions         Which callback is fill / impression / click (reconciliation)
Reference
  reference/api               Hand-written public API index until generated reference lands
  changelog                   <Update> entries per release
```

## Phases

| Phase | Deliverable | Gate |
|---|---|---|
| 1 (this PR) | Skeleton + first drafts from the real API, TODOs for unknowns | `mint validate`, `mint broken-links`; engineering review of every snippet |
| 2 | Resolve open questions; screenshots/video of the interstitial; real test slot IDs | Open questions closed |
| 3 | Snippet sync from `examples/*` + CI build of the snippets; generated DocC/Dokka reference linked from `reference/api` | A signature change on `dev` fails docs CI |
| 4 | Decide visibility (private auth vs public), custom domain (e.g. `docs.kargo.com/inapp`), `markdown.instructions` for AI tools, llms.txt check | Product + legal sign-off |

## Open questions (blockers for publishing)

| # | Question | Why it matters | Suggested owner |
|---|---|---|---|
| Q1 | **Distribution**: when do Android artifacts move off private GitHub Packages (Maven Central?) and when is a public iOS tag cut after `v0.2.0`? | Install page cannot be followed by an outside publisher today | SDK eng (Serhii) |
| Q2 | **Adapter distribution**: how does a publisher add `KargoAdsGAM` / `KargoAdsMAX` (iOS) and `kargo-ads-gam` / `kargo-ads-max` (Android)? | Mediation pages need install lines | SDK eng |
| Q3 | **Test ads**: is there a public always-fill test slot ID per platform, or a test-device allowlist? | Competitors' most-used page; Quickstart depends on it | SDK eng + Ad Ops |
| Q4 | **Visibility**: public site, or Mintlify private auth until GA? | Repo is public; Mintlify sites are public by default | Product (Langdon) |
| Q5 | **Privacy disclosures**: data inventory for App Store privacy labels and Play Data Safety; ship `PrivacyInfo.xcprivacy`? | App review blocker; diagnostics upload is on by default | SDK eng + Legal |
| Q6 | **SKAdNetwork IDs**: hosted JSON/XML list of IDs publishers should declare? | iOS install campaigns only | SDK eng + Demand |
| Q7 | **app-ads.txt**: exact Kargo line(s) and the seller ID a publisher uses | Brand buyers require it | Ad Ops / Supply |
| Q8 | **MAX Custom Parameters format** (MAX.Q4 in the SDK doc) and live-account validation | MAX page could be wrong | SDK eng |
| Q9 | **Versioning / deprecation policy** (ERD Q9) | Changelog and migration notes | SDK eng |
| Q10 | **Support channel** for publishers (email / form) | Every page footer + errors page | Product |
| Q11 | **Branding**: Kargo logo SVGs and colors for light/dark | Starter kit still uses Mintlify assets | Marketing |
