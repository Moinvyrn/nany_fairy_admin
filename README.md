# Nanny Fairy Admin

The web admin panel for **Nanny Fairy**, a two-sided app where families find and book nannies (called *providers* in the code). Staff use it to see who has signed up, check who is subscribed, and approve community posts before they go live.

![Flutter](.github/badges/flutter.svg)
![Dart](.github/badges/dart.svg)
![Firebase](.github/badges/firebase-realtime-database.svg)
![Platform](.github/badges/platform-web.svg)
![License](.github/badges/license-mit.svg)

![Nanny Fairy project cover](docs/media/cover.webp)

*Cover of the Nanny Fairy project. This repository is the admin panel; the family and nanny app is a separate codebase. More on the [project page](https://portfolio.mwien.com/projects/nanny-fairy).*

## Features

- **Dashboard** with live totals of registered families and providers, read from Firebase Realtime Database.
- **Families** and **Providers** lists that stream updates in real time, with search by first name and an *All / Subscribed* filter (subscribed = `paymentInfo.status == "completed"`).
- **User details** panel: profile photo, name, email, phone, date of birth, address, post code, house number and user ID.
- **Community moderation** for both the family and the provider communities: browse posts and approve pending ones with one click (sets the post's `status` to `true`).
- Responsive layout with a side menu on desktop widths, built for Flutter Web and deployed with Firebase Hosting.

## Tech stack

- Flutter (web target) and Dart
- Firebase Core and Firebase Realtime Database
- Google Fonts (Poppins), `intl`, `fluttertoast`
- Firebase Hosting (`firebase.json`)

## Project structure

```
lib/
├── main.dart                     # Firebase init (web options) and app entry
├── views/
│   ├── main_Screen.dart          # Shell: header, side menu, dashboard
│   ├── dashboard_screen.dart     # Family / provider totals
│   ├── family_screen.dart        # Families list, search, subscription filter, details
│   ├── providers_screen.dart     # Providers list, search, subscription filter, details
│   ├── family_community.dart     # Family community posts + approve
│   ├── provider_community.dart   # Provider community posts + approve
│   └── notification.dart         # Notification icon with badge
└── Res/Components/               # Side menu, header, cards, colors, responsive helper
```

## Getting started

Requirements: Flutter SDK (Dart 3.4 or newer) and access to a Firebase project with Realtime Database.

```bash
git clone https://github.com/Moinvyrn/nany_fairy_admin.git
cd nany_fairy_admin
flutter pub get
flutter run -d chrome
```

The Firebase web config is set in `lib/main.dart`. To point the panel at your own project, replace the `FirebaseOptions` values there. The app reads the `Family`, `Providers`, `FamilyCommunityPosts` and `ProviderCommunityPosts` nodes, so your database needs the same shape as the Nanny Fairy app writes.

To deploy:

```bash
flutter build web
firebase deploy --only hosting
```

The app uses `dart:html`, so it runs on the web target only.

## About

Built by **Mueen Aly**, a mobile developer (Flutter, Swift, Kotlin) based in Islamabad, Pakistan, working remotely.

- Portfolio: [portfolio.mwien.com](https://portfolio.mwien.com)
- GitHub: [@Moinvyrn](https://github.com/Moinvyrn)

Released under the [MIT License](LICENSE).
