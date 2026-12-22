---
title: https://developer.android.com/blog/posts/android-cli-build-android-apps-3x-faster-using-any-agent
url: https://developer.android.com/blog/posts/android-cli-build-android-apps-3x-faster-using-any-agent
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Android CLI and skills: Build Android apps 3x faster using any agent

4 min read ![](https://developer.android.com/static/blog/assets/hours_CLI_Dark_Strapi_2x_427f20cc78_2j204D.webp) 16 Apr 2026 [![View Adarsh Fernando's profile](https://developer.android.com/static/blog/assets/Adarsh_profile_picture_8e88f2831a_Z1Axs64.webp)](https://developer.android.com/blog/authors/adarsh-fernando.md.txt)[![View Esteban de la Canal's profile](https://developer.android.com/static/blog/assets/estebandlc_profile_800x800_1d536f02a7_QwHh2.webp)](https://developer.android.com/blog/authors/esteban-de-la-canal.md.txt) [Adarsh Fernando](https://developer.android.com/blog/authors/adarsh-fernando.md.txt) \& [Esteban de la Canal](https://developer.android.com/blog/authors/esteban-de-la-canal.md.txt) As Android developers, you have many choices when it comes to the agents, tools, and LLMs you use for app development. Whether you are using Gemini in Android Studio, Gemini CLI, Antigravity, or third-party agents like Claude Code or Codex, our mission is to ensure that high-quality Android development is possible everywhere.
[Video](https://www.youtube.com/watch?v=AhrXPjk22OE)

Today, we are introducing a new suite of [**Android tools and resources for agentic workflows**](http://d.android.com/tools/agents) --- Android CLI with Android skills and the Android Knowledge Base. This collection of tools is designed to eliminate the guesswork of core Android development workflows when you direct an agent's work outside of Android Studio, making your agents more efficient, effective, and capable of following the latest recommended patterns and best practices.

Whether you are just starting your development journey on Android, are a seasoned Android developer, or managing apps across mobile and web platforms, building your apps with the latest guidance, tools, and AI-assistance is easier than ever. No matter which environment you begin with these resources, you can always transition your development experience to Android Studio---where the state-of-the-art tools and agents for Android development are available to help your app experience truly shine.

### **(Re)Introducing the Android CLI**

Your agents perform best when they have a lightweight, programmatic interface to interact with the Android SDK and development environment. So, at the heart of this new workflow is a revitalized **Android CLI**. The new Android CLI serves as the primary interface for Android development from the terminal, featuring commands for environment setup, project creation, and device management---with more modern capabilities and easy updatability in mind.

*The *`*create*`* command makes an Android app project in seconds.*

In our internal experiments, Android CLI improved project and environment setup by reducing LLM token usage by more than **70%,** and tasks were completed **3X faster** than when agents attempted to navigate these tasks using only the standard toolsets.

Key capabilities available to you include:

- **SDK management** : Use `android sdk install` to download only the specific components needed, ensuring a lean development environment.
- **Snappy project creation** : The `android create` command generates new projects from official templates, ensuring the recommended architecture and best practices are applied from the very first line of code.
- **Rapid device creation and deployment** : Create and manage virtual devices with `android emulator` and deploy apps using `android run`, eliminating the guesswork involved in manual build and deploy cycles.
- **Updatability:** Run `android update` to ensure that you have the latest capabilities available.

*Android CLI can create a device, run your app on it, and make it easier for agents to navigate UI.*

While Android CLI will empower your agentic development flows, it's also been designed to streamline CI, maintenance, and any other scripted automation for the increasingly distributed nature of Android development. [Download](https://developer.android.com/tools/agents.md.txt) and try out the Android CLI today!

### **Grounding LLMs with official Android Skills**

Traditional documentation can be descriptive, conceptual, and high-level. While perfect for learning, LLMs often require precise, actionable instructions to execute complex workflows without using outdated patterns and libraries.

To bridge this gap, we are launching the [**Android skills GitHub repository**](http://goo.gle/android-skills). Skills are modular, markdown-based (`SKILL.md`) instruction sets that provide a technical specification for a task and are designed to trigger automatically when your prompt matches the skill's metadata, saving you the hassle of manually attaching documentation to every prompt.

Android skills cover some of the most common workflows that some Android developers and LLMs may struggle with---they help models better understand and execute specific patterns that follow our best practices and guidance on Android development.

In our initial release, the repository includes skills like:

- **Navigation 3**setup and migration.
- Implementing **edge-to-edge** support.
- **AGP 9** and **XML-to-Compose** migrations.
- R8 config analysis, and more!

If you're using Android CLI, you can browse and set up your agent workflow with our growing collection of skills using the `android skills` command. These skills can also live alongside any other skills you create, or third-party skills created by the Android developer community. Learn more about getting started with [Android skills](http://d.android.com/tools/agents/android-skills).

*Install Android skills via the Android CLI to make your agent more effective and efficient. *

### **The latest guidance via the Android Knowledge Base**

The third component we are launching today is the **Android Knowledge Base.** Accessible through the `android docs` command and already available in the latest version of Android Studio, this specialized data source enables agents to search and fetch the latest authoritative developer guidelines to use as relevant context.

*The Android Knowledge Base ensures agents have the latest context, guidance, and best practices for Android.*

By accessing the frequently updated knowledge base, agents can ground their responses in the most recent information from Android developer docs, Firebase, Google Developers, and Kotlin docs. This ensures that even if an LLM's training cutoff is a year old, it can still provide guidance on the latest frameworks and patterns we recommend today.

### **Android Studio: The ultimate destination for premium apps**

In addition to empowering developers and agents to handle project setup and boilerplate code, we've also designed these new tools and resources to make it easier to transition to **Android Studio**. That means you can start a prototype quickly with an agent using Android CLI and then open the project in Android Studio to fine-tune your UI with visual tools for code editing, UI design, deep debugging, and advanced profiling that scale with the growing capabilities of your app.

And when it is time to build a high-quality app for large-scale publication across various device types, our agent in Android Studio is here to help, while leveraging the latest development best practices and libraries. Beyond the powerful **Agent and Planning Modes** for active development, we have introduced an **AI-powered New Project flow**, which provides an entry point to rapidly prototyping your next great idea for Android.

These built-in agents make it simple to extend your app ideas across phones, foldables, tablets, Wear OS, Android Auto, and Android TV. Equipped with full context of your project's source code and a comprehensive suite of debugging, profiling, and emulation tools, you have an end-to-end, AI-accelerated toolkit at your disposal.

### **Get started today**

Android CLI is available in preview today, along with a growing set of Android skills and knowledge for agents. To get started, head over to [**d.android.com/tools/agents**](https://developer.android.com/tools/agents.md.txt) to download Android CLI.
Written by:

-

  ## [Adarsh Fernando](https://developer.android.com/blog/authors/adarsh-fernando.md.txt)

  ###### Group Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/adarsh-fernando) ![View Adarsh Fernando's profile](https://developer.android.com/static/blog/assets/Adarsh_profile_picture_8e88f2831a_Z1Axs64.webp) ![View Adarsh Fernando's profile](https://developer.android.com/static/blog/assets/Adarsh_profile_picture_8e88f2831a_Z1Axs64.webp)
-

  ## [Esteban de la Canal](https://developer.android.com/blog/authors/esteban-de-la-canal.md.txt)

  ###### Senior Staff Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/esteban-de-la-canal) ![View Esteban de la Canal's profile](https://developer.android.com/static/blog/assets/estebandlc_profile_800x800_1d536f02a7_QwHh2.webp) ![View Esteban de la Canal's profile](https://developer.android.com/static/blog/assets/estebandlc_profile_800x800_1d536f02a7_QwHh2.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Catching Jetpack Compose performance gotchas with your AI coding agent](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.
  December 15, 2026 10 min read
- ![](https://developer.android.com/static/blog/assets/ABL_167_Strapi_264096a359_1cAtKp.webp) [![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)](https://developer.android.com/blog/authors/dohyun-kim.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Vulkan: The Essential Standard for High-Performance Android Gaming](https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming.md.txt)

  [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt)


  Vulkan is not just a replacement for older APIs; it is a fundamental shift in how software communicates with graphics hardware. By shifting direct control from the driver to the application, Vulkan empowers developers to unlock key advantages.
  December 2, 2026 5 min read
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/0817_Booking_assistant_agentic_cloud_Strapi_36710f6e0c_hrRjy.webp) [![View Jolanda Verhoef's profile](https://developer.android.com/static/blog/assets/jolanda_b0e2beee3e_1gwMmp.webp)](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: In-app agentic workflows](https://developer.android.com/blog/posts/build-intelligent-android-apps-in-app-agentic-workflows.md.txt)

  [Jolanda Verhoef](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where you take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post you learned how to connect to the intelligence system using AppFunctions.
  September 28, 2026 9 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)