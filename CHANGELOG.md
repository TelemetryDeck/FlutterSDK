## 5.1.2

- [iOS/macOS] The SwiftSDK has been updated to [3.0.2](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/3.0.2).

## 5.1.1

- [iOS/macOS] The SwiftSDK has been updated to [3.0.1](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/3.0.1).

## 5.1.0

- Heartbeat signals: `startHeartbeatEvents(HeartbeatFrequency.minute)` sends a `TelemetryDeck.Session.heartbeat` signal at the beginning of every minute of active use, until `stopHeartbeatEvents()` or `stop()` is called.

- [iOS/macOS] The SwiftSDK has been updated to [3.0.0-beta.10](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/3.0.0-beta.10).

- [Android] The KotlinSDK has been updated to [7.4.1](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/7.4.1).

- [BREAKING] Signals are now sent to the TelemetryDeck v3 ingest API.

- [BREAKING] Signal names and parameter keys are validated client side.

- [iOS/macOS] The `TelemetryDeck.AppInfo.bundleIdentifier` parameter is now automatically included.

- [BREAKING] [Android] A configuration rejected by `start()` completes with code `INIT_FAILED` instead of `TELEMETRY_ERROR`.

- [BREAKING] [Android] A session now starts or resumes when `start()` is called instead of when the apps enters foreground for the first time.

- [BREAKING] [Android] `TelemetryDeck.Retention.previousSessionSeconds` and `TelemetryDeck.Retention.averageSessionSeconds` count foreground time only.

- [BREAKING] [Android] `TelemetryDeck.Acquisition.firstSessionDate`, `TelemetryDeck.Retention.distinctDaysUsed` and `TelemetryDeck.Retention.distinctDaysUsedLastMonth` use calendar dates in UTC instead of the device's time zone.

- [Android] Signals that have not been sent yet are no longer lost when `start()` is called right after `stop()`.

- [Android] `TelemetryDeck.SDK.buildType` correctly reprents if the app has been built as  `debug` or `release`.

## 5.0.2

- [Android] The KotlinSDK has been updated to [7.3.1](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/7.3.1).

- [Android] The plugin no longer applies the `kotlin-android` Gradle plugin, which is built into AGP 9.

- [iOS/macOS] The SwiftSDK has been updated to [3.0.0-beta.6](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/3.0.0-beta.6).

- [iOS/macOS] Signals sent right after `start()` are no longer dropped while the native SDK is still initializing.

- [iOS/macOS] Signal, navigation, duration and preset event methods are ignored after `stop()`.

- [iOS/macOS] The Flutter SDK metadata parameters (`TelemetryDeck.SDK.*`) no longer log reserved-prefix errors on every signal.

- `ErrorCategory.integration` and `ErrorCategory.unknown` are deprecated. The native SDKs do not support them, so the category is omitted from the `TelemetryDeck.Error.occurred` signal on every platform. On iOS/macOS they were previously sent as a plain `category` parameter.

## 5.0.1

- [BREAKING] **Minimum platform versions have been raised:**
  - Flutter: now requires `>=3.47.0` (Dart `^3.13.0`)
  - iOS: minimum deployment target raised to **iOS 15.0** (was 13.0)
  - macOS: minimum deployment target raised to **macOS 12.0** (was 10.15)
  - Android: `minSdkVersion` raised to **24** (was 23)

- [BREAKING] **CocoaPods support has been removed.** The library requires Flutter's Swift Package Manager integration, which is enabled by default since Flutter 3.44.

- [iOS/macOS] The SwiftSDK has been updated to [3.0.0-beta.5](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/3.0.0-beta.5).

- [BREAKING] **`namespace` is now a required parameter.**

- [Android] The KotlinSDK has been updated to [7.2.0](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/7.2.0). 

- [Android] The toolchain now requires Kotlin **2.4.10**. If you pin this in your app's `build.gradle`, update `ext.kotlin_version = '2.4.10'`.

## 4.0.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/4.0.0


- **Swift Package Manager support** The iOS and macOS plugins now ship as Swift packages, so they integrate with Flutter's SwiftPM-based plugin resolution. While CocoaPods continues to work, we recommend that you try to switch to SPM as soon as possible.

- [Android] The KotlinSDK has been updated to [7.0.0](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/7.0.0).


- [BREAKING] **Minimum platform versions have been raised:**
  - Flutter: now requires `>=3.41.0`
  - iOS: minimum deployment target raised to **iOS 13.0** (was 12.0)
  - macOS: minimum deployment target raised to **macOS 10.15** (was 10.11)
  - Android: `minSdkVersion` raised to **23** (was 21)

- [Android] The toolchain has moved to Kotlin **2.3.21** and Android Gradle Plugin **9.2.1**. If you pin these in your app's `build.gradle`, update `ext.kotlin_version = '2.3.21'` and your AGP version accordingly.

## 3.0.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/3.0.0

- This update introduces the latest features from the native SDKs including:

  - it's now possible to set `floatValue`
  - added helper methods: acquiredUser, leadStarted, leadConverted, onboardingCompleted, coreFeatureUsed, paywallShown, purchaseCompleted, referralSent, userRatingSubmitted and errorOccurred
  
- [Android] Gradle Kotlin 2.2.20 and Gradle 8.14

## 2.5.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.5.0


## 2.4.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.4.0

- This update adds support for duration signals and custom namespace configuration

## 2.3.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.3.0

- This update introduces the latest features from the native SDKs, including support for the new session tracking and acquisition parameters.

- The SwiftSDK for macOS has been updated to version [2.9.1](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/2.9.1)
- The SwiftSDK for iOS has been updated to version [2.9.1](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/2.9.1)
- The KotlinSDK for Android has been updated to [6.0.1](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/6.0.1)

## 2.2.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.2.0

## 2.1.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.1.0

- It's now possible to set defaultSignalPrefix, defaultParameterPrefix as well as a map of defaultParameters in the `TelemetryManagerConfiguration` class. This allows you to set default values for all signals and parameters sent by the SDK.

- The SwiftSDK for macOS has been updated to version [2.7.2](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/2.7.2)
- The SwiftSDK for iOS has been updated to version [2.7.2](https://github.com/TelemetryDeck/SwiftSDK/releases/tag/2.7.2)
- The KotlinSDK for Android has been updated to [4.1.0](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/4.1.0)

### Notes

- The minimum Kotlin compiler version has been raised to [2.0.21](https://kotlinlang.org/docs/releases.html#release-details) and can be configured by setting `ext.kotlin_version = '2.0.21'` in your `build.gradle` file.

## 2.0.1

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.0.1
- The SwiftSDK for macOS has been updated to the latest version
- Added the option to provide a custom salt for macOS targets

## 2.0.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/2.0.0
- The KotlinSDK has been updated to [version 4.0.2](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/4.0.2) introducing automatic generation of random user identifiers ([link](https://github.com/TelemetryDeck/KotlinSDK/issues/14)) and other improvements.
- Added the option to provide a custom salt for consistent user identifiers.

## 1.0.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/1.0.0
- This version introduces the Grand Rename for all native SDKs. You can read more about the motivation behind these changes [here](https://telemetrydeck.com/docs/articles/grand-rename/).
- Upgrade to the latest Kotlin SDK version introducing a new `TelemetryDeck` class and [more](https://github.com/TelemetryDeck/KotlinSDK/releases/tag/3.0.3).
- Upgrade to the latest Swift SDK version with [various improvements](https://github.com/TelemetryDeck/SwiftSDK/compare/2.2.4...2.6.1).

## 0.6.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.6.0
- Update coordinates for Kotlin SDK to Maven Central

## 0.5.1

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.5.1
- Fix a possible crash when calling `stop()`.

## 0.5.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.5.0
- Add support for navigation signals
- Upgrades to the latest version of the Swift and Kotlin SDKs

## 0.4.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.4.0
- Updated `flutter_lints` dependency
- Updated package to make it compliant with flutter package rules
- Made all calls in `Telemetrydecksdk` class static - no need to create an instance anymore
- `additionalPayload` takes a `Map<String, dynamic>`now instead of a `Map<String, String>` and values will now be stringified automatically
- [Fixes](https://github.com/TelemetryDeck/KotlinSDK/pull/27) an issue which causes signals from Android to always appear in test mode.

## 0.3.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.3.0

## 0.2.0

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.2.0

## 0.1.0

- TelemetryDeck SDK is now available for macOS apps
- Improvements to documentation and pub.dev listing

## 0.0.5

- https://github.com/TelemetryDeck/FlutterSDK/releases/tag/0.0.5

## 0.0.4

- The initial release of TelemetryDeck SDK for Flutter

## 0.0.3

- The initial release of TelemetryDeck SDK for Flutter
