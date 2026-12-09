---
name: flutter-to-native-android
description: Migrate an existing Flutter mobile frontend to a standalone native Android app. Inventory screens and behaviors from Flutter source, establish a runnable baseline, port UI and state to Compose or Views, and deliver reproducible APKs with visual and interaction regression evidence.
---

# Flutter Frontend to Native Android

Use this workflow when an existing Flutter frontend is the reference. Start from the source and a versioned runnable baseline. Flutter's Android host folder provides integration and build context, while widgets, routes, state, and rendering still require a native implementation.

## 1. Scope and prerequisites

Inspect and confirm the Flutter checkout or source archive, revision, runnable build or conditions to rebuild it, assets, desired modules, Android target, test data, and reuse permissions. Ask only about missing decisions. Accept Figma and PRDs as additional references when supplied. Ask whether required features currently use mocks, local persistence, plugins, or live services. Record conflicts between the design and observed behavior and obtain a decision before porting the affected paths.

Check the installed Flutter SDK if rebuilding the baseline. Check Android SDK, JDK, Gradle Wrapper, adb, and a test target for the native build. Reuse compatible tools already installed. For a missing required tool, name its official source, required version, installation impact, and blocked task, then obtain explicit authorization before installing. See [migration setup and mapping](references/migration.md).

Use the target repository's established native framework. For a new native project and no target preference, default to Kotlin and Compose when supported and state that assumption. Use Views when the target requires Views, Java, or compatibility with an existing component library. Implement native UI, state, and navigation. Document any explicitly agreed hybrid dependency.

## 2. Baseline and inventory

Keep a reproducible Flutter reference. Use an isolated test build or a supplied APK and record provenance, commit or package version, SHA-256, dataset, screen dimensions, density, OS, language, theme, font scale, and navigation mode. Build with independent test config and debug signing. Preserve user data by using a designated emulator and native test package ID. Keep production configuration, real advertising, and analytics emission out of test runs.

Inventory Flutter routes, tabs, dialogs, sheets, loading, empty, and failure states. Include system permissions, keyboard, back, gestures, rotation or lifecycle where applicable, and persistence. Trace state and data transitions to their source and record which capabilities use plugins. List every in-scope item in a migration matrix before implementation. Mark unavailable baseline paths and why.

## 3. Port by module

Start with one representative end-to-end module. Match screen states, typography, insets, navigation and state ownership. Reuse licensed assets and map names, logical sizes, density, and code references. Preserve Flutter validation, button states, cancellation, completion, and data behavior inside the agreed boundary.

Port one interaction module at a time. Use native APIs for approved OS capabilities. Use explicit fixtures or adapters for mock behaviors. An existing plugin may depend on platform channels, manifests, or external configuration. Confirm its supported Android replacement, and track anything unavailable as a scope gap. Treat migration of installed app data, signing identity, package identity, and live SDK configuration as separate decisions requiring explicit product authorization.

## 4. Build and regression

Build a native test APK with the project's checked-in Wrapper. Confirm its package ID, build variant, signing type, and hash, then install it on the chosen emulator or test device. Replay the same paths and capture matched Flutter and Android screenshots with comparable viewport and data. Account for OS dialogs, density and fonts, keyboard, system bars, and timed frames. Test logic with assertions independent of screenshot capture.

Check cold start, first run, repeated use, cancellation, back, returning from background, and enabled capability branches. Verify meaningful input and side effects, including state restoration and local persistence where in scope. Record each verified branch and its environment. Run cross-module regression before handing off. See [regression and delivery](references/regression-delivery.md).

## 5. Handoff

Deliver native source, build and replay instructions, an installable APK, the baseline and scope inventory, asset and route mappings, paired frames, interaction results, and known gaps. Use a single ZIP when requested. Extract it in a separate directory and rebuild using only the archive and its stated dependencies. Record what was verified on the emulator, on a physical device, and through archived evidence. Leave unavailable checks pending.

Maintain PROJECT_HANDOFF.md. Follow the project's Git rules and validate the remote only when publishing is authorized. Keep original source, design and evidence in authorized project storage.
