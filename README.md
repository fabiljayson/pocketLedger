# Pocket Ledger

A Flutter personal-finance application project for organizing day-to-day money management. The current codebase is structured around expense tracking, budgets, categories, recurring entries, a dashboard and settings.

> **Status:** In development. The repository structure and dependencies indicate the intended feature areas; this README does not claim that every workflow is complete or production-ready.

## Feature areas

The application is organized into these feature modules:

- **Dashboard** — overview and visual summaries
- **Expenses** — expense records and transaction management
- **Budgets** — budget planning and tracking
- **Categories** — organizing financial activity
- **Recurring** — recurring transaction workflows
- **Settings** — application preferences

## Technology

| Area | Technology |
|---|---|
| Application | Flutter / Dart |
| State management | Riverpod |
| Navigation | go_router |
| Local persistence | SQLite via sqflite |
| Desktop SQLite support | sqflite_common_ffi |
| Charts | fl_chart |
| File selection and sharing | file_picker, share_plus |

## Requirements

- Flutter SDK with Dart compatible with the constraint in `pubspec.yaml` (`^3.13.5`)
- Android Studio / Android SDK for Android development
- A supported Flutter desktop toolchain if running on Linux, macOS or Windows

## Getting started

```bash
git clone https://github.com/fabiljayson/pocketLedger.git
cd pocketLedger
flutter pub get
flutter run
```

Run static analysis and tests with:

```bash
flutter analyze
flutter test
```

These commands are provided as the project validation workflow; their results have not been independently run or verified as part of this documentation update.

## Project structure

```text
lib/
├── app/
├── core/
├── database/
├── features/
│   ├── budgets/
│   ├── categories/
│   ├── dashboard/
│   ├── expenses/
│   ├── recurring/
│   └── settings/
└── main.dart
```

## Data and security

- Treat locally stored financial records as sensitive user data.
- Avoid logging transaction details, account identifiers or other personal financial information.
- Validate imported files and handle malformed input safely.
- Back up user data carefully before changing database schemas; use explicit migrations as the schema evolves.
- Do not commit real financial records, local database files, secrets or production credentials.

## Design system

[`DESIGN.md`](DESIGN.md) contains the project's design tokens and interface-preservation rules. Keep it as the reference when changing the UI.

## Validation and limitations

This README documents the repository's structure and declared dependencies. It does not certify feature completeness, data-loss protection, backup/restore behavior, platform compatibility or production security. Verify those areas with automated tests and real-device testing before release.
