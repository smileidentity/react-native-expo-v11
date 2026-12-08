# Release Notes

### Unreleased

### Added
* Added `applyLocalization()` so iOS apps can show the Smile ID screens with their own translated text from the app's `Localizable.strings`. On Android, translations already come from the app's `si_*` string resources.

### 11.2.14 - Nov 27, 2026

### Fixed
* Fixed an Android crash ("Unable to destroy activity") when a screen showing a Smile ID view closed, in apps that use an older version of Jetpack Compose.

### Changed
* Bump Android SDK to [v11.2.3](https://github.com/smileidentity/android-v11/releases/tag/v11.2.3)
* Bump iOS SDK to [v11.2.4](https://github.com/smileidentity/ios/releases/tag/v11.2.4)

### 11.2.13 - Sep 10, 2026

### Changed
* Bump Android SDK to [v11.2.2](https://github.com/smileidentity/android-v11/releases/tag/v11.2.2)
* Bump iOS SDK to [v11.2.2](https://github.com/smileidentity/ios/releases/tag/v11.2.2)

### 11.2.12 - Aug 14, 2026

### Changed
* Bump Android SDK to [v11.2.1](https://github.com/smileidentity/android-v11/releases/tag/v11.2.1)
* Bump iOS SDK to [v11.2.1](https://github.com/smileidentity/ios/releases/tag/v11.2.1)

### 11.2.11 - Aug 7, 2026

### Changed
* Bump Android SDK to [v11.2.0](https://github.com/smileidentity/android-v11/releases/tag/v11.2.0)
* Bump iOS SDK to [v11.2.0](https://github.com/smileidentity/ios/releases/tag/v11.2.0)

### 11.2.10 - May 15, 2026

### Changed
* Bump Android SDK to [v11.1.11](https://github.com/smileidentity/android-v11/releases/tag/v11.1.11)
* Bump iOS SDK to [v11.1.11](https://github.com/smileidentity/ios/releases/tag/v11.1.11)

## 11.2.9 - April 15, 2026

### Changed
* Bump Android SDK to [v11.1.9](https://github.com/smileidentity/android-v11/releases/tag/v11.1.9)
* Bump iOS SDK to [v11.1.9](https://github.com/smileidentity/ios/releases/tag/v11.1.9)

### Added
* Added `forceAgentMode` option on SmartSelfie Enrollment, SmartSelfie Authentication, Document Verification, 
 Enhanced Document Verification and Biometric KYC. When enabled, the back camera is always used without showing a 
 toggle switch to the user.

### Fixed
* Set `allowNewEnroll` default value to false across Android and iOS components.

## 11.2.8 - February 17, 2026

### Fixed
* Fix `didSubmitBiometricJob` not being returned from Android Biometric KYC Job.
* Fix `extraPartnerParams` not being properly propagated on Android.

## 11.2.7 - January 23, 2026

### Changed
* Bump Android SDK to [v11.1.7](https://github.com/smileidentity/android-v11/releases/tag/v11.1.7)
* Bump iOS SDK to [v11.1.7](https://github.com/smileidentity/ios/releases/tag/v11.1.7)

## 11.2.1 - December 23, 2025

### Changed
* Renamed `selfie` return type on `SmileIDDocumentVerificationView` and  `SmileIDDocumentVerificationEnhancedView` to
 `selfieFile` to match Android and the docs. 
* Extracted result mapping logic on Android to separate extension functions.
* Bump Android SDK to [v11.1.6](https://github.com/smileidentity/android-v11/releases/tag/v11.1.6)
* Bump iOS SDK to [v11.1.5](https://github.com/smileidentity/ios/releases/tag/v11.1.5)

### Added
* Added smile sensitivity parameter for customizable selfie capture thresholds.
* Added smile sensitivity parameter to biometric and document verification.

### Fixed
* Added workaround for iOS Swift module interface verification error (`SwiftVerifyEmittedModuleInterface`) that may occur with certain Xcode versions

## 11.2.0 - October 7, 2025

### 🚀 Major Updates
* **Upgraded Expo SDK from 53 to 54** - Full compatibility with the latest Expo release
    * Updated React and React Native to the latest compatible versions
    * Updated Kotlin to version 2.1.20 and removed dependencies pinned to Kotlin 2.0.21 for Expo SDK 54 compatibility
    * Upgraded Android Gradle Plugin (AGP) to version 8.13

### Changed
* **Android SDK**: Bumped to [v11.1.2](https://github.com/smileidentity/android-v11/releases/tag/v11.1.2)
* **sample-react-native**: Updated Metro and package configuration to use a local SDK source, fixed iOS entry point, and resolved TypeScript type and path issues

### Added
* Added Dependabot for automatic dependency updates.

## 11.1.1 - August 26, 2025

### Changed
* Bump iOS to 11.1.1 (https://github.com/smileidentity/ios/releases/tag/v11.1.1)

## 11.1.0 - August 5, 2025

### Changed
* Changed `enableAutoCapture` to `AutoCapture` enum to allow partners change document capture options
* Upgraded Smile ID Android and iOS SDKs to version **v11.1.0**.
* Bumped `compileSdkVersion` to 36 and resolved related build issues.

### Added
* Added `autoCaptureTimeout` to allow partners to configure the auto-capture timeout duration.

### Removed
* Removed the default `ConsentInformation`

## 11.0.0 - July 31, 2025

* Initial Release
