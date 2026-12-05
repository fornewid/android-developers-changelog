---
title: https://developer.android.com/tools/agents/android-cli/commands/run
url: https://developer.android.com/tools/agents/android-cli/commands/run
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Deploys and launches an Android app on a connected device or emulator.

## Usage

```bash
android run [-h] [--activity=PARAM] [--apks=PARAM] [--build-system=PARAM] [--build-working-dir=PARAM] [--build-workspace=PARAM] [--debug] [--device=PARAM] [--install-options=PARAM] [--type=PARAM] [--use-delta-install] [<apks_or_reference>] [-- <build_args>]
```

## Options

- `--activity=PARAM` - The activity name.
- `--apks=PARAM` - The paths to the APKs, comma separated.
- `--build-system=PARAM` - Build system name, for example gradle, bazel, or a custom build system from .androidconfig (by default, detected from the workspace).
- `--build-working-dir=PARAM` - Directory to resolve the build from (the default value is the current directory).
- `--build-workspace=PARAM` - Workspace root directory (by default, detected from the working directory).
- `--debug` - Run in debug mode.
- `--device=PARAM` - The device serial number.
- `-h,--help` - Shows the help message for the specified command.
- `--install-options=PARAM` - Additional options or flags to pass to package manager install (for example, `-g`, `-d`).
- `--type=PARAM` - The component type (`ACTIVITY`, `WATCH_FACE`, `TILE`, `COMPLICATION`, `DECLARATIVE_WATCH_FACE`, `WEAR_WIDGET`).
- `--use-delta-install` - Use fast delta install (speeds up incremental updates by transferring only modified code and resources; default: `true`).

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Positional arguments

- `<apks_or_reference>` - APK file path(s) or a build reference (\[system://\]\[path\]?\[target\]).
- `-- <build_args>` - Arguments passed verbatim to the build system. Use -- to separate from other arguments.

## Description

`android run` deploys one or more APK files to a connected Android device or
emulator and immediately launches the target app component.

Pass a build reference (`[system://][path]?[target]`) to build and deploy from
source, or pass pre-built APK file paths (in `<apks_or_reference>` or with
`--apks`).

In Gradle workspaces, `target` has the form `[<project>][@<variant>]` (for
example, `:app`, `:app@release`, `:app@freeDebug` for a product flavor and build
type, or `@release` for the module in the build working directory). When
`@<variant>` is omitted, the variant defaults to `debug`; if the module defines
product flavors and has no `debug` variant, specify `@<variant>` explicitly.
Pass a Gradle project path with an optional `@<variant>` (or `@<variant>` alone)
rather than a Gradle task name such as `:app:assembleDebug`.

### Specify what to run (`--type` and `--activity`)

By default, `android run` launches the default main activity declared in the app
manifest. You can override what gets started using the following options:

- `--activity`: Specifies the activity or component class name to launch (required if the APK declares multiple launchable activities).
- `--type`: Specifies the [component type](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt#components) to start instead of a standard UI activity. Supported values include `ACTIVITY`, `WATCH_FACE`, `TILE`, `COMPLICATION`, `DECLARATIVE_WATCH_FACE`, and `WEAR_WIDGET`.
- `--debug`: Launches the app in [debug mode](https://developer.android.com/studio/debug.md.txt) and waits for a debugger from Android Studio or a command-line tool to attach.

### Examples

Build, deploy, and launch the default `debug` variant of `:app` in the current
Gradle workspace:

```bash
android run :app
```

Build, deploy, and launch the `release` variant of `:app` in the current Gradle
workspace:

```bash
android run :app@release
```

Build and run the `freeDebug` variant of `:app` from the Gradle workspace at
`$HOME/my-app`, passing extra arguments to Gradle:

```bash
android run $HOME/my-app?:app@freeDebug -- --offline
```

Deploy a single debug APK and launch its main activity on the default connected
device:

```bash
android run --apks=app/build/outputs/apk/debug/app-debug.apk
```

Deploy multiple split APKs to a specific emulator:

```bash
android run --device=emulator-5554 --apks=base.apk,density-hdpi.apk,lang-en.apk
```

Deploy an APK and launch a specific activity in debug mode:

```bash
android run --debug --activity=.ui.MainActivity --apks=app-debug.apk
```