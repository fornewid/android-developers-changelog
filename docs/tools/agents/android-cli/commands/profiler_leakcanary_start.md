---
title: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start
url: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Start monitoring an app that includes the Studio LeakCanary library for memory
leaks in a background session (requires API 29+), keeping a leak report folder
up to date in the current directory (or --output).

## Usage

```bash
android profiler leakcanary start [-h] [--activity=PARAM] [--device=PARAM] [--module=PARAM] [--no-auto-dump] [--output=PARAM] [--package=PARAM] [--project=PARAM] [--session=PARAM] [--threshold=PARAM] [--variant=PARAM]
```

## Options

- `--activity=PARAM` - Activity to launch with --project. If omitted, launches the app's launcher activity.
- `--device=PARAM` - Device serial or AVD name (requires API 29+).
- `-h,--help` - Shows the help message for the specified command.
- `--module=PARAM` - Application module to build with --project, as a Gradle path (:app) or directory.
- `--no-auto-dump` - Never dump the heap automatically: heap dumps are only taken by dump and stop, so the app is not frozen by a heap dump while it is being used.
- `-o,--output=PARAM` - Where to create the leak report folder. The default is the current directory. An existing directory, or a path that ends with a separator, gets a new `<package>-<yyyyMMdd_HHmmss>-leaks` folder inside it. Any other path becomes the report folder and must not exist yet.
- `--package=PARAM` - Package name of the app to monitor. Required without --project. With --project, it defaults to the application ID of the built APK and must match it.
- `--project=PARAM` - Path to the Android project to build, deploy, and monitor.
- `--session=PARAM` - Session ID for background daemon.
- `--threshold=PARAM` - Number of objects retained since the last heap dump that triggers an automatic heap dump (the default value is 5). A heap dump is also taken when the count stops changing. An automatic heap dump starts at least one minute after the previous heap dump started.
- `--variant=PARAM` - Build variant to build with --project, such as freeDebug (the default value is debug). A module with product flavors has no variant named debug, so it needs this option.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Description

`android profiler leakcanary start` starts a background session that monitors a
debuggable app for memory leaks. It requires a device running Android 10 (API
level 29) or higher, and the app must include
`com.android.tools.studio.leakcanary:leakcanary:1.1.0` or newer.

The Studio LeakCanary library brings Square LeakCanary 2.14 with it. `start`
fails if the library is missing from the app or cannot attach. If startup logs
are gone from logcat and no retained objects have been reported yet, `start` and
`stop` warn that they could not confirm the library works.

### Select the app (`--project` and `--package`)

Pass either `--project` or `--package`:

- `--project`: Builds a debuggable variant of the project (`--variant`, which defaults to `debug`), checks that the APK includes the Studio LeakCanary library, installs and launches the app, and starts monitoring it. Use `--module` if the project has multiple application modules, and `--activity` to launch a specific activity.
- `--package`: Attaches to an installed app that is already running on the device.

### Heap dumps (`--threshold` and `--no-auto-dump`)

By default, the daemon takes an automatic heap dump when the number of newly
retained objects reaches `--threshold`, or when the retained object count stops
changing. Automatic heap dumps run at most once per minute.

Pass `--no-auto-dump` to disable automatic heap dumps so the app is not paused
while you interact with it. Then take heap dumps manually with
[`android profiler leakcanary dump`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_dump.md.txt) or when ending the session
with [`android profiler leakcanary stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt).

### Leak report folder (`--output`)

The daemon writes a leak report folder containing a `leaks.txt` summary and
individual trace files in `traces/`, and keeps it up to date after every heap
analysis. Pass `-o, --output` to choose where to write the folder, or omit it to
create a `<package>-<yyyyMMdd_HHmmss>-leaks` folder in the current directory.

### Manage the session (`--session`)

Pass `--session` to name the session so you can check or end it from another
terminal with the [`android profiler session`](https://developer.android.com/tools/agents/android-cli/commands/profiler_session.md.txt) commands.

Monitoring stops when the monitored app process ends, or after 30 minutes
without a `leakcanary` command. Run
[`android profiler leakcanary stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt) to print the full report
and end the session.

### Examples

Build, install, launch, and monitor a Gradle project:

```bash
android profiler leakcanary start --project=.
```

Build a specific flavor variant and disable automatic heap dumps:

```bash
android profiler leakcanary start --project=. --variant=freeDebug --no-auto-dump
```

Monitor an app that is already running on a specific device and write reports to
a custom directory:

```bash
android profiler leakcanary start --device=emulator-5554 --package=com.example.app --output=./leak-reports/
```