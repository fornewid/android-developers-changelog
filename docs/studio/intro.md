---
title: https://developer.android.com/studio/intro
url: https://developer.android.com/studio/intro
source: md.txt
---

> Documentation index: https://developer.android.com/studio/intro/llms.txt

Android Studio is the official Integrated Development Environment (IDE) for
Android app development. Based on the powerful code editor and developer tools
from [IntelliJ IDEA](https://www.jetbrains.com/idea/), Android
Studio offers even more features that enhance your productivity when building
Android apps, such as:

- A flexible Gradle-based build system
- A fast and feature-rich emulator
- A unified environment where you can develop for all Android devices
- Live Edit to update composables in emulators and physical devices in real time
- Code templates and GitHub integration to help you build common app features and import sample code
- Extensive testing tools and frameworks
- Lint tools to catch performance, usability, version compatibility, and other problems
- C++ and NDK support

This page provides an introduction to basic Android Studio features.
For a summary of the latest changes, see the
[Android Studio release notes](https://developer.android.com/studio/releases.md.txt).

## Project structure

![](https://developer.android.com/static/studio/images/project-android-view.png)

**Figure 1.** Project files in
**Android** view.

Each project in Android Studio contains one or more modules with source code
files and resource files. The types of modules include:

- Android app modules
- Library modules
- Google App Engine modules

By default, Android Studio displays your project files in the **Android** view,
as shown in figure 1. This view is organized by modules to provide quick
access to your project's key source files. All the build files are visible at
the top level, under **Gradle Scripts**.

Each app module contains the following folders:

- **manifests** : Contains the `AndroidManifest.xml` file.
- **kotlin+java**: Contains the Kotlin and Java source code files, including JUnit test code.
- **res**: Contains all non-code resources such as UI strings and images.

The Android project structure on disk differs from this flattened
representation. To see the actual file structure of the project, select
**Project** instead of **Android** from the **Project** menu.

For more information, see [Projects overview](https://developer.android.com/studio/projects.md.txt).

## Gradle build system

Android Studio uses Gradle as the foundation of the build system, with more
Android-specific capabilities provided by the
[Android Gradle plugin](https://developer.android.com/build/releases/gradle-plugin). This build
system runs as an integrated tool from the Android Studio menu and
independently from the command line. You can use the features of the build
system to do the following:

- Customize, configure, and extend the build process.
- Create multiple APKs for your app with different features, using the same project and modules.
- Reuse code and resources across source sets.

By employing the flexibility of Gradle, you can achieve all of this without
modifying your app's core source files.

Android Studio build files are named `build.gradle.kts` if you use
[Kotlin](https://kotlinlang.org) (recommended) or `build.gradle` if
you use [Groovy](http://groovy-lang.org). They are plain text files
that use the Kotlin or Groovy syntax to configure the build with elements
provided by the Android Gradle plugin. Each project has one top-level build file
for the entire project and separate module-level build files for each module.
When you import an existing project, Android Studio automatically generates the
necessary build files.

> [!NOTE]
> **Note:** We might reference either the `build.gradle.kts` or `build.gradle` file alone in the documentation, but they're conceptually interchangeable. For example if you see `build.gradle.kts` but you use the Groovy DSL to configure your build, you can think of it as the `build.gradle` file (and the other way around).

To learn more about the build system and how to configure your build, see
[Configure your build](https://developer.android.com/build.md.txt).

### Build variants

The build system can help you create different versions of the same app
from a single project. This is useful when you have both a free version and a
paid version of your app or if you want to distribute multiple APKs for
different device configurations on Google Play.

For more information about configuring build variants, see
[Configure build variants](https://developer.android.com/build/build-variants.md.txt).

### Resource shrinking

Resource shrinking in Android Studio automatically removes unused resources
from your packaged app and library dependencies. For example, if you add an
image or string to your project but never actually reference it in your UI,
resource shrinking safely removes that asset from your packaged app.

> [!NOTE]
> **Note:** Resource shrinking works in conjunction with code shrinking tools, such as R8.

For more information on shrinking code and resources, see
[Enable app optimization with R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt).

### Manage dependencies

Dependencies for your project are specified by name in the module-level build
script. Gradle finds dependencies and makes them available in your build. You
can declare module dependencies, remote binary dependencies, and local binary
dependencies in your `build.gradle.kts` file.

Android Studio configures projects to use the Maven Central Repository by
default. This configuration is included in the top-level build file for the
project.

For more information about configuring dependencies, read
[Add build dependencies](https://developer.android.com/build/dependencies.md.txt).

## Debug and profile tools

Android Studio helps you debug and improve the performance of your
code, including inline debugging and performance analysis tools.

### Inline debugging

Use inline debugging to enhance your code walkthroughs in the debugger view
with inline verification of references, expressions, and variable values.

Inline debug information includes:

- Inline variable values
- Objects that reference a selected object
- Method return values
- Lambda and operator expressions
- Tooltip values

To enable inline debugging, in the **Debug** window, click **Settings**
![](https://developer.android.com/static/studio/images/studio-debug-settings-icon.png) and select **Show Variable Values in Editor**.

### Layout Inspector

Layout Inspector lets you inspect a Compose layout inside a running app in an
emulator or physical device. You can use the Layout Inspector to check how
often a composable is recomposed or skipped, which can help identify issues
with your app.

To start the Layout Inspector, [run your app](https://developer.android.com/studio/run.md.txt), go to the
**Running Devices** window, and click **Toggle Layout Inspector**
![](https://developer.android.com/static/studio/images/design/start-embedded-layout-inspector.png).
If you switch among multiple devices or projects, the Layout Inspector
automatically connects to the debuggable processes running in the foreground of
the connected device.

For more information, see [Layout Inspector](https://developer.android.com/studio/debug/layout-inspector.md.txt).

### Performance profilers

Android Studio provides performance profilers so you can easily track your
app's memory and CPU usage, find deallocated objects, locate memory leaks,
optimize graphics performance, and analyze network requests.

To use performance profilers, with your app running on a device or emulator,
open the Android Profiler by selecting **View \> Tool Windows \> Profiler**.

For more information about performance profilers, see
[Profile your app performance](https://developer.android.com/studio/profile.md.txt).

### Heap dump

When profiling memory usage in Android Studio, you can simultaneously
initiate garbage collection and dump the Java heap to a heap snapshot in an
Android-specific `HPROF` binary format file. The HPROF viewer displays classes,
instances of each class, and a reference tree to help you track memory usage
and find memory leaks.

For more information about working with heap dumps, see
[Capture a heap dump](https://developer.android.com/studio/profile/capture-heap-dump.md.txt).

### Memory Profiler

Use Memory Profiler to track memory allocation and watch where objects
are being allocated when you perform certain actions. These allocations help you
optimize your app's performance and memory use by adjusting the
method calls related to those actions.

For information about tracking and analyzing allocations, see
[Heap dump overview](https://developer.android.com/studio/profile/capture-heap-dump.md.txt#heap-dump-overview).

### Data file access

The Android SDK tools, such as [Systrace](https://developer.android.com/topic/performance/tracing/command-line.md.txt) and [Logcat](https://developer.android.com/studio/debug/am-logcat),
generate performance and debugging data for detailed app analysis.

To view the available generated data files:

1. Open the Android Profile and select Past Recordings.
2. In the list of the generated files, double-click a file to view the data.
3. Right-click any HPROF files to convert them to the standard.
4. Investigate your RAM usage file format.

### Code inspections

Whenever you compile your program, Android Studio automatically runs configured
[lint](https://developer.android.com/studio/write/lint.md.txt) checks and other [IDE inspections](https://www.jetbrains.com/help/idea/2026.1/code-inspection.html) to help you easily
identify and correct problems with the structural quality of your code.

The lint tool checks your Android project source files for potential bugs and
optimization improvements for correctness, security, performance, usability,
accessibility, and internationalization.

![](https://developer.android.com/static/studio/images/lint-inspection-results.png)


**Figure 2.** The results of a lint inspection in Android Studio.

In addition to lint checks, Android Studio performs IntelliJ code
inspections and validates annotations to streamline your coding workflow.

For more information, see
[Improve your code with lint checks](https://developer.android.com/studio/write/lint.md.txt).

### Annotations in Android Studio

Android Studio supports annotations for variables, parameters, and return
values to help you catch bugs, such as null pointer exceptions and resource
type conflicts.

The Android SDK Manager packages the Jetpack Annotations
library in the Android Support Repository for use with Android Studio. Android
Studio validates the configured annotations during code inspection.

For more details about Android annotations, see
[Improve code inspection with annotations](https://developer.android.com/studio/write/annotations.md.txt).

### Log messages

When you build and run your app with Android Studio, you can view
[`adb`](https://developer.android.com/studio/command-line/adb) output and device log messages
in the [**Logcat** window](https://developer.android.com/studio/debug/am-logcat).

## Sign in to your developer account

Sign in to your developer account in Android Studio to access
additional tools that require authentication, such as Firebase and Android
Vitals in [App Quality Insights](https://developer.android.com/studio/debug/app-quality-insights.md.txt) and
[Gemini in Android Studio](https://developer.android.com/studio/preview/gemini). By signing in, you give
those tools permission to view and manage your data across Google services.

To sign in to your developer account in Android Studio, click the profile icon
![](https://developer.android.com/static/studio/images/intro/profile-icon.png) at
the end of the toolbar. Follow the prompts to provide the IDE with only the
permissions required for each feature you want to enable. If you're already
signed in, manage the permissions at **File** (**Android Studio** on macOS) \>
**Settings** \> **Tools** \> **Google Accounts**.