# Flutter Frontend to Native Android

A Codex skill for migrating the frontend of an existing Flutter app into native Android code, with an installable test APK, screen-by-screen comparison, interaction results, and a reproducible handoff.

## What it does

Use it when Flutter is the implementation baseline and Android is the target. It guides analysis of widgets, routes, state, assets, and plugins before porting modules to Compose or Views. It supports both offline demos and scoped migrations that keep agreed real capabilities.

## Dependencies

| Dependency | When needed | Official download or source |
| --- | --- | --- |
| Codex | To run the skill | [Codex](https://openai.com/codex/) |
| Flutter SDK | Only to rebuild or run the Flutter baseline from source | [Flutter install](https://docs.flutter.dev/install), [source](https://github.com/flutter/flutter) |
| Android SDK and a compatible JDK | For the native build | [Android Studio and SDK](https://developer.android.com/studio), [Temurin JDK](https://adoptium.net/temurin/releases/) |
| Gradle Wrapper | To run the version pinned by the native project | [Gradle releases](https://gradle.org/releases/) |
| adb and a device or emulator | For installation and runtime checks | [Platform Tools](https://developer.android.com/tools/releases/platform-tools), [Android Emulator](https://developer.android.com/studio/run/emulator) |

On first run, confirm Codex can load the skill. Check the pinned Flutter version if rebuilding the baseline, resolve the JDK and Android SDK from project settings, then check the Gradle Wrapper and run `adb devices -l` for the selected device. See the [first-run checks](references/migration.md). The skill requests authorization before installing required dependencies that are missing.

## Inputs

- Flutter source checkout or source archive, revision, and assets.
- Versioned runnable baseline APK or adequate build configuration and test data to reproduce it.
- Target modules, UI languages, supported devices, existing native project if any, and the intended boundaries for system or backend behavior.
- Optional approved design or PRD to supplement the baseline.

## Deliverables

- Native Android source, build instructions, asset and route mappings, and an installable debug APK.
- Baseline provenance, paired screen evidence, interaction results and open gaps.
- A recipient-verified handoff ZIP when requested.

## Install and invoke

With [Git](https://git-scm.com/downloads) installed, clone the repository into the Codex skills directory.

```sh
git clone https://github.com/ak474399-sketch/flutter-to-native-android.git "${CODEX_HOME:-$HOME/.codex}/skills/flutter-to-native-android"
```

Open a new Codex conversation and invoke `$flutter-to-native-android`.

> Use $flutter-to-native-android to migrate the Flutter project in this workspace. First map the screens and interactions from the supplied reference build. Use an independent Android test identity. Verify the native APK on the agreed emulator and deliver source, a visual comparison, and a replayable handoff ZIP.

Read the [skill](SKILL.md), [migration mapping](references/migration.md), and [regression checklist](references/regression-delivery.md).
