# Kargo In-App SDK docs — plan

Source of truth for content: `KargoGlobal/kargo-inapp-sdk-mobile` `main` (snapshot `d4d368c`,
2026-12-28), as shipped in `kargo-ads-ios` / `kargo-ads-android` `0.1.0-beta.2` — the public API in
`sdk-android/api/kargo-ads.api`, the iOS public headers under `sdk-ios/Sources`, and the GAM adapters
(`gam-ios`, `sdk-android/gam`). The pre-refactor `kargo-inapp-sdk` repo (0.2.0) is superseded
(APP-479). This file is excluded from the published site (`.mintignore`).

## Design principles

| Principle | Why |
|---|---|
| Same section tree for every platform (Overview / Ad formats / Testing / Changelog) | Someone who knows the iOS docs knows the Android docs |
| Identical per-format template: what → load → show → clean up → every callback → test → sample | Predictable pages; nothing is "see the reference" |
| Code tabs on every snippet (Swift / Kotlin first) | Publishers work in both languages |
| Full working class with retry and preload, not fragments | Copying the sample gives correct behavior |
| Error table with cause and fix | Errors become actionable |
| "Which callback is the impression" table | Prevents reporting discrepancies |
| Public test credentials | A first ad without waiting on anyone |
| Store privacy answers (App Store + Play Data Safety) | Unblocks app review |
| Mediation pages with exact dashboard values | Most publishers buy through a mediator |
| Real per-page dates, specific release notes | Readers can trust what they read |
| Generated API reference | Cannot drift from the code |

Failure modes to design out: stale APIs in current pages, samples that do not compile,
placeholders eaten by HTML (`<YOUR_ID>` in prose), duplicated per-platform pages that drift,
and pages that look fresher than they are.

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
| Q1 | **Distribution**: when do the packages move off private GitHub (Maven Central, public SPM repo), and when is a stable release cut (APP-407)? | Outside publishers cannot install without a GitHub account Kargo grants access to | SDK eng |
| Q2 | ~~Adapter distribution~~ Resolved for GAM: `KargoAdsGAM` / `com.kargo.ads:kargo-ads-gam`. MAX adapter not built yet. | | |
| Q3 | **Test ads**: is there a public always-fill test slot ID per platform, or a test-device allowlist? | Competitors' most-used page; Quickstart depends on it | SDK eng + Ad Ops |
| Q4 | **Visibility**: public site, or Mintlify private auth until GA? | Repo is public; Mintlify sites are public by default | Product |
| Q5 | **Privacy disclosures**: Legal sign-off on the data inventory, and default diagnostics/crash sampling rates and retention. No public opt-out exists. | App review blocker | SDK eng + Legal |
| Q6 | **SKAdNetwork IDs**: hosted JSON/XML list of IDs publishers should declare? | iOS install campaigns only | SDK eng + Demand |
| Q7 | **app-ads.txt**: exact Kargo line(s) and the seller ID a publisher uses | Brand buyers require it | Ad Ops / Supply |
| Q8 | **MAX adapter**: package names, class names, custom parameters, timeline (not in `kargo-inapp-sdk-mobile` yet) | MAX page is a placeholder | SDK eng |
| Q9 | **Versioning / deprecation policy** (ERD Q9) | Changelog and migration notes | SDK eng |
| Q10 | **Support channel** for publishers (email / form) | Every page footer + errors page | Product |
| Q11 | **Branding**: Kargo logo SVGs and colors for light/dark | Starter kit still uses Mintlify assets | Marketing |
| Q12 | **Publisher floor**: direct integrations have no public floor (the floor overload is adapter-only). Should publishers be able to set one? | Interstitial page | SDK eng + Product |
| Q13 | **Friendly obstructions**: the old SDK had a publisher API; the new one declares only its close button. Bring it back? | Viewability for apps with overlays | SDK eng |
