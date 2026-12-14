# Phase 19 — A Real Android App

**Duration:** 4 evenings · **Week 21** · **7 steps** · **Optional**

Wrap the same PWA in Capacitor to get the Play Store, a fingerprint lock, and — the real reason — native SMS reading that replaces MacroDroid.

**Done when:** The app is installed from the Play Store internal testing track on your own phone, and bKash messages reach your ledger with no third-party automation app involved.

**Tools introduced:** Capacitor, Android Studio, native plugins, Play Console

---

## 19.1 Decide whether you need this at all

**Why:** Phase 18 already gave you an installable app. This phase only earns its keep for two specific things.

**Learn this:** Be honest about the reason. "It would be cool to be on the Play Store" is not a reason to maintain a second build pipeline.

```
WORTH IT
  native SMS reading      no MacroDroid, no forwarding setup,
                          works after a phone reset
  biometric app lock      fingerprint on your financial data
  real background sync    Android throttles web background sync hard

NOT WORTH IT
  "being in the store"    nobody else is installing this
  push notifications      installed PWAs support them already
  offline                 Phase 18 already did it

If native SMS is not on your list, stop here. Phase 18 is enough.
```

**Check it works:** You wrote down which of the three reasons applies to you

---

## 19.2 Add Capacitor and run on a real device

**Why:** Capacitor wraps your existing built web app in an Android WebView. No UI rewrite, no second codebase.

**Learn this:** `webDir` points at the same `dist` folder Cloudflare Pages serves. You keep shipping the web app exactly as before; the native shell is an additional target, not a replacement.

```bash
pnpm --filter @ledger/web add @capacitor/core @capacitor/cli @capacitor/android
cd apps/web
pnpm exec cap init "Money Ledger" com.yourname.ledger --web-dir=dist
pnpm build && pnpm exec cap add android && pnpm exec cap sync
pnpm exec cap open android
```

**File:** `apps/web/capacitor.config.ts`

```ts
import type { CapacitorConfig } from "@capacitor/cli";

const config: CapacitorConfig = {
  appId: "com.yourname.ledger",
  appName: "Money Ledger",
  webDir: "dist",
  android: {
    allowMixedContent: false,
  },
  server: {
    androidScheme: "https", // required for cookies to behave normally
  },
};

export default config;
```

**Check it works:** The app builds in Android Studio and runs on your phone over USB, showing your real ledger

---

## 19.3 Read SMS natively

**Why:** The actual point of this phase. No MacroDroid, no forwarding rules, no setup to redo after a factory reset.

**Learn this:** A Capacitor plugin is a small Kotlin class you expose to JavaScript. The Android side listens for an SMS broadcast and hands it to the same ingest code you already wrote — the pipeline from Phase 16 does not change at all.

**File:** `android/app/src/main/java/.../SmsPlugin.kt`

```kotlin
@CapacitorPlugin(
  name = "SmsReader",
  permissions = [Permission(strings = [Manifest.permission.RECEIVE_SMS], alias = "sms")]
)
class SmsPlugin : Plugin() {
  // BroadcastReceiver on SMS_RECEIVED_ACTION
  // filter by sender: bKash, NAGAD, your bank
  // notifyListeners("smsReceived", JSObject().put("sender", from).put("body", text))
}
```

**File:** `apps/web/src/offline/smsBridge.ts`

```ts
import { SmsReader } from "./plugins/smsReader";

SmsReader.addListener("smsReceived", async ({ sender, body, receivedAt }) => {
  // exactly the same outbox path as everything else:
  // queue it, sync it, and Phase 16's content hash stops any duplicate
  await queueIngest({ sender, body, receivedAt });
});
```

**Check it works:** Spend ৳10 on bKash with MacroDroid uninstalled — the transaction still appears

**Read:** https://capacitorjs.com/docs/plugins/android

---

## 19.4 Store the tokens in the Android Keystore

**Why:** In a WebView, a token in JavaScript memory is no safer than in a browser. Native storage is hardware-backed.

**Learn this:** The Keystore keeps keys in a separate secure chip where even a rooted phone cannot read them directly. This is the one genuine security upgrade the native shell gives you.

```bash
pnpm --filter @ledger/web add @capacitor/preferences capacitor-secure-storage-plugin
```

**File:** `apps/web/src/auth/tokenStore.ts`

```ts
// on native: hardware-backed secure storage
// on web:    stays in memory, exactly as before (F04.5.2)
export const tokenStore = Capacitor.isNativePlatform()
  ? {
      get: (k: string) => SecureStorage.get({ key: k }).then((r) => r.value),
      set: (k: string, v: string) => SecureStorage.set({ key: k, value: v }),
      clear: (k: string) => SecureStorage.remove({ key: k }),
    }
  : memoryStore;
```

**Check it works:** Force-close and reopen the app — you are still logged in, and no token is readable from the WebView

---

## 19.5 Add a fingerprint lock

**Why:** Your whole financial history in one tap on an unlocked phone is not a good default.

**Learn this:** Lock on resume, not only on launch. Someone picking up your unlocked phone will find the app already open — that is the case that matters.

```bash
pnpm --filter @ledger/web add @aparajita/capacitor-biometric-auth
```

**File:** `apps/web/src/auth/appLock.ts`

```ts
App.addListener("appStateChange", async ({ isActive }) => {
  if (!isActive) {
    backgroundedAt = Date.now();
    return;
  }
  // re-lock after 60 seconds away
  if (Date.now() - backgroundedAt > 60_000) {
    setLocked(true);
    await BiometricAuth.authenticate({
      reason: "Unlock your ledger",
      allowDeviceCredential: true, // PIN fallback if no fingerprint
    });
    setLocked(false);
  }
});
```

**Check it works:** Switch away for two minutes, come back — it asks for your fingerprint

---

## 19.6 Make it behave like a native app

**Why:** Four small things separate "a website in a box" from something that feels made for the phone.

**Learn this:** The hardware back button is the one people notice most. If it closes the app instead of going back one screen, the app feels broken immediately.

```bash
pnpm --filter @ledger/web add @capacitor/app @capacitor/status-bar @capacitor/haptics @capacitor/splash-screen
```

**File:** `apps/web/src/native/setup.ts`

```ts
// 1. back button follows your router, and only exits from the root
App.addListener("backButton", ({ canGoBack }) => {
  if (canGoBack) history.back();
  else App.exitApp();
});

// 2. status bar matches your theme
StatusBar.setStyle({ style: isDark ? Style.Dark : Style.Light });
StatusBar.setBackgroundColor({ color: "#16202b" });

// 3. a small tap confirms a saved entry
await Haptics.impact({ style: ImpactStyle.Light });

// 4. hide the splash once the app has actually rendered
await SplashScreen.hide();
```

**Check it works:** Back button navigates instead of quitting, the status bar matches, and saving an expense gives a small buzz

---

## 19.7 Sign it and ship to internal testing

**Why:** Internal testing gives you Play Store installs and updates without a public listing or a review wait.

**Learn this:** Guard the keystore file and its password like a production secret. Lose them and you can never update the app again under the same id — Google cannot recover it for you.

```bash
keytool -genkey -v -keystore ledger-release.keystore \
  -alias ledger -keyalg RSA -keysize 2048 -validity 10000

# back this file up somewhere you will still have in five years.
# then in Android Studio: Build > Generate Signed Bundle > AAB
```

**Play Console setup:**

```
1. Play Console, one-off USD 25 developer account
2. Create app -> Internal testing -> upload the .aab
3. Add your own email as a tester
4. Install from the opt-in link on your phone

No review queue, no public listing, updates in minutes.
If you ever want a public release, that is a separate track.
```

**Check it works:** The app installs on your phone from the Play Store link and updates when you upload a new build

**Next:** Keep shipping the web version too. The PWA stays the primary target; Android is a second front end onto the same API.
