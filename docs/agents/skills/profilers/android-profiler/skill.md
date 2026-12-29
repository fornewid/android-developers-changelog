---
title: https://developer.android.com/agents/skills/profilers/android-profiler/skill
url: https://developer.android.com/agents/skills/profilers/android-profiler/skill
source: md.txt
---

Profiles Android apps, games, and system services on a connected device or
emulator with Android CLI (`android profiler`), and diagnoses bottlenecks and
memory leaks.

## Workflows

Set `$SKILL_ROOT` per [`references/env_setup.md`](https://developer.android.com/agents/skills/profilers/android-profiler/references/env_setup.md.txt) before running any
workflow. Follow the matching `$SKILL_ROOT/workflows/<name>/<name>.md`:

- `recording` - Records a trace, Java heap dump, LeakCanary session, native heap profile, or CPU call-stack sample.
  - Use when: capturing a system trace, Java heap dump, LeakCanary session, native heap profile, CPU call-stack sample, or custom Perfetto trace config from a device or emulator (for jank, slow app startup, Compose recomposition, GPU or rendering stalls, or memory leaks).
  - Needs: device with USB debugging enabled; package name when profiling a specific app.
- `system-trace-analysis` - Diagnoses bottlenecks in an Android trace, or writes and debugs PerfettoSQL.
  - Use when: diagnosing jank, dropped frames, Compose recomposition, low game FPS, GPU or rendering stalls, slow app startup, ANRs, CPU or thread bottlenecks, memory pressure, LMKs, or battery and power rail usage in an Android trace; querying slices, threads, counters, or memory; or writing and debugging PerfettoSQL (`SPAN_JOIN`, SQL errors, re-runnable scripts), even without a trace.
  - Needs: trace file (path or URL) or Perfetto UI link for analysis; nothing for standalone query writing or debugging.

## Routing

- If the user has a trace and only describes a symptom, follow `system-trace-analysis`.
- Multi-step requests (for example, record then analyze): state the workflow order, then run them sequentially.
- Ask only when no workflow matches or a required input is missing (for example, trace path or package name). For vague requests (for example, "my app is slow"), ask for the symptom and whether to record a new trace or analyze an existing one, listing matching workflows with a one-line summary each.