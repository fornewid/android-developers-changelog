---
title: https://developer.android.com/blog/posts/top-3-updates-for-android-developer-productivity
url: https://developer.android.com/blog/posts/top-3-updates-for-android-developer-productivity
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Top 3 updates for Android developer productivity

2 min read ![](https://developer.android.com/static/blog/assets/MM_Dev_Productivity_Strapi_b7e79722e6_Z1dSchf.webp) 09 Jun 2026 [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt) Developer Relations Engineer Every year, Google I/O brings new announcements and resources across ecosystems and products, including Android development. As development shifts toward AI and agent-assisted tooling, we've expanded our offerings to better support you, however you decide to build for Android.
[Video](https://www.youtube.com/watch?v=7fQhKxQGy5A)

To help you stay up to date, here is a summary of the **top 3 announcements for Android Developer Productivity at I/O.**

### **1. Android CLI is now stable**

[Android CLI](https://developer.android.com/tools/agents/android-cli.md.txt) is now**stable at version 1.0**, with more capabilities and integrations.

The latest version of Android CLI introduces many new features, like programmatic version lookup and support for Journeys, and bridging capability to allow agents to **integrate directly with Android Studio** , via the [studio command](https://developer.android.com/tools/agents/android-cli.md.txt#studio-check).

Running Android Studio alongside the agent and Android CLI enables more efficient navigation in your project, more precise output, and access **Android Studio's unique tooling**, such as performance profilers, Compose Previews, and Android Device Streaming.
![](https://developer.android.com/static/blog/assets/1_agy_android_studio_a46e984e8b_ZrkCtX.webp) Android CLI now integrates seamlessly with Android Studio

Additionally, Google Antigravity now officially supports Android development, with the **Android resources bundle**, which includes the Android CLI and skills.

You can either install the bundle during onboarding after installation, or later from the **Settings \> Customizations \> Build With Google Plugins** menu. This provides Antigravity with all the powerful tools and knowledge of Android CLI to enable it to perform core tasks---from creating projects to deploying your app on a new virtual device---much more easily and efficiently.
![](https://developer.android.com/static/blog/assets/1_agy_android_cli_3aaba89633_2MUmn.webp) Google Antigravity now offers the Android resources bundle

Android CLI is now available through more package managers: like npm and homebrew. For more information, check out the [Android CLI blog post](https://android-developers.googleblog.com/2026/05/android-cli-stable-1-0-agent-development.html) and [official documentation.](https://developer.android.com/tools/agents/android-cli.md.txt)

### **2. Android skills keep growing**

To help models gain expertise for specific development patterns that follow our best practices, we are continuing to **expand our repository of Android skills** , available through [Android CLI](https://developer.android.com/tools/agents/android-cli.md.txt#skills-add) and [GitHub](https://github.com/android/skills).

Android skills ground LLMs in **specialized workflows and domain knowledge,** for the most common and more complex user journeys they might struggle with. We've shipped a fresh **new batch of skills,**with now more than 17 skills for areas such as:

- Adaptive UI
- Display Glasses and Jetpack Compose Glimmer for XR
- Migration to CameraX
- Perfetto SQL and Trace Analysis
- Jetpack Compose Styles API
- AppFunctions
- Verified email retrieval with Android Credential Manager
- Engage SDK integration
- Testing setup
- Wear OS Jetpack Compose Material3

![](https://developer.android.com/static/blog/assets/2_android_skills_dev_keynote_d8cd996b6f_wR5zY.webp) Android skills keep growing

You can browse skills and install using the Android CLI commands:

```
android skills list
android skills add –skill=<skill-name>
```

For more information, check out the [official documentation.](https://developer.android.com/tools/agents/android-skills.md.txt)

### **3. Android Bench adds new models**

Earlier this year, we launched [Android Bench](https://developer.android.com/bench) - our leaderboard for **testing LLMs on real-world Android development** challenges and tasks, with the goal of accelerating model improvements, so you have more helpful options for AI assistance.
![](https://developer.android.com/static/blog/assets/Bqxc_Gr_Pp_A9ya_Lkh_472be974e6_Z2hExuK.webp) Latest results from Android Bench leaderboard

You asked us to evaluate open models. So, at I/O, we added more commonly used ones, including our local model **Gemma 4** , to the leaderboard. We also added the latest models including **Gemini 3.5 Flash.**

We are also working on increasing the difficulty of challenges we're giving LLMs, including creating long running tasks, to continue encouraging improvements. These tasks will be coming soon to Android Bench. Check out the [Android Bench leaderboard](https://developer.android.com/bench) to see the latest results.

### **Android development anywhere**

By expanding our AI-assisted Android development offerings to Antigravity, through Android CLI and Android skills, and solidifying with the pro capabilities and production grade polish of Android Studio, we're **supporting Android developers wherever they choose to build.**

Have fun bringing your ideas to life faster and easier than ever before - we're excited to see what you build in this new era of agentic development.

Check out the full [Developer productivity at Google I/O 2026 YouTube playlist](https://www.youtube.com/playlist?list=PLWz5rJ2EKKc-XnEzj1_CBClxpkGwYQeLy) for more information.
Written by:

-

  ## [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/simona-milanovic) ![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp) ![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_186_1_24313f7522_Z1EOl0B.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Compose Previews, Crashlytics signals, profiling, and 40+ skills --- what's new in Android CLI and skills](https://developer.android.com/blog/posts/android-cli-skills-compose-previews-crashlytics-profiling.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  Today, we're sharing the latest updates to Android CLI.
  December 15, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/ABL_135_Android_CLI_and_Android_skills_Strapi_d22702426a_ZIUXgH.webp) [![View Simona Milanovic's profile](https://developer.android.com/static/blog/assets/Screenshot_2026_05_19_at_9_30_31_AM_4ebf3b750d_OxFbo.webp)](https://developer.android.com/blog/authors/simona-milanovic.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Device Streaming and Android skills - available in Android CLI](https://developer.android.com/blog/posts/android-cli-device-streaming-and-skills.md.txt)

  [Simona Milanovic](https://developer.android.com/blog/authors/simona-milanovic.md.txt)


  As Android developers, you have many choices when it comes to the agents, LLMs, tools, and command-line interfaces (CLI) you use for app development. Our goal is to help you build beautiful, high-quality Android apps, no matter how you choose to build.
  October 2, 2026 4 min read
  - [#Agentic Android development](https://developer.android.com/blog/topics/agentic-android-development.md.txt)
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