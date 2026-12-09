# Migration setup and mapping

## Discover what the recipient will need

| Need | Where to look | First-run check |
| --- | --- | --- |
| Flutter toolchain | Flutter version manager files, CI settings, pubspec SDK constraints and lockfile | Resolve the pinned SDK and confirm dependency availability. A supplied runnable baseline APK can serve for reference without installing Flutter. |
| Native build | Android project Gradle Wrapper, AGP plugin, Java target, Android platform and Build Tools | Resolve Java and SDK paths, check version compatibility, and run a build from a clean copy. |
| Android runtime target | adb device list and installed AVDs | Confirm chosen serial, API, ABI, boot status, and permission to use the target. |
| Fonts and art | pubspec asset declarations, density variants, font files, Material or custom glyphs | Identify licenses, actual dimensions, alpha channel, font family and weight. |
| Plugins and services | pubspec.lock, imports, calls through platform channels, Android manifest and Gradle files | Classify each as UI-only, native platform capability, mock, or real integration. Record an equivalent, gap, or separate approval. |

Official entry points are listed in the [README](../README.md). Record each missing dependency and the work it blocks. Recheck the actual capability after any authorized installation.

## Migration matrix

Record this for each in-scope unit:

```text
ID | Flutter route or screen | Entry action | State and sample data
Expected action and result | Back or cancel target | Required persistence
Android destination | Asset or integration source | Screenshot pair
Interaction evidence | Status or reason pending
```

Start with a representative flow that stresses more than appearance, such as an input screen with validation, a result and a return path. Compare the normal entry point and at least one cancellation or failure branch before expanding. For recurring logic, use the target project's natural state ownership and avoid translating every widget into its own native class.

| Flutter source | Native implementation decisions |
| --- | --- |
| Routes, Navigator, Router and nested tabs | Choose a native navigation graph or host that preserves tab state, Android Back and modal dismissal targets. |
| Provider, Riverpod, BLoC, or local widget state | Map to screen state, state holder, and repository as appropriate. Decide what survives process death and what resets. |
| SafeArea, MediaQuery and keyboard padding | Apply Android system bar and IME insets once. Verify visible actions against gesture and three-button navigation. |
| ListView, slivers and gestures | Preserve lazy loading, position restoration, scroll direction, selection and accessibility behavior. |
| Canvas, custom painters and animation | Compare frame geometry, timing, clipping and user interruption. Reuse the original asset if authorized. |
| Flutter plugins and platform channels | Use supported native APIs or SDKs for confirmed capabilities. Verify permissions and unavailable-service behavior on the correct device. |
| SharedPreferences, local database and cached files | Reproduce the local data contract for a new test install. Existing user data migration needs a separate schema and upgrade plan. |
