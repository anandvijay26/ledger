# Lending Manager — Android App

This is a Flutter Android project implementing the core lending workflow from the supplied specification.

## Included
- Dashboard with blue banking-style header
- Business name and currency settings
- Light/dark mode
- Parties with phone/address/note
- Weekly and monthly loan creation
- Payment recording with Hand cash / UPI / Adjusted
- Monthly profit calculation
- Expenses-ready data model
- Collection/history table
- CSV export
- PDF statement export
- Full JSON backup through Android share sheet
- Local automatic persistence

## Build
Install Flutter 3.x and Android Studio, then:

    flutter pub get
    flutter run

For an APK:

    flutter build apk --release

The APK will be in:
`build/app/outputs/flutter-apk/app-release.apk`

## Cloud sync
The app is structured around an AppStore so Firebase/Firestore can be added without changing the UI model. The production shared-ledger layer should use:
- one `parties` collection/document group
- monthly `loans_YYYY_MM`
- monthly `payments_YYYY_MM`
- monthly `expenses_YYYY_MM`

Use authenticated owner/editor and viewer roles. Sync should merge by record `id`, never replace the local ledger with an empty remote copy.

## Important
The supplied project is intentionally offline-first so it can run immediately. Firebase credentials are app-specific and should not be embedded by a generated assistant without the owner's Firebase project configuration.
