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

## Version 1.1.17205650 (December 2026)

- **LeakCanary memory leak detection** : `android profiler leakcanary` monitors debuggable apps for memory leaks and analyzes heap dumps on the host with Shark. Use `start` (with `--project` or `--package`), `events`, `dump`, and `stop` to track retained objects and write a leak report folder. It requires Android 10 (API level 29) or higher and `com.android.tools.studio.leakcanary:leakcanary` 1.1.0 or newer in the app.
- **Consistent screen annotation labels** : `android screen capture --annotate` now renumbers features after noise filtering so drawn labels always match the labels used by `android screen resolve`.
- **Show emulator logs on failure** : If `android emulator start` fails to boot the emulator, print emulator warnings and errors from the log.
- **Permissions structure in analyze output (breaking change)** : In `android analyze --format=json` and `--format=textproto`, each result's `permissions` field is now an object with `declared` (the permission list), `error`, and `errorMessage` (`error_message` in `textproto`) instead of a top-level list and `permissionsError` (`permissions_error` in `textproto`). APKs, AABs, and AARs whose manifest declares no permissions now emit an empty `permissions` object and print `Declared Permissions: None` in text output.
- **Memory recording in system traces** : `android profiler systemtrace` now records process memory (`memory.process`) and system memory (`memory.system`) by default, including in system-wide traces without `--package` and in `--preset=graphics`. Turn them off with `--disable=memory`, `--disable=memory.process`, or `--disable=memory.system`.

## Version 1.1.17123800 (December 2026)

- **Deprecated `android studio render-compose-preview`** : `android studio render-compose-preview` is now deprecated and will be removed in a future release. Use `android preview render` instead, which renders Jetpack Compose `@Preview` functions and exports component tree JSON files without requiring a running Android Studio instance.
- **Declared permissions in artifact analysis** : `android analyze` now lists the permissions that the manifest of an APK, AAB, or AAR declares, with the API levels of those that are declared for some levels only. Pass `--analysis=permissions` to report only those.
- **Skills agents** : `android skills` supports more agents and installs to each agent's current skill directories.
- **Package and `disabled`/`enabled` support for layout and input** : `android layout` JSON windows and nodes report owning `package` names (omitted when matching an ancestor) and sparse `disabled` flags, while `android input` selectors filter by `enabled` and include these fields.
- **Docs index failures are remembered** : When the Knowledge Base can't be indexed, `android docs` remembers the failure until the Knowledge Base changes, instead of indexing it again on every command.
- **Build resolution flags** : `android build`, `android install`, `android run`, `android preview list`, and `android preview render` accept `--build-workspace`, `--build-working-dir`, and `--build-system` to override workspace detection, the build resolution directory, or the build system separately from the `<reference>` positional argument. Pass an empty value (for example, `--build-workspace=`) to clear a default from `~/.androidrc`.
- **Preview render warnings in JSON output** : `android preview render --format=json` now also includes renderer warnings in each result's `issues` list with `type` set to `RENDER` and `severity` set to `WARNING`, without failing the render.
- **Free preview resources** : Use the new `android preview release` command to free the resources used by the preview rendering engine, such as a warm renderer kept alive by `android preview render --daemon`.
- **Preview render issues in JSON output** : In `android preview render --format=json` output, each entry in `results` now reports failures in an `issues` list instead of an `error` field. Render failures appear as items with `type` set to `RENDER` and `severity` set to `ERROR`, along with `message` and the failure details.
- **Compose preview ids** : Each `@Preview` of a function rendered by `android preview render` now has its own preview id: the function's fully qualified name, followed by the preview's `name` and a hash of its parameters, if any (for example, `com.example.HomeKt.HomePreview_Dark_4be26859`). Its images are named after it, without the class (for example, `com/example/HomeKt/HomePreview_Dark_4be26859_0.png`), and identical `@Preview` annotations of a function are rendered once.
- **Stable preview render output** : `android preview render` now lists its results (the JSON `results` and the printed paths) in a deterministic order (independent of `--fqn` order), so the same previews always give the same output.
- **Idle wait options for input** : `android input tap`, `scroll`, `text`, and `swipe` accept `--idle-interval` and `--idle-timeout`. They set how long the target element must stay unchanged before the action (the default value is 200 ms) and how long to wait for that (the default value is 1000 ms). Pass `--idle-interval=0` to act without waiting.
- **Additional input key names** : `android input key` now accepts any Android KeyEvent name (for example, `dpad-center`, `stem-1`, or `KEYCODE_MEDIA_PLAY_PAUSE`), resolved on the device, and lists common names by category in `android input key --help`.
- **Screenshots of other displays** : `android screen capture` captures the default display of a device with more than one display. Pass `--display-id` or `--physical-display-id` to capture another physical display. A failed capture keeps an existing output file, and an error is reported if the device does not return a PNG.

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