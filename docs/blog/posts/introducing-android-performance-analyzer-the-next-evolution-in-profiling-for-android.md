---
title: https://developer.android.com/blog/posts/introducing-android-performance-analyzer-the-next-evolution-in-profiling-for-android
url: https://developer.android.com/blog/posts/introducing-android-performance-analyzer-the-next-evolution-in-profiling-for-android
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Introducing Android Performance Analyzer - The Next Evolution in Profiling for Android

5 min read ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Combo_Strapi_2000x1000_5793c01e36_2bzRoq.webp) 19 May 2026 [![View Mayank Jain's profile](https://developer.android.com/static/blog/assets/unnamed_2_feee4f83eb_2v5Cdi.webp)](https://developer.android.com/blog/authors/blog-author.md.txt)[![View Simon Cooke's profile](https://developer.android.com/static/blog/assets/unnamed_3_3e22f4965c_1EPpUS.webp)](https://developer.android.com/blog/authors/simon-cooke.md.txt) [Mayank Jain](https://developer.android.com/blog/authors/blog-author.md.txt) \& [Simon Cooke](https://developer.android.com/blog/authors/simon-cooke.md.txt)

### What is Android Performance Analyzer?

**Android Performance Analyzer (APA)** is Android's new profiler and performance analysis tool for the Android mobile ecosystem.

APA is intended as a profiling tool for any developer building for Android who needs to make their app or game run better and faster. It is helpful for all performance-minded engineers, especially those using Vulkan in their game engines who want to squeeze every bit of performance out of their code.

APA aims to be the tool that helps you optimize apps and games for all modern Android devices and simplifies your most common workflows, with a simple interface that anyone on your team can quickly learn and be productive.

Available today in **open beta**is APA's new System Profiler that you can use to analyze the CPU, GPU, Memory, and power usage of your app or game - and see how it interacts with system behavior.
[Video](https://www.youtube.com/watch?v=peplbYt0Ohg)

Developed in collaboration with Samsung Austin Research Center (SARC) and LunarG, APA relies on [Perfetto](https://perfetto.dev/)for system tracing and its upcoming frame profiling/debugging features (stay tuned!) are powered by LunarG's GFXReconstruct technology for graphics capture and replay.

Devices running Android 12+ will provide the best experience for capturing system-wide performance and GPU counters and render stages.

We're also working across the Android ecosystem with our esteemed industry partners to bring more profiling \& optimization related data into APA.
![](https://developer.android.com/static/blog/assets/01_apa_hero_c03f05cb0d_ZdySK1.webp)

### How to get Android Performance Analyzer

APA ships in two different forms, and you can download whichever one suits your needs best

- As a [lightweight standalone desktop app](https://developer.android.com/android-performance-analyzer).
- And also integrated directly into Android Studio as the updated System Trace viewer (available in [Panda 4 canary builds](https://developer.android.com/studio/preview.md.txt) and later).

The standalone desktop app is intended to be used without an Android Studio project or Gradle build - and provides deep customization of recording configuration, built-in Vulkan layers for graphics analysis, deep inspection of GPU counters and much more.

APA is also cross-platform: works natively on Windows, MacOS, and Linux.

## Features in this release

### Basic profiling functionality

**Capturing your profile data**

You don't always want to take a capture immediately at application or game launch. APA allows you to choose, and capture traces from your device at launch or triggered manually. The user interface allows you to select which GPU counters and other data is captured in a trace - and if you have more complex needs, you can provide your own custom [Perfetto configuration](https://perfetto.dev/docs/concepts/config).

**Deep-Dive System Analysis**

With APA, you can analyze the entire system's behavior in one view. For example, you can easily examine CPU cores - both their frequencies and the work scheduled on them or inspect processes \& their thread activity.

For graphics-heavy apps, APA provides GPU performance counter data across hardware from Qualcomm, Arm, Imagination, and Samsung. You can even track battery and power consumption to see the impact of your code on power consumption.

To understand exactly where frames are spending time, SurfaceFlinger events provide deep visibility into the rendering and display composition pipeline, from initial code acquisition to final display. And with the new screenshots feature, you can visually scrub through to easily find the exact areas where you want to focus your attention.

You can open existing Perfetto traces, zoom through the timeline for precise detail, and use rulers to measure the duration of work and events. APA also lets you bookmark and annotate interesting findings, and you can pin critical tracks to the top of your screen to keep your focus exactly where it needs to be as you optimize.

### Workflow features

**Tabbed interface and split windows**: You can open multiple traces in side-by-side tabs or split a single trace into two windows to compare different regions of the same trace simultaneously.
![](https://developer.android.com/static/blog/assets/02_apa_side_by_side_tabs_8d692be1db_6wJB8.webp)

**Project-based workflow:** APA uses a project model that allows you to keep track of multiple traces from the project sidebar. This is especially useful for gathering the results of A/B testing and longitudinal tests, and keeping all of your results together for comparison \& quick access purposes.
![](https://developer.android.com/static/blog/assets/03_apa_workspace_management_c755c4a790_hHSMK.webp)

**Navigate visually using screenshots**: APA lets you capture screenshots during a trace (without any noticeable performance overhead) to home in on areas where you saw something affect performance by scrubbing through the timeline. Or even just to get your bearings.
![](https://developer.android.com/static/blog/assets/04_apa_netmarble_62ea3ae1c6_1G3axs.webp)

**Persistent view customizations:** When you pin or vertically resize tracks, we save those customizations so that they persist the next time you open the trace.

### Analysis tools \& new skills for AI agents

**Vulkan debug trace markers for render passes:** We support Vulkan debug annotations for render passes - which allow you to view Render Pass names you set from your codebase directly in the tracks and slices shown in APA.

This immensely helps you to make logical connections between the workloads you see in the profiler to where they are originating from in your codebase.
![](https://developer.android.com/static/blog/assets/05_vulkan_debug_markers_7032b9b1f2_ZkdF6H.webp)

**Use AI to build SQL queries for custom analysis work**: APA supports trace analysis via SQL queries and ships with a new Perfetto SQL skill for use with your favorite AI agents. This makes it easier to build queries without needing to remember Perfetto SQL schemas or the SQL syntax.
![](https://developer.android.com/static/blog/assets/06_apa_sql_queries_708d5e839f_NUel2.webp)

**Ask Gemini to analyze traces for you:**We've also added another Perfetto Analysis skill to answer high-level questions for you - like "Why is my app startup slow?" - helping you to find starting points when analyzing complex traces, using your favorite AI agent to pinpoint the answers.
![](https://developer.android.com/static/blog/assets/07_apa_sql_analysis_3d7b6c6536_1rfJVK.webp)

**FPS and Frame Duration times :** You can review the FPS and Frame duration time at a glance in the tracks to correlate it with other activity happening in your trace.
![](https://developer.android.com/static/blog/assets/08_apa_fps_track_1e661cbe2c_Z1T45ms.webp)

## Speed \& robustness improvements

**Speed and robustness improvements:** Rendering a trace is now typically 6x to 26x faster than Android GPU Inspector, and APA is significantly more stable when working with large traces.

### Case studies

We've worked with our early access partners to create detailed case studies showcasing how APA could be used to improve performance for Vulkan apps \& games.

## The Forge Interactive

[The Forge](https://theforge.dev/) used Android Performance Analyzer to identify the need to batch calls to vkCmdBindDescriptorSets, which reduced CPU setup costs by \~50%. This, in turn, slowed heat production on their device by 2-3x, leading to longer session times. They also used APA to identify opportunities to move font and UI rendering work over to the GPU, improving scalability.

You can read the full [case study from The Forge here](https://developer.android.com/android-performance-analyzer/case-study/the-forge.md.txt).

**Note:** This case study demonstrates how to use custom SQL queries in the profiler to generate a total rendering cost metric.
![](https://developer.android.com/static/blog/assets/09_apa_the_forge_fe64ec5d23_2uRtRu.webp)

## NetMarble -- Seven Deadly Sins: Origin

[Netmarble](https://www.netmarble.com/) used Android Performance Analyzer to fine-tune their game [*Seven Deadly Sins: Origin*](https://play.google.com/store/apps/details?id=com.netmarble.nanaori), focusing particularly on improving performance by making changes to the precision of their shaders, and exploring the impact of upscaling on the performance of their renderer.

This allowed them to reduce the GPU cost of rendering some scenes by up to 90%.

Read the full [NetMarble case study here](https://developer.android.com/android-performance-analyzer/case-study/netmarble-perf-analyzer.md.txt).
![](https://developer.android.com/static/blog/assets/10_apa_netmarble_00c3912087_Z1oOFI2.webp)

## Profiling model complexity in Google's Filament engine

Google has been improving the [Filament](https://github.com/google/filament) glTF Viewer, our physically-based rendering engine.

We spent some time digging into the viewer with a variety of scenes, and showed how to use Android Performance Analyzer to identify scenes that are too complex for the GPU, and how to trim them down to hit a target 60FPS, by improving texture compression and optimizing geometry. Memory consumption was also reduced in this process.

You can read [our exploration of Filament here](https://developer.android.com/android-performance-analyzer/case-study/filament.md.txt).
![](https://developer.android.com/static/blog/assets/11_apa_filament_02_2c8ffaff8c_1Nulxw.webp)

### Try out the Android Performance Analyzer Beta today!

The Android Performance Analyzer is available for you to try out and use today:

- **Standalone profiler:** [https://developer.android.com/android-performance-analyzer](https://developer.android.com/android-performance-analyzer)
- **Android Studio Canary Build (Panda 4 canary builds and later):** [https://developer.android.com/studio/preview](https://developer.android.com/studio/preview.md.txt)

This is beta software, which means that you might run into an occasional bug -- please report it to us if you find any (**Help Menu \> Submit a bug report**).

We're excited to see how you use the new Android Performance Analyzer, and how it will help your project's performance and reliability.

Explore this announcement and all Google I/O 2026 updates on [io.google](https://io.google/2026/?utm_source=blogpost&utm_medium=pr&utm_campaign=devblogs&utm_content).
Written by:

-

  ## [Mayank Jain](https://developer.android.com/blog/authors/blog-author.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/blog-author) ![View Mayank Jain's profile](https://developer.android.com/static/blog/assets/unnamed_2_feee4f83eb_2v5Cdi.webp) ![View Mayank Jain's profile](https://developer.android.com/static/blog/assets/unnamed_2_feee4f83eb_2v5Cdi.webp)
-

  ## [Simon Cooke](https://developer.android.com/blog/authors/simon-cooke.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/simon-cooke) ![View Simon Cooke's profile](https://developer.android.com/static/blog/assets/unnamed_3_3e22f4965c_1EPpUS.webp) ![View Simon Cooke's profile](https://developer.android.com/static/blog/assets/unnamed_3_3e22f4965c_1EPpUS.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
- ![](https://developer.android.com/static/blog/assets/04_Blog_Strapi_Banner_V6_cb105d2df4_1qAgX9.webp) [![View Sam Bright's profile](https://developer.android.com/static/blog/assets/Sam_Bright_Headshot_2023_ca4877d69c_Gv1hT.webp)](https://developer.android.com/blog/authors/sam-bright.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Notes from Google Play 2026: Broader reach, smarter tools, lasting growth](https://developer.android.com/blog/posts/notes-from-google-play-2026.md.txt)

  [Sam Bright](https://developer.android.com/blog/authors/sam-bright.md.txt)


  Thank you for making 2026 our best year yet. Together, we continued to deliver delightful experiences to over 3 billion users and make Google Play so much more than a store.
  December 16, 2026 7 min read
  - [#Google Play](https://developer.android.com/blog/topics/google-play.md.txt)
- ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  Today, we're sharing the latest updates to Android CLI.
  December 15, 2026 5 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)