# flutter-riverpod-template

A Flutter starter that lays out a **feature-first clean architecture** with Riverpod for state management and GoRouter for navigation. It gives new apps a consistent folder structure and a first feature (`auth`) to copy, so that every project starts with the same layering.

> **Status:** project skeleton. The architecture and folder conventions are in place, but most layer folders contain only barrel files and the login screen is a placeholder. There is no authentication logic, API client or test suite yet.

## What is included

| Area | Contents |
|---|---|
| **Structure** | `auth` and `shared` features, each split into `domain`, `infrastructure` and `presentation` layers, plus a `config` module |
| **State management** | `flutter_riverpod` with `ProviderScope` at the root and a `Provider<GoRouter>` |
| **Navigation** | `go_router` with a router notifier (`refreshListenable`) ready for auth-based redirects |
| **Form inputs** | `formz` inputs for email and password validation (`lib/auth/infrastructure/inputs`) |
| **Configuration** | `flutter_dotenv` wrapper (`Env`), theme module (`AppTheme`) |
| **Platforms** | Android and iOS project files |

## Architecture

```text
lib/
├── main.dart
├── config/
│   ├── constants/         # Env wrapper, constants
│   ├── router/            # GoRouter provider and refresh notifier
│   └── theme/             # AppTheme
├── auth/                  # feature
│   ├── domain/            # entities, datasource and repository contracts, services, enums
│   ├── infrastructure/    # datasource and repository implementations, models, mappers, errors, form inputs
│   └── presentation/      # providers, screens, widgets
└── shared/                # same three layers, for code reused across features
```

The dependency rule runs inward: `presentation` and `infrastructure` depend on `domain`; `domain` depends on nothing in the app. Each folder exposes a barrel file (for example `auth/domain/domain.dart`) so features import one path per layer.

To add a feature, copy the `auth/` folder structure, rename it, and register its screens in `config/router/app_router.dart`.

## Tech stack

Flutter · Dart `^3.8` · flutter_riverpod · go_router · formz · flutter_dotenv · flutter_lints

## Getting started

### Prerequisites

- Flutter SDK with Dart `^3.8.0`
- Android Studio or Xcode for device targets

### Run

```bash
git clone https://github.com/xavy26/flutter-riverpod-template.git
cd flutter-riverpod-template
cp .env.template .env
flutter pub get --no-example
flutter run
```

### Environment variables

`.env.template` lists the variables the `Env` wrapper reads:

| Variable | Description | Example |
|---|---|---|
| `API_URL` | Backend base URL | `http://localhost:3000/api` |
| `SPACE_URL` | Base URL for hosted media | `https://example.com/space` |

`Env.loadEnvs()` is commented out in `main.dart`, and `.env` is not yet declared as an asset in `pubspec.yaml`. To use these values, add `.env` under `flutter: assets:` and call `await Env.loadEnvs()` before `runApp`. The `API_URL` fallback default in `env.dart` also contains a typo (`htpp`), so set the variable explicitly.

Values loaded through `flutter_dotenv` are bundled into the app binary. Do not store secrets in `.env`.

## Quality checks

```bash
flutter analyze
```

On Flutter 3.50 this reports three informational `deprecated_member_use` hints for `package:flutter/material.dart` and no errors. There is no `test/` directory yet; add widget and unit tests per feature as you build on the template.

## Building for release

Android and iOS release builds follow the standard Flutter flow.

```bash
flutter build appbundle   # Android
flutter build ipa         # iOS
```

Before the first release, change the application ID and bundle identifier, the launcher icon and the splash screen, and configure signing (an upload keystore for Android, a team and provisioning profile in Xcode for iOS). Keep keystores and `key.properties` out of version control.

## Next steps

- Implement the auth feature end to end (repository, datasource, session provider)
- Redirect logic in the router notifier
- Dio-based HTTP client in `shared/infrastructure`
- Unit and widget tests
