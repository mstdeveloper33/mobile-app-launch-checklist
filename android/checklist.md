# 🤖 Android / Kotlin App Launch Checklist (2025)

> Production-grade checklist for shipping a native Android app (Kotlin + Jetpack Compose or XML) to the Google Play Store.  
> Updated for API level 35 / Android 15.

---

## 📋 How to use
Check each box before submitting. Items marked 🔴 are critical — do not skip.

---

## 1. Project Configuration

- [ ] 🔴 `applicationId` in `build.gradle` is finalized and unique
- [ ] 🔴 `versionCode` incremented from previous release
- [ ] 🔴 `versionName` matches what users will see (e.g., `"2.1.0"`)
- [ ] 🔴 `compileSdk`, `targetSdk` set to latest stable (35 for 2025)
- [ ] `minSdk` set to the minimum you actually support — don't set it too low
- [ ] No `TODO` or `FIXME` comments in code that ships to production
- [ ] All Gradle dependencies up to date — check for known CVEs
- [ ] `android:debuggable` is NOT set to `true` in release manifest
- [ ] `android:allowBackup` setting intentional — consider `false` for sensitive apps
- [ ] `lint` passes with no errors: `./gradlew lint`
- [ ] Unit tests pass: `./gradlew test`
- [ ] Instrumented tests pass: `./gradlew connectedAndroidTest`

---

## 2. Signing

- [ ] 🔴 Release keystore generated — stored securely outside the repo
- [ ] 🔴 Keystore backed up in at least two separate secure locations
- [ ] 🔴 `keystore.properties` or equivalent is in `.gitignore`
- [ ] 🔴 `signingConfig` in `build.gradle` references properties file, not hardcoded values
- [ ] 🔴 Play App Signing enrolled in Google Play Console (Google holds the app signing key; you keep the upload key)
- [ ] Built with `./gradlew bundleRelease` (AAB format — required by Play Store for new apps)
- [ ] AAB tested on a real device via `bundletool` before submission

```kotlin
// build.gradle.kts — signing config
android {
    signingConfigs {
        create("release") {
            val props = Properties()
            props.load(rootProject.file("keystore.properties").inputStream())
            keyAlias = props["keyAlias"] as String
            keyPassword = props["keyPassword"] as String
            storeFile = file(props["storeFile"] as String)
            storePassword = props["storePassword"] as String
        }
    }
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

---

## 3. Build & Obfuscation

- [ ] 🔴 `isMinifyEnabled = true` in release build type
- [ ] 🔴 `isShrinkResources = true` in release build type
- [ ] ProGuard / R8 rules added for all third-party libraries that need them
- [ ] Retrofit / Gson / Moshi rules present if used
- [ ] Hilt rules present if used
- [ ] Room rules present if used
- [ ] No important classes accidentally stripped — test release build thoroughly
- [ ] Release APK / AAB size is within acceptable range — use Android Size Analyzer
- [ ] App Bundle reviewed in Play Console's "Android vitals" after upload

---

## 4. Permissions

- [ ] 🔴 Only permissions actually needed are declared in `AndroidManifest.xml`
- [ ] 🔴 Dangerous permissions (camera, location, contacts) requested at runtime with clear rationale
- [ ] No over-broad permissions (e.g., `READ_CONTACTS` when you only need the camera)
- [ ] `QUERY_ALL_PACKAGES` permission — have a valid reason if used; Play Store scrutinizes this
- [ ] `SCHEDULE_EXACT_ALARM` — justify or replace with inexact alarms where possible
- [ ] Background location (`ACCESS_BACKGROUND_LOCATION`) — only if genuinely needed; requires extra Play review

---

## 5. App Architecture & Code Quality

- [ ] MVVM or MVI architecture used consistently
- [ ] ViewModels survive configuration changes correctly
- [ ] No direct `Context` held in ViewModel — use `ApplicationContext` or Hilt-injected resources
- [ ] Coroutines used with correct `CoroutineScope` (`viewModelScope`, `lifecycleScope`)
- [ ] No coroutines started in `GlobalScope` in production code
- [ ] LiveData / StateFlow / SharedFlow used correctly — no event loss
- [ ] Repository pattern separates data layer from UI layer
- [ ] Dependency injection set up with Hilt (or Koin)
- [ ] No `null` pointer exceptions in critical paths — Kotlin null-safety respected

---

## 6. Jetpack Compose (if used)

- [ ] Composables are stateless where possible — state hoisted to ViewModel
- [ ] `remember` and `rememberSaveable` used correctly
- [ ] `LazyColumn` / `LazyRow` used for lists — not `Column` with `forEach`
- [ ] Recomposition scope minimized — no unnecessary lambdas capturing state
- [ ] `derivedStateOf` used for derived state to prevent redundant recompositions
- [ ] Navigation with `NavHostController` set up correctly — back stack behaves as expected
- [ ] Predictive Back Gesture (Android 13+) handled correctly
- [ ] `Modifier` chain ordered correctly (size before padding, etc.)
- [ ] Theming uses Material 3 `MaterialTheme` tokens — no hardcoded colors
- [ ] Dark theme fully supported and tested

---

## 7. UI / UX

- [ ] App tested on multiple screen sizes (small, normal, large, xlarge)
- [ ] Edge-to-edge display handled (`WindowInsets` for status bar / nav bar)
- [ ] Predictive back animation supported (Android 14+)
- [ ] Splash Screen API used (`SplashScreen` from `core-splashscreen`) — not legacy theme trick
- [ ] App icon follows adaptive icon guidelines (foreground + background layers)
- [ ] All tappable targets at least 48dp × 48dp
- [ ] Content descriptions set on all images and icons for accessibility (TalkBack)
- [ ] Fonts scale correctly — layout doesn't break at 200% font size
- [ ] Keyboard doesn't cover input fields — `WindowSoftInputMode` configured correctly
- [ ] RTL layout tested if targeting Arabic, Hebrew, or Persian markets

---

## 8. Performance

- [ ] App startup time measured — cold start under 5 seconds on mid-range device
- [ ] No work on main thread (no `StrictMode` violations in debug)
- [ ] `StrictMode` enabled in debug builds and all violations resolved
- [ ] `WorkManager` used for background tasks — not raw threads or `AsyncTask`
- [ ] Database queries run on background thread (Room + coroutines)
- [ ] Large bitmaps decoded at appropriate sample size — no OOM crashes
- [ ] Memory leaks checked with LeakCanary in debug builds
- [ ] ANR (Application Not Responding) rate < 0.47% (Play Store policy threshold)
- [ ] Crash rate < 1.09% (Play Store policy threshold)

```kotlin
// Enable StrictMode in debug builds
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(
        StrictMode.ThreadPolicy.Builder()
            .detectAll()
            .penaltyLog()
            .build()
    )
    StrictMode.setVmPolicy(
        StrictMode.VmPolicy.Builder()
            .detectAll()
            .penaltyLog()
            .build()
    )
}
```

---

## 9. Security

- [ ] 🔴 No secrets or API keys in source code or `res/values`
- [ ] 🔴 Secrets stored in `EncryptedSharedPreferences` or Android Keystore
- [ ] 🔴 All network traffic over HTTPS — no cleartext HTTP in production
- [ ] Network Security Config (`network_security_config.xml`) blocks cleartext in production
- [ ] Certificate pinning implemented for critical API endpoints
- [ ] `FLAG_SECURE` set on Activity for sensitive screens (prevents screenshots)
- [ ] Root detection implemented if app handles financial/health data
- [ ] `android:exported` correctly set for all Activities, Services, Receivers in manifest
- [ ] Deep link intent filters validated — no open redirect vulnerabilities
- [ ] WebView: `setAllowFileAccess(false)`, `setJavaScriptEnabled` only if needed, validated URLs

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

---

## 10. Error Handling & Crash Reporting

- [ ] 🔴 Crash reporting integrated (Firebase Crashlytics or Sentry)
- [ ] Uncaught exception handler configured
- [ ] User-facing error messages are clear and actionable
- [ ] Network errors show retry option — not a blank screen
- [ ] All API calls handle HTTP error codes explicitly (401, 403, 404, 500)
- [ ] No `e.printStackTrace()` in production code — use proper logging

---

## 11. Analytics & Monitoring

- [ ] Analytics SDK integrated and tracking key user flows
- [ ] Firebase Performance Monitoring or equivalent added
- [ ] ANR and crash rate tracked in Play Console Android Vitals
- [ ] Key conversion events tracked (install → signup → first action)

---

## 12. Notifications

- [ ] Push notification permission requested at appropriate moment (Android 13+ requires runtime permission)
- [ ] `POST_NOTIFICATIONS` permission declared in manifest
- [ ] Notification channels created with correct importance levels (Android 8+)
- [ ] Notification icon is pure white/transparent monochrome
- [ ] Notifications deep link to correct screen on tap
- [ ] Foreground Service notification shown if using foreground services

---

## 13. Data & Storage

- [ ] Room database schema migrations handled — no `fallbackToDestructiveMigration` in production
- [ ] Sensitive data NOT stored in external storage without encryption
- [ ] SharedPreferences used only for non-sensitive preferences
- [ ] Data cleared correctly on logout — no data leaks between users
- [ ] File provider configured correctly for sharing files externally

---

## 14. Google Play Console

- [ ] 🔴 Privacy Policy URL live and linked in Play Console
- [ ] 🔴 Data safety form completed — declared data matches actual collection
- [ ] 🔴 Content rating questionnaire completed
- [ ] App screenshots uploaded (phone + tablet recommended)
- [ ] Feature graphic (1024×500) uploaded
- [ ] Short description (80 chars max) written
- [ ] Full description (4000 chars max) written
- [ ] "What's New" text written for this version
- [ ] Target API level meets Google's current requirement
- [ ] Correct app category selected
- [ ] Release notes reviewed

---

## 15. Testing Before Release

- [ ] 🔴 Release build tested on a real physical device — not emulator only
- [ ] 🔴 Fresh install tested (uninstall → install)
- [ ] 🔴 Upgrade from previous version tested
- [ ] Tested on minimum supported Android version
- [ ] Tested on latest Android version
- [ ] Internal testing track deployed in Play Console
- [ ] At least one other person tested the release build
- [ ] All in-app purchase flows tested (if applicable)
- [ ] Deep links tested from browser and other apps

---

*Last updated: 2025 | Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md)*
