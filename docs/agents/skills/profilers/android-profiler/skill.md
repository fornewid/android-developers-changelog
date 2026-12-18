---
title: https://developer.android.com/agents/skills/profilers/android-profiler/skill
url: https://developer.android.com/agents/skills/profilers/android-profiler/skill
source: md.txt
---

Find the workflow that fits the user's request, then follow it step by step.

## Prerequisites and Setup

Before executing any workflows, read [`references/env_setup.md`](https://developer.android.com/agents/skills/profilers/android-profiler/references/env_setup.md.txt). It defines
what to set `$SKILL_ROOT` to - the anchor every other path in this skill is
written against.

## Workflows

Each workflow is `$SKILL_ROOT/workflows/<name>/<name>.md`. Pick the matching
workflow and follow its procedure.

- `recording`
  - Use when: capturing a new system trace, Java heap dump, native heap profile, CPU callstack sample or custom trace config from a device or emulator, for example to investigate jank, slow rendering, slow startup, recompositions or a memory leak.
  - Needs: a device with USB debugging enabled; the package name for app profiles.
- `system-trace-analysis`
  - Use when: finding the root cause of jank, frame drops, low game frame rate, GPU-bound rendering, slow app startup, latency stalls, thread or CPU bottlenecks, or memory problems in a Perfetto trace, even when the user only describes a symptom; pulling specific data (slices, threads, counters, memory) from a trace; or writing, debugging or running a PerfettoSQL query with `trace_processor`, including SQL errors, `SPAN_JOIN` and re-runnable scripts, even when a trace file is not provided.
  - Needs: a trace file, URL or Perfetto UI link to query a trace or diagnose a symptom; nothing to write or debug a query.

How to choose:

- Follow the workflow that matches the request. If the user has a trace and only describes a symptom (for example, jank or slow startup), follow `system-trace-analysis`.
- If the request has several jobs (for example, record a trace and then analyze it), state the plan (which workflows, in what order), then run them in that order.

Ask the user only when no workflow matches or a required input is missing (for
example, no trace to analyze, or no package name to record). When the request
is vague (for example, "my app is slow"), ask what the symptom is and whether
to record a new trace or analyze an existing one. When you ask, list the
workflows that apply to the user's request, with a one-line description of
what each does.