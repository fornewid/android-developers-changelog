---
title: https://developer.android.com/blog/posts/go-from-prompt-to-working-prototype-with-android-studio-panda-2
url: https://developer.android.com/blog/posts/go-from-prompt-to-working-prototype-with-android-studio-panda-2
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Go from prompt to working prototype with Android Studio Panda 2

3 min read ![](https://developer.android.com/static/blog/assets/as_Panda3_385cde5eac_ZcKD0l.webp) 03 Mar 2026 [![View Matt Dyor's profile](https://developer.android.com/static/blog/assets/matt_dyor_b779fca40e_Z1zsAdP.webp)](https://developer.android.com/blog/authors/matt-dyor.md.txt) [Matt Dyor](https://developer.android.com/blog/authors/matt-dyor.md.txt) Senior Product Manager Android Studio Panda 2 is now stable and ready for you to use in production. This release brings new agentic capabilities to Android Studio, enabling the agent to create an entire working application from scratch with the AI-powered New Project flow, and allowing the agent to automate the manual work of dependency updates.

Whether you're building your first prototype or maintaining a large, established codebase, these updates bring new efficiency to your workflow by enabling Gemini in Android Studio to help more than ever.

Here's a deep dive into what's new:

## **Create New Projects with AI**

Say goodbye to boilerplate starter templates that just get you to the start line. With the [AI-powered New Project flow](https://developer.android.com/studio/gemini/create-a-new-project-with-ai.md.txt), you can now build a working app prototype with just a single prompt.

The agent reduces the time you spend setting up dependencies, writing boilerplate code, and creating basic navigation, allowing you to focus on the creative aspects of app development. The AI-powered New Project flow allows you to describe exactly what you want to build - you can even upload images for style inspiration. The agent then creates a detailed project plan for your review.

When you're ready, the agent turns your plan into a first draft of your app using Android best practices, including Kotlin, Compose, and the latest stable libraries. Under your direction, it creates an autonomous generation loop: it generates the necessary code, builds the project, analyzes any build errors, and attempts to self-correct the code, looping until your project builds successfully. It then deploys your app to an Android Emulator and walks through each screen, verifying that the implementation works correctly and is true to your original request. Whether you need a simple single-screen layout, a multi-page app with navigation, or even an application integrated with Gemini APIs, the AI-powered New Project flow can handle it.

### **Getting Started**

To use the agent to set up a project, do the following:

1. Start Android Studio.
2. Select **New Project** on the **Welcome to Android Studio** screen (or **File \> New \> New Project** from within a project)
3. Select **Create with AI**.
4. Type your prompt into the text entry field and click **Next** . For best results we recommend using a paid [Gemini API key](https://developer.android.com/studio/gemini/add-api-key.md.txt) or third-party [remote model](https://developer.android.com/studio/gemini/use-a-remote-model.md.txt).

![](https://developer.android.com/static/blog/assets/img1_what_do_you_want_to_build_8b609005c6_1pGtyM.webp)

*Create a New Project with AI in Android Studio*

5. Name your app and click **Finish** to start the generation process.

6. Validate the finished app using the project plan and by running your app in the Android Emulator or on an Android device.
![](https://developer.android.com/static/blog/assets/newproject_Flow_86d8c2c331_Z1yBuwi.webp)

*AI-powered New Project flow*

For more details on the New Project flow, check out the [official documentation](https://developer.android.com/studio/gemini/create-a-new-project-with-ai.md.txt).

### **Share What You Build**

We want to hear from you and see the apps you're able to build using the New Project flow. Share your apps with us by using #AndroidStudio in your social posts. We'll be amplifying some of your submissions on our social channels.

### **Unlock more with your Gemini API key**

While the agent works out-of-the-box using Android Studio's default no-cost model, providing your own Google AI Studio API key unlocks the full potential of the assistant. By connecting a paid Gemini API key, you get access to the fastest and latest models from Google. It also allows the New Project flow to access Nano Banana, our best model for image generation, in order to ideate on UI design --- allowing the agent to create richer, higher fidelity application designs.

In the AI-powered New Project flow, this increased capability means larger context windows for more tailored generation, as well as superior code quality. Furthermore, because the Agent uses Nano Banana behind the scenes for enhanced design generation, your prototype doesn't just work well---it features visually appealing, modern UI layouts and looks professional from the get go.

## Version Upgrade Assistant

Keeping your project dependencies up to date is time-consuming and often causes cascading build errors. You fix one issue by updating a dependency, only to introduce a new issue somewhere else.

The Version Upgrade Assistant in Android Studio just made that a problem of the past. You can now let AI do the heavy lifting of managing dependencies and boilerplate so you can focus on creating unique experiences for your users.

To use this feature, simply right-click in your version catalog, select **AI** , and then **Update Dependencies**.
![](https://developer.android.com/static/blog/assets/versions_823cdf76df_Z1hpzmH.webp)

*Version Upgrade Assistant accessed from Version Catalog*

You can also access the Version Upgrade Assistant from the **Refactor** menu---just choose **Update all libraries with AI**.
![](https://developer.android.com/static/blog/assets/versions2_12062592c2_20zkOq.webp)

*Version Upgrade Assistant accessed from the Refactor menu*

The agent runs multiple automated rounds---attempting builds, reading error messages, and adjusting versions---until the build succeeds. Instead of manually fighting through dependency conflicts, you can let the agent handle the iterative process of finding a stable configuration for you. Read the [documentation](https://developer.android.com/studio/gemini/manage-dependencies) for more information on Version Upgrade Assistant.

### **Gemini 3.1 Pro is available in Android Studio**

We released Gemini 3.1 Pro preview, and it is even better than Gemini 3 Pro for reasoning and intelligence. You can access it in Android Studio by plugging in your Gemini API key. Put the new model to work on your toughest bugs, code completion, and UI logic. Let us know what you think of the new model.
![](https://developer.android.com/static/blog/assets/geminipro2_f3626b4f5d_YwXkl.webp)

* Gemini 3.1 Pro Now Available in Android Studio*

## **Get started**

Dive in and accelerate your development. [Download](https://developer.android.com/studio.md.txt) Android Studio Panda 2 and start exploring these powerful new agentic features today.

As always, your feedback is crucial to us. [Check known issues](https://developer.android.com/studio/known-issues.md.txt), [report bugs](https://developer.android.com/studio/report-bugs.md.txt), and be part of our vibrant community on [LinkedIn](https://www.linkedin.com/showcase/androiddev/posts/?feedView=all), [Medium](https://medium.com/androiddevelopers), [YouTube](https://www.youtube.com/c/AndroidDevelopers/videos), or [X](https://twitter.com/androidstudio). Happy coding!
Written by:

-

  ## [Matt Dyor](https://developer.android.com/blog/authors/matt-dyor.md.txt)

  ###### Senior Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/matt-dyor) ![View Matt Dyor's profile](https://developer.android.com/static/blog/assets/matt_dyor_b779fca40e_Z1zsAdP.webp) ![View Matt Dyor's profile](https://developer.android.com/static/blog/assets/matt_dyor_b779fca40e_Z1zsAdP.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/as_Panda3_385cde5eac_ZcKD0l.webp) [![View Matt Dyor's profile](https://developer.android.com/static/blog/assets/matt_dyor_b779fca40e_Z1zsAdP.webp)](https://developer.android.com/blog/authors/matt-dyor.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Level up your development with Planning Mode and Next Edit Prediction in Android Studio Panda 4](https://developer.android.com/blog/posts/level-up-your-development-with-planning-mode-and-next-edit-prediction-in-android-studio-panda-4.md.txt)

  [Matt Dyor](https://developer.android.com/blog/authors/matt-dyor.md.txt)


  Android Studio Panda 4 is now stable and ready for you to use in production. This release brings Planning Mode, Next Edit Prediction, and more, making it easier than ever to build high-quality Android apps.
  April 21, 2026 4 min read
- ![](https://developer.android.com/static/blog/assets/as_Panda3_385cde5eac_ZcKD0l.webp) [![View Matt Dyor's profile](https://developer.android.com/static/blog/assets/matt_dyor_b779fca40e_Z1zsAdP.webp)](https://developer.android.com/blog/authors/matt-dyor.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Increase Guidance and Control over Agent Mode with Android Studio Panda 3](https://developer.android.com/blog/posts/increase-guidance-and-control-over-agent-mode-with-android-studio-panda-3.md.txt)

  [Matt Dyor](https://developer.android.com/blog/authors/matt-dyor.md.txt)


  Android Studio Panda 3 is now stable and ready for you to use in production. This release gives you even more control and customization over your AI-powered workflows, making it easier than ever to build high-quality Android apps.
  April 2, 2026 3 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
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
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)