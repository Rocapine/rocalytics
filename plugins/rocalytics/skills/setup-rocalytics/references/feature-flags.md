# Feature flags (`/flags`)
`@rocapine/rocalytics-sdk/flags` reads feature flags written in Lens (`lens.rocapine.io`, project → Flags). Needs rocalytics-sdk **>= 0.14.1**. The installed `docs/site/feature-flags.md` (in `node_modules/@rocapine/rocalytics-sdk/`) is the source of truth.

How it works: the SDK fetches the app's rules file from `https://flags.rocapine.io/v1/flags/<bundle id>`, keeps it in storage, and picks each flag's variant on the device (bucket on `roca_id`). `get` is synchronous and works offline. The first read of a flag in a session sends `$exposure` through product analytics.

## 0. Needs product analytics
`$exposure` goes through the analytics instance from `references/product-analytics.md`. Without it flags still work but nothing reaches the warehouse, so Lens shows no exposures. Wire product analytics first (it is pre-selected when flags are chosen).

## 1. The flags module
Next to the client and analytics modules, one instance at module scope:

```ts
import AsyncStorage from "@react-native-async-storage/async-storage";
import { createUseFlag, RocalyticsFlags } from "@rocapine/rocalytics-sdk/flags";
import React from "react";
import { AppState } from "react-native";
import { analytics } from "./analytics";
import { rocalytics } from "./rocalytics";

export const flags = new RocalyticsFlags(rocalytics, {
  analytics,
  storage: AsyncStorage,      // the last good file: an offline launch reads the same values as the last one
  appState: AppState,         // refetch on return to the foreground (at most every 5 minutes)
  readyTimeoutMs: 2000,
  overrides: __DEV__ ? {} : undefined, // dev only: { flag_key: "variant_key" }
});

export const useFlag = createUseFlag(React, flags);
```

## 2. Wait on the splash
Await `flags.ready` where the app already waits for start-up work (fonts, auth, the onboarding fetch), before the first screen that reads a flag. It never rejects and resolves after at most `readyTimeoutMs`. Do not add a new splash or a new spinner for it.

## 3. Migrate existing flags (only if asked)
If the app reads flags from another tool (Amplitude Experiment, a remote config), list them in the report under *By hand*: each needs a flag created in Lens with the same key and a Control variant equal to the code default, then a code change from the old read to `flags.get(key, default)` / `useFlag(key, default)`. Do not remove the old tool in this run unless the user asked.

## Rules
- Read with a code default whose JSON type is the flag's type (`flags.get("signup_cta", { label: "Create account" })`). Read keys of an object variant defensively: variants need not share a shape.
- In components use `useFlag`, so a flag turned Off in Lens (the kill switch) re-renders.
- Values for `custom.<name>` audience filters: `flags.setAttributes({ name: value })` where the app learns them (plan, cohort).
- Never put a secret in a variant: the rules file is public to anyone who knows the bundle id.
- A flag that is a Draft or Archived in Lens is not served: `get` returns the default.

## Verify
- `npx tsc --noEmit`, and the bundle check from step 6 of the skill.
- On a device, with a flag On in Lens: `curl -s https://flags.rocapine.io/v1/flags/<bundle id>` shows it, the app reads its variant after `ready`, and an `$exposure` row appears in Lens' Live view for that user.
