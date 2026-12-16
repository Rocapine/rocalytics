# Changelog

All notable changes to the Rocalytics API and client are documented here.

Format: `[version or date] — summary`. Breaking changes are marked **BREAKING**.

---

## [2026-12-15] — rocalytics plugin 0.5.0: feature flags in setup-rocalytics
### Added
- `/setup-rocalytics` offers **Feature flags**: `references/feature-flags.md` wires `@rocapine/rocalytics-sdk/flags` (>= 0.14.1) — one `RocalyticsFlags` next to the client and analytics modules (storage, AppState, `$exposure` through product analytics), `await flags.ready` on the existing splash, `flags.get` / `useFlag` reads with code defaults, `setAttributes` for custom filters, and a device check against `https://flags.rocapine.io/v1/flags/<bundle id>`. Flags are written in Lens.

---

## [2026-11-24] — rocalytics plugin 0.4.0: setup-adjust
### Added
- `/setup-adjust`: installs `react-native-adjust` + `@config-plugins/react-native-adjust` and wires one Adjust module — tokens read from the publishing platform (`adjust_app_token`, `adjust_event_tokens`; one multi-platform Adjust app, provisioned by `/provision-adjust`), init with sandbox in dev, attribution forwarded to Rocalytics `identify` (`adjust_id`, `adjust_attribution`) and RevenueCat, `roca_id` global partner parameter, `user_converted` (+ `trial_started` / `direct_subscription` when provisioned, ids matching meta-capi's StartTrial / Subscribe twins) from the purchase pipeline with `order_id` / `event_id` (no `setRevenue`: the store subscription call books revenue), App Store / Play subscription tracking, optional events. Replaces the `adjust-superwall` bridge and the expo-marketing-stack Adjust provider.
- `references/provisioning.md`: what to create per app in Adjust and save in the publishing platform.
- `/facebook-superwall` moved here from `rocalytics-setup`, unchanged.
### Removed
- **BREAKING** The `rocalytics-setup` plugin (`/rocalytics-setup`, `/rocalytics-superwall`, `/rocalytics-onboarding`, `/adjust-superwall`, `/facebook-superwall`). Use `/setup-rocalytics`, `/setup-adjust` and `/facebook-superwall` from the `rocalytics` plugin.

---

## [2026-11-12] — setup-rocalytics 0.3.1: fixes from the first real run (oly)
### Fixed
- An existing purchase pipeline wins over the per-stack recipes: the Superwall recipe added beside a pipeline the delegate already feeds counted every purchase twice. Check for a Superwall `PurchaseController` first.
- `usePaywallHost().complete(result, transaction)` takes two arguments; the one-object form is only the `customScreens` prop.
- `toAnswer` keeps only key-shaped choice values; display titles were refused with only a diagnostic.
- New recipe: Studio steps merged into the app's own config, with a manifest that drops unkeyed and repeated steps (either made the run inert and lost `onboarding_completed`).
- react-native-onboarding's CHANGELOG is read from GitHub (the npm package does not ship it).
- Jest: mock the client module in specs that now import it (`AsyncStorage is null`).
- Ask before wiring `assignmentId` while Studio experiments are live (it re-buckets users); keep an existing currency fallback during the migration; match the repo's file naming; no hardcoded `/tmp`; `locale` is a BCP 47 tag, prefer the in-app language; dev / preview ids are expected to be off the ingest allowlist.

---

## [2026-11-10] — setup-rocalytics 0.3.0: product analytics
### Added
- `/setup-rocalytics` can wire `@rocapine/rocalytics-sdk/analytics` (rocalytics-sdk >= 0.10.0): new option *Product analytics*, reference `references/product-analytics.md`. An allowlist gate first probes `https://ingest.rocapi.ne/v1/batch` per bundle id (no events sent) and reports a non-allowlisted app as a release blocker. The module passes expo-crypto's `getRandomValues` (Hermes has no `crypto` global), AsyncStorage, `rocaId` from the client and a background flush. Amplitude stays: events fan out to both through the app's wrapper until the warehouse switches the app's `sdkFrom`.

---

## [2026-11-03] — Doc: sending an event to Adjust
### Added
- `docs/adjust-events.md`: how to fire a conversion through the Adjust SDK with `roca_id` (global partner parameter), `order_id` (`originalTransactionIdentifier`, matched by `AppendValue`) and `event_id` (`getEventId`, Meta dedup), plus the Adjust dashboard mapping to Meta.
### Changed
- README: the Adjust `event_id` goes in the `event_id` partner parameter, not `setCallbackId`; the example now uses `@rocapine/rocalytics-sdk/client` and sends `order_id`.

---

## [2026-10-27] — setup-rocalytics 0.2.0: Studio variants
### Changed
- `/setup-rocalytics` wires Studio variants: onboarding runs send `studio.variantKey` (from `metadata.variantKey`, `"main"` for the parent) and `studio.deploymentId` (`String(metadata.deploymentId)`, `null` kept), never `onboarding.variantKey`; Studio paywall presentation info carries the paywall's `variantKey` / `deploymentId` with no app code; sticky assignment via react-native-onboarding's `assignmentId: () => Purchases.getAppUserID()`, with `false` and `OnboardingStudio.clearAssignmentId()` for consent. Every field needs react-native-onboarding >= 1.78.0; `studio.variantKey` also needs rocalytics-sdk >= 0.7.0 (the other fields work with any published rocalytics-sdk).

---

## [2026-10-02] — rocaId is safe to use as the Superwall / RevenueCat primary key

### Changed
- `RocalyticsClient` exposes `rocaIdReady` (SecureStore only, no network, never null), `isNewRocaId` and `isTemporaryRocaId`, matching `rocapine/app-template` PR #27 where the `rocaId` becomes the Superwall and RevenueCat primary key. A failed SecureStore read no longer throws out of `init()` or overwrites the stored id; a new id that cannot be stored is temporary. The `this.rocaId!` assertions are gone.
- `/rocalytics-setup` Step 2: a reconcile must never change `KEY_ROCA_ID` (template apps use `"rocalitics-roca-id"`) nor drop the fields above.

---

## [2026-09-07] — Fix: Stripe web-checkout purchases + document per-app dedup prefixes

### Fixed
- `trackPurchase` threw on a Superwall web-checkout (Stripe) purchase: `product` and `transaction` were required and `product.productIdentifier` was dereferenced unconditionally, but a web purchase carries neither. They are now optional, `product_id` comes from a new required `productId` param, and `redemptionResult` is forwarded as `experimental.redemption_result` — the key `/track` already reads to capture the purchaser's email and Stripe customer id onto the identity.

### Changed
- **BREAKING (types only)**: `TrackPurchaseParams` now takes `productId: string`; `product` and `transaction` became optional. Callers that relied on `product.productIdentifier` being read for them must pass `productId`.

### Docs
- The README claimed `/track` forwards conversions to Meta CAPI, TikTok Events API **and** Adjust S2S. Only `meta-capi` is dispatched — there is no Adjust or TikTok forward in the project. Corrected, with a note that an `event_id` set on an Adjust/TikTok event has no server-side counterpart to dedupe against.
- Documented the per-app `event_id` prefix overrides in `meta-capi/event_id.ts` (`9xiipt` for Unchaind, `user_converted` for Harmony, `purchase` for everything else) and that `getEventId` uses its `name` argument verbatim. Their absence from the docs let Unchaind's client drift to two different prefixes in July 2026; Meta double-counted every purchase for ~7 weeks (5498 events in 30 days).
- Corrected the dedup-field table: Adjust's deduplication field is `setDeduplicationId`, not `setCallbackId`.

---

## [2026-07-21] — Check for Adjust subscription tracking during setup

### Added
- `/rocalytics-setup` Step 5: if `react-native-adjust` is a dependency, checks whether Adjust subscription tracking on Superwall purchases is already implemented (`adjust-superwall-bridge.ts` or a direct `trackAppStoreSubscription`/`trackPlayStoreSubscription` call). If it's already there, leaves it alone; if not, asks the user whether to scaffold it via `/adjust-superwall` (not invoked silently, unlike the Rocalytics/Superwall wiring in Step 4 — this forwards to Adjust, not Rocalytics, so it's opt-in).

---

## [2026-07-21] — Fix: /rocalytics-setup silently skipping Superwall wiring

### Changed
- `/rocalytics-setup` had a trailing "if expo-superwall is present, run /rocalytics-superwall" note at the very end of the skill, easy to miss and not enforced — in practice it was skipped and Superwall purchase/event tracking wasn't wired. Promoted to a required Step 4 in the main flow: check `package.json` for `expo-superwall` and invoke `/rocalytics-superwall` in the same run before reporting done.

---

## [2026-07-21] — Raw Superwall event logging

### Added
- `POST /functions/v1/superwall-events` — stores the Superwall SDK's `superwallEventInfo` payload verbatim (no schema validation) into the `superwall_events` table, alongside the normalized `track` events. Documented in `openapi.yaml` (`SuperwallEventPayload`).
- `client.trackSuperwallEvent(superwallEventInfo)` on the Rocalytics client, calling the new route.
- `/rocalytics-superwall` skill — new optional Step 3 scaffolding `rocalytics-superwall-events-bridge.ts`, which forwards every `useSuperwallEvents({ onSuperwallEvent })` event to `trackSuperwallEvent`.

---

## [2026-07-21] — Meta-via-Adjust purchase naming fix

### Changed — **BREAKING**
- The `name` passed to `getEventId` for purchase conversions forwarded to Meta via Adjust is now `"purchase"`, not `"user_converted"`. `user_converted` was already retired as an analytics event name; reusing it as the Meta callback_id name was inconsistent. Update any `getEventId("user_converted", ...)` call to `getEventId("purchase", ...)`.

---

## [2026-07-08] — qonversion_id identity field

### Added
- `qonversion_id` added to `IdentifyPayload` (`openapi.yaml`) and the client's `IdentifyParams` type — pass a Qonversion user id via `rocalytics.identify({ qonversion_id })`.

---

## [2026-07-03] — Custom events

### Added
- `trackCustomEvent(name, properties?)` on the client — fire an arbitrary-named event that the backend forwards to the CRM to drive automations (email flows, etc.) instead of storing it as an analytics event. Deduped on `${rocaId}-${name}`, so re-firing is safe.
- `POST /functions/v1/track` accepts a `custom_event: true` flag (see `CustomEventPayload` in `openapi.yaml`): when set, the `VALID_EVENTS` gate + property validation are skipped, no analytics row is written, and the event is redirected to the CRM ingest webhook with `{ application_id, event, roca_id, properties, event_id }` (where `event_id` is the `${rocaId}-${name}` deduplication_id, stored as the CRM's `custom_events.dedup_key` for idempotency). The CRM resolves the project + recipient email and runs the matching automation.

---

## [2026-07-01] — Meta-via-Adjust event naming

### Added
- Documented the event names to use as the Adjust `callback_id` when forwarding conversions to Meta through the Adjust SDK: `purchase` (purchase), `trial_started` (trial start), `subscribe` (subscribe). Compute the id with the existing `getEventId(name, properties)` — no new client code required.

---

## [2026-06-09] — Status endpoint + subscription events removed

### Added
- `GET /functions/v1/status?app={application_id}` — check event ingestion per app. Returns event names, counts, and `latest_received_at`. Use after setup to confirm `install`, `onboarding_completed`, and `purchase` are reaching the backend.

### Removed — **BREAKING**
- `trial_started` event removed from `TrackEventName` and client API. The `openapi.yaml` schema is kept for reference but the event is no longer tracked by the standard client.
- `subscription_started` event removed from `TrackEventName` and client API. Same — schema preserved, not tracked.

**Migration:** Remove any `rocalytics.track("trial_started", ...)` or `rocalytics.track("subscription_started", ...)` calls. Purchase tracking is now consolidated into `trackPurchase(...)` which fires `purchase` with `is_trial: true/false` to distinguish trial starts from paid conversions.

---

## [2026-05-13] — Superwall delegate + cross-network deduplication

### Added
- `getEventId(name, properties)` — returns a stable `"{name}-{originalTransactionIdentifier}"` string for passing as `event_id` to Meta CAPI/Pixel, TikTok Events API, and Adjust S2S to dedupe client-side and server-side conversion fires.
- `/rocalytics-superwall` skill — wires `trackPurchase` into `SuperwallDelegate.handleSuperwallEvent` for `EventType.transactionComplete`.

---

## [pre-history] — Initial events (reference only)

Events that existed before this repo was created. Documented here so AIs and integrators know these names are retired and should not be re-introduced.

| Event | Status | Notes |
|---|---|---|
| `user_converted` | Removed | Early conversion event, superseded by `purchase` |
| `paywall_presented` | Present in schema, not tracked by default | Schema exists in `openapi.yaml` but not in `TrackEventName`; wire manually if needed |
| `subscription_started` | Removed (see 2026-06-09) | Use `purchase` with `is_trial: false` |
| `trial_started` | Removed (see 2026-06-09) | Use `purchase` with `is_trial: true` |

---

## Current events (as of 2026-06-09)

| Event | How to fire | Notes |
|---|---|---|
| `install` | Auto-tracked on first launch | Guarded by SecureStore flag, fires once |
| `onboarding_completed` | `rocalytics.track("onboarding_completed")` | Fire when user finishes onboarding |
| `purchase` | `rocalytics.trackPurchase(params)` | Covers both trials (`is_trial: true`) and paid conversions |
