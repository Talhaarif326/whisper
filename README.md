# Whisper

Whisper is a Flutter messaging app with Firebase authentication, contact browsing, and real-time one-to-one conversations.

[![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![BLoC](https://img.shields.io/badge/State-flutter__bloc-5C3EE8?style=flat-square)](https://bloclibrary.dev)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)](https://firebase.google.com/)

<p align="center">
  <img src="lib/core/app_images/ChatAppLogo2.png" alt="Whisper app logo" width="140">
</p>

## Features

- Email and password sign-up, login, and password recovery through Firebase Authentication.
- Onboarding and splash flows, contact browsing, and direct messaging backed by Cloud Firestore.
- BLoC-based state management with data, domain, and presentation layers.
- Profile/settings screens, light and dark themes, and Firebase notification helpers.

## Tech stack

Flutter and Dart, `flutter_bloc`, Firebase Authentication, Cloud Firestore, and Firebase Cloud Messaging.

## Getting started

### Requirements

- Flutter SDK and a configured Android or iOS development environment.
- A Firebase project with the app's required services enabled.

### Install and configure

```bash
git clone https://github.com/Talhaarif326/whisper.git
cd whisper
flutter pub get
flutterfire configure
```

Configure the Android and/or iOS app in your Firebase project. Enable Email/Password sign-in and Cloud Firestore; configure Firebase Cloud Messaging if you want to use notifications. `flutterfire configure` generates platform-specific Firebase options for your project.

### Run

```bash
flutter run
```

## Project structure

```text
lib/
├── core/      # Shared routes, themes, widgets, and notifications
└── features/  # Authentication, onboarding, contacts, chat, and settings
```

Firebase configuration and notification delivery depend on the Firebase project and platform setup. Do not include private service-account credentials in the Flutter app.
