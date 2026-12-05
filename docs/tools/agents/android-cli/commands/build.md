---
title: https://developer.android.com/tools/agents/android-cli/commands/build
url: https://developer.android.com/tools/agents/android-cli/commands/build
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Build android artifacts.

## Usage

```bash
android build [-h] [--build-system=PARAM] [--build-working-dir=PARAM] [--build-workspace=PARAM] [<reference>] [-- <build_args>]
```

## Options

- `--build-system=PARAM` - Build system name, for example gradle, bazel, or a custom build system from .androidconfig (by default, detected from the workspace).
- `--build-working-dir=PARAM` - Directory to resolve the build from (the default value is the current directory).
- `--build-workspace=PARAM` - Workspace root directory (by default, detected from the working directory).
- `-h,--help` - Shows the help message for the specified command.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Positional arguments

- `<reference>` - Build reference (\[system://\]\[path\]?\[target\]).
- `-- <build_args>` - Arguments passed verbatim to the build system. Use -- to separate from other arguments.

## Description

`android build` detects the build system of a workspace (Gradle, Bazel, Soong,
Lightbuild, or a build system declared in the Android CLI configuration) and
builds the requested target with it.

Pass a build reference (`[system://][path]?[target]`) to select the workspace
and target to build, or omit `<reference>` to build the default target in the
current workspace.

### Build references

A build reference has three optional parts:

- `system://`: Forces a specific build system (for example, `gradle://` or `bazel://`) instead of detecting it from the workspace.
- `path`: Directory inside the workspace to build from, absolute or relative to the current directory (defaults to the current directory).
- `?target`: What to build, in the build system's own syntax (for example, a Gradle project path with `@<variant>` such as `:app@debug` or `:app@freeDebug`, a Gradle task such as `:app:assembleRelease`, or a Bazel label such as `//app:app`).

The `?` separator is required whenever `system://` or `path` is present (for
example, `gradle://?`, `./app?`, or `gradle://./app?:app@debug`). Without `?`,
the whole reference is treated as the target.

In Gradle workspaces, `target` can be either `[<project>]@<variant>` (an
optional Gradle project path with a build variant, such as `:app@debug`,
`:app@release`, `:app@freeDebug`, or `@release` for the module in the build
working directory), which runs `assemble<Variant>`, or a Gradle task
(`[:<project>:]<task>`, such as `:app:assembleRelease`, `:app:bundleRelease`, or
`testDebugUnitTest` for the module in the build working directory). Omitting
`target` assembles the `debug` variant of the module in the build working
directory. Unlike [`android install`](https://developer.android.com/tools/agents/android-cli/commands/install.md.txt), [`android run`](https://developer.android.com/tools/agents/android-cli/commands/run.md.txt), and
[`android preview`](https://developer.android.com/tools/agents/android-cli/commands/preview.md.txt), a project path without `@<variant>` or `:<task>`
(such as `:app`) is treated as a task name.

Arguments after `--` are passed verbatim to the underlying build system.

### Examples

Build the default target in the current workspace:

```bash
android build
```

Assemble the `release` variant of `:app` in the current Gradle workspace:

```bash
android build :app@release
```

Run a specific Gradle task in `:app`:

```bash
android build :app:testDebugUnitTest
```

Assemble the `freeDebug` variant of `:app` from the Gradle workspace at
`$HOME/my-app`, passing extra arguments to Gradle:

```bash
android build $HOME/my-app?:app@freeDebug -- --offline
```

Build a Bazel target, forcing the Bazel build system:

```bash
android build bazel://?//app:app
```