# Regression and delivery

## Test design

Compare each applicable screen in both builds using the same dimensions, density, font scale, language, theme and sample records. Label screenshots from a previous capture as archived and give their version. For each interaction record exact input, expected visible and persisted result, actual result, and destination on Back or Cancel.

Split counts for screens, overlays, states, interaction paths, and images. List untested branches explicitly. A pixel-difference metric can flag areas for review. Verify layout and behavior directly, and only claim pixel equality if the chosen comparison actually establishes it.

Exercise:

- Fresh launch followed by onboarding, regular launch after onboarding, and cold launch in supported light and dark modes.
- Deeper routes through their normal entry point, including multiple entries to the same screen.
- Empty, loading, failure, success, cancellation and retry where those states exist.
- Validation, input focus, IME, bottom sheets, Back, overlay dismissal, and system bar insets.
- Reopening, repeated actions, rotation or background return where applicable, and preservation of in-scope data.
- Touch and gesture behavior, real permission flows, and system capability assumptions on the agreed device.

Test transient states using an observation window or a test-only capture technique. Missed launch frames are separate evidence from an app failing to open. Test normal timers independently. Verify both the explicit dismissal controls and system Back, which may close the keyboard first.

## Artifact and device verification

Use the repository's supported variant tasks. For a common Android Gradle project:

```sh
./gradlew :app:assembleDebug
adb devices -l
adb -s SERIAL install path/to/app-debug.apk
```

Run only against the agreed test serial. Inspect package identity with available Android Build Tools, verify signing, and hash the exact distributed APK. When automated replay needs a separate Android test APK, match the application variant and signing identity and inspect test assertions and the instrumentation result.

A suggested handoff contains PROJECT_HANDOFF.md, native source and wrapper, assets, a dependency and configuration guide, APK, test APK if used, baseline inventory and media, route and asset mappings, and the per-path evidence. Include authorized source specifications when available. Use relative paths for reports. Test a clean extract outside the original workspace. Verify that the recipient can open the evidence and build again from the provided source. Record missing real-device checks and whether rebuilding relied on preinstalled tools or cached dependencies.

If the release or upgrade path is in scope, verify it separately under the approved identity and signing configuration. A debug package installed beside the Flutter reference establishes an isolated test run.
