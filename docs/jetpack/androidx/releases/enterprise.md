---
title: https://developer.android.com/jetpack/androidx/releases/enterprise
url: https://developer.android.com/jetpack/androidx/releases/enterprise
source: md.txt
---

> Documentation index: https://developer.android.com/jetpack/androidx/llms.txt

# Enterprise

[User Guide](https://developer.android.com/work/overview) [Code Sample](https://github.com/android/enterprise-samples) Create enterprise-ready applications.

| Latest Update | Stable Release | Release Candidate | Beta Release | Alpha Release |
|---|---|---|---|---|
| December 16, 2026 | [1.1.0](https://developer.android.com/jetpack/androidx/releases/enterprise.md.txt#1.1.0) | [1.2.0-rc01](https://developer.android.com/jetpack/androidx/releases/enterprise.md.txt#1.2.0-rc01) | - | - |

## Declaring dependencies

To add a dependency on Enterprise Feedback, you must add the Google Maven repository to your
project. Read [Google's Maven repository](https://developer.android.com/studio/build/dependencies#google-maven)
for more information.

Add the dependencies for the artifacts you need in the `build.gradle` file for
your app or module:

### Groovy

```groovy
dependencies {
    def enterprise_version = "1.1.0"

    implementation "androidx.enterprise:enterprise-feedback:$enterprise_version"
    // For testing enterprise feedback in isolation
    implementation "androidx.enterprise:enterprise-feedback-testing:$enterprise_version"
}
```

### Kotlin

```kotlin
dependencies {
    val enterprise_version = "1.1.0"

    implementation("androidx.enterprise:enterprise-feedback:$enterprise_version")
    // For testing enterprise feedback in isolation
    implementation("androidx.enterprise:enterprise-feedback-testing:$enterprise_version")
}
```

For more information about dependencies, see [Add Build Dependencies](https://developer.android.com/studio/build/dependencies).

## Feedback

Your feedback helps make Jetpack better. Let us know if you discover new issues or have
ideas for improving this library. Please take a look at the
[existing issues](https://issuetracker.google.com/issues?q=componentid:606794+status:open)
in this library before you create a new one. You can add your vote to an existing issue by
clicking the star button.

[Create a new issue](https://issuetracker.google.com/issues/new?component=606794&template=1250193)

See the [Issue Tracker documentation](https://developers.google.com/issue-tracker)
for more information.

## Version 1.2

### Version 1.2.0-rc01

December 16, 2026

`androidx.enterprise:enterprise-feedback:1.2.0-rc01` and `androidx.enterprise:enterprise-feedback-testing:1.2.0-rc01` are released. Version 1.2.0-rc01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/3e55c1ad889c6c0087b0bf6720b1a970b6e8ea3b..665c8ab738a136e760f168b1ee9d17e4f5b2e66c/enterprise).

### Version 1.2.0-beta01

November 18, 2026

`androidx.enterprise:enterprise-feedback:1.2.0-beta01` and `androidx.enterprise:enterprise-feedback-testing:1.2.0-beta01` are released. Version 1.2.0-beta01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/9c8961185ed7c431b9e78870acb3393f8f27cd1e..3e55c1ad889c6c0087b0bf6720b1a970b6e8ea3b/enterprise).

### Version 1.2.0-alpha01

November 04, 2026

`androidx.enterprise:enterprise-feedback:1.2.0-alpha01` and `androidx.enterprise:enterprise-feedback-testing:1.2.0-alpha01` are released. Version 1.2.0-alpha01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/55d7bedcdcca20013223c29e0cde8d11c86970ae..9c8961185ed7c431b9e78870acb3393f8f27cd1e/enterprise).

**API Changes**

- Merged public and experimental API files for d,e,f,g-paths ([I03646](https://android-review.googlesource.com/#/q/I03646bc0839d44b40105cff9bd4662c77e0d3c50), [b/278769092](https://issuetracker.google.com/issues/278769092))

**Bug Fixes**

- Moving the default `minSdk` from API 21 to API 23 ([Ibdfca](https://android-review.googlesource.com/#/q/Ibdfca5942dbb414ca07594ba240093db14aad4df), [b/380448311](https://issuetracker.google.com/issues/380448311), [b/435705964](https://issuetracker.google.com/issues/435705964), [b/435705223](https://issuetracker.google.com/issues/435705223))
- This library now uses [JSpecify nullness annotations](https://jspecify.dev/), which are type-use. Kotlin developers should use the following compiler arguments to enforce correct usage: -Xjspecify-annotations=strict, -Xtype-enhancement-improvements-strict-mode ([I3d340](https://android-review.googlesource.com/#/q/I3d340562cef73af357f6a763dc663893f6a46be2), [b/326456246](https://issuetracker.google.com/issues/326456246))
- Fixed a `ClassCastException` or `NullPointerException` that could occur in `KeyedAppStatesService` when processing received application states. [I6909a28a](https://android-review.googlesource.com/q/I6909a28aa177923ff594652adb24d1175564d93b)

## Version 1.1.0

### Version 1.1.0

January 13, 2021

`androidx.enterprise:enterprise-feedback:1.1.0` and `androidx.enterprise:enterprise-feedback-testing:1.1.0` are released. [Version 1.1.0 contains these commits.](https://android.googlesource.com/platform/frameworks/support/+log/769082e2b0a4eed4d6ab4189c19bfa1f9cc5753b..55d7bedcdcca20013223c29e0cde8d11c86970ae/enterprise/feedback)

**Major changes since 1.0.0**

- New Features

  - New methods added which allow for callbacks to indicate success or error.
- API Changes

  - Deprecated set and setState methods which do not give feedback on error.
  - Added callback to be triggered when setting states.

### Version 1.1.0-rc01

December 2, 2020

`androidx.enterprise:enterprise-feedback:1.1.0-rc01` and `androidx.enterprise:enterprise-feedback-testing:1.1.0-rc01` are released with no changes since `1.1.0-beta01`. [Version 1.1.0-rc01 contains these commits.](https://android.googlesource.com/platform/frameworks/support/+log/f413b8be76bfa0a4d109a3afb583188c580a2aa6..769082e2b0a4eed4d6ab4189c19bfa1f9cc5753b/enterprise/feedback)

### Version 1.1.0-beta01

October 14, 2020

`androidx.enterprise:enterprise-feedback:1.1.0-beta01` and `androidx.enterprise:enterprise-feedback-testing:1.1.0-beta01` are released. [Version 1.1.0-beta01 contains these commits.](https://android.googlesource.com/platform/frameworks/support/+log/31022a2dda22705843be1199c786552a6f9f875d..f413b8be76bfa0a4d109a3afb583188c580a2aa6/enterprise/feedback)

No changes since 1.1.0-alpha02

### Version 1.1.0-alpha02

September 2, 2020

`androidx.enterprise:enterprise-feedback:1.1.0-alpha02` and `androidx.enterprise:enterprise-feedback-testing:1.1.0-alpha02` are released. [Version 1.1.0-alpha02 contains these commits.](https://android.googlesource.com/platform/frameworks/support/+log/316f882e649c600372170f013a18515f590f490d..31022a2dda22705843be1199c786552a6f9f875d/enterprise/feedback)

**New Features**

- New methods added which allow for callbacks to indicate success or error.

**API Changes**

- Deprecate set and setState methods which do not give feedback on error.
- Add callback to be triggered when setting states. ([Ic181e](https://android-review.googlesource.com/#/q/Ic181ef2ee10d00cdb281810b081957682ffe3913))

### Version 1.1.0-alpha01

August 5, 2020

`androidx.enterprise:enterprise-feedback:1.1.0-alpha01` and `androidx.enterprise:enterprise-feedback-testing:1.1.0-alpha01` are released. [Version 1.1.0-alpha01 contains these commits.](https://android.googlesource.com/platform/frameworks/support/+log/825d4a371a29f073d46f219936f7ef0f6e5f437d..316f882e649c600372170f013a18515f590f490d/enterprise/feedback)

**API Changes**

- Replaced constants for max field sizes with getters. ([I2e351](https://android-review.googlesource.com/#/q/I2e351b47a2ed16adfc0545fb9b1d7a3343b8bb92), [b/140519786](https://issuetracker.google.com/issues/140519786))

**Bug Fixes**

- Now compatible with apps targeting API 30

## Version 1.0.0

### Version 1.0.0

December 18, 2019

`androidx.enterprise:enterprise-feedback:1.0.0` and `androidx.enterprise:enterprise-feedback-testing:1.0.0` are released. [Version 1.0.0 contains these commits](https://android.googlesource.com/platform/frameworks/support/+log/3d995d2fc12e3103b5bd3a5c414dfa3987f9f76c..825d4a371a29f073d46f219936f7ef0f6e5f437d/enterprise/feedback).

**Major features in 1.0.0**

- `KeyedAppStatesReporter` allows apps to report state changes to EMMs (Enterprise Mobility Management)
- `KeyedAppStatesService` allows Device Policy Managers to receive reported state changes

### Version 1.0.0-rc01

October 9, 2019

`androidx.enterprise:enterprise-feedback:1.0.0-rc01` and `androidx.enterprise:enterprise-feedback:1.0.0-rc01` are released with no changes since `1.1.0-beta01`. [Version 1.0.0-rc01 contains these commits](https://android.googlesource.com/platform/frameworks/support/+log/4c599f151e9be0541562bc4ac98048408eac4425..3d995d2fc12e3103b5bd3a5c414dfa3987f9f76c/enterprise).

### Version 1.0.0-beta01

September 18, 2019

`androidx.enterprise:enterprise-feedback:1.0.0-beta01` and `androidx.enterprise:enterprise-feedback-testing:1.0.0-beta01` are released with no changes since `1.0.0-alpha03`. [Version 1.0.0-beta01 contains these commits](https://android.googlesource.com/platform/frameworks/support/+log/254b8b88f073fddd0c1e30b0f9e9893cbf27f4b5..64f11e5722d8a574ccb72bfb042fa89f51129c68/enterprise).

> [!NOTE]
> **Note:** This version is dependent on the Java 8 programming language. Please read [Use Java 8 language features](https://developer.android.com/studio/write/java8-support.md.txt) to learn how to use it in your project.

### Version 1.0.0-alpha03

August 7, 2019

`androidx.enterprise:enterprise-feedback:1.0.0-alpha03` and `androidx.enterprise:enterprise-feedback-testing:1.0.0-alpha03` are released. The commits included in this version can be found [here](https://android.googlesource.com/platform/frameworks/support/+log/9af0336e86be3d32abf5194cd7208e6bcc8ad693..254b8b88f073fddd0c1e30b0f9e9893cbf27f4b5/enterprise).

> [!NOTE]
> **Note:** This version is dependent on the Java 8 programming language. Please read [Use Java 8 language features](https://developer.android.com/studio/write/java8-support.md.txt) to learn how to use it in your project.

**API changes**

- `KeyedAppStatesReporter` is no longer a singleton. Use `KeyedAppStatesReporter#create` to create an instance.

### Version 1.0.0-alpha02

June 5, 2019

`androidx.enterprise:enterprise-feedback:1.0.0-alpha02` and `androidx.enterprise:enterprise-feedback-testing:1.0.0-alpha02` are released. This is the first release of `androidx.enterprise:enterprise-feedback-testing`. The commits included in this version can be found [here](https://android.googlesource.com/platform/frameworks/support/+log/b0b22bbedaad3ad1f808037a7ada92f0335a71d3..9af0336e86be3d32abf5194cd7208e6bcc8ad693/enterprise/feedback).

**New features**

- New `FakeKeyedAppStatesReporter` to be used in tests.

**API changes**

- Move `getInstance` and `initialize` from `KeyedAppStatesReporter` to new class `SingletonKeyedAppStatesReporter`.
- Rename `set` and `setImmediate` to `setStates` and `setStatesImmediate`.
- Valid severity is enforced in `KeyedAppState#build`.
- Add 'get' prefix to getters on `KeyedAppState` and `ReceivedKeyedAppState`.

### Version 1.0.0-alpha01

March 21, 2019

This the first release of `androidx.enterprise:enterprise-feedback`.

`androidx.enterprise:enterprise-feedback:1.0.0-alpha01` introduces
`KeyedAppStatesReporter` and `KeyedAppStatesService`, which allow apps to report
state changes to EMMs (Enterprise Mobility Management).

The commits included in this initial release can be found [here](https://android.googlesource.com/platform/frameworks/support/+log/b0b22bbedaad3ad1f808037a7ada92f0335a71d3/enterprise).

**Features**

- `KeyedAppStatesReporter` can be used by apps to report state changes.
- `KeyedAppStatesService` can be used by DPCs to receive and handle state changes.