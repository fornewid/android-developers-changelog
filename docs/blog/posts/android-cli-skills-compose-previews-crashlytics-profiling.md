---
title: https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
url: https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills

5 min read ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) 15 Dec 2026 [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt) Developer Relations Engineer Today, we're sharing the latest updates to [Android CLI](https://developer.android.com/cli), including Compose Preview rendering, production crash and heap dump analysis with Firebase Crashlytics, live device mirroring with Android Device Hub, system tracing and heap dump capture, APK and R8 analysis, and official agent plugins for Google Antigravity, Claude Code, and OpenAI's Codex.

We've also expanded our [Android skills repository](https://developer.android.com/tools/agents/android-skills.md.txt) to over 40 skills, and have two spotlights highlighting our new [Compose Performance skill](https://www.google.com/url?q=https://youtube.com/shorts/v3C9uNATfx8&sa=D&source=docs&ust=1797348133267397&usg=AOvVaw1iabixgYxKL17aIzHIAkAt) and a walkthrough of the [Play Policy Insights skill](https://www.google.com/url?q=https://youtube.com/shorts/bpzna5zZW7c&sa=D&source=docs&ust=1797348133264720&usg=AOvVaw3a30qTRt_BFp_PcUiajr7v) to help you learn more.
[Video](https://www.youtube.com/watch?v=8KVg1wWfTVE)

## What's new in Android CLI

Android CLI is our agent-first command-line interface built with descriptive commands and structured outputs for agents to understand and use. Instead of guessing commands and wasting agent turns, Android CLI gives direct access to the Android toolchain from any terminal, agent or CI pipeline. You can use Android CLI in combination with any agent of your choice, including Antigravity, Claude Code, Codex, or any other.
![](https://developer.android.com/static/blog/assets/android_cli_agent_carousel_1_0d626e0d7f_ZJFVcj.webp)

Here is what's new in the latest releases of Android CLI:

### Render Compose Previews (android preview)

Your agents work best when they can visually check their own work. With the new [`android preview`](https://developer.android.com/tools/agents/android-cli/commands/preview.md.txt) command, you and your agents can discover (`android preview list`) and render (`android preview render --fqn <name>`) Jetpack Compose Previews directly to PNG images, plus component tree JSON files with `--component-tree`, with no emulator or IDE required.
![](https://developer.android.com/static/blog/assets/android_preview_1_a4e6c57f0a_ZaQ65m.webp)

Instead of waiting on a full build-and-deploy loop just to check a layout across screen sizes, your agent can now render and verify Preview states in seconds. In our internal testing, evals showed that agents using `android preview` completed UI tasks up to **77% faster**.

### Bring production Firebase Crashlytics signals to your agent (android signals)

How do you fix a bug without even being aware it exists in production? The new [`android signals`](https://developer.android.com/tools/agents/android-cli/commands/signals.md.txt) command brings Firebase Crashlytics data and reporting directly into your agent's context:

- **Investigate crashes, ANRs, and issues:** After signing in, your agent can list accessible projects (`android signals context with --firebase-app` and your app ID) to find the top issues impacting your users (`android signals crashes list`), break down occurrences by device or OS version (`facets`), list sample events (`samples`), and inspect full stack traces (`describe --include=stack`)
- **Download heap dumps:** For OOM crashes, Crashlytics can collect heap dumps. Your agent can list, inspect, and download them as Perfetto traces using android signals heaps (`list, describe, download`)

![](https://developer.android.com/static/blog/assets/android_signal_0bcaf37b01_Z20ptab.webp)

### Test on real devices and watch live (android device remote \& android device hub)

Some crashes only reproduce on the one foldable nobody on your team owns. Two new `android device` commands cover both sides of that workflow, one for your agent and one for you:

- **Real devices for your agent:** [`android device remote`](https://developer.android.com/tools/agents/android-cli/commands/device_remote.md.txt) brings Android Device Streaming to your agent workspace. After you sign in (android auth login), your agent can find a ready Google Cloud project (android device remote projects), browse available devices (android device remote models), and reserve a physical device (android device remote create).
- **A live window for you:** The new [`android device hub`](https://developer.android.com/tools/agents/android-cli/commands/device_hub.md.txt) command launches a desktop window that mirrors and controls devices connected over adb. You can switch between connected devices right from the window.

### Interact with UI semantically (android input)

To help agents reproduce bugs and validate user flows reliably, the new [`android input`](https://developer.android.com/tools/agents/android-cli/commands/input.md.txt) command lets agents tap, scroll, swipe, and type text using semantic accessibility selectors (such as `'text=Submit'` or `'id=email_input,class=EditText'`), instead of guessing screen coordinates. In our benchmarks, this resulted in **25% faster** overall task execution.

### Profile performance, capture heap dumps, and analyze R8 (android profiler \& android analyze)

Writing code faster with AI is only part of the story---your app still needs to be fast, lean, and stable. For this, new features in Android CLI bring:

- **System tracing and heap dumps:** [`android profiler`](https://developer.android.com/tools/agents/android-cli/commands/profiler.md.txt) lets your agent record Perfetto system traces (`android profiler systemtrace`) to diagnose startup latency and frame drops, capture JVM heap dumps (`android profiler heapdump capture`), and manage profiling sessions (`android profiler session`) on a connected device or emulator.
- **APK, bundle, and library analysis:** The new [`android analyze`](https://developer.android.com/tools/agents/android-cli/commands/analyze.md.txt) command inspects .apk, .aab, .aar, and .jar artifacts in a single call, reporting DEX sizes and R8 shrinking and optimizations---our internal evaluations showed **5.5x fewer output tokens** than the multi-step manual inspections agents usually run.

![](https://developer.android.com/static/blog/assets/android_profiler_7c8e23f0a6_uH2QW.webp)

### Official agent plugins for Google Antigravity, Claude Code, and Codex

Boosting your agent with Android CLI is now even simpler. Android CLI is available as an [official agent plugin](https://developer.android.com/tools/agents/android-cli/agent-plugins.md.txt) for Google Antigravity, Claude Code, and OpenAI's Codex:

**In Google Antigravity,** Android CLI plugin can be found under **Customizations \> Build with Google** , and now includes deeper integration with interactive Compose Previews and Android Device Hubright alongside your chat window.
![](https://developer.android.com/static/blog/assets/agy_plugin_previews_and_devicehub_1_10cb4c6d15_Z21H84e.webp)

**For Claude Code and OpenAI Codex,**install our official plugins directly from your terminal:

`# Install for Claude Code`

`claude plugin marketplace add android/android-cli-plugin`

`claude plugin install android-cli@android-cli-plugin`

`# Install for OpenAI Codex`

`codex plugin marketplace add android/android-cli-plugin`

`codex plugin add android-cli@android-cli-plugin`

## Grounding agents with 40+ Android skills

Even the most capable models aren't trained on yesterday's API releases or every platform change. Android skills close that gap by grounding it in official, evaluation-backed guidance from [developer.android.com](https://developer.android.com/).
![](https://developer.android.com/static/blog/assets/Android_skills_dna_loop_optimized_2f62449508_Z193icR.webp)

With [over 40 skills now available](https://developer.android.com/tools/agents/android-skills/browse.md.txt) across 20 Android domains, we've added a fresh new batch of new and updated skills over the last couple of months:

- Audit and fix permission security (android-permissions-security)
- Audit and fix JNI and native C/C++ security (android-jni-security)
- Audit and fix ANRs (anr-audit-and-fix)
- Optimize Compose performance (jetpack-compose-performance)
- Migrate iOS apps and features to Android (ios-to-android)
- Make app adaptive for Googlebook and foldables (adaptive)
- Build Wear OS widgets (wear-widgets)
- Create and manage Glance app widgets (glance-canonical-layouts \& glance-appwidget-updates-and-memory)
- Build Ink drawing apps and custom brushes (ink-app-builder \& ink-custom-brush-builder)
- Build on-device AI experiences (mlkit-agent-api, litert-lm, \& litert-runtime)
- Retrieve verified email (verified-email)
- Issue, store, and verify digital credentials (credential-issuer, credential-holder, \& credential-verifier)
- Verify phone numbers without SMS (phone-number-verification)
- Access XR projected hardware (projected-hardware)
- Adapt parked apps for cars (android-for-cars-parked-apps)
- ML Kit GenAI decision (ml-kit-genai-decision)
- ML Kit GenAI embedding (ml-kit-genai-embedding)

### Skill spotlight: Play Policy Insights

Getting rejected from review is a frustrating way to slow down a launch. While LLMs are great at writing feature code, they may miss subtle and evolving Google Play Policy requirements.

The Play Policy Insights skill reviews your code, manifest, and SDKs against Google Play policies before you submit, and can even cross-check your existing Data safety declarations.

`android skills add play-policy-insights`

Check out [this video](https://www.youtube.com/shorts/bpzna5zZW7c) for a full walkthrough.

### Skill spotlight: Compose Performance

Your phone gets about eight milliseconds to draw a frame--- miss it and you'll definitely notice. Subtle pitfalls like non-lambda modifiers reading frequently changing state or accidental backwards writes are an easy way for AI-generated UI code to trigger unnecessary recompositions and drop frames.

Our new Compose performance skill inspects your UI across seven categories---including Layouts, Animations, and State---and teams like Google Photos and Google Health have already been running it in code review to catch tricky invalidation scopes and backwards writes.

To spot these gotchas in your own codebase, add the skill and ask your agent, *"Audit this app for Compose performance issues":*

`android skills add jetpack-compose-performance`

Check out [this video](https://youtube.com/shorts/v3C9uNATfx8) and [blog post](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt) for a full walkthrough.

**Case Study: Entri saves time and effort with the Retrieve verified email skill**

The team at Entri built a Credential Manager email verification flow in under 2 hours, upgraded to Android Gradle 9, and optimized their R8 configuration using Android CLI and Android skills. [Learn more](https://www.youtube.com/shorts/UUXz665B7sM)!

## Get started today

### Best practice tip: Keep Android CLI and skills updated

1. Install [Android CLI](https://goo.gle/android-cli) or update to the latest release with `android update`
2. Run `android init` to install/update the base android-cli skill.
3. Search or list available skills for your task: `android skills` find compose or `android skills list`
4. Add the skills that you're interested in: `android skills` add `jetpack-compose-performance anr-audit-and-fix`
5. Keep your installed skills fresh with `android skills update --all`

Have fun and see you in the next episode of Android CLI and skills!
Written by:

-

  ## [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/simona-milanovic) ![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp) ![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_135_Android_CLI_and_Android_skills_Strapi_d22702426a_ZIUXgH.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Device Streaming and Android skills - available in Android CLI](https://developer.android.com/blog/posts/android-cli-device-streaming-and-skills.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  As Android developers, you have many choices when it comes to the agents, LLMs, tools, and command-line interfaces (CLI) you use for app development. Our goal is to help you build beautiful, high-quality Android apps, no matter how you choose to build.
  October 2, 2026 4 min read
  - [#Agentic Android development](https://developer.android.com/blog/topics/agentic-android-development.md.txt)
- ![](https://developer.android.com/static/blog/assets/MM_Dev_Productivity_Strapi_b7e79722e6_Z1dSchf.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Top 3 updates for Android developer productivity](https://developer.android.com/blog/posts/top-3-updates-for-android-developer-productivity.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  Every year, Google I/O brings new announcements and resources across ecosystems and products, including Android development. As development shifts toward AI and agent-assisted tooling, we've expanded our offerings to better support you, however you decide to build for Android.
  June 9, 2026 2 min read
- ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Combo3_Strapi_2000x1000_56726aebea_2hInNY.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt)[![View Ben Trengrove's profile](https://developer.android.com/static/blog/assets/Ben_Trengrove_b9e17c8c2e_Z1TO68U.webp)](https://developer.android.com/blog/authors/ben-trengrove.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android CLI Now Stable 1.0: Accelerate developing for Android using any agent](https://developer.android.com/blog/posts/android-cli-now-stable-1-accelerate-developing-for-android-using-any-agent.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt), [Ben Trengrove](https://developer.android.com/blog/authors/ben-trengrove.md.txt)


  As Android developers, you have many choices when it comes to the agents, tools, command-line interfaces (CLI), and LLMs you use for app development.
  May 19, 2026 5 min read
  - [#Google I/O](https://developer.android.com/blog/topics/google-i-o.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)