---
title: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop
url: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Dump the heap if objects were retained since the last dump, end the session, and
print its leaks.

## Usage

```bash
android profiler leakcanary stop [-h] [--device=PARAM] [--session=PARAM]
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

`android profiler leakcanary stop` takes a final heap dump if new objects were
retained since the last heap dump, ends the LeakCanary session, and prints a
summary table of all detected leak groups along with their latest retention
traces.

The leak report folder created by
[`android profiler leakcanary start`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start.md.txt) remains on disk after
the session ends. The command exits with code 1 if the report is incomplete, for
example when monitoring stopped early or the final heap dump failed.

### Examples

Stop the only active LeakCanary session and print its leaks:

```bash
android profiler leakcanary stop
```

Stop a specific session:

```bash
android profiler leakcanary stop --session=my-session
```