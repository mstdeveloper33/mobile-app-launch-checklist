# 📦 General Mobile App Launch Checklist (2025)

> Platform-agnostic checklist. Applies to Flutter, Android, iOS, and React Native.  
> Use this alongside your platform-specific checklist.

---

## 1. Pre-Launch Strategy

- [ ] Target audience clearly defined
- [ ] App Store Optimization (ASO) keyword research done
- [ ] Competitor apps analyzed — positioning is clear
- [ ] Soft launch / beta plan defined (which countries, which users)
- [ ] Launch date set and communicated to stakeholders
- [ ] Press kit prepared (app description, screenshots, icon in high-res)

---

## 2. Monetization (if applicable)

- [ ] 🔴 In-app purchase or subscription products created in Play Console and App Store Connect
- [ ] 🔴 Pricing set for all target markets
- [ ] Free trial logic tested in sandbox
- [ ] Refund policy documented in Privacy Policy or Terms of Service
- [ ] Revenue attribution tracking set up (what converts users to paid?)
- [ ] Pricing page / paywall UI tested on all screen sizes

---

## 3. Backend & API Readiness

- [ ] 🔴 Production backend deployed — not the same server as staging
- [ ] 🔴 API keys and credentials are production-specific
- [ ] Backend can handle expected launch traffic — load tested if needed
- [ ] API error responses are consistent and app handles them gracefully
- [ ] API versioning in place — app won't break when backend updates
- [ ] Database backups configured
- [ ] Monitoring / alerting configured (Datadog, Better Uptime, etc.)
- [ ] Rate limiting implemented on sensitive endpoints (login, OTP)

---

## 4. Authentication (if applicable)

- [ ] Login, registration, and password reset flows tested end-to-end
- [ ] Social login (Google, Apple) tested on real devices
- [ ] "Sign in with Apple" required by Apple if other social logins offered
- [ ] Token refresh / expiry handled gracefully — user not silently logged out
- [ ] Logout clears all user data and tokens from device
- [ ] Account deletion flow implemented (required by both stores as of 2024)

---

## 5. Offline & Edge Cases

- [ ] App behavior when there is no internet connection is acceptable
- [ ] App recovers correctly when network comes back
- [ ] App handles being killed mid-operation (e.g., during a purchase)
- [ ] App handles low storage on device gracefully
- [ ] App handles low battery / power saving mode
- [ ] App tested after being backgrounded for a long time (token expiry, stale data)

---

## 6. Localization (if applicable)

- [ ] All user-facing strings externalized — no hardcoded text
- [ ] Translation files reviewed by a native speaker — not just machine translation
- [ ] RTL layout tested for Arabic, Hebrew, Persian if targeting those markets
- [ ] Date, time, and number formats correct per locale
- [ ] App name and store listing translated if targeting non-English markets
- [ ] Push notification content translated

---

## 7. Accessibility

- [ ] All interactive elements have accessibility labels
- [ ] Color contrast meets WCAG AA standard (4.5:1 for normal text)
- [ ] App navigable with keyboard / TalkBack (Android) / VoiceOver (iOS)
- [ ] Tap targets at least 48×48dp (Android) / 44×44pt (iOS)
- [ ] No information conveyed by color alone
- [ ] Animations can be reduced for users with motion sensitivity

---

## 8. Legal

- [ ] 🔴 Privacy Policy published and URL live
- [ ] 🔴 Privacy Policy accurately reflects all data collected and how it's used
- [ ] Terms of Service published if app involves user accounts or purchases
- [ ] GDPR compliance (if EU users):
  - [ ] Consent collected before non-essential data processing
  - [ ] Users can request data export
  - [ ] Users can request account/data deletion
- [ ] CCPA compliance (if California users):
  - [ ] "Do Not Sell My Personal Information" option available
- [ ] COPPA (if children under 13 might use the app):
  - [ ] Parental consent mechanism
  - [ ] No behavioral advertising
- [ ] Third-party SDK licenses reviewed — attribution required?

---

## 9. Analytics & KPIs

- [ ] Day 1, Day 7, Day 30 retention tracking set up
- [ ] Conversion funnel events instrumented (install → sign up → first action → conversion)
- [ ] Crash-free rate tracking live before launch
- [ ] App store rating / review tracking set up
- [ ] UTM tracking or referral attribution configured

---

## 10. Customer Support

- [ ] Support email or contact method visible in the app
- [ ] FAQ or help center ready before launch
- [ ] App store review response process defined — who responds and how fast?
- [ ] Crash triage process defined — who gets paged at 3am?
- [ ] Rollback plan defined — can you pull the release if something is critically wrong?

---

## 11. Launch Day Checklist

- [ ] All team members notified of go-live time
- [ ] Monitoring dashboards open (crash rate, server errors, analytics)
- [ ] App store listing reviewed one final time before publish
- [ ] Social media / announcement prepared
- [ ] First-day support person assigned and available
- [ ] Rollback plan ready — know exactly how to halt the rollout if needed

---

## 12. Post-Launch (First 48 Hours)

- [ ] Crash rate monitored — any spikes above baseline?
- [ ] App store reviews monitored — any critical issues reported?
- [ ] Server metrics monitored — any unexpected load?
- [ ] Analytics funnel reviewed — any drop-off at unexpected points?
- [ ] App store rating trend noted — baseline established

---

*Last updated: 2025 | Contributions welcome — see [CONTRIBUTING.md](../CONTRIBUTING.md)*
