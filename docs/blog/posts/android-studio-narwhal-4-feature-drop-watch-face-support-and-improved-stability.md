---
title: https://developer.android.com/blog/posts/android-studio-narwhal-4-feature-drop-watch-face-support-and-improved-stability
url: https://developer.android.com/blog/posts/android-studio-narwhal-4-feature-drop-watch-face-support-and-improved-stability
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Android Studio Narwhal 4 Feature Drop: watch face support and improved stability

5 min read ![](https://developer.android.com/static/blog/assets/as_Narwhal_7bf25b6657_Z1mV2I8.webp) 09 Oct 2025 [![View Paris Hsu's profile](https://developer.android.com/static/blog/assets/2_o2_H5_V1lr_Zrcfhto_Au9_B2_Q_fd3ec10461_acae303cd5_ZASx4V.webp)](https://developer.android.com/blog/authors/paris-hsu.md.txt) [Paris Hsu](https://developer.android.com/blog/authors/paris-hsu.md.txt) Product Manager, Android Studio [Android Studio Narwhal 4 Feature Drop](https://developer.android.com/studio.md.txt) is now stable and ready for you to use! This release brings targeted support for declarative Wear OS watch faces, a new customization option for your Project view, and continues our focus on quality by fixing 550+ numbers of bugs to improve stability and performance. You told us Agent Mode has been really helpful for your productivity, and we've now graduated it from being in preview to being stable.

This is also the final feature drop for the Android Studio Narwhal releases. With the [new monthly release cadence](https://android-developers.googleblog.com/2025/08/accelerating-development-with-monthly-releases-android-studio-2x-more-than-before.html), we've been delivering new features and bug fixes every month. The last three Narwhal releases have been packed with features, including the launch of Agent Mode and Compose previews. We'd like to not only share what's new in this release, but also recap some key features from the Narwhal releases.

## What's New in Android Studio Narwhal 4 Feature Drop

Here are the new features shipping with this release:

### Declarative Wear OS watch faces support in Android Studio ⌚

Android Studio Narwhal 4 Feature Drop improves the workflow for creating Wear OS [watch faces](https://developer.android.com/training/wearables/watch-faces) by introducing editor support for the [Watch Face XML Format](https://developer.android.com/training/wearables/wff.md.txt) to write, debug, and fine-tune your watch face designs directly within the IDE. This helps you work faster by bringing the Android development process into the IDE instead of having to change context and work with multiple programs when developing watch faces.
![](https://developer.android.com/static/blog/assets/Declarative_watchfaces_4fa8d2cf1c_1u8PC1.webp)

Android Studio lets you directly edit the XML files used in the Watch Face Format. It now provides code completion for tags and attributes based on the official Watch Face Format schemas and live error validation that helps identify issues like missing required attributes. Android Studio also includes resource linking to quickly navigate to drawable resources and other referenced XML elements along with advanced syntax support for handling arithmetic expressions and data source references embedded in the XML. Finally, you can deploy watch faces directly to a Wear OS emulator or physical device from Android Studio.

### Option to make Project view your default 📂

Tired of always having to switch to the Project view every time you open a new project? There is a new setting to have new projects open in Project view by default. To enable the setting go to **File** (**Android Studio** on macOS) **\> Settings \> Advanced Settings \> Project View** and select **Set Project view as the default**.
![](https://developer.android.com/static/blog/assets/large_Project_view_default_8f84ca0259_6a23e31a8f_Z1TxiHc.webp)

## A look back: key features from the Android Studio Narwhal releases

The Android Studio Narwhal releases have been packed with features, especially with our move to monthly releases. Between powerful AI integrations and new testing tools, it can be easy to miss an update. Below, we highlight a few key features, but for a complete look at everything we shipped, we highly recommend reading the full posts for [Narwhal Feature Drop](https://android-developers.googleblog.com/2025/07/android-studio-narwhal-feature-drop-stable-agent-mode.html) and [Narwhal 3 Feature Drop](https://android-developers.googleblog.com/2025/09/android-studio-narwhal-3-smarter-ai-backup-restore-compose-preview.html).

Here's a quick summary of some of the top features you should be trying out:

### Agent Mode (now stable!)

Have Google Gemini help with your tasks by using [Agent Mode](https://developer.android.com/studio/gemini/agent-mode.md.txt). The AI agent can understand your project, break down complex tasks into smaller steps, make edits on your behalf, and help you with multi-step operations --- like adding new features, refactoring code, or debugging complex issues right inside your IDE. [Developers such as Entri used Agent Mode](https://youtu.be/zpAy91KUkfg?si=AM2U73VviAheBXxu&t=146) to generate Jetpack Compose layouts from UI mockups, and found that Gemini in Android Studio reduced their overall UI development time by 40%.
![](https://developer.android.com/static/blog/assets/large_agent_mode_bc15d51e81_398cb81353_23ew4t.webp)

### Android partner device labs (using Android Device Streaming)

We expanded Android Device Streaming by adding [Android Partner Device Labs](https://developer.android.com/studio/run/android-device-streaming.md.txt#2P). This gives you secure access to a wide range of remote, physical devices from partners like Samsung, enabling you to test your app's compatibility and performance on some of the most popular devices in the market, directly from Android Studio.
![](https://developer.android.com/static/blog/assets/large_Partner_device_labs_9f591f44d0_a8477e5007_1Odkwr.webp)

### Test app backup and restore

We added tools to test your app's data backup and restoration flow. This is critical for ensuring a smooth user experience when switching to a new device. You can generate a backup of your app's data, restore it to another device, and even attach backups to your run configurations to test this flow easily.
![](https://developer.android.com/static/blog/assets/large_Backup_restore_50901ad504_4255c19f0b_ZlBoPN.webp)

### Resizable Compose Preview

Building responsive UIs became much easier in Android Studio Narwhal. [Compose Preview](https://developer.android.com/develop/ui/compose/tooling/previews.md.txt) now supports dynamic resizing, giving you instant visual feedback on how your UI adapts to different screen sizes. You can simply enter Focus mode in the Compose Preview and drag the edges to see your layout change in real time.
![](https://developer.android.com/static/blog/assets/resizable_preview_87e89db34a_dfee635ba1_1N1aKP.webp)

### Google Play policy insights

Get early warnings about potential Google Play policy violations to help you build more compliant apps with Play Policy Insights, now in Android Studio. The IDE now shows lint warnings directly in your code when it relates to a Google Play policy requirement. You can also integrate these lint checks into your CI/CD pipelines. These insights provide an overview of the policy, dos and don'ts, and links more resources, helping you address potential issues early in your development cycle.
![](https://developer.android.com/static/blog/assets/small_unnamed_488ff3b00e_0c9103612e_2gC8fS.webp)

*** ** * ** ***

### Summary

To recap, the entire Android Studio Narwhal release series, including this Narwhal 4 Feature Drop, has delivered a wide array of powerful features. Here is a comprehensive summary of the major additions:

**Develop with AI (Gemini)**

- **Agent Mode:** An semi-autonomous AI assistant that helps with complex, multi-step operations like refactoring, adding features, and debugging.
- **AGENTS.md support:** Provide project-specific context, instructions, and style guides to Gemini.
- **Rules in Prompt Library:** Customize Gemini's output to match your team's coding standards.
- **Image \& @File attachment:** Attach screenshots and project files for more context-aware responses.
- **Transform UI (Studio Labs):** Use natural language to iterate on Compose UI directly in the preview window.

**Faster UI iteration and development**

- **Declarative Wear OS watch faces support (New in Narwhal 4 ✨):** Write, debug, and deploy watch faces with code completion, error validation, and direct deployment.
- **Resizable Compose Preview:** Dynamically resize previews in Focus mode to instantly test responsive UIs.
- **Compose preview improvements:** Better code navigation and a new picker for managing previews.

**Optimize, refine and test**

- **Test App Backup and Restore:** Easily test your app's data backup and restoration flow for new device transfers.
- **Android Partner Device Labs:** Access a wide range of remote, physical partner devices from Samsung and more for testing.
- **Google Play policy insights:** Get early warnings about potential Play Policy violations directly in the IDE.
- **Proguard inspections:** Identify and fix overly broad keep rules for better code optimization.
- **K2 mode by default:** Faster performance with the next-generation Kotlin compiler.
- **16 KB page size support:** Lint warnings and an emulator to prepare for new devices.

**Immersive development (XR)**

- **Embedded Android XR emulator:** Run the XR emulator directly inside the IDE.
- **Embedded Layout Inspector for Android XR:** Inspect and optimize UI layouts within the XR environment.
- **Android XR project template:** A new template to quickly start XR projects.

**IDE workflow and quality improvements**

- **Project view default (New in Narwhal 4 ✨):** A new advanced setting to always open new projects in the Project view.
- **Display build files under module:** Improve project navigation in the Android view.
- **Manual project sync:** Gain more control over when Gradle syncs occur in large projects.
- **Quality improvements:** Fixed xx numbers of bugs in this release for better stability and performance.

*** ** * ** ***

## Get started

Ready to accelerate your development? [**Download**](https://developer.android.com/studio.md.txt)**Android Studio Narwhal 4 Feature Drop from the stable channel today!**

Your feedback is essential. Please continue to share your thoughts by [reporting bugs](https://developer.android.com/studio/report-bugs.md.txt) or [suggesting features](https://developer.android.com/studio/report-bugs.md.txt). For early access to the latest features, download Android Studio from the [Canary channel](https://developer.android.com/studio/preview.md.txt).

Join our vibrant Android developer community on[LinkedIn](https://www.google.com/search?q=https://www.linkedin.com/company/android-developers/),[Medium](https://android-developers.googleblog.com/),[YouTube](https://www.youtube.com/user/androiddevelopers), or[X](https://x.com/AndroidDev). We can't wait to see what you build!
- [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
Written by:

-

  ## [Paris Hsu](https://developer.android.com/blog/authors/paris-hsu.md.txt)

  ###### Product Manager, Android Studio

  [read_more
  View profile](https://developer.android.com/blog/authors/paris-hsu) ![View Paris Hsu's profile](https://developer.android.com/static/blog/assets/2_o2_H5_V1lr_Zrcfhto_Au9_B2_Q_fd3ec10461_acae303cd5_ZASx4V.webp) ![View Paris Hsu's profile](https://developer.android.com/static/blog/assets/2_o2_H5_V1lr_Zrcfhto_Au9_B2_Q_fd3ec10461_acae303cd5_ZASx4V.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_177_02_6ea1088ef1_Z1Xrfcq.webp) [![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp)](https://developer.android.com/blog/authors/burak-nehbit.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose.md.txt)

  [Burak Nehbit](https://developer.android.com/blog/authors/burak-nehbit.md.txt)


  Jetpack Compose is how Android UI gets built today. More than 72% of the top 1,000 apps use it in production, and at Google I/O 2026 we announced that Android is Compose first: our team is dedicated to supporting your Compose development, while the Views toolkit is in maintenance mode.

  December 9, 2026 4 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- ![](https://developer.android.com/static/blog/assets/Rabbit2_Strapi_27563aeaf4_1BAzRM.webp) [![View Matthew Warner's profile](https://developer.android.com/static/blog/assets/matthew_warner_67a99317e4_ZNF3fo.webp)](https://developer.android.com/blog/authors/matthew-warner.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Your favorite agents are now integrated in Android Studio](https://developer.android.com/blog/posts/ai-agents-android-studio-integration.md.txt)

  [Matthew Warner](https://developer.android.com/blog/authors/matthew-warner.md.txt)


  Android Studio Rabbit 2 is now stable and ready for you to use in production. This release includes key features to improve your development such as Bring Your Own Agent, new XR Emulator features, a LeakCanary update, a new agent skills manager tool, AI code review, and more.
  October 28, 2026 3 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- ![](https://developer.android.com/static/blog/assets/Introducing_Fast_and_Reliable_Wireless_Debugging_Strapi_cf55ad145b_2vFLdh.webp) [![View Steven Jenkins's profile](https://developer.android.com/static/blog/assets/headshot_e042d23f90_dYVWq.webp)](https://developer.android.com/blog/authors/steven-jenkins.md.txt)[![View Sherif Eid's profile](https://developer.android.com/static/blog/assets/unnamed_21_15c8771770_1MKUKC.webp)](https://developer.android.com/blog/authors/sherif-eid.md.txt)[![View Fabien Sanglard's profile](https://developer.android.com/static/blog/assets/unnamed_22_2cb6a389f1_Poh5q.webp)](https://developer.android.com/blog/authors/fabien-sanglard.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing Fast and Reliable Wireless Debugging with Android Debug Bridge (ADB) Wi-Fi 2.0](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0.md.txt)

  [Steven Jenkins](https://developer.android.com/blog/authors/steven-jenkins.md.txt), [Sherif Eid](https://developer.android.com/blog/authors/sherif-eid.md.txt), [Fabien Sanglard](https://developer.android.com/blog/authors/fabien-sanglard.md.txt)


  Wireless debugging on Android is now faster, more reliable, and easier to set up than ever. With ADB Wi-Fi 2.0, we've introduced a new server stack and smarter network handling to directly address developer feedback around usability gaps.
  September 9, 2026 1 min read
  - [#Wireless Debugging](https://developer.android.com/blog/topics/wireless-debugging.md.txt)
  - [#ADB Wi-Fi 2.0](https://developer.android.com/blog/topics/adb-wi-fi-2-0.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/Quail_Blog_Strapi_c8d4ba2105_ZqnmK9.webp) [![View Amman Asfaw's profile](https://developer.android.com/static/blog/assets/unnamed_11_a00df7e0e8_Z1CHwnO.webp)](https://developer.android.com/blog/authors/amman-asfaw.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Leverage Android skills and Gemma 4 in Android Studio Quail 4](https://developer.android.com/blog/posts/leverage-android-skills-and-gemma-4-in-android-studio-quail-4.md.txt)

  [Amman Asfaw](https://developer.android.com/blog/authors/amman-asfaw.md.txt)


  This is the final stable release for Android Studio Quail. The new features in Android Studio enable you to build premium apps with AI efficiently and effectively.
  September 1, 2026 5 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - [#Android Skills](https://developer.android.com/blog/topics/android-skills.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)