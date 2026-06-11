# ⚛️ React Native / Expo App Launch Checklist (2025)

> Production-grade checklist for shipping a React Native (Expo or bare workflow) app.  
> Updated for React Native 0.76+ / Expo SDK 52+.

---

## 📋 How to use
Check each box before submitting. Items marked 🔴 are critical. Sections labeled `[Expo]` or `[Bare]` apply to the respective workflow only.

---

## 1. Project Configuration

- [ ] 🔴 `app.json` / `app.config.js` — `name`, `slug`, `version`, `bundleIdentifier` (iOS), `package` (Android) all finalized
- [ ] 🔴 Version bumped: `version` in `app.json` (user-facing) + `versionCode` (Android) + `buildNumber` (iOS)
- [ ] 🔴 All environment variables point to **production** — not staging or local
- [ ] No `console.log()` left in production code — or guarded with `__DEV__` check
- [ ] `__DEV__` flag used correctly — debug-only code not running in release
- [ ] `package.json` dependencies have no known security vulnerabilities — run `npm audit`
- [ ] Unused packages removed from `package.json`
- [ ] Metro bundler cache cleared before final production build: `npx react-native start --reset-cache`

```javascript
// Environment guard — debug logs only in dev
if (__DEV__) {
  console.log('Debug info:', data);
}
```

---

## 2. Expo-Specific Setup [Expo]

- [ ] 🔴 EAS CLI installed and logged in: `npm install -g eas-cli && eas login`
- [ ] 🔴 `eas.json` configured with `production` build profile
- [ ] 🔴 Expo project linked to EAS: `eas init`
- [ ] OTA (Over-the-Air) updates configured with correct `runtimeVersion` policy
- [ ] Push notification credentials configured in EAS: `eas credentials`
- [ ] `expo-updates` configured correctly — update URL points to production
- [ ] `app.json` `expo.extra` values are production-safe
- [ ] `eas.json` `submit` profile configured for automated store submission

```json
// eas.json
{
  "build": {
    "production": {
      "android": {
        "buildType": "app-bundle"
      },
      "ios": {
        "distribution": "store"
      }
    }
  },
  "submit": {
    "production": {}
  }
}
```

---

## 3. Android — Signing & Build

- [ ] 🔴 Release keystore generated and stored securely outside the repo
- [ ] 🔴 Keystore file path and credentials NOT committed to git
- [ ] 🔴 `android/gradle.properties` or environment variables used for signing credentials

**Expo EAS [Expo]:**
- [ ] Keystore uploaded to EAS: `eas credentials` → Android → set up keystore
- [ ] Production build triggered: `eas build --platform android --profile production`

**Bare workflow [Bare]:**
- [ ] `android/app/build.gradle` `signingConfigs` configured
- [ ] Build with: `cd android && ./gradlew bundleRelease`

- [ ] `targetSdkVersion` set to 35 (required for Play Store as of 2025)
- [ ] `minSdkVersion` correctly set (Expo SDK 52 minimum is Android 6 / API 23)
- [ ] ProGuard / R8 enabled for release builds
- [ ] AAB (not APK) used for Play Store submission

---

## 4. iOS — Signing & Build

- [ ] 🔴 Apple Developer account active
- [ ] 🔴 Bundle ID registered in Apple Developer portal
- [ ] 🔴 Distribution certificate and provisioning profile valid

**Expo EAS [Expo]:**
- [ ] iOS credentials configured: `eas credentials` → iOS → Distribution certificate
- [ ] Production IPA built: `eas build --platform ios --profile production`

**Bare workflow [Bare]:**
- [ ] Archive created in Xcode → Product → Archive
- [ ] Distributed via Xcode Organizer → App Store Connect

- [ ] Build number incremented above last uploaded build
- [ ] Info.plist privacy descriptions present for all used permissions

---

## 5. App Icons & Splash Screen

- [ ] 🔴 App icon configured in `app.json` under `expo.icon` or native asset catalogs
- [ ] 🔴 Android adaptive icon configured (`expo.android.adaptiveIcon`)
- [ ] 🔴 iOS icon is 1024×1024, no alpha channel
- [ ] Splash screen configured with `expo-splash-screen`
- [ ] `SplashScreen.preventAutoHideAsync()` called and `SplashScreen.hideAsync()` called after app is ready

```javascript
// Proper splash screen handling
import * as SplashScreen from 'expo-splash-screen';

SplashScreen.preventAutoHideAsync();

export default function App() {
  const [appIsReady, setAppIsReady] = useState(false);

  useEffect(() => {
    async function prepare() {
      try {
        await loadFonts();
        await loadInitialData();
      } catch (e) {
        console.warn(e);
      } finally {
        setAppIsReady(true);
      }
    }
    prepare();
  }, []);

  const onLayoutRootView = useCallback(async () => {
    if (appIsReady) {
      await SplashScreen.hideAsync();
    }
  }, [appIsReady]);

  if (!appIsReady) return null;
  return <RootLayout onLayout={onLayoutRootView} />;
}
```

---

## 6. Navigation

- [ ] React Navigation (or Expo Router) set up correctly
- [ ] All screens registered — no `undefined` screen names
- [ ] Deep linking configured and tested:
  - [ ] `linking` prop configured in `NavigationContainer`
  - [ ] Android: intent filter in `AndroidManifest.xml`
  - [ ] iOS: URL scheme or Universal Links in `Info.plist`
- [ ] Back behavior on Android tested — hardware back button works correctly
- [ ] Navigation state persisted correctly (or intentionally not persisted)

---

## 7. UI / UX

- [ ] App tested on multiple screen sizes (small Android, large Android, iPhone SE, iPhone Pro Max)
- [ ] `Platform.OS` checks used for platform-specific styling where needed
- [ ] `SafeAreaView` or `useSafeAreaInsets` used to avoid notch / nav bar overlap
- [ ] Dark mode supported (React Navigation `DarkTheme` applied, colors adaptive)
- [ ] `accessibilityLabel` set on interactive components
- [ ] Keyboard Avoiding View configured for forms — input not hidden by keyboard
- [ ] `ScrollView` or `FlatList` used for long content — no full-page vertical overflow

---

## 8. Performance

- [ ] 🔴 Hermes JavaScript engine enabled (default in React Native 0.70+)
- [ ] `FlatList` with `keyExtractor` and `getItemLayout` used for long lists
- [ ] `React.memo` / `useMemo` / `useCallback` used to prevent unnecessary re-renders
- [ ] Heavy components lazy-loaded with `React.lazy` + Suspense or dynamic imports
- [ ] Images optimized — use `expo-image` (not core `Image`) for caching and performance
- [ ] Bundle size checked with `react-native-bundle-visualizer` or Metro's bundle analysis
- [ ] New Architecture (Fabric + JSI) enabled if not using incompatible libraries
- [ ] Flipper removed from release builds (adds overhead)

---

## 9. Security

- [ ] 🔴 No secrets or API keys in source code or `app.json`
- [ ] 🔴 `expo-secure-store` (or `react-native-keychain`) used for tokens and sensitive data — NOT `AsyncStorage`
- [ ] 🔴 All network calls use HTTPS
- [ ] Certificate pinning implemented for critical API calls
- [ ] `AsyncStorage` used only for non-sensitive data (preferences, cache)
- [ ] OTA update signing configured — tampered updates will not be applied
- [ ] Deep link parameters validated before use

---

## 10. Error Handling & Crash Reporting

- [ ] 🔴 Crash reporting integrated (Sentry with `@sentry/react-native`, or Firebase Crashlytics)
- [ ] `ErrorBoundary` component wrapping the root navigator
- [ ] Unhandled promise rejections logged to crash reporter
- [ ] Sentry initialized before any navigation renders

```javascript
// Sentry setup in index.js / App.tsx
import * as Sentry from '@sentry/react-native';

Sentry.init({
  dsn: 'YOUR_PRODUCTION_DSN',
  enabled: !__DEV__,
  tracesSampleRate: 0.2,
});
```

---

## 11. Analytics

- [ ] Analytics SDK initialized early (`App.tsx` or entry point)
- [ ] Screen tracking set up with navigation listener
- [ ] Key conversion events tracked (sign up, purchase, feature adoption)

---

## 12. Push Notifications (if used)

- [ ] `expo-notifications` or `react-native-push-notification` set up correctly
- [ ] APNs key or certificate configured in push service
- [ ] FCM server key configured for Android
- [ ] Permission requested at appropriate moment — not on first launch
- [ ] Notification received in foreground, background, and killed state tested
- [ ] Notification tap navigates to correct screen

---

## 13. Over-the-Air Updates [Expo]

- [ ] `expo-updates` configured with production update URL
- [ ] Update policy understood — `runtimeVersion` prevents incompatible updates
- [ ] Manual update check implemented if using `checkAutomatically: "ON_LOAD"` isn't sufficient
- [ ] Rollback strategy defined — what if a bad OTA update ships?

---

## 14. Store Listing — Google Play

- [ ] 🔴 Privacy Policy URL live
- [ ] 🔴 Data safety form completed
- [ ] Short description and full description written
- [ ] Screenshots uploaded (phone + tablet)
- [ ] Content rating completed
- [ ] Target API level meets 2025 requirement (API 35)

---

## 15. Store Listing — Apple App Store

- [ ] 🔴 Privacy Policy URL live
- [ ] App Privacy report in App Store Connect completed
- [ ] Screenshots for iPhone 6.9" and 6.5" uploaded
- [ ] App name, subtitle, keywords filled
- [ ] Age rating completed
- [ ] Review notes added if tester needs demo credentials

---

## 16. Testing Before Release

- [ ] 🔴 Production build tested on real physical device (Android + iOS)
- [ ] 🔴 Fresh install tested — no leftover AsyncStorage or state from development
- [ ] Upgrade from previous version tested
- [ ] Internal test track (Play) and TestFlight (iOS) tested
- [ ] OTA update tested end-to-end if using expo-updates
- [ ] All payment flows tested in sandbox mode

---

*Last updated: 2025 | Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md)*
