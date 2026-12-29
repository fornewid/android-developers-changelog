---
title: https://developer.android.com/blog/posts/android-studio-quail-2-is-stable-multi-task-with-the-android-studio-ai-agent
url: https://developer.android.com/blog/posts/android-studio-quail-2-is-stable-multi-task-with-the-android-studio-ai-agent
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Android Studio Quail 2 is Stable: Multi-task with the Android Studio AI agent

3 min read ![](https://developer.android.com/static/blog/assets/Quail_Blog_Strapi_46fcc9f1a1_1b91Ge.webp) 16 Jul 2026 [![View Amman Asfaw's profile](https://developer.android.com/static/blog/assets/unnamed_11_a00df7e0e8_Z1CHwnO.webp)](https://developer.android.com/blog/authors/amman-asfaw.md.txt) [Amman Asfaw](https://developer.android.com/blog/authors/amman-asfaw.md.txt) Product Manager, Android Studio Android Studio Quail 2 is now stable and ready for you to use in production, bringing a shift to your IDE with concurrent agentic workflows, natively integrated memory leak profiling, and context-aware crash remediation. Whether you are performing a sweeping architectural overhaul, tracing a memory leak, or resolving a critical production crash, Android Studio keeps you anchored in your workspace by reducing manual friction.

Here's a deep dive into what's new:

### **Multi-tasking with parallel chats**

In Android Studio Quail 2, we've been hard at work redesigning Agent Mode from the ground up. This new architecture provides better performance, offers more flexibility for decomposing complex tasks, and improves the suite of internal tools the agent uses to do its work.

In addition to these behind-the-scenes improvements, these changes also allow you to converse across multiple agent chats simultaneously. Waiting for the Android Studio agent to finish a task before you can ask another question or initiate a separate task in Agent Mode is a bottleneck of the past. You can multi-task seamlessly: kick off a UI refactor in one tab, fix a ProGuard rule in a second, and generate documentation in a third.

You can also change which models the agent uses from chat to chat based on the requests you have. Take a look at [Android Bench](http://d.android.com/bench) for an analysis of how LLMs perform Android development tasks.

- With parallel chats, **How to use:** Click the **"+"** icon to start a new parallel conversation, and use the **History** icon to navigate between active tasks. Alternatively, select File \> New \> New Agent Tab to open a conversation in a dedicated tab.
- **Note:** Worktree support is currently unavailable. Exercise caution when running concurrent chats that modify the same project files, which can potentially lead to editor conflicts.

[Video](https://www.youtube.com/watch?v=U6T67Lbar-w)

![](https://developer.android.com/static/blog/assets/image_baf6beb0a8_12Rb9j.webp) Use the History icon to navigate between active tasks.

### **Memory leak detection with LeakCanary**

Memory leaks in Android occur when your code holds onto an object's reference long after its life cycle has ended. This prevents the Garbage Collector from reclaiming that memory, eventually leading to sluggish performance or OutOfMemoryError.

Hunting down memory leaks can be a tedious, manual task. Starting with Android Studio Quail 2, the popular open-source leak detector [LeakCanary](https://square.github.io/leakcanary/) is natively integrated directly into the Profiler as a dedicated, first-class task.

This integration transforms your debugging performance by lifting and shifting the heap analysis off your resource-constrained testing phone, and onto your powerful development computer. By running the analysis on your computer, leak tracing is up to five times faster and jank-free, leaving your test app running smoothly on the device.

Once a leak is detected during a profiling session:

- The Profiler renders an interactive, color-coded leak trace, grouping occurrences and estimating lost memory.
- You can click **Go to declaration** on any leaking object in the trace to instantly jump to that exact line of code in your editor.
- You can click **Fix with Agent** to have the Gemini agent ingest the trace, explain the root cause of the retained reference, and write the exact code change (such as unbinding a listener or clearing a static reference) to plug the leak.

![](https://developer.android.com/static/blog/assets/Leak_Canary_Lg_a2b012e26e_RTJr8.webp) Review memory leaks identified via LeakCanary through the Fix with Agent button.

### **App Quality Insights agent integration**

Tracking down the root cause of an app crash can require manually synthesizing stack traces, device data, and source code. However Android Studio's App Quality Insights (AQI) is now fully integrated with Agent Mode to do the heavy lifting for you.

When you click on a crash in the AQI panel, you immediately get a concise, high-level summary of the issue. If you need to dig deeper, simply click **See more**. This opens a dedicated chat where the agent uses your selected model and pulls in local source code and the full stack trace to deliver a comprehensive explanation of the failure.

With the new agent integration, you move directly from issue identification to resolution. By clicking **Fix with AI**, the agent will analyze the issue, propose a step-by-step fix plan, and---upon your approval---apply the necessary code changes directly to your project and verify the resulting fix

[Video](https://www.youtube.com/watch?v=JjgEePciHHg)

### **Quality \& stability improvements**

Beyond new features, we've continued our focus on quality by addressing numerous bugs and incorporating the latest stability and performance improvements from the IntelliJ platform, making this a significant enhancement for your daily development.

### **Get Started**

Ready to dive in and accelerate your development? [Download](https://developer.android.com/studio.md.txt) Android Studio Quail 2 and start exploring these new features today! As always, your feedback is crucial to us. [Check known issues](https://developer.android.com/studio/known-issues.md.txt), [report bugs](https://developer.android.com/studio/report-bugs.md.txt), and be part of our vibrant community on [LinkedIn](https://www.linkedin.com/showcase/androiddev/posts/?feedView=all) [Medium](https://medium.com/androiddevelopers), [YouTube](https://www.youtube.com/c/AndroidDevelopers/videos), or [X](https://twitter.com/androidstudio).
- [#Gemini in Android Studio](https://developer.android.com/blog/topics/gemini-in-android-studio.md.txt)
- [# Quail 2](https://developer.android.com/blog/topics/quail-2.md.txt)
- [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
Written by:

-

  ## [Amman Asfaw](https://developer.android.com/blog/authors/amman-asfaw.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/amman-asfaw) ![View Amman Asfaw's profile](https://developer.android.com/static/blog/assets/unnamed_11_a00df7e0e8_Z1CHwnO.webp) ![View Amman Asfaw's profile](https://developer.android.com/static/blog/assets/unnamed_11_a00df7e0e8_Z1CHwnO.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Quail_Blog_Strapi_c8d4ba2105_ZqnmK9.webp) [![View Amman Asfaw's profile](https://developer.android.com/static/blog/assets/unnamed_11_a00df7e0e8_Z1CHwnO.webp)](https://developer.android.com/blog/authors/amman-asfaw.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Leverage Android skills and Gemma 4 in Android Studio Quail 4](https://developer.android.com/blog/posts/leverage-android-skills-and-gemma-4-in-android-studio-quail-4.md.txt)

  [Amman Asfaw](https://developer.android.com/blog/authors/amman-asfaw.md.txt)


  This is the final stable release for Android Studio Quail. The new features in Android Studio enable you to build premium apps with AI efficiently and effectively.
  September 1, 2026 5 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - [#Android Skills](https://developer.android.com/blog/topics/android-skills.md.txt)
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
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)