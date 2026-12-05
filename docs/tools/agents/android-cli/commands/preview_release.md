---
title: https://developer.android.com/tools/agents/android-cli/commands/preview_release
url: https://developer.android.com/tools/agents/android-cli/commands/preview_release
source: md.txt
---

> Documentation index: https://developer.android.com/tools/agents/android-cli/commands/llms.txt

Frees the resources currently held by the preview rendering engine.

## Usage

```bash
android preview release [-h]
```

## Options

- `-h,--help` - Shows the help message for the specified command.

`android` options:

- `--sdk=PARAM` - Path to the Android SDK.
- `-v,--verbose` - Enable verbose output for troubleshooting.
- `-V,--version` - Print version information and exit.

## Description

`android preview release` frees any background resources held by the preview
rendering engine, such as a warm renderer kept alive by
[`android preview render --daemon`](https://developer.android.com/tools/agents/android-cli/commands/preview_render.md.txt). Any render that is using
the background renderer is interrupted. If another command is currently starting
the background renderer, `android preview release` waits for it to finish.

### Examples

Free background resources held by the preview rendering engine:

```bash
android preview release
```