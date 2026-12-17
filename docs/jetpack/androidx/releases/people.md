---
title: https://developer.android.com/jetpack/androidx/releases/people
url: https://developer.android.com/jetpack/androidx/releases/people
source: md.txt
---

> Documentation index: https://developer.android.com/jetpack/androidx/llms.txt

# People

--

| Latest Update | Stable Release | Release Candidate | Beta Release | Alpha Release |
|---|---|---|---|---|
| December 16, 2026 | - | - | - | [1.0.0-alpha01](https://developer.android.com/jetpack/androidx/releases/people.md.txt#1.0.0-alpha01) |

## Declaring dependencies

To add a dependency on people, you must add the Google Maven repository to your
project. Read [Google's Maven repository](https://developer.android.com/studio/build/dependencies#google-maven)
for more information.

Add the dependencies for the artifacts you need in the `build.gradle` file for
your app or module:

### Groovy

```groovy
dependencies {
    implementation "androidx.people:people:1.0.0-alpha01"
    implementation "androidx.people:people-client:1.0.0-alpha01"
    implementation "androidx.people:people-play-services:1.0.0-alpha01"
    implementation "androidx.people:people-testing:1.0.0-alpha01"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.people:people:1.0.0-alpha01")
    implementation("androidx.people:people-client:1.0.0-alpha01")
    implementation("androidx.people:people-play-services:1.0.0-alpha01")
    implementation("androidx.people:people-testing:1.0.0-alpha01")
}
```

For more information about dependencies, see [Add build dependencies](https://developer.android.com/studio/build/dependencies).

## Feedback

Your feedback helps make Jetpack better. Let us know if you discover new issues or have
ideas for improving this library. Please take a look at the
[existing issues](https://issuetracker.google.com/issues?q=componentid:2327310+status:open)
in this library before you create a new one. You can add your vote to an existing issue by
clicking the star button.

[Create a new issue](https://issuetracker.google.com/issues/new?component=2327310&template=2446212)

See the [Issue Tracker documentation](https://developers.google.com/issue-tracker)
for more information.

## Version 1.0

### Version 1.0.0-alpha01

December 16, 2026

`androidx.people:people:1.0.0-alpha01`, `androidx.people:people-client:1.0.0-alpha01`, and `androidx.people:people-play-services:1.0.0-alpha01` are released. Version 1.0.0-alpha01 contains [these commits](https://android.googlesource.com/platform/frameworks/support/+log/91bcefe7db71504378f3c01775fafbca1813e212/people).

**API Changes**

- Initial release of androidx.people:people and androidx.people:people-client. ([I37aab](https://android-review.googlesource.com/#/q/I37aab8b715c9ca1ea6bf70c4c210f2cbcea01760))
- Initial release of androidx.people:people. ([I9646e](https://android-review.googlesource.com/#/q/I9646ebf35c372db6847c39915844473d3535d63c))

**Bug Fixes**

- Initial release of androidx.people:people-play-services. ([I4ddce](https://android-review.googlesource.com/#/q/I4ddceecd041121d3e92c27353620e8ec51dc8fdb))
- Initial release of androidx.people:people-client. ([I653d4](https://android-review.googlesource.com/#/q/I653d4993d2ba09cdbaf35b67aa7b2c8eafaf265a))