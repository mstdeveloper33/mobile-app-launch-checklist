# 🍎 iOS App Launch Checklist (2025)

> Production-grade checklist for shipping a native iOS app (Swift / SwiftUI / UIKit) to the Apple App Store.  
> Updated for iOS 18 / Xcode 16.

---

## 📋 How to use
Check each box before submitting to App Store Connect. Items marked 🔴 are critical — do not skip.

---

## 1. Apple Developer Account & Certificates

- [ ] 🔴 Apple Developer Program membership active ($99/year)
- [ ] 🔴 Distribution certificate created in Keychain — not expired
- [ ] 🔴 App ID registered in developer.apple.com with correct Bundle ID
- [ ] 🔴 App Store provisioning profile created and downloaded
- [ ] 🔴 Provisioning profile installed in Xcode
- [ ] Distribution certificate backed up — export `.p12` and store securely
- [ ] If using Fastlane Match: `match` repo updated with new certificates if renewed
- [ ] Team membership roles set correctly in App Store Connect

> ⚠️ Distribution certificates expire in 1 year. Calendar reminder set for renewal?

---

## 2. Xcode Project Configuration

- [ ] 🔴 Bundle ID in Xcode exactly matches App ID in developer portal and App Store Connect
- [ ] 🔴 Version number (`CFBundleShortVersionString`) updated — e.g., `2.1.0`
- [ ] 🔴 Build number (`CFBundleVersion`) incremented — must be higher than last uploaded build
- [ ] 🔴 Deployment Target set to minimum supported iOS version
- [ ] `Automatically manage signing` disabled for App Store distribution
- [ ] Correct team selected under Signing & Capabilities
- [ ] Correct provisioning profile selected for Release scheme
- [ ] All app capabilities (Push Notifications, Sign in with Apple, etc.) enabled in both Xcode and developer portal
- [ ] `SWIFT_OPTIMIZATION_LEVEL` set to `Optimize for Speed [-O]` for Release
- [ ] Bitcode setting configured correctly (deprecated in Xcode 14+ — set to No)
- [ ] Warning count in Release build reviewed and addressed

---

## 3. Info.plist — Privacy & Permissions

- [ ] 🔴 All `NSUsageDescription` keys present for every permission the app uses
- [ ] 🔴 Usage descriptions explain clearly WHY the app needs the permission (Apple reviews this)
- [ ] Camera: `NSCameraUsageDescription`
- [ ] Microphone: `NSMicrophoneUsageDescription`
- [ ] Photo Library: `NSPhotoLibraryUsageDescription`, `NSPhotoLibraryAddUsageDescription`
- [ ] Location: `NSLocationWhenInUseUsageDescription` and/or `NSLocationAlwaysAndWhenInUseUsageDescription`
- [ ] Contacts: `NSContactsUsageDescription`
- [ ] Bluetooth: `NSBluetoothAlwaysUsageDescription`
- [ ] Face ID: `NSFaceIDUsageDescription`
- [ ] Tracking (ATT): `NSUserTrackingUsageDescription` (required if using IDFA / ad tracking)
- [ ] App Transport Security: no `NSAllowsArbitraryLoads: true` in production
- [ ] `UILaunchScreen` or `UILaunchStoryboardName` configured correctly
- [ ] Required device capabilities declared accurately
- [ ] Privacy manifest (`PrivacyInfo.xcprivacy`) filled in — required by Apple since 2024

---

## 4. App Icons & Assets

- [ ] 🔴 All required app icon sizes provided (use Xcode Asset Catalog)
- [ ] 🔴 App icon has no alpha channel (App Store will reject)
- [ ] 🔴 App icon is 1024×1024px for App Store (added in Xcode 13+ single image format)
- [ ] Launch screen / splash screen implemented and tested on all target devices
- [ ] All image assets provided in @1x, @2x, @3x resolutions
- [ ] No missing asset references — build shows no yellow warnings about assets

---

## 5. UI / UX

- [ ] App tested on all target device sizes (iPhone SE, iPhone 15, iPhone 15 Pro Max, iPad if applicable)
- [ ] Safe area insets respected — content not hidden behind notch, Dynamic Island, or home indicator
- [ ] Dark mode fully supported and tested
- [ ] Dynamic Type (font scaling) tested — layout works at accessibility font sizes
- [ ] VoiceOver support tested — all interactive elements have accessibility labels
- [ ] `accessibilityLabel`, `accessibilityHint` set on custom controls
- [ ] Keyboard behavior: inputs not covered when keyboard appears
- [ ] iPad split-screen tested if universal app
- [ ] Landscape orientation handled if supported, or `supportedInterfaceOrientations` restricted correctly
- [ ] Status bar style set correctly for all screens

---

## 6. Performance

- [ ] App launch time measured — Time to Interactive under 2 seconds on supported devices
- [ ] Instruments (Time Profiler) run on main user flows — no hitches > 16ms
- [ ] Memory usage profiled — no obvious leaks (Allocations + Leaks instrument)
- [ ] App does not crash on low-memory warning (`didReceiveMemoryWarning`)
- [ ] Images loaded asynchronously — main thread not blocked
- [ ] Large data processing done on background queue
- [ ] URLSession tasks not running on main thread

---

## 7. Security

- [ ] 🔴 No API keys, tokens, or secrets hardcoded in source or `Info.plist`
- [ ] 🔴 Sensitive data stored in Keychain — not UserDefaults
- [ ] 🔴 All network calls use HTTPS — ATS not disabled
- [ ] Certificate pinning implemented for critical endpoints (using `URLSession` delegate or `TrustKit`)
- [ ] Jailbreak detection implemented if app handles sensitive data
- [ ] Screen recording / screenshot protection on sensitive screens (`isHidden = true` overlay on `applicationWillResignActive`)
- [ ] Deep link URL validation — no unvalidated URL parameters executed
- [ ] WebView loads only trusted URLs — no arbitrary URL schemes
- [ ] Keychain items use appropriate accessibility constants (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly` for sensitive data)

---

## 8. Error Handling & Crash Reporting

- [ ] 🔴 Crash reporting integrated (Firebase Crashlytics, Sentry, or Bugsnag)
- [ ] `NSSetUncaughtExceptionHandler` or crash SDK initialized early in `AppDelegate`
- [ ] All network errors handled — user sees a meaningful message
- [ ] App does not crash when network is unavailable
- [ ] All optional unwrapping done safely — no force unwrap (`!`) on production paths
- [ ] All `try` operations have proper `catch` handling

---

## 9. Analytics

- [ ] Analytics SDK initialized correctly in `AppDelegate` or `@main`
- [ ] Key user events tracked (onboarding completed, first purchase, etc.)
- [ ] User ID set after login — events associated correctly
- [ ] Analytics tested in staging — events appearing in dashboard

---

## 10. Push Notifications (if used)

- [ ] APNs certificate or key (`.p8`) configured in notification service
- [ ] Push notification entitlement enabled in Xcode
- [ ] Remote notification background mode enabled if using silent notifications
- [ ] `UNUserNotificationCenter` delegate set up
- [ ] Notification permission requested at appropriate moment — not on first launch
- [ ] Notification tapped → deep link to correct screen tested
- [ ] Push notification tested on real device (simulators don't support APNs)

---

## 11. In-App Purchases (if used)

- [ ] 🔴 All products configured in App Store Connect
- [ ] 🔴 StoreKit 2 used (modern, async API) — not legacy SKProductsRequest
- [ ] Purchase, restore, and subscription management flows tested in Sandbox environment
- [ ] Sandbox test accounts set up in App Store Connect
- [ ] Receipt validation implemented server-side (or using App Store Server API)
- [ ] Subscription status handled correctly: active, expired, grace period, billing retry
- [ ] `SKErrorPaymentCancelled` handled gracefully — not treated as a real error
- [ ] "Restore Purchases" button present where required by App Store guidelines

---

## 12. App Store Connect — Metadata

- [ ] 🔴 App name (max 30 chars) finalized
- [ ] 🔴 Subtitle (max 30 chars) written
- [ ] 🔴 Privacy Policy URL live and correct
- [ ] 🔴 Support URL live and correct
- [ ] Full description (max 4000 chars) written
- [ ] Keywords (max 100 chars total, comma-separated) optimized
- [ ] Screenshots for required device sizes:
  - [ ] iPhone 6.9" (iPhone 16 Pro Max) — required
  - [ ] iPhone 6.5" (iPhone 14 Plus / 15 Plus)
  - [ ] iPhone 5.5" (iPhone 8 Plus)
  - [ ] iPad Pro 12.9" (if iPad supported)
- [ ] Screenshots accurately represent the current app — no fake UI
- [ ] Age rating questionnaire completed
- [ ] App category correct
- [ ] "What's New" section written
- [ ] If reviewer needs login: test account credentials added in Review Notes
- [ ] Any special instructions for reviewer added in Review Notes (e.g., "tap Settings → Demo Mode to bypass login")

---

## 13. TestFlight Before Submission

- [ ] 🔴 Build uploaded to TestFlight and tested by at least one person other than the developer
- [ ] Internal testers (App Store Connect team) have tested the build
- [ ] External beta tested if major new features
- [ ] All TestFlight feedback reviewed
- [ ] TestFlight build is exactly the same configuration as the App Store submission

> TestFlight builds expire after 90 days — plan your testing timeline.

---

## 14. App Review Preparation

- [ ] App complies with [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [ ] No placeholder content, lorem ipsum, or "Coming Soon" screens
- [ ] All features in screenshots are actually in the app
- [ ] If app requires account creation: easy demo account provided OR Sign in with Apple offered
- [ ] If app uses location: purpose is clear and accurate
- [ ] No references to competitor platforms (e.g., "also available on Android" in screenshots)

---

## 15. Legal & Privacy

- [ ] 🔴 Privacy Policy clearly states what data is collected
- [ ] 🔴 App Privacy Report in App Store Connect filled accurately
- [ ] `PrivacyInfo.xcprivacy` manifest included (required for third-party SDK APIs)
- [ ] ATT (App Tracking Transparency) prompt implemented if using IDFA
- [ ] GDPR: consent mechanism implemented if serving EU users
- [ ] COPPA: children's privacy handled if app targets under-13 users
- [ ] Terms of Service linked if app involves user accounts

---

*Last updated: 2025 | Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md)*
