---
title: https://developer.android.com/studio/preview/features
url: https://developer.android.com/studio/preview/features
source: md.txt
---

> Documentation index: https://developer.android.com/studio/preview/llms.txt

This page lists the new features introduced in Android Studio preview releases.
The preview builds provide early access to the latest features and improvements
in Android Studio. [You can download these preview versions](https://developer.android.com/studio/preview.md.txt).
If you encounter any problems using a preview version of Android Studio, [let us
know](https://developer.android.com/studio/report-bugs). Your bug reports help to make Android Studio better.

Canary releases contain leading edge features under active development, and are
lightly tested. While you can use Canary builds for development, be aware that
features might be added or changed. Release Candidates (RC) are the next version
of Android Studio, and are almost ready for stable release. The feature set for
the next version has been stabilized. See
[Android Studio release names](https://developer.android.com/studio/releases/studio-release-names.md.txt) to understand Android
Studio version naming.

For the latest news on Android Studio preview releases, including a list of
notable fixes in each preview release, see the [Release
Updates](https://androidstudio.googleblog.com/) in the Android Studio blog.


## Current versions of Android Studio

The following table lists the current versions of Android Studio and their
respective channels.

| Version | Channel |
|---|---|
| Android Studio Rabbit 3 | Stable |
| Android Gradle plugin 9.5.0 | Stable |
| Android Studio Stingray 1 | RC |
| Android Studio Stingray 2 | Canary |

<br />

## Compatibility with Android Gradle plugin previews

Each preview version of Android Studio is published alongside a corresponding
version of the Android Gradle plugin (AGP). Preview versions of Studio should
work with any [compatible](https://developer.android.com/studio/releases.md.txt#android_gradle_plugin_and_android_studio_compatibility)
stable version of AGP. However, if you're using a preview version of AGP, you
must use the corresponding preview version of Studio (for example, Android
Studio Chipmunk Canary 7 with AGP 7.2.0-alpha07). Attempts to use divergent
versions (for example, Android Studio Chipmunk Beta 1 with AGP
7.2.0-alpha07) will cause a Sync failure, which results in a prompt to update to
the corresponding version of AGP.

For a detailed log of Android Gradle plugin API deprecations and removals, see
the [Android Gradle plugin API
updates](https://developer.android.com/build/releases/gradle-plugin-api-updates).

## Android Studio Stingray 1

The following are new features in Android Studio Stingray 1.

To see what's been fixed in this version of Android Studio, see the [closed
issues](https://developer.android.com/studio/releases/fixed-bugs/studio/2026.3.1).

### Publish to Google Play for testing

Android Studio now gives you the ability to upload new releases of your app
directly to Google Play Console test tracks. You can do this by selecting
a new option to continue to 'Publish for Testing' at the end of the Generate
Signed App Bundle flow. You can use this feature to upload releases of existing
apps to test tracks. You need to be registered on Google Play Console to take
advantage of this functionality.

### Editor tabs for profiler tasks and a redesigned Home tab

Starting with Android Studio Stingray 1, profiler tasks open as editor tabs
instead of inside the **Profiler** tool window. You can work with recordings the
same way you work with source files: keep several recordings open at once, split
a tab to compare two recordings side by side, or move a tab to a separate
window.

- **Recorded tasks:** System Trace, Method Trace, Stack Sampling, Heap Dump, and Native Allocations each open in their own editor tab, as do recordings you reopen from **Past Recordings**.
- **Live tasks:** Live Telemetry, Java/Kotlin Allocations, and LeakCanary also run in an editor tab. One live task runs at a time; if you split or move its tab, the view moves to the new location instead of being duplicated. Closing the tab stops the task, and the recording is available in **Past Recordings**.
- **Faster trace viewing:** System Trace and Method Trace recordings open in a new trace viewer that loads and renders large traces faster and more reliably. You can now open much larger method traces than before.

The redesigned **Profiler Home** tab helps you choose the right task. Each task
has a clearer name and description, and you can hover over a task to see when to
use it and its tradeoffs, such as the overhead that method tracing adds to
timing measurements. The **Home** tab also updates several task names: **Live
View** is now **Live Telemetry** , **Callstack Sample** is now **Stack
Sampling** , and **Java/Kotlin Method Recording** is now **Method Trace**.
![](https://developer.android.com/static/studio/releases/assistant/images/profiler-home-tab.png)

To learn more, see [Profile your app performance](https://developer.android.com/studio/profile.md.txt). If you have
feedback or encounter issues, [report a bug](https://developer.android.com/studio/report-bugs.md.txt).

### Find and add icons with the Icon Widget

![](https://developer.android.com/static/studio/releases/assistant/images/icon-widget.png)

You can now ask the agent in Android Studio to find and add icons for you.
Describe the icon you need, by name or by what it's for, and the agent first
checks your project's existing resources for a match. If there isn't one, it
searches the Material Symbols library and shows you a set of options to choose
from directly in the chat. The selected icon is added to your project as an
optimized Kotlin ImageVector for Compose, or as an XML vector drawable, placed
in the right package and file following your project's conventions and tracked
in the Changes drawer so you can review or revert it.

### Visualize the Navigation 3 back stack

![](https://developer.android.com/static/studio/releases/assistant/images/vis-nav3.png)

You can now see your app's Navigation 3 back stack directly in Android Studio.
To visualize in Interactive Preview without deploying to a device, open the
navigation panel on any Compose Preview that uses NavDisplay to see the live
back stack with the current destination marked, updating as you tap through the
UI.

In Layout Inspector, selecting a NavDisplay in the Component Tree shows a Back
stack section in the Properties panel that lists each destination and its
arguments, updating as you navigate the running app. This makes it easier to
spot navigation loops, unexpected stack growth, and incorrect back destinations
while you develop.

### Edit Compose gradients visually with the Gradient Editor

![The Gradient Editor showing a mesh gradient with draggable points,
a color palette, and the generated Kotlin code.](https://developer.android.com/static/studio/releases/assistant/images/gradient-editor.png)

You can now create and adjust Jetpack Compose gradients visually in Android
Studio instead of typing colors and coordinates by hand. A gutter icon appears
next to supported gradient calls in your Kotlin code: the `Brush`
`linearGradient`, `radialGradient`, `sweepGradient`, `horizontalGradient`, and
`verticalGradient` functions, and `MeshGradientPainter`. Click the icon to open
the Gradient Editor on that gradient, drag the handles, color stops, or mesh
points until it looks right, and click **OK**. Only the arguments you changed
are updated, and your comments and formatting are kept.

To start a new gradient, select **Tools \> Gradient Editor** to open the editor
as a playground, try the different gradient types, and copy the generated
Kotlin code into your project.

### AGP test suites and unified reports

Group unit tests, instrumented tests, asset tests, or mixed combinations into
named test suites using the AGP `testOptions` DSL. Each suite defines its own
source sets, dependencies, JUnit Platform test engines, and target build
variants. For more information, see [Test suites in the Android Gradle
plugin](https://developer.android.com/studio/preview/test-suites), [Unit test suites](https://developer.android.com/studio/preview/unit-test-suites.md.txt), and [Instrumented
test suites](https://developer.android.com/studio/preview/instrumented-test-suites).

This feature also lets you view [unified test reports](https://developer.android.com/studio/test/command-line.md.txt#view-test-reports) and
[unified code coverage reports](https://developer.android.com/studio/test/coverage-report.md.txt#unified).

### Faster project opening with Phased Sync

Starting with Android Studio Stingray 1, Phased Sync incrementally sets up
modules, source roots, and dependencies when you open a project. Instead of
waiting for Gradle sync to finish, Android Studio receives project information
as it becomes available. You can start navigating code, using code completion,
and working on your project while the remaining sync phases run in the
background. This approach reduces wait times, especially for large multi-module
projects.

### Better error recovery with Resilient Sync

Starting with Android Studio Stingray 1, Resilient Sync allows partial project
imports. Instead of aborting the entire sync on a configuration or dependency
failure affecting a Gradle project, Android Studio continues importing
unaffected projects and preserves source roots for partially configured ones.
You can keep navigating code, using code completion, and editing your IDE
project while fixing the errors reported in the Sync tool window. Resilient Sync
requires Gradle 9.7 or higher with Phased Sync enabled.

## Android Studio Stingray 2

The following are new features in Android Studio Stingray 2.

To see what's been fixed in this version of Android Studio, see the [closed
issues](https://developer.android.com/studio/releases/fixed-bugs/studio/2026.3.2).

### Compose Preview Screenshot Testing tool

Use the Compose Preview Screenshot Testing tool to test your Compose UIs and
prevent regressions. The new tool helps you generate HTML reports that let you
visually detect any changes to your app's UI. Learn more at [Compose Preview
Screenshot Testing](https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites).

### Model Assignment

The Model Assignment feature lets you pick different AI models for different
types of tasks in Android Studio. For example, you can assign a large, pro-tier
model for complex reasoning tasks in Agent Mode, and a faster, lightweight model
for simpler, latency-sensitive tasks like commit message generation or next edit
prediction. This lets you balance quality, speed, and quota usage across
features.
![](https://developer.android.com/static/studio/preview/images/model-assignment.png) Model Assignment settings in Android Studio.

To configure this, go to **File** (**Android Studio** on macOS) **\> Settings \>
Tools \> AI \> Model Providers** , select the **Model Assignment** tab, and use the
dropdowns to assign a model to each feature category. You can also change the
model directly from the model selector drop-down in the Agent Mode panel---the
Model Assignment settings for **Thinking** features will automatically update to
reflect your selection.