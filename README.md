# Kemet Way — Multi-Language Tourism & Booking Platform

> **Architecture & Engineering Case Study** | *Source code is maintained in private repositories.*

**Kemet Way** is a responsive Flutter tourism and trip-booking application built for international travelers, supporting **instant runtime switching across 15 languages**, Firebase-backed bookings & ticketing, and PayPal checkout.

---

## Key Engineering Highlights

### 1. Instant 15-Language Localization (`l10n/`)
- Implemented an instant runtime localization switcher (`LocaleScope.setLocale`) requiring **zero app restart**, covering **15 languages**: Arabic, English, German, Spanish, French, Hindi, Italian, Japanese, Korean, Dutch, Portuguese, Russian, Swedish, Turkish, and Chinese.

### 2. Booking, Ticketing & Admin Operations
- **Firebase Integration:** Powered authentication, ticket records, and trip data with `firebase_auth` and `cloud_firestore` (`auth_and_tickets.dart`, `booking_modals.dart`).
- **Admin Management:** Dedicated `admin_page.dart` for managing bookings, trips, and customer tickets.
- **Online Payments:** Integrated **PayPal Checkout** (`paypal_checkout.dart`) via HTTP APIs alongside external booking links (`url_launcher`).

---

## Architecture & Trade-offs

- **Lightweight `InheritedWidget` / Scope Localization vs. Heavy Codegen:** Using a custom `LocaleScope` with modular per-language maps (`lang_*.dart`) enabled instantaneous in-session language toggling across Web and Mobile without forcing app reloads or build-runner overhead.

---

## Tech Stack
`Flutter` · `Dart` · `Firebase Auth` · `Cloud Firestore` · `PayPal Checkout` · `http` · `Multi-Language L10n (15 Locales)` · `Responsive Web & Mobile`

---

*© Abdullah Khairy — All Rights Reserved. Public showcase for technical review only.*
