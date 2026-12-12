---
title: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_events
url: https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_events
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Print the events of a LeakCanary session, optionally waiting for new ones.

## Usage

```bash
android profiler leakcanary events [-h] [--after=PARAM] [--device=PARAM] [--session=PARAM] [--wait=PARAM]
```

## Options

- `--after=PARAM` - Only print events after this cursor, as printed by earlier calls.
- `--device=PARAM` - Device serial or AVD name.
- `-h,--help` - Shows the help message for the specified command.
- `--session=PARAM` - Session ID for background daemon.
- `--wait=PARAM` - Seconds to wait for an event if there is none after --after yet, at most 300. Without it, the command returns at once.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Description

`android profiler leakcanary events` prints the event log of an active
LeakCanary session started by
[`android profiler leakcanary start`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_start.md.txt), including retained
object count updates, heap dump progress, and detected leaks.

While the session is active, the output ends with a `Next:` line showing the
command with `--after=<cursor>` to run next. Pass `--after=<cursor>` to print
only new events, and pass `--wait=<seconds>` to wait up to 300 seconds for the
next event instead of returning right away. No `Next:` line is printed once
monitoring stops or the session ends. Run
[`android profiler leakcanary stop`](https://developer.android.com/tools/agents/android-cli/commands/profiler_leakcanary_stop.md.txt) to print the full report
and end the session.

### Examples

Print all events recorded so far in the active session:

```bash
android profiler leakcanary events
```

Wait up to 30 seconds for new events after cursor `4`:

```bash
android profiler leakcanary events --session=my-session --after=4 --wait=30
```