# GroomCard Android / Google Play Store readiness review

**Date:** 21 August 2026  
**Scope:** Play Store release readiness for a GroomCard Android port  
**Sources:** this public website repository (`RyanANewstead/groomcard-site`), the live GitHub Pages site, and current Google Play Console / Android policy pages  
**Not in scope:** changes to live privacy or support copy (iOS is in App Store review)

This document is a shipping checklist and product decision record, not an Android implementation. There is no Android app in this repository.

---

## 1. Executive summary

**No Android app exists.** `groomcard-site` is the public marketing, privacy, and support site for GroomCard. It is a static GitHub Pages property. It is not an Android project, does not contain Kotlin/Java/Gradle sources, and cannot be submitted to Google Play.

GroomCard as described on the live site is an **iOS-only** professional record app for independent and mobile dog groomers:

- Client and dog profiles, cut specifications, photos, visits, prices, and report cards
- 3 dogs free; **GroomCard Lifetime** is a one-time non-consumable unlock (introductory **A$9.99**, regular **A$19.99** from 1 December 2026)
- No subscription, no ads, no analytics, no GroomCard account, no developer database
- Optional private iCloud / CloudKit sync
- Apple photo picker, on-device rebooking notifications, CSV/PDF export via the iOS share sheet

**Play Store conclusion:** Android is a **greenfield port**, not a store-listing exercise on this repo. Shipping requires a new Android codebase, a Play Console developer account, Play Billing (Apple IAP is not reusable), and a hard decision about sync that the current “no developer database / private iCloud” model does not solve on Android.

**Do not change live customer-facing privacy or support pages in this pull request.** Those URLs are the App Store Connect privacy and support links while iOS is in review. Android-aware legal copy should land in a later PR after App Store review completes (or after a deliberate dual-platform rewrite).

### What this review can and cannot do

| Can do | Cannot do |
| --- | --- |
| Map the **public product** to Android APIs and Play policy | Review SwiftUI / CloudKit / StoreKit source |
| Flag Play Console blockers and listing gaps | Produce a code-level port plan from the iOS project |
| Draft listing copy and Data safety answers that match current privacy claims | Guarantee those answers after the Android app is written |

A code-level review needs access to `RyanANewstead/GroomCard-ios` (see §2).

---

## 2. Access note: `GroomCard-ios`

The user stated that the iOS app now lives under `GroomCard-ios`. This cloud agent’s GitHub token is scoped to **`RyanANewstead/groomcard-site` only**.

Retried on 21 August 2026:

| Target | Result |
| --- | --- |
| `gh repo view RyanANewstead/GroomCard-ios` | GraphQL: repository could not be resolved |
| `gh repo view RyanANewstead/groomcard-ios` | GraphQL: repository could not be resolved |
| `git clone` / `git ls-remote` for both names | `Repository not found` |
| `gh search repos "groomcard" --owner RyanANewstead` | Only `RyanANewstead/groomcard-site` is visible |

That pattern is the GitHub response for a **private or missing** repo when the token has no access. It is not proof that the repo does not exist.

**This review is therefore written from the live product described by the site**, which is the same source of truth used for Apple submission:

- Site: <https://ryananewstead.github.io/groomcard-site/>
- Privacy: <https://ryananewstead.github.io/groomcard-site/privacy/> (effective 4 August 2026)
- Support: <https://ryananewstead.github.io/groomcard-site/support/>

### Do not use an unrelated public repo

`greetroll8/groomcard-ios` is a **different product** (`com.greetroll8.groomcard`, subscriptions, 10-pet limit). Do not treat it as GroomCard and do not copy its listing, billing model, or privacy posture.

### How to unblock a code-level Android review later

1. Grant this agent (or a follow-up agent) read access to `RyanANewstead/GroomCard-ios`, **or**
2. Add that repository to the Cursor cloud environment, **or**
3. Open a follow-up task from a clone of the iOS project.

Until then, treat every Swift-to-Kotlin mapping below as a **product-level** port map, not a file-by-file rewrite plan.

---

## 3. Product baseline (authoritative for the Apple submission)

Taken from the live site and privacy/support pages. Android must not contradict these claims unless the legal pages are updated first.

### Features

| Area | Behaviour on iOS today |
| --- | --- |
| Clients / dogs | Contact details, breed, temperament, allergies, handling notes |
| Cut specs | Blade numbers, comb lengths, products, finishing notes |
| Photos | Before / after / follow-up, attached to the dog’s history |
| Visits | Prices, rebooking dates, customer report cards (PDF, optional visit price) |
| Export | Settings → Export Records → CSV or PDF via iOS share sheet |
| Free tier | Complete records for **up to 3 dogs** (visits, photos, report cards included) |
| Paid unlock | **GroomCard Lifetime**, one-time, unlimited dogs, not a subscription |
| Identity | No GroomCard account. Purchases use Apple Account. Optional sync uses iCloud. |
| Privacy | No developer collection of app records, no ads, no third-party analytics, no tracking SDKs |

### Commercial terms

- Introductory lifetime price: **A$9.99**
- Regular price scheduled **from 1 December 2026: A$19.99**
- Restore through the **Apple Account** that made the purchase
- App Store prices can vary by region
- Support: **support.groomcard@gmail.com**

### Technical claims that Android cannot copy as-is

- StoreKit non-consumable + Apple receipt/entitlement
- Private CloudKit database in the user’s iCloud account
- Apple’s system photo picker
- Apple’s on-device notification scheduler
- Standard iOS share sheet

---

## 4. Architecture port map

Recommended Android stack for a privacy-preserving professional tool: **Kotlin, Jetpack Compose, Room, DataStore, Play Billing Library 7+**, `minSdk` 26 (or 29 if you want to drop legacy storage edge cases), **`targetSdk` / `compileSdk` 36**.

Do not start on API 35. From **31 August 2026**, new Play apps and updates must target API 36 (see §6).

| iOS (from product claims) | Android equivalent | Notes |
| --- | --- | --- |
| SwiftUI screens | Jetpack Compose | Single-activity; Material 3; dark theme aligned to site (`#100713`, accent `#59d5cf`) |
| Likely SwiftData / Core Data (unconfirmed) | Room + SQLCipher-optional | Keep records on-device. SQLCipher is native — 16 KB page-size applies if used. Prefer unencrypted Room for v1 unless threat model requires encryption at rest. |
| UserDefaults / AppStorage | DataStore | Entitlement flag, notification prefs, onboarding |
| CloudKit private DB | **No equivalent** | See §5. Do not call Google CloudKit APIs; they do not exist for Android third-party apps. |
| StoreKit 2 non-consumable | Play Billing `INAPP` one-time product | Mandatory for Play distribution of this unlock. Restore via Google account. |
| Apple photo picker (`PHPicker`) | Android Photo Picker (`ActivityResultContracts.PickVisualMedia`) | Do **not** request `READ_MEDIA_IMAGES`. |
| Photos copied into app storage | App-specific storage (`context.filesDir` / `FileProvider`) | Match iOS: selected images are copied into GroomCard records; developer never receives them. |
| `UNUserNotificationCenter` | `POST_NOTIFICATIONS` + `NotificationCompat` | Request only when the user creates a reminder. |
| Exact/calendar-like fire dates | **Inexact** `AlarmManager` or WorkManager | Exact alarms are restricted. GroomCard is not an alarm-clock or calendar app, so do not use `USE_EXACT_ALARM`. |
| UIActivityViewController | Android sharesheet (`Intent.ACTION_SEND` + `FileProvider`) | CSV/PDF from cache; no broad storage permission. |
| PDFKit / report card PDF | `android.graphics.pdf.PdfDocument` | Keep generation on-device. |
| CSV export | Write CSV to cache, then share | Same as iOS: destination is chosen by the user. |
| iCloud Drive toggle in Settings | Either omit, or Google Drive **appDataFolder** | See §5. |
| App icon 1024×1024 | Adaptive icon (fg/bg layers) **and** Play 512×512 | Listing icon ≠ launcher icon. Play applies its own mask. |
| No analytics SDKs | Ship **no** Firebase Analytics, Crashlytics, Ads, or Meta/Firebase “free” kits unless you change the privacy policy | Play Billing is the only Google SDK that should talk off-device in a faithful port. |

### Suggested Android modules (v1)

1. **`app`** — Compose UI, navigation, Photo Picker, notifications, sharesheet  
2. **`data`** — Room entities (Client, Dog, Visit, Photo, CutSpec, Reminder)  
3. **`billing`** — Play Billing wrapper, restore, 3-dog gate  
4. **`export`** — CSV / PDF builders  

Keep the 3-dog gate in one place, evaluated from Room (count of dogs) plus a Billing entitlement. Mirror iOS: free users already get complete records for those three dogs.

### Package name

Pick once. It cannot change after the first Play upload.

Recommendations, in order:

1. A domain you actually own, reversed (`au.com.groomcard` or `com.groomcard`)  
2. If no domain yet, register one before creating the Play app  
3. Avoid `com.ryananewstead.groomcard` unless you want a personal namespace forever  

Do not reuse `com.greetroll8.groomcard`.

---

## 5. Hard product decisions (resolve before writing Android code)

These are the decisions that will either preserve GroomCard’s privacy positioning or quietly turn it into a different product.

### 5.1 There is no CloudKit on Android

Private CloudKit is an Apple account feature. Android cannot read or write the user’s iCloud private database.

| Option | What the user gets | Privacy / ops cost | Verdict |
| --- | --- | --- | --- |
| **A. Local-only Android** | Device storage + CSV/PDF export (already in the iOS product) | Matches “no developer database”. No cross-device sync. Phone loss without export = data loss. | **Recommended for v1** |
| **B. Google Drive backup** | User’s Google account, `appDataFolder` or a user-picked folder via Storage Access Framework | Still no GroomCard server. Closest analogue to “optional private iCloud”. Requires new privacy copy, Data safety updates (backup data leaves the device to Google), Drive scopes, and restore UX. | Sensible **v1.1** if groomers demand multi-device |
| **C. New backend** (Firebase / Supabase / custom) | Real accounts, cross-platform sync, possibly a shared Apple/Google entitlement | Directly conflicts with “no developer account / no developer database / the developer does not collect your records”. Needs a rewritten privacy policy, Data safety, support, and likely a security review. | **Do not do this for a faithful port** |

**Recommendation:** ship Android v1 as local-only with robust export/import. Put Drive backup on a later milestone. Do **not** mention iCloud, CloudKit, or “sync between your devices” on the Play listing unless option B or C is actually implemented.

Android Auto Backup (`android:allowBackup`) is **not** a substitute for iCloud:

- Default Auto Backup cap is about **25 MB** — photo-heavy records will not fit  
- It is opaque, not user-initiated, and still sends data off-device  
- For v1, either disable Auto Backup or back up the Room database only (exclude photos) and keep telling users to export

### 5.2 Apple IAP is not transferable without a backend

StoreKit entitlements live on the Apple Account. Play Billing entitlements live on the Google account. There is **no** supported way to honour “I already paid A$9.99 on iPhone” on Android unless you:

1. Run a developer-owned identity + receipt/purchase-token backend, and  
2. Have users sign in on both platforms  

That backend is a developer database. It contradicts the current privacy policy (“The developer does not collect, receive, sell or use the records you store in GroomCard” and “The app has no GroomCard account system”). Even a “receipt-only” server still collects Apple/Google account linkage and purchase history.

| Approach | User experience | Policy / product fit |
| --- | --- | --- |
| Independent Play purchase | iOS buyers pay again on Android | Honest, matches “no account”. State this clearly in Play listing and (later) support. |
| Promo codes / Play license testers | Only for QA | Fine for closed testing |
| Cross-platform unlock via your server | One purchase, both OSes | Requires accounts + backend; rewrite privacy first |
| Honour Apple purchase via “email us a screenshot” | Support nightmare, fraud, Play policy risk if it bypasses Play Billing for Android unlocks | Do not |

**Play policy:** digital goods that unlock app functionality **must** use Google Play Billing when distributed on Play. Do not sell the Android unlock via Stripe, a website, or Apple, and then unlock the Play-installed app.

**Recommendation:** sell **GroomCard Lifetime** again on Play as a one-time `INAPP` product, same intro/regular price intent (Play will localise). Restore via the Google account that paid. Tell iOS customers, in support copy **after** iOS review, that the unlock is per store.

### 5.3 Listing language vs privacy language

Until legal pages are updated, the live privacy policy is iOS-only (Apple photo picker, Apple Account, CloudKit, iOS share sheet). A Play listing that claims Google Drive sync, accounts, or analytics would be inconsistent with that policy **and** with Data safety.

Keep Android v1 claims inside what the current policy already says in substance:

- Records stay on the device  
- Developer does not collect them  
- Photos are chosen by the user and stored in the app  
- Reminders are on-device  
- Purchases are handled by the store  
- Exports leave the device only when the user shares them  

Swap “Apple” for “Google Play” in the **Play listing**, and update the **website** only when you are ready to describe both platforms.

---

## 6. Play Console blockers

These block upload or production, independent of feature work.

### 6.1 Developer account

- One-time **Play Console registration fee** (USD $25, confirm current amount at signup)
- Personal vs organisation account. Independent groomer-developer → personal is typical
- **Payments profile / merchant account** required to sell GroomCard Lifetime
- Tax identity: the site is `en-AU` with A$ prices. Configure Australian tax (GST) in the payments profile if that is the legal seller. Play will still convert prices per country.

Start account setup **in parallel** with coding. Identity review can take days.

### 6.2 Identity verification and package registration

New Play developers complete identity verification at signup (government ID for a personal account).

Separately, Android developer verification / package-name registration is rolling out. For a **new** Play app created after the March 2026 Play Console updates, package registration is normally automatic because new Play apps use Play App Signing. Still complete identity verification before you care about production. From **30 September 2026**, unverified developers can lose installability on certified devices in the first-wave countries (Brazil, Indonesia, Singapore, Thailand), with a wider rollout after that.

### 6.3 Play App Signing and AAB

- New apps **must** upload an **Android App Bundle (`.aab`)**, not a production APK
- **Play App Signing** is required: Google holds the app-signing key; you hold an upload key
- Generate and **back up** the upload keystore offline. Losing it means a Play support key-reset
- Never commit keystores or `keystore.properties` to git

### 6.4 Target API 36 — 31 August 2026

Official Play requirement ([Target API level](https://support.google.com/googleplay/android-developer/answer/11926878)):

> Starting 31 August 2026, new apps and app updates must target **Android 16 (API 36)** or higher (Wear / Automotive / TV / XR have different floors; GroomCard is a phone app).

Today is **21 August 2026**. That deadline is for apps you **submit**. There is no Android binary yet, so there is nothing to rush onto API 35. **Build targeting 36 from the first commit.** An extension to 1 November 2026 exists for some existing apps; do not plan a new app around an extension.

Also set `compileSdk 36` and test on an API 36 emulator, including:

- Photo Picker  
- notification permission  
- exact-alarm restrictions  
- predictive back  
- edge-to-edge

### 6.5 16 KB page size (native code)

Apps targeting API 35+ must support **16 KB memory pages** on 64-bit devices. Google’s current enforcement date for blocking non-compliant **updates** is **1 February 2027** (earlier Nov 2025 / May 2026 dates were superseded; confirm on [Support 16 KB page sizes](https://developer.android.com/guide/practices/page-sizes) before upload).

- **Pure Kotlin/Java, including Play Billing, Room, Compose:** already compliant if no `.so` files sneak in  
- **Risk:** SQLCipher, image codecs, React Native, Flutter engines, some PDF libraries  
- Tooling: Android Gradle Plugin **8.5.1+**; if you use NDK, **r28+**  
- Verify in Play Console bundle explorer (“Memory page size”) before closed testing

**Recommendation:** stay on Compose + Room + Android `PdfDocument`. Do not add Flutter/RN for a first Play build.

### 6.6 Closed testing gate (personal accounts after 13 Nov 2023)

If the Play developer account is **personal and created after 13 November 2023**, production is locked until:

1. A **closed testing** track is live (internal testing **does not count**)  
2. At least **12 testers** are opted in through the official Play opt-in link  
3. Those 12 have been opted in **continuously for the preceding 14 days**  
4. You apply for production access from the Play Console dashboard and answer the production-readiness questions  

Organisation accounts (D-U-N-S) and personal accounts created **before** 13 November 2023 are not under this tester rule.

Practical notes:

- Testers must use real Google accounts, install from Play, and **stay opted in**  
- If the count drops below 12, the 14-day window is not met  
- Google has been checking **real usage**, not just installs — have testers actually create a dog, add a photo, and export  
- Recruit: fellow groomers, friends with Android phones, or a testing service. Do not use a farm of emulator accounts on one IP  
- Closed-test review itself can take 1–3 days before the opt-in link works  

Budget **at least three weeks** from first closed-test AAB to a production application, plus production review after that.

### 6.7 Other Console declarations that will block review if skipped

| Play Console “App content” item | Expected GroomCard answer (v1 local-only) |
| --- | --- |
| Privacy policy URL | Required. Today’s URL is iOS-specific; replace with dual-platform copy **before production**, not in this PR |
| Ads | No |
| App access | App does not restrict to a login. No “all or some functionality locked behind a reviewer login” unless you add one |
| Content ratings (IARC) | Complete the questionnaire. Professional records, no violence, no social UGC |
| Target audience | Adults 18+; not directed at children; **do not** opt into Families |
| News / COVID | No |
| Data safety | See §8 |
| Government apps | No |
| Financial features | In-app purchases (one-time unlock) only; not a wallet/banking app |
| Health | Not a health/medical app |
| Photo/video permissions declaration | Should be **unused** if you only use the Photo Picker |

---

## 7. Store listing assets

### Required to publish

| Asset | Spec | GroomCard status |
| --- | --- | --- |
| High-res icon | **512×512**, 32-bit PNG **with alpha**, ≤ 1024 KB, full square (Play rounds corners ~30%) | **Starter file generated:** [`docs/play-store-assets/hi-res-icon-512.png`](play-store-assets/hi-res-icon-512.png) downscaled from `assets/app-icon.png` (1024×1024 RGB). Source has a solid navy field, so it is a valid opaque RGBA PNG. Re-export from the original design file if you have vectors. |
| Feature graphic | **1024×500** exactly, JPEG or **24-bit PNG, no alpha** | **Missing.** Do not ship a stretched icon. Design a banner with the folder-and-dog mark, short phrase (“Remember every dog.”), and a safe centre zone (~80%). Avoid tiny type. |
| Phone screenshots | Minimum **2**, maximum 8. JPEG or 24-bit PNG **no alpha**. Each side 320–3840 px; longest side ≤ 2× shortest | **Missing** (no Android UI). Capture from an API 36 emulator. |
| Short description | ≤ **80** characters | Draft in §12 |
| Full description | ≤ **4000** characters | Draft in §12 |
| App name | ≤ **30** characters | `GroomCard` |
| Category | Choose one | **Business** (professional records). Lifestyle is a weaker fit. |
| Contact | Email, plus physical address for the developer account | Email: `support.groomcard@gmail.com`. Add a legal address in Play Console (not necessarily on the marketing site). |
| Privacy policy URL | HTTPS | `https://ryananewstead.github.io/groomcard-site/privacy/` — iOS-only until updated |
| Support URL / email | HTTPS or mailto | `https://ryananewstead.github.io/groomcard-site/support/` |

### Strongly recommended

- **4+ phone screenshots at 1080×1920** (9:16). Google’s featuring / recommendation eligibility wants at least four screenshots at ≥1080 px. Two is the publish minimum; four is the quality bar.
- Optional 7-inch and 10-inch tablet screenshots if you support tablets (Compose should, if you don’t lock orientation poorly).
- Optional promo video; not required.

### Screenshot shot list (once UI exists)

1. Dog profile with cut spec and temperament (the “Teddy” marketing card is a good composition reference)  
2. Photo history / before-after  
3. Visit + price + rebooking  
4. Customer report card / export share sheet  
5. Pricing / 3-dogs-free + lifetime unlock (without fake “best seller” badges)

Use real-looking **dummy** data, not a real client’s name, phone, or dog photo.

### Adaptive launcher icon (inside the APK, not the listing)

Play’s 512 icon is **not** the launcher icon. For Android 8+:

- Foreground: teal folder + coral/cream tabs + dog silhouette  
- Background: `#100713` or the icon’s navy  
- Keep artwork inside the 66% safe zone so circular/squircle masks don’t crop the dog

### Feature graphic

Skipped in this PR (no design pass). When you make it:

- 1024×500, no transparency  
- Brand colours from the site: background `#100713`, accent `#59d5cf`, warning/coral `#ffb07e`  
- Do not put the only title in the outer 10% — Play crops for TV and some surfaces

---

## 8. Data safety form — draft answers

Assumption for these answers: **Android v1 is local-only**, uses **Play Billing** for the lifetime unlock, uses the **Photo Picker** (no media permission), has **no** analytics/ads/crash SDK, **no** account, **no** Drive/Cloud sync, and exports only through a user-initiated sharesheet.

“Collected” means **transmitted off the device** (including via SDKs). On-device Room data, photos, and reminders are **not** collected.

### Overview questions

| Question | Answer |
| --- | --- |
| Does your app collect or share any of the required user data types? | **Yes** — declare **Purchase history** because Play Billing Library communicates purchase state off-device to Google. Client records, photos, and reminders stay on-device and are **not** declared. |
| Is all user data encrypted in transit? | **Yes** (Play Billing over TLS). |
| Do you provide a way for users to request that their data is deleted? | For declared purchase history: the developer does not keep a copy. Users manage Play purchases via their Google account; uninstalling removes local entitlement. If you later persist purchase tokens on **your** server, you must offer deletion. For on-device records (not declared): in-app delete + uninstall already exist on iOS and should exist on Android. |
| Independent security review? | **No** |

### Data types

| Type | Collect? | Share? | Required / optional | Purpose | Notes |
| --- | --- | --- | --- | --- | --- |
| Purchase history | **Yes** | **No** | Required to unlock unlimited dogs; the free 3-dog tier works without it | App functionality | Play is a **payment service**. Do **not** declare User payment info (card numbers). The app never sees PAN/CVC. Google processing IAP is not “sharing” if treated as a service provider; still declare **collection** of purchase state the Billing Library handles. |
| User payment info | No | No | — | — | Handled entirely by Google Play |
| Photos | No | No | — | — | Copied into app storage only. User-initiated share is not collection. |
| Personal info (name, email, phone) | No | No | — | — | Client contacts stay on-device. Support email is outside the app. |
| Financial info other than IAP | No | No | — | — | Visit **prices** are the groomer’s records, stored locally — not collected. |
| App activity / analytics | No | No | — | — | Do not add Crashlytics/Firebase without revising this form and the privacy policy |
| Location, contacts (device), SMS, audio, health | No | No | — | — | Do not request those permissions |
| Files and docs | No | No | — | — | Exports are user-initiated sharesheet (not declared as sharing: user-initiated action) |

### If you later add Google Drive backup

You must **re-submit** Data safety before that version ships, likely adding Photos, Personal info, and App activity (or Files and docs) as **collected**, purpose App functionality, **optional**, encrypted in transit, with a deletion story (user disconnects Drive / deletes the backup). That is a product change, not a form tweak.

### Privacy policy link

Play will not show Data safety without a privacy policy URL. Using the current iOS policy for a closed test of a local-only Android build is imperfect but closer than a missing URL. **Do not go to production** until the policy names Android, Play Billing, and Photo Picker (see §11).

---

## 9. Permissions

Goal: a short, boring manifest. Extra permissions trigger extra Play declarations and user distrust.

### Use

| Permission / API | When | How |
| --- | --- | --- |
| `com.android.vending.BILLING` | Lifetime unlock | Play Billing Library; added by the dependency |
| `POST_NOTIFICATIONS` (runtime, API 33+) | Rebooking reminders | Ask **in context** when the user first sets a rebooking date. If denied, save the date anyway and explain in Settings. |
| Photo Picker (`PickVisualMedia`) | Adding dog/visit photos | **No** `READ_MEDIA_*` permission on API 33+. Use the [Android Photo Picker](https://developer.android.com/training/data-storage/shared/photopicker). On older APIs, use the androidx Play services backports rather than broad storage. |
| `WAKE_LOCK` (if AlarmManager needs it) | Optional | Prefer WorkManager; avoid a foreground service |

### Do not use

| Permission | Why it is a problem for GroomCard |
| --- | --- |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` / `READ_EXTERNAL_STORAGE` | Photo and Video Permissions policy; Data safety photo collection; Play asks why you need all photos. The iOS app explicitly uses the system picker to avoid this. |
| `MANAGE_EXTERNAL_STORAGE` | All-files access is essentially banned for this category |
| `READ_MEDIA_VISUAL_USER_SELECTED` | Only if you abandon Photo Picker for the older photo grid |
| `USE_EXACT_ALARM` | Reserved for alarm/calendar apps. GroomCard reminders are rebooking nudges, not alarms. |
| `SCHEDULE_EXACT_ALARM` | Special-access screen; easy policy rejection. Use **inexact** alarms. Disclose on support that reminders may fire in a window, not to the minute. |
| `CAMERA` | Not claimed on iOS (picker only). Do not add a camera permission unless you also add in-app capture **and** update privacy/support. |
| `ACCESS_FINE_LOCATION` / Contacts / SMS | Unrelated; would contradict “no tracking” |
| `QUERY_ALL_PACKAGES` | Not needed |
| Advertising ID / `com.google.android.gms.permission.AD_ID` | Declare **no advertising ID**; keep Ads SDK out of Gradle |

### Exact alarms and reminders

iOS can schedule a local notification for a future rebooking date with high reliability. Android 12–16 progressively restrict exact alarms.

**v1 design:**

- Store `rebookOn` in Room  
- Schedule an inexact `AlarmManager.setAndAllowWhileIdle` or a `WorkManager` one-time work at the rebook date  
- Show a notification: “Teddy is due for a groom”  
- Reschedule on boot (`RECEIVE_BOOT_COMPLETED` **is** justified if you use AlarmManager — declare it in the manifest and expect a Play question)

Do not promise “6 weeks at 9:00 sharp” in the Play listing.

---

## 10. Play Billing (mandatory for the lifetime unlock)

Play’s payments policy: if the app is distributed on Google Play and unlocks digital functionality (unlimited dogs), **Google Play Billing is mandatory**.

### Product setup

| Field | Suggested value |
| --- | --- |
| Product ID | `groomcard_lifetime` (immutable; pick carefully) |
| Type | One-time product (`INAPP`), **not** a subscription |
| Default price | Match intro **A$9.99**; plan a Play price change to ~A$19.99 effective 1 December 2026 |
| Purchase type | Non-consumable behaviour: acknowledge, **never consume** |
| Restore | Settings → Restore purchase → `queryPurchasesAsync(QueryPurchasesParams.inapp)` while the user is signed into the paying Google account |

### Implementation rules

- Use the current Play Billing Library (7.x or whatever is current at implementation)  
- Call `queryProductDetails` before showing the price (do not hard-code “A$9.99” as the only displayed price; Play localises)  
- Acknowledge purchases  
- License-test with Gmail accounts in Play Console before real charges  
- Handle `ITEM_ALREADY_OWNED` as success + restore  
- Gate: `dogCount < 3 \|\| hasLifetimeEntitlement`  
- Offline: cache entitlement locally after a successful query, but re-query when the app is online so refunds/revocations apply  

### What not to do

- Do not unlock via a website payment  
- Do not “restore Apple purchase” inside the Play app  
- Do not use a subscription product to mimic a lifetime price (that would contradict “No subscription” on the site)

---

## 11. Website / legal gaps

Live pages are **iOS-only**. Examples:

- Privacy: Apple photo picker, Apple Account, CloudKit, iOS sharing interface, iPhone notifications  
- Support: iPhone model / iOS version, Restore Purchase on Apple Account, iCloud Drive toggles, iOS share sheet  

**Do not edit `privacy/index.html` or `support/index.html` in this PR.** Those URLs are the App Store Connect marketing/legal links while GroomCard iOS is in review. A drive-by rewrite could change the reviewer’s copy mid-review.

### When iOS review is finished (later PR)

Update, in one coordinated change:

1. Privacy policy — add an Android / Google Play section: Photo Picker, Play Billing, on-device notifications, no CloudKit, optional Drive only if built, still no developer database  
2. Support — Android restore (Google account), notification settings, Photo Picker, sharesheet, boot/reminder caveats  
3. Homepage badges — today “Optional private iCloud” is iOS-specific; either split by platform or add “Android: on-device, export for backup”  
4. Effective date bump  

Until that ships, **do not send a production Android build** that would make the Play-linked privacy policy inaccurate.

Draft Android paragraphs (for that **future** PR, not this one) can live in the iOS-complete privacy policy as an extra section. They should not go live now.

### Other site gaps (non-blocking for a docs PR)

- No Play badge yet (correct — no Android app)  
- No custom domain; GitHub Pages is fine for policy URLs  
- Support asks for iPhone model / iOS version only  

---

## 12. Recommended sequence to ship Android

Keep iOS review isolated. Do website legal updates last among customer-facing steps, not first.

1. **Play Console (now, parallel)**  
   Create/verify the developer account, identity, payments profile, tax. You can do this without an APK.

2. **Product lock**  
   Confirm: local-only v1, independent Play lifetime product, no cross-store restore, no backend. Write that on the Android repo README so agents do not “helpfully” add Firebase.

3. **New Android repository**  
   Do not put Gradle sources in `groomcard-site`. Site stays Pages-only. Grant the future Android agent access to `GroomCard-ios` if you want a true port rather than a clean-room rebuild.

4. **If iOS source becomes available**  
   Map real models, free-tier rules, PDF layout, and edge cases. Until then, rebuild from this document + the site.

5. **Implement v1**  
   Compose + Room + Photo Picker + inexact reminders + CSV/PDF sharesheet + Play Billing + 3-dog gate. `targetSdk 36`. No analytics. No `READ_MEDIA_IMAGES`.

6. **Listing kit**  
   Replace the starter 512 icon if needed; design 1024×500 feature graphic; capture 4× 1080×1920 screenshots; paste §13 copy; complete IARC / Data safety from §8.

7. **Internal test**  
   Upload AAB, Play App Signing, license testers for a $0.00 or test purchase.

8. **Closed test**  
   12 real Android users, 14 continuous days, actual usage. Support email as feedback URL.

9. **Legal pages (after iOS review)**  
   Dual-platform privacy + support. Point Play at the same URLs.

10. **Apply for production**  
    Then production review. Expect policy questions on Billing, Data safety, and notifications.

11. **Post-launch**  
    Price bump 1 December 2026 in **both** stores. Optional Drive backup as 1.1.

---

## 13. Draft Play listing copy

Character counts are inclusive of spaces. Review again after any edit.

### App name (30)

```
GroomCard
```

(9 characters)

### Short description — recommended (80 max)

```
Private grooming records for independent dog groomers. 3 dogs free.
```

(67 characters)

Alternates:

```
Client, cut, photo and visit records for independent dog groomers.
```

(66 characters)

```
Remember every dog. Private records, one-time unlock, no ads.
```

(61 characters)

Do **not** mention iCloud, Apple, or subscriptions in the short description.

### Full description (4000 max)

```
GroomCard keeps client details, cut specifications, handling notes, photos, visits and prices close at hand—without turning into a full salon system.

Built for independent and mobile dog groomers who need the useful details in front of them, with full history one tap away.

WHAT YOU CAN RECORD
• Client and dog profiles — contact details, breed, temperament, allergies and handling notes together
• Cut specifications — blade numbers, comb lengths, products and finishing notes so you can repeat the finish
• Photo history — before, after and follow-up photos attached to each dog
• Visits and report cards — track prices and rebooking dates, then create a polished customer report card
• Portable records — export CSV and PDF whenever you need a backup or a copy outside the app

SIMPLE PRICING
Create complete records for up to three dogs, including visits, photos and report cards. Unlock unlimited dogs with GroomCard Lifetime, a one-time Play purchase. No subscription.

Introductory lifetime price: A$9.99. Regular A$19.99 scheduled from 1 December 2026. Play prices can vary by region.

Restore your unlock from Settings while signed in to the Google account that made the purchase. An Apple App Store purchase does not unlock the Android app.

PRIVATE BY DESIGN
GroomCard has no GroomCard account, advertising or third-party analytics. Your grooming records stay on your device. The developer does not collect them.

Photos you choose are copied into your GroomCard records using the Android photo picker. Rebooking reminders use on-device notifications you can control in system settings. If you export or share a file, the destination you pick controls that copy.

GroomCard is a professional record-keeping tool for pet groomers and is not directed to children.

NEED HELP?
Email support.groomcard@gmail.com
Privacy policy and troubleshooting: https://ryananewstead.github.io/groomcard-site/
```

That draft is well under 4000 characters. It deliberately **omits iCloud** so a local-only Android build does not over-claim. When Drive backup ships, add one short paragraph and update Data safety / privacy together.

### Category, tags, contact

| Field | Value |
| --- | --- |
| App category | Business |
| Tags (if offered) | Pets, Productivity — only if accurate |
| Default language | English (Australia) `en-AU` |
| Support email | support.groomcard@gmail.com |
| Marketing URL | https://ryananewstead.github.io/groomcard-site/ |
| Privacy URL | https://ryananewstead.github.io/groomcard-site/privacy/ |
| Support URL | https://ryananewstead.github.io/groomcard-site/support/ |

### Content rating hints (IARC questionnaire)

Expect an **Everyone** / low-maturity rating if you answer honestly:

- No user-to-user communication, no public UGC  
- Photos are the user’s private records, not a social feed  
- No violence, gambling, ads, or location sharing  

### Store listing policy reminders

- No “Best app”, fake awards, or “#1 on Play”  
- No App Store screenshots on the Play listing  
- No subscription language  
- Show the real 3-dog limit; don’t imply the free tier is unlimited  

---

## 14. Data safety — Console walkthrough (copy/paste)

Use with §8. Paths are **Play Console → App content → Data safety** (labels shift slightly over time).

1. Privacy policy URL: `https://ryananewstead.github.io/groomcard-site/privacy/`  
2. **Does your app collect or share the required user data types?** Yes  
3. Data types collected: **Financial info → Purchase history** only  
4. Purchase history:  
   - Collected: yes  
   - Shared: no  
   - Processing is ephemeral: **no** if you cache entitlement; **yes** only if you never persist purchase data and only hit Billing in memory (Room entitlement cache means answer no)  
   - Required: yes (for unlimited dogs; app is still usable without it)  
   - Purpose: App functionality  
   - Encrypted in transit: yes  
   - Users can request deletion: see §8 — do not claim you delete Google’s purchase records  
5. Security practices: encrypted in transit **yes**; independent review **no**  
6. Confirm **no** account creation in the separate Account deletion / App access forms: the app does not offer a developer account  

Submit a new Data safety form whenever you add Drive, analytics, or a backend.

---

## 15. Helper assets in this PR

| File | Purpose |
| --- | --- |
| [`docs/play-store-assets/hi-res-icon-512.png`](play-store-assets/hi-res-icon-512.png) | Play Console high-res icon starter (512×512, RGBA PNG), scaled from `assets/app-icon.png` |
| [`docs/play-store-assets/README.md`](play-store-assets/README.md) | How the icon was made; remaining asset gaps |

Not generated: feature graphic, screenshots, adaptive-icon layers.

---

## 16. Review limitations

- No iOS source: free-tier edge cases, PDF layout, CloudKit schema, StoreKit product ID, and notification timing are inferred from the public site.  
- Play policies cited as of **21 August 2026**. Re-check target API, 16 KB, and closed-testing rules before upload; Google changes these yearly.  
- This repository cannot host the Android app without abandoning the “static Pages site” design. Use a sibling repo.

When `GroomCard-ios` is available, a follow-up should add: entity-by-entity Room schema, a screen map, StoreKit → Play product mapping from real IDs, and a test plan copied from iOS QA.
