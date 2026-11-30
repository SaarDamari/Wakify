# Setting up Wakify from a fresh clone

This is the checklist for getting Wakify building and playing Spotify again after cloning the repo onto a new (or wiped) machine. It lists everything that is **not** in git — files you have to create, values you have to fill in, and accounts/dashboards that live outside the repo.

For the full Spotify dashboard walkthrough, sharing the APK with someone, and troubleshooting, see the [README](README.md).

---

## Quick checklist

1. Install the toolchain → [§1](#1-toolchain)
2. `npm install` (this also applies the patches) → [§4](#4-build-and-run)
3. Put your Spotify **Client ID** in `src/config/spotify.ts` → [§2](#2-files-you-must-create-or-edit)
4. Check the **Spotify Developer Dashboard** app is configured and your account is in **User Management** → [§3](#3-accounts-and-dashboards-outside-the-repo)
5. Android: make sure Gradle can find the Android SDK (`ANDROID_HOME` or `android/local.properties`)
6. Build: `npx react-native run-android` (dev) or `./gradlew assembleRelease` (APK)

Steps 3 and 4 are the ones that are easy to forget — without them the app builds fine but **"Connect Spotify" silently fails**.

---

## 1. Toolchain

| Tool | Version | Notes |
|---|---|---|
| Node.js | **≥ 22.11** | Required by `package.json` → `engines`. Last built with Node 25. |
| npm | comes with Node | Use npm (the repo has a `package-lock.json`). |
| JDK | **17 or newer** | Last built with JDK 21. Set `JAVA_HOME`. |
| Android SDK | Platform **36**, Build-Tools **36.0.0**, NDK **27.1.12297006** | Install via Android Studio → SDK Manager. Versions come from `android/build.gradle`. |
| Gradle | 9.3.1 | Downloaded automatically by `./gradlew` — don't install it. |
| *iOS only:* Xcode | 26.x | Plus Ruby + Bundler for CocoaPods (`Gemfile` pins CocoaPods ≥ 1.13). |

The app is **Android-first**. iOS builds and schedules alarms, but Spotify playback is not wired on iOS (see the README's *Platform support* section).

---

## 2. Files you must create or edit

None of these are committed — either they hold your personal/secret values, or they're machine-specific.

| File | Required? | What to put in it |
|---|---|---|
| `src/config/spotify.ts` → `CLIENT_ID` | **Yes** | The repo ships the placeholder `'YOUR_SPOTIFY_CLIENT_ID'` on purpose. Replace it with the **Client ID** of your app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard) (Dashboard → your app → Settings). The Client ID is not a secret, but **never** add a client *secret* here — the app uses PKCE and doesn't need one. |
| `android/local.properties` | Only if `ANDROID_HOME` isn't set | `sdk.dir=/Users/<you>/Library/Android/sdk` (gitignored). Android Studio creates it automatically when you open the `android/` folder. |
| `android/keystore.properties` + your release `.keystore` | Only for a Play Store / public release | Copy `android/keystore.properties.example` → `android/keystore.properties`, generate a keystore with the `keytool` command in that file, and fill in the passwords. Both files are gitignored. **Without it, release builds are signed with the committed debug key** — fine for sideloading, not for publishing. **Back up the release keystore somewhere safe — if you lose it you can never update the published app.** |
| `ios/.xcode.env.local` | Only if Xcode can't find `node` | `export NODE_BINARY=$(command -v node)` (or the absolute path to your Node binary). Gitignored. |

Everything else needed to build is already committed, including `android/app/debug.keystore` (the key the APK is signed with by default — the Spotify SHA-1 below depends on it, so **don't regenerate or replace it**).

---

## 3. Accounts and dashboards (outside the repo)

### Spotify Developer Dashboard — required

At <https://developer.spotify.com/dashboard>, the app whose Client ID you put in `spotify.ts` must have **exactly** these settings:

| Setting | Value |
|---|---|
| Redirect URI | `wakify://callback` |
| APIs used | **Web API** and **Android** |
| Android package name | `com.wakify.app` |
| Android SHA-1 | `5E:8F:16:06:2E:A3:CD:2C:4A:0D:54:78:76:BA:A6:F3:8C:AB:F6:25` |
| User Management | Every Spotify account that will log in (name + email) |

- The SHA-1 above is the fingerprint of the committed **`android/app/debug.keystore`** — *not* `~/.android/debug.keystore`. Re-check it any time with:
  ```bash
  keytool -list -v -keystore android/app/debug.keystore -alias androiddebugkey -storepass android -keypass android | grep SHA1
  ```
- If you sign with your own release keystore (§2), add **its** SHA-1 as a second Android package entry as well.
- The app is in **Development Mode**, so only accounts listed under **User Management** (max ~25) can connect. Anyone not listed gets a login that hangs and times out.
- Scopes are requested by the app at login (`SPOTIFY_SCOPES` in `src/config/spotify.ts`) — nothing to configure in the dashboard for them.

Matching values that are already set in the code (change both sides together if you ever change one):

| Value | Where it's set in the repo |
|---|---|
| `wakify://callback` | `REDIRECT_URI` in `src/config/spotify.ts`; `appAuthRedirectScheme` in `android/app/build.gradle`; `CFBundleURLSchemes` in `ios/Wakify/Info.plist` |
| `com.wakify.app` | `applicationId` / `namespace` in `android/app/build.gradle` |

### On the test phone

- **Spotify app** installed and logged in
- **Spotify Premium** (App Remote playback requires it)
- That account added under **User Management** (above)
- Then in Wakify: **Settings → Connect Spotify → approve**

### Apple Developer account — iOS device builds only

The Xcode project still uses the React Native template bundle ID `org.reactjs.native.example.Wakify` and has no signing team set. To install on a real iPhone: open `ios/Wakify.xcworkspace` → target **Wakify** → **Signing & Capabilities** → pick your team and change the bundle ID to your own.

### Not set up yet (nothing to configure)

- **Payments / Premium** — purchases are mocked. `FORCE_PREMIUM = true` in `src/context/PremiumContext.tsx` unlocks Premium features for everyone. Wiring RevenueCat is a `TODO(revenuecat)`; there are no payment keys to restore.

---

## 4. Build and run

### Install dependencies

```bash
npm install
```

This runs `patch-package` automatically (`postinstall`) and applies the two patches in `patches/`:

- **`react-native-spotify-remote+0.3.10.patch`** — makes the library build on AGP 8 / React Native 0.85, and adds the native `connectWithAuthView` method used for the Spotify consent screen. **Without it, Spotify connect doesn't work.**
- **`react-native-events+1.0.21.patch`** — AGP 8 / React Native 0.85 build fixes.

Don't upgrade either of these two packages without regenerating its patch (`npx patch-package <package-name>`). If `npm install` reports a patch failed to apply, the installed version drifted from the lockfile — use `npm ci` to install the exact locked versions.

The Spotify Android SDK (`.aar` files) comes from inside the npm package (`node_modules/react-native-spotify-remote/android/external/SpotifySDK/`) and is linked from `android/app/build.gradle`, so there's nothing to download separately.

### Android

```bash
# Development (phone/emulator plugged in; Metro serves the JS)
npm start                       # terminal 1
npx react-native run-android    # terminal 2

# Self-contained APK to install on a phone
cd android && ./gradlew assembleRelease
# → android/app/build/outputs/apk/release/app-release.apk
```

### iOS

```bash
bundle install
cd ios && bundle exec pod install && cd ..
open ios/Wakify.xcworkspace     # set your signing team (§3), then Run
```

---

## 5. If something doesn't work

| Symptom | Likely cause |
|---|---|
| Build fails: *SDK location not found* | `ANDROID_HOME` not set and no `android/local.properties` (§2) |
| Build fails in `react-native-spotify-remote` or `react-native-events` | Patches didn't apply — run `npm ci` (§4) |
| "Connect Spotify" spins, then times out | `CLIENT_ID` is still the placeholder, or the account isn't in **User Management** |
| Spotify auth never returns to the app | Package name / SHA-1 / redirect URI in the dashboard don't match §3 |
| Connects, but alarms ring with a ringtone instead of music | Account isn't **Premium**, or the Spotify app isn't installed/logged in |

More detail in the README's *Troubleshooting* section.
