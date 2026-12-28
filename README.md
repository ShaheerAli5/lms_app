# Mini LMS — Offline Learning Management System

A role-based Flutter learning management prototype for teachers and students, storing application data locally using Hive.

## Features

- Teacher and student role selection and account screens
- Course list and dashboard workflows
- Teacher management of assignments, quizzes and presentations
- Student quiz attempts and assignment submissions
- Hive-backed local storage and built-in sample course data

## Technology stack

Flutter · Dart · Hive · hive_flutter · intl

## Getting started

### Prerequisites

- Flutter SDK and Dart compatible with [the project manifest](pubspec.yaml) (Dart constraint: `^3.10.1`).
- A supported device/emulator and the required platform development tools.

### Run locally

```bash
git clone https://github.com/ShaheerAli5/lms_app.git
cd lms_app
flutter pub get
flutter run
```

### Development checks

```bash
flutter analyze
flutter test
```

## Code overview

- [`lib/pages/`](lib/pages/)
- [`lib/models/`](lib/models/)
- [`lib/services/database_service.dart`](lib/services/database_service.dart)

## Project status

Offline-first prototype; data is local to the device and sample accounts/course data are not a production authentication or multi-user synchronization service.

Setup commands are provided as a development guide; a build or live deployment has not been verified as part of this documentation update.
