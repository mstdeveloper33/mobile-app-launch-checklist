# 🐦 Flutter App Launch Checklist (2025)

> Production-grade checklist for shipping a Flutter app to Google Play and Apple App Store.  
> Updated for Flutter 3.x / Dart 3.x.

---

## 📋 How to use
Check each box before submitting your app. Items marked 🔴 are critical — do not skip.

---

## 1. Project Configuration

- [ ] 🔴 `pubspec.yaml` — `name`, `version`, `description` are correctly set
- [ ] 🔴 `version` field uses correct format: `1.0.0+1` (version name + build number)
- [ ] 🔴 App name is finalized — changing it post-release is painful
- [ ] 🔴 `applicationId` (Android) and `Bundle ID` (iOS) are unique and finalized
- [ ] `flutter analyze` passes with zero errors and zero warnings
- [ ] `flutter test` passes — all unit and widget tests green
- [ ] No unused dependencies in `pubspec.yaml`
- [ ] `dart fix --apply` has been run
- [ ] Flutter and Dart SDK constraints are set correctly in `pubspec.yaml`

---

## 2. Environment & Configuration

- [ ] 🔴 All API keys, base URLs, and secrets point to **production** environment — not dev/staging
- [ ] 🔴 No hardcoded secrets, tokens, or API keys in source code
- [ ] 🔴 `.env` files or `dart-define` used for environment separation
- [ ] `kDebugMode` / `kReleaseMode` checks are used correctly
- [ ] `print()` and `debugPrint()` calls removed or guarded by `kDebugMode`
- [ ] Firebase / Supabase / backend configs are production-specific
- [ ] Remote config or feature flags set to production defaults

---

## 3. Android — Signing & Build

- [ ] 🔴 Release keystore generated and stored securely (NOT in the repo)
- [ ] 🔴 `key.properties` file is in `.gitignore`
- [ ] 🔴 `build.gradle` references keystore via `key.properties`, not hardcoded
- [ ] 🔴 App signed with production keystore, NOT the debug keystore
- [ ] 🔴 Building with `flutter build appbundle --release` (AAB preferred over APK for Play Store)
- [ ] `minSdkVersion` is set correctly (minimum supported Android version)
- [ ] `targetSdkVersion` is set to the latest stable API level (API 35+ for 2025)
- [ ] `compileSdkVersion` matches `targetSdkVersion`
- [ ] ProGuard / R8 enabled for release builds (`minifyEnabled true`)
- [ ] ProGuard rules added for any libraries that require them (Retrofit, Gson, etc.)
- [ ] App Bundle tested on a real device before submission
- [ ] Backup keystore copy stored in a secure, separate location (e.g., password manager)

```groovy
// android/app/build.gradle — signing config example
android {
    signingConfigs {
        release {
            keyAlias keystoreProperties['keyAlias']
            keyPassword keystoreProperties['keyPassword']
            storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
            storePassword keystoreProperties['storePassword']
        }
    }
    buildTypes {
        release {
            signingConfig signingConfigs.release
            minifyEnabled true
            proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
        }
    }
}
```

---

## 4. iOS — Signing & Build

- [ ] 🔴 Apple Developer account active ($99/year)
- [ ] 🔴 App ID registered in Apple Developer portal
- [ ] 🔴 Distribution certificate created and valid
- [ ] 🔴 App Store provisioning profile created and installed in Xcode
- [ ] 🔴 Bundle ID in Xcode matches App Store Connect exactly
- [ ] 🔴 Automatic signing disabled for release; manually managed
- [ ] `IPHONEOS_DEPLOYMENT_TARGET` set to minimum supported iOS version
- [ ] `Info.plist` — all required privacy usage descriptions filled in (camera, location, etc.)
- [ ] App version and build number match what's in App Store Connect
- [ ] Built with `flutter build ipa --release` and validated in Xcode Organizer
- [ ] Archive validated with no errors before upload

```bash
# Build release IPA
flutter build ipa --release

# Or build iOS without codesign (then sign in Xcode)
flutter build ios --release --no-codesign
```

---

## 5. App Icons & Splash Screen

- [ ] 🔴 App icon set for all required sizes — use `flutter_launcher_icons` package
- [ ] 🔴 No alpha channel in Android launcher icon (Play Store rejects it)
- [ ] 🔴 iOS icon — no alpha, no rounded corners (Apple adds corners automatically)
- [ ] Splash screen configured using `flutter_native_splash` package
- [ ] Android 12+ Splash Screen API used (`android:windowSplashScreenAnimatedIcon`)
- [ ] Splash screen looks correct on multiple screen sizes
- [ ] Icon tested in both light and dark mode

```yaml
# pubspec.yaml — flutter_launcher_icons config example
flutter_launcher_icons:
  android: "launcher_icon"
  ios: true
  image_path: "assets/icon/icon.png"
  min_sdk_android: 21
  adaptive_icon_background: "#FFFFFF"
  adaptive_icon_foreground: "assets/icon/icon_foreground.png"
```

---

## 6. UI & UX

- [ ] App tested on multiple screen sizes (small phone, large phone, tablet)
- [ ] Dark mode fully supported and tested
- [ ] All text strings externalized — no hardcoded user-facing strings
- [ ] Localization set up correctly if multi-language
- [ ] Date, number, and currency formats respect locale
- [ ] Back navigation behaves predictably on Android (back button, swipe)
- [ ] Deep links / App Links tested end-to-end
- [ ] Empty states, loading states, and error states designed for all key screens
- [ ] All tappable targets are at least 48dp
- [ ] Keyboard behavior: inputs don't get covered, dismiss on tap outside
- [ ] `Semantics` widgets added for accessibility (TalkBack / VoiceOver)
- [ ] App tested with large font sizes — layout doesn't break
- [ ] Contrast ratio checked for all text in light and dark mode
- [ ] Animations respect `MediaQuery.disableAnimations`

---

## 7. Performance

- [ ] 🔴 Profile mode build tested (`flutter run --profile`) — no jank on main flows
- [ ] App startup time is reasonable (under 3 seconds cold start)
- [ ] `const` constructors used wherever possible
- [ ] No unnecessary `setState` or `build()` calls — widget rebuild scope minimized
- [ ] Large images compressed and using appropriate formats (WebP where possible)
- [ ] Images use `cached_network_image` or equivalent for network assets
- [ ] Long lists use `ListView.builder` / `SliverList`, not `Column` + children
- [ ] No synchronous operations on the main isolate
- [ ] Heavy computation moved to `Isolate` or `compute()`
- [ ] Flutter DevTools flame chart reviewed — no expensive frames

---

## 8. Security

- [ ] 🔴 No API keys or secrets in source code or assets
- [ ] 🔴 `flutter_secure_storage` used for sensitive data (tokens, passwords)
- [ ] HTTPS enforced for all network calls — no plain HTTP in production
- [ ] Certificate pinning implemented for critical API endpoints (consider `dio` with custom interceptor)
- [ ] Sensitive data not stored in `SharedPreferences`
- [ ] Network calls do not log request/response bodies in release
- [ ] Jailbreak / root detection added if app handles sensitive data (e.g., `flutter_jailbreak_detection`)
- [ ] Screenshot protection enabled on sensitive screens (e.g., payment screens)
- [ ] ProGuard/R8 obfuscation enabled on Android

---

## 9. Error Handling & Crash Reporting

- [ ] 🔴 Crash reporting integrated (Firebase Crashlytics or Sentry)
- [ ] 🔴 `FlutterError.onError` configured to forward errors to crash reporter
- [ ] `PlatformDispatcher.instance.onError` configured for uncaught async errors
- [ ] User-facing error messages are helpful and non-technical
- [ ] Network errors handled gracefully — offline state communicated to user
- [ ] All `Future`s have error handling (`.catchError` or `try/catch`)

```dart
// main.dart — proper error handling setup
void main() async {
  runZonedGuarded(
    () async {
      WidgetsFlutterBinding.ensureInitialized();
      await Firebase.initializeApp();
      FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
      runApp(const MyApp());
    },
    (error, stack) => FirebaseCrashlytics.instance.recordError(error, stack, fatal: true),
  );
}
```

---

## 10. Analytics

- [ ] Analytics SDK integrated (Firebase Analytics, Mixpanel, PostHog, etc.)
- [ ] Key user flows tracked: onboarding, sign up, first action, conversion
- [ ] Crash-free rate baseline established via Crashlytics / Sentry
- [ ] Analytics tested in debug mode — events firing correctly
- [ ] User ID / session ID being set correctly after login

---

## 11. Notifications

- [ ] Push notification permissions requested at the right moment (not on app launch)
- [ ] FCM (Firebase Cloud Messaging) or APNs configured correctly
- [ ] Notification payload handling tested for foreground, background, and terminated states
- [ ] Deep link from notification opens correct screen
- [ ] Notification icon is pure white/transparent on Android (required by Android guidelines)

---

## 12. Store Listing — Google Play

- [ ] 🔴 App title (max 50 chars) finalized
- [ ] 🔴 Short description (max 80 chars) written
- [ ] 🔴 Full description (max 4000 chars) written
- [ ] 🔴 Privacy Policy URL live and accessible
- [ ] Screenshots uploaded (phone + 7-inch tablet + 10-inch tablet)
- [ ] Feature graphic (1024x500) uploaded
- [ ] App icon (512x512 PNG, no alpha) uploaded
- [ ] Content rating questionnaire completed accurately
- [ ] Target audience and content settings configured
- [ ] Data safety form completed honestly — declared data types match what app actually collects
- [ ] App category selected correctly
- [ ] Release notes (What's New) written for version

---

## 13. Store Listing — Apple App Store

- [ ] 🔴 App name (max 30 chars) finalized
- [ ] 🔴 Subtitle (max 30 chars) written
- [ ] 🔴 Description (max 4000 chars) written
- [ ] 🔴 Keywords (max 100 chars total) optimized for ASO
- [ ] 🔴 Privacy Policy URL live and accessible
- [ ] 🔴 Support URL live and accessible
- [ ] Screenshots for all required device sizes (iPhone 6.9", 6.5", 5.5"; iPad Pro if applicable)
- [ ] App preview video optional but recommended
- [ ] Age rating questionnaire completed
- [ ] Content rights declared if app uses third-party content
- [ ] "What's New" section written
- [ ] App Review notes added if reviewer needs test credentials

---

## 14. Legal & Compliance

- [ ] 🔴 Privacy Policy written and publicly accessible
- [ ] 🔴 Terms of Service written if app involves accounts or purchases
- [ ] GDPR compliance implemented if serving EU users
  - [ ] Consent banner for data collection
  - [ ] "Delete my account" / data deletion mechanism
- [ ] COPPA compliance if app may be used by children under 13
- [ ] In-app purchases use platform billing only (Apple/Google) — no bypassing
- [ ] Third-party SDKs reviewed for their own data collection practices

---

## 15. Testing Before Release

- [ ] 🔴 Full regression test on a real physical device (not just emulator)
- [ ] 🔴 Fresh install tested — no assumptions about existing data
- [ ] Upgrade from previous version tested — data migration works
- [ ] Tested on minimum supported OS version
- [ ] Tested on latest OS version
- [ ] Tested with slow network (airplane mode + wifi briefly)
- [ ] Tested with no network — offline behavior acceptable
- [ ] Internal test track (Play) or TestFlight (iOS) deployed and tested by at least one other person
- [ ] All payment flows tested end-to-end (if applicable)
- [ ] All auth flows tested: login, logout, password reset, token expiry

---

## 16. CI/CD & Release Process

- [ ] Build number incremented correctly
- [ ] Version name updated correctly
- [ ] Git tag created for release commit
- [ ] Release branch / tag pushed to remote
- [ ] Build artifacts stored securely (Codemagic, Bitrise, GitHub Actions, or similar)

---

*Last updated: 2025 | Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md)*
