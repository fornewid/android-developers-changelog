---
title: https://developer.android.com/jetpack/androidx/releases/credentials-agesignals
url: https://developer.android.com/jetpack/androidx/releases/credentials-agesignals
source: md.txt
---

> Documentation index: https://developer.android.com/jetpack/androidx/llms.txt

# Credentials Agesignals

[User Guide](https://developer.android.com/identity/age-signals.md.txt) --

| Latest Update | Stable Release | Release Candidate | Beta Release | Alpha Release |
|---|---|---|---|---|
| December 02, 2026 | - | - | - | [1.0.0-alpha01](https://developer.android.com/jetpack/androidx/releases/credentials_agesignals#1.0.0-alpha01) |

## Declaring dependencies

To add a dependency on credentials agesignals, you must add the Google Maven repository to your
project. Read [Google's Maven repository](https://developer.android.com/studio/build/dependencies#google-maven)
for more information.

Add the dependencies for the artifacts you need in the `build.gradle` file for
your app or module:

### Groovy

```groovy
dependencies {
    implementation "androidx.credentials.agesignals:agesignals:1.0.0-alpha01"
    implementation "androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    implementation("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
}
```

For more information about dependencies, see [Add build dependencies](https://developer.android.com/studio/build/dependencies).

## Feedback

Your feedback helps make Jetpack better. Let us know if you discover new issues or have
ideas for improving this library. Please take a look at the
[existing issues](https://issuetracker.google.com/issues?q=componentid:1301097+status:open)
in this library before you create a new one. You can add your vote to an existing issue by
clicking the star button.

[Create a new issue](https://issuetracker.google.com/issues/new?component=1301097&template=1773864)

See the [Issue Tracker documentation](https://developers.google.com/issue-tracker)
for more information.

## Agesignals

### Version 1.0

#### Version 1.0.0-alpha01

December 02, 2026

`androidx.credentials.agesignals:agesignals:1.0.0-alpha01` and `androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01` are released. Version 1.0.0-alpha01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/5086ec67fb0ed9263046241f1efff502af9cf5ba/credentials/agesignals).

**API Changes**

- Add `AgeSignalManager` and `AgeSignalProvider` to agesignals library ([Ib412c](https://android-review.googlesource.com/#/q/Ib412cdb6702fa4bef175b71bbb57873093dc3c27))
- Add core models, annotations, exceptions, and callbacks for Age Signals API ([Ibf71f](https://android-review.googlesource.com/#/q/Ibf71fa58fd8e6e604aec2852ca10f3f16b276f75))
- Added new libraries to add age signals support ([Iebde7](https://android-review.googlesource.com/#/q/Iebde7e4e86fb243251d0ca276b93f744584307e8))