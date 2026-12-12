---
title: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary
url: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Detect memory leaks with LeakCanary (requires API 29+).

## Usage

```bash
android profiler leakcanary [-h]
```

## Options

- `-h,--help` - Shows the help message for the specified command.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Subcommands

- **[`dump`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_dump.md.txt)** - Dump the heap now and analyze it for leaks, if the app has retained objects.
- **[`events`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_events.md.txt)** - Print the events of a LeakCanary session, optionally waiting for new ones.
- **[`start`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start.md.txt)** - Start monitoring an app that includes the Studio LeakCanary library for memory leaks in a background session (requires API 29+), keeping a leak report folder up to date in the current directory (or --output).
- **[`stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt)** - Dump the heap if objects were retained since the last dump, end the session, and print its leaks.

## Description

The `android profiler leakcanary` command set detects memory leaks in a
debuggable Android app running on a connected device or emulator. It requires
Android 10 (API level 29) or higher, and the app must include the Studio
LeakCanary library (`com.android.tools.studio.leakcanary:leakcanary:1.1.0` or
newer).

Each monitoring run uses a profiling session kept alive by a background daemon.
When the app retains destroyed objects, the daemon pulls a heap dump, analyzes
it on the host with [Shark](https://square.github.io/leakcanary/shark/), and keeps a leak report folder up to date.
If you omit `--session`, commands use the only active [LeakCanary](https://square.github.io/leakcanary/)
session.

### Typical workflow

Here is the sequence of commands for a typical workflow:

1. Run [`android profiler leakcanary start`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start.md.txt) with `--project` (to build, install, and launch the app) or `--package` (to attach to an installed app that is already running).
2. Interact with the app to exercise the flows you want to check for leaks.
3. Optional: Run [`android profiler leakcanary events`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_events.md.txt) to watch retained object counts and detected leaks, or [`android profiler leakcanary dump`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_dump.md.txt) to take a heap dump on demand.
4. Run [`android profiler leakcanary stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt) to take a final heap dump if objects are still retained, print all detected leaks, and end the session.

If a session gets stuck, run
[`android profiler session terminate`](https://developer.android.com/tools/agents/android-cli/commands/profiler_session_terminate.md.txt) to end it.

### Examples

Build, deploy, and monitor an Android project for memory leaks:

```bash
android profiler leakcanary start --project=.
# Interact with the app.
android profiler leakcanary stop
```

Monitor an app that is already installed and running, taking heap dumps only on
demand:

```bash
android profiler leakcanary start --package=com.example.app --no-auto-dump
# Interact with the app.
android profiler leakcanary dump
android profiler leakcanary stop
```