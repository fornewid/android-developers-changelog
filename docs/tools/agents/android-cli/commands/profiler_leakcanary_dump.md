---
title: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_dump
url: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_dump
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Dump the heap now and analyze it for leaks, if the app has retained objects.

## Usage

```bash
android profiler leakcanary dump [-h] [--device=PARAM] [--session=PARAM]
```

## Options

- `--device=PARAM` - Device serial or AVD name.
- `-h,--help` - Shows the help message for the specified command.
- `--session=PARAM` - Session ID for background daemon.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Description

`android profiler leakcanary dump` triggers an immediate heap dump of the
monitored app, pulls it to the host, and analyzes it with Shark. It updates the
leak report folder created by
[`android profiler leakcanary start`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start.md.txt).

If the app has no retained objects, the heap dump is skipped and the command
exits with code 0. The session stays active after the dump finishes. Run
[`android profiler leakcanary stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt) when you are ready to
print all leaks and end the session.

### Examples

Take an on-demand heap dump in the only active LeakCanary session:

```bash
android profiler leakcanary dump
```

Take a heap dump in a specific session:

```bash
android profiler leakcanary dump --session=my-session
```