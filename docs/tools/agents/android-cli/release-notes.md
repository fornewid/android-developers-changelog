---
title: https://developer.android.com/tools/agents/android-cli/release-notes
url: https://developer.android.com/tools/agents/android-cli/release-notes
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/llms.txt

Android CLI is the primary interface for Android development from the terminal,
built to empower your development workflows using the agent and tools of your
choice.

This page lists the new features in every Android CLI release. To download
Android CLI, go to the [download page](https://developer.android.com/tools/agents/android-cli/download.md.txt). To learn more,
see the [Android CLI overview](https://developer.android.com/tools/agents/android-cli.md.txt).

## Version 1.1.16919734 (November 2026)

- **Delta installs reuse repositioned files** : `android install` and `android run` no longer resend unchanged files whose position in the APK changed. To disable, pass `--use-delta-install-instructions=COPY,DATA`.
- **Compose tracing** : `android profiler systemtrace` can record what Jetpack Compose does in an app. Pass `--enable=compose.composition` to record a slice for each composable function that runs, or `--enable=compose.recomposition` to also record the state reads and writes that cause recompositions. The app needs `androidx.compose.runtime:runtime-tracing` 1.13 or newer. The trace is saved as a ZIP archive that you open in the Android Studio profiler.
- **Perfetto heap dumps** : Pass `--type=perfetto` to `android profiler heapdump capture` to record the heap dump as a Perfetto trace. It has the objects and the references between them, but not their values, so it's smaller than an `.hprof` file. It requires Android 12 (API level 31) or higher, and an app that is profileable or debuggable.
- **Library DEX size format in analyze JSON** : In `android analyze --format=json` output for library artifacts (AARs and JARs), the `dexSizeBytes` fields in `d8CompileResult` and `r8CompileResult` are now 64-bit integers serialized as strings instead of numbers.
- **Input results as JSON** : `android input` subcommands print their result as a JSON object with a `results` list on standard output, in the same format for every subcommand. Failures such as no matching elements or multiple matches are reported in each result's `status` field instead of as text on standard error.
- **Emulator exit codes** : `android emulator create`, `start`, `stop`, and `remove` now exit with a non-zero code on failure and print errors to standard error.

## Version 1.1.16717390 (October 2026)

- **Field crash signals** : Use the new `android signals` command to investigate how your app behaves in the field with Firebase Crashlytics. After you sign in with `android auth login`, find your projects and apps with `android signals context`, then list, filter, and break down crash, ANR, and non-fatal issues with `android signals crashes list`, `facets`, `describe`, and `samples`.
- **Field heap dumps** : Use `android signals heaps` to list, describe, and download the heap dumps that Crashlytics collects on out-of-memory crashes and memory limiter kills, together with the metadata, custom keys, and logs of the session that produced them.
- **App profiling** : Use the new `android profiler` command to record system traces with `android profiler systemtrace` and capture JVM heap dumps with `android profiler heapdump capture` on a connected device or emulator. Manage the profiling sessions with `android profiler session` `list`, `status`, and `terminate`.
- **Artifact analysis** : Use the new `android analyze` command to inspect one or more APKs, AABs, AARs, and JARs, and report their package details, DEX sizes, R8 shrinking and optimization metrics, and warnings about library keep rules and low optimization. Pass `--format=json` or `--format=textproto` for machine-readable output.
- **Compose previews** : Use the new `android preview list` command to find the Jetpack Compose `@Preview` functions in a target, and `android preview render --fqn <name>` to render them to PNG images and component tree JSON files on your machine, without Android Studio. Pass `--output` to choose where the files are written.
- **Build references in run and install** : `android run` and `android install` accept a positional build reference to build and deploy a specific target. Gradle targets without a variant, such as `:app`, now default to the `debug` variant.
- **Device mirroring window** : Use the new `android device hub` command to open a desktop window for real-time screen mirroring and interactive control of connected physical Android devices (including remote devices connected through `android device remote connect`) and Android emulators.

## Version 1.0.16625370 (October 2026)

- **UI interaction** : Use the new `android input` command to tap, scroll, swipe, type text, and press keys on a connected device or emulator. Target UI elements with selectors such as `text=Submit` or `id=email,class=EditText`, and combine it with `android layout` to find the elements to interact with.

## Version 1.0.16500706 (October 2026)

- **Connect on reservation** : `android device remote create` now connects the new reservation to `adb` automatically. Pass `--connect=false` to only create the reservation and connect later with `android device remote connect`.

## Version 1.0.16457483 (September 2026)

- **Sign in to Google services** : With `android auth login` sign Android CLI in to your Google account so that it can call the Google services that require authentication.
- **Remote device catalog** : Find the Google Cloud projects you can stream devices from with `android device remote projects`, and browse the available physical devices with `android device remote models`.
- **Remote device reservations** : Reserve a remote physical device with `android device remote create`, then manage your reservations with `list`, `extend --duration <minutes>`, and `remove`.
- **Connect to remote devices** : Use `android device remote connect` to attach a reserved device to `adb` through a background connection, so it works with `android run`, `android install`, and other device commands like a local device. Use `android device remote disconnect` to detach it.

## Version 1.0.16406183 (September 2026)

- **Faster startup**: Android CLI starts about twice as fast because the native downloader library is loaded only when it is used and is no longer unpacked to a temporary directory on every invocation.
- **Fixed exit codes** : Commands now return a non-zero exit code when they fail, including `create`, `run`, `install`, `describe`, `layout`, `docs`, `info`, `skills`, and `update`, which makes scripting and CI more reliable.
- **Screen annotation tuning** : `android screen --annotate` exposes tuning parameters for its feature detection, including edge detection thresholds, shape filtering, and clustering strategy, documented in `--help`.
- **Project creation options** : `android create` supports the `--application-id` and `--namespace` flags and hyphenated option names such as `--min-sdk`. The Compose template now uses a `src/main/kotlin` source set and a Material 3 theme.
- **Headless emulator** : Start an emulator without a window using `android emulator start --headless`.
- **Sdk reliability** : `android sdk` commands take an inter-process lock so that concurrent invocations don't conflict, verify the path and version of installed packages, update legacy XML files only when needed, and report clearer errors.
- **Compose preview output** : `android studio render-compose-preview` prints the absolute path of the rendered image, and confirms the write even when `--print-semantics` is used.
- **Older API level support** : Fixed device interaction failures, such as `android layout`, on devices running API level 32 and lower.

## Version 1.0.16261425 (September 2026)

- **Layout fixes** : Fixed problem with layout command not working on some scenarios. To temporarily revert to old layout behavior, `export ANDROID_CLI_LAYOUT_V1=1`.

## Version 1.0.16251017 (September 2026)

- **Layout dump** : `android layout` now supports the `--no-idle` flag to fetch layout without waiting for idle state. `android layout` also supports the `--full` flag to return the whole layout tree without filtering; by default, `layout` returns only interactive elements.
- **Shell completion** : Generate and install shell autocomplete scripts for Bash and Zsh using the new `android completion` command.
- **Update skills** : Keep skills up to date with the new `android skills update` command, and install or remove multiple skills in a single invocation (for example, `android skills install <skill1> <skill2>`).
- **List skills by agent** : `android skills list` now defaults to detailed display, including skill descriptions and the agents where the skill is installed. `android skills list` also supports the `--agent <agent>` flag to list all skills installed for an agent.
- **Delta install performance** : Accelerated incremental APK patching in `android install` using zero-copy kernel system calls.
- **Screen edge detection** : Improved feature and edge detection in `android screen` using Canny edge detection algorithms.

## Version 1.0.15985488 (July 2026)

- **Dedicated install command** : Install APKs using the standalone `android install` command that features incremental APK push making incremental installations orders of magnitude faster than `adb`.
- **Run incremental installs** : Similarly, use the new `--use-delta-install` flag in `android run` for faster incremental APK deployments to devices.
- **Cross-platform SDK management** : Target non-host platforms with the new `--platform <os_arch>` flag in `android sdk` commands (`install`, `update`, `materialize`) to inspect, resolve, and install components across OS and CPU architectures.
- **Skills CLI enhancements** : Expanded `android skills` subcommands (`add`, `remove`, `list`, `find`) with `--help` documentation, clear feedback when skills are missing, and safer atomic download staging with automatic rollback.

## Version 1.0.15857036 (July 2026)

- **Broader agent skills support** : Install skills across dozens of agent environments (including Claude Code, Cursor, Cline, OpenHands, Windsurf, Zed, and Devin) using `android skills install`.
- **Native downloader with proxy support**: Download network resources reliably using a native HTTP downloader with out-of-the-box support for corporate proxies.
- **SDK package management** : Manage SDK packages with multi-package removal in `android sdk remove` and SHA-based resolution in `android sdk resolve`.
- **Describe and screen improvements** : View Gradle build errors directly on standard output in `android describe`, and target specific devices using the `--device` flag in `android screen`.
- **CLI usability and error reporting** : Clearer error messages when entering unknown commands or invalid project creation targets, case-insensitive `android emulator` commands.

## Version 1.0.15498356 (May 2026)

- **Dynamic SDK template loading** : Project templates for `android create` are now downloaded dynamically from the Android SDK package rather than bundled in the CLI binary, ensuring new projects always use the latest templates.
- **SDK license compatibility** : Accepted SDK licenses saved by `android sdk` now match the file format expected by older Android SDK tools and Gradle plugins.
- **Symlink support**: Added support for symbolic links across CLI commands and file operations.
- **Atomic binary extraction**: Prevent extraction race conditions during concurrent multi-process CLI invocations by unpacking binaries to a temporary directory before atomically moving them into place.
- **Windows stability**: Improved Windows compatibility and performance on Windows 11, alongside fixes for home directory path resolution.

## Version 1.0.15433482 (May 2026)

- **Antigravity integration** : Android CLI and skills are now officially integrated into [Google Antigravity 2.0](https://antigravity.google/docs/build-with-google) as an optional bundle of resources to streamline your agentic development.
- **Android Studio commands** : Use the new [`android studio`](https://developer.android.com/tools/agents/android-cli/commands/studio_check.md.txt) command to enable your agents to leverage the deep, contextual capabilities of Android Studio, including code analysis, semantic lookups, and Compose rendering.
- **Support for Journeys** : Validate critical user experiences using [Journeys](https://developer.android.com/tools/agents/android-cli/journeys.md.txt), which are natural language descriptions of user flows that your agents can run from the terminal or in CI/CD.
- **New Android skills** : Access new [Android skills
  library](https://developer.android.com/tools/agents/android-skills/browse), including skills for CameraX migration, adaptive UI, AppFunctions, and Compose Styles.
- **More installation options** : Install and update Android CLI using popular package managers, including `apt-get`, `winget`, and `homebrew`. For details, see the [download options](https://developer.android.com/tools/agents/android-cli/download.md.txt).

## Version 0.7 (April 2026)

First release!