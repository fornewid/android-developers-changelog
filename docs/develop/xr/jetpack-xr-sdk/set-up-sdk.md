---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/xr-headsets-icon.svg) XR Headsets [](https://developer.android.com/develop/xr/devices.md.txt#xr-headsets) ![](https://developer.android.com/static/images/develop/xr/xr-glasses-icon.svg) Wired XR Glasses [](https://developer.android.com/develop/xr/devices.md.txt#xr-glasses) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

Before you can start building, you need to set up the Jetpack XR SDK. Follow the
steps in each section to set up your development environment with the SDK.

## Check Android SDK compatibility

The Jetpack XR SDK requires your app to use an Android [`minSdk`](https://developer.android.com/build.md.txt#min-sdk) of 24 and a
[`compileSdk`](https://developer.android.com/build.md.txt#compile-sdk) of 34 or higher.

## Add library dependencies

The dependencies that your app requires depend on the types of experiences and
XR devices that you are building for. See the following sections for more
information about adding the dependencies for your app.

### Add library dependencies for immersive experiences (XR headsets and XR glasses)

First, see the following reference guides to understand necessary dependencies
and compatibility issues for each of the required libraries:

- [XR Runtime](https://developer.android.com/jetpack/androidx/releases/xr-runtime.md.txt)
- [Jetpack SceneCore](https://developer.android.com/jetpack/androidx/releases/xr-scenecore.md.txt)
- [Jetpack Compose for XR](https://developer.android.com/jetpack/androidx/releases/xr-compose.md.txt)
- [Material Design for XR](https://developer.android.com/jetpack/androidx/releases/xr-compose-material3.md.txt)
- [ARCore for Jetpack XR](https://developer.android.com/jetpack/androidx/releases/xr-arcore.md.txt)

Then, add the necessary dependencies to your app's `build.gradle.kts` file:

### Groovy

```groovy
dependencies {
    implementation "androidx.xr.runtime:runtime:1.1.0-alpha03"
    implementation "androidx.xr.scenecore:scenecore:1.1.0-alpha02"
    implementation "androidx.xr.compose:compose:1.0.0-rc01"
    implementation "androidx.xr.compose.material3:material3:1.0.0-alpha18"
    implementation "androidx.xr.arcore:arcore:1.1.0-alpha02"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.xr.runtime:runtime:1.1.0-alpha03")
    implementation("androidx.xr.scenecore:scenecore:1.1.0-alpha02")
    implementation("androidx.xr.compose:compose:1.0.0-rc01")
    implementation("androidx.xr.compose.material3:material3:1.0.0-alpha18")
    implementation("androidx.xr.arcore:arcore:1.1.0-alpha02")
}
```

#### Enable code minification (optional)

If you want to enable code minification and obfuscation using ProGuard for your
builds, you must also add a dependency on the Android Extensions for XR library.
This is required for projects using Jetpack XR `alpha05` or newer.

Add the following `compileOnly` dependency to your module's `build.gradle.kts`
file:

### Groovy

```groovy
dependencies {
    // ... other dependencies
    compileOnly "com.android.extensions.xr:extensions-xr:1.4.0"
}
```

### Kotlin

```kotlin
dependencies {
    // ... other dependencies
    compileOnly("com.android.extensions.xr:extensions-xr:1.4.0")
}
```

> [!CAUTION]
> **Caution:** You must use `compileOnly` for this dependency. Using `implementation` or `api` causes your app to break at runtime.

### Add library dependencies for augmented experiences (intelligent eyewear)

First, see the following reference guides to understand necessary dependencies
and compatibility issues for each of the required libraries:

- [XR Runtime](https://developer.android.com/jetpack/androidx/releases/xr-runtime.md.txt)
- [Jetpack Projected](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt)
- [ARCore for Jetpack XR](https://developer.android.com/jetpack/androidx/releases/xr-arcore.md.txt)
- [Jetpack Compose Glimmer](https://developer.android.com/jetpack/androidx/releases/xr-glimmer.md.txt) (for [additional dependencies for display
  glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk#display-glasses) if you're trying out glanceable UI)

Then, add the necessary dependencies to your app's `build.gradle.kts` file:

### Groovy

```groovy
dependencies {
    implementation "androidx.xr.runtime:runtime:1.1.0-alpha03"
    implementation "androidx.xr.projected:projected:1.0.0-alpha14"
    implementation "androidx.xr.arcore:arcore:1.0.0"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.xr.runtime:runtime:1.1.0-alpha03")
    implementation("androidx.xr.projected:projected:1.0.0-alpha14")
    implementation("androidx.xr.arcore:arcore:1.0.0")
}
```

> [!CAUTION]
> **Caution:** Some of these Jetpack libraries might undergo rapid changes. To promote stability while developing for intelligent eyewear, use these stated library versions even if newer versions of these Jetpack libraries have already been released, especially if you are already publishing your app to users.

#### Add additional dependencies for display glasses ( Preview)

If you're [trying out glanceable UI](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/display.md.txt) for your app on display glasses, you
also need to add the following dependencies:

### Groovy

```groovy
dependencies {
    implementation "androidx.xr.glimmer:glimmer:1.0.0-alpha22"
    implementation "androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha22"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.xr.glimmer:glimmer:1.0.0-alpha22")
    implementation("androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha22")
}
```

> [!IMPORTANT]
> **Important:** If you're already publishing your app to users on intelligent eyewear devices, declare these dependencies for a separate build variant or create a small, separate project to use for testing display glasses. This way, you won't add unnecessary dependencies to your published app.