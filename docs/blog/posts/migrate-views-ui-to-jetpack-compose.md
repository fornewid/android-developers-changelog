---
title: https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose
url: https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Migrate your Views UI to Jetpack Compose with Android Studio

4 min read ![](https://developer.android.com/static/blog/assets/ABL_177_02_6ea1088ef1_Z1Xrfcq.webp) 09 Dec 2026 [![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp)](https://developer.android.com/blog/authors/burak-nehbit.md.txt) [Burak Nehbit](https://developer.android.com/blog/authors/burak-nehbit.md.txt) Product Manager, Android Developer Experience [Jetpack Compose](http://d.android.com/compose) is how Android UI gets built today. More than 72% of the top 1,000 apps use it in production, and at Google I/O 2026 we announced that Android is [Compose first](https://developer.android.com/develop/ui/compose/first.md.txt): our team is dedicated to supporting your Compose development, while the Views toolkit is in maintenance mode.

For new screens, [getting started with Compose](https://developer.android.com/develop/ui/compose/setup.md.txt) is straightforward. The harder part is the screens you already have: the login screens, detail views, and flows that have worked for years in XML. Because they still work, migrating them manually is hard to justify when you're balancing new feature development; and moving from an imperative toolkit to a declarative one changes how state flows through your UI, adding to the complexity.  

Views to Compose migration, now available in [Android Studio Rabbit 3](http://d.android.com/studio), can help take much of that work off your plate. We showed you a [preview at Android Dev Summit](https://www.youtube.com/watch?v=8Lmv7LGgL4E&t=1229s), and the feature is now ready for you to use on your own apps. It runs on the AI coding agent you choose in Android Studio, whether that's Antigravity, Claude, Codex, or another agent you've added. That agent converts your XML layouts and the code around them into idiomatic Compose, and then checks its own work: the agent takes screenshots of your UI before and after the migration and compares them, so the Compose screen you get back can look like the one your users already know.
![2-headliner.png](https://developer.android.com/static/blog/assets/2_headliner_d1af682889_1dKDmk.webp) Views to Compose migration in Android Studio.

## **Turn an XML layout into a Compose screen**

You can start a migration from two places:

- **A single layout:** Right-click a layout XML file and choose **Migrate to Compose** . You'll also find it under **AI** in the editor's context menu, and as a gutter icon at the top of the layout file.
- **Your project:** Choose **Code \> Migrate Project to Compose** , or search for **Migrate Project to Compose** in Find Action. The agent surveys your layouts, builds a prioritized roadmap, and recommends where to start.

![3-entrypoint.png](https://developer.android.com/static/blog/assets/3_entrypoint_bccff5d41c_1zt2hh.webp) Migrating an XML layout to Compose in Android Studio.

A migration covers more than the layout file:

- **Layouts, styles, and themes:** Your XML layouts become @Composable functions with Compose previews, and your XML themes and styles are mapped to your Compose theme. If your app already has a Compose theme, the agent can reuse it.
- **The code around the layout:** The agent wires the new composables into the Activity, Fragment, RecyclerView adapter, or custom View that hosts the layout, and migrates the view binding and interaction logic along with it.
- **Your tests:** Your existing unit and UI tests are adapted to cover the Compose screen. The agent is designed to retain the tests you already have, rather than deleting or disabling them.
- **Build setup:** If a module doesn't use Compose yet, the agent adds the dependencies it needs.

## **Verified against the UI you already ship**

A migrated screen should look and behave like the one it replaces, so the agent checks both. It starts with how the screen looks, by comparing screenshots from before and after the migration:
![4-visual-verification-loop-v2.png](https://developer.android.com/static/blog/assets/4_visual_verification_loop_v2_9ceaf66bcd_Z1ipJ0M.webp) How the agent checks a migrated screen against the original.

The screenshots come from your UI and screenshot tests where you have them, and from a test the agent writes where you don't. Android Studio records the comparison in a visual audit report, and if the screens still don't match, the agent is designed to tell you what differs instead of reporting the migration as done.

## **Review the migration plan and roll out behind a feature flag**

You decide what gets migrated and how it goes live:

- **Plan first:** The agent analyzes the layout and the code behind it, including state, interactions, custom drawing, and animations, and writes a migration plan. You can comment on the plan to tell the agent what to adjust, and the agent is designed to wait for your approval before it changes your code.
- **Your rollout, your choice:** You decide how the Compose screen goes live. Put it behind a feature flag, using your project's own flag framework when the agent finds one, and your XML layout stays in place as a fallback. Or replace the layout directly, and the agent cleans up the old XML and its references at the end.

![5-impl-plan.png](https://developer.android.com/static/blog/assets/5_impl_plan_696a3e1409_wPUSj.webp) A migration plan ready for review and and approval.

## **Follow every step**

Migrations can run for a long time, so they come with a live view in the agent window: a timeline of the six stages with their status and duration, which collapses to a slim bar while you work. It flags when the agent needs your input, and progress is saved with the conversation, so you can pick up where you left off.

## **Migrate at your own pace**

You don't have to convert your app in one go. Compose and Views [work together](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis.md.txt), so you can migrate one screen at a time and keep shipping in between. What you get back is Kotlin in your repository, and it goes through the same code review, CI, and tests as the rest of your code.

The migration can do much of the work for you, and the screenshots and reports produced give you evidence to review rather than a diff to take on trust. A good way to start is to pick two or three self-contained screens, such as a settings or an about screen, check the output against your design system and Compose conventions, and expand from there.

**Gemini Built-In Agent \> Google Antigravity agent in Android Studio**

Android developers using Gemini in Android Studio will be [upgraded to the Antigravity agent](https://developer.android.com/studio/gemini/get-started.md.txt#use-antigravity), which includes access to the latest Gemini models and more quota.

After December 17th 2026, Gemini will be removed from Model Provider settings for the built-in agent. Developers can continue to use the built-in agent for local models like Gemma.

## **Get started**

Here's how to run your first migration:

1. **Update Android Studio:** Download [Android Studio Rabbit 3](https://developer.android.com/studio).
2. **Choose your AI coding agent:** The migration runs on whichever agent you use in Android Studio, such as Antigravity, Claude, or Codex. To add or switch agents, open **Settings \> Tools \> AI \> Agents**.
3. **Start a migration:** Right-click a layout XML file and choose **Migrate to Compose**, then review the plan the agent proposes.

As always, your feedback helps shape Android Studio. If you find a bug or issue, please [file an issue](https://developer.android.com/studio/report-bugs.md.txt). You can also connect with the Android developer community on [LinkedIn](https://www.linkedin.com/showcase/androiddev/posts/?feedView=all), [YouTube](https://www.youtube.com/c/AndroidDevelopers/videos), and [X](https://x.com/androidstudio). We can't wait to see what you build!
- [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
- [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
Written by:

-

  ## [Burak Nehbit](https://developer.android.com/blog/authors/burak-nehbit.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/burak-nehbit) ![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp) ![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp)
Continue reading
- [![View Matthew Warner's profile](https://developer.android.com/static/blog/assets/matthew_warner_67a99317e4_ZNF3fo.webp)](https://developer.android.com/blog/authors/matthew-warner.md.txt) 28 Oct 2026 28 Oct 2026 ![](https://developer.android.com/static/blog/assets/Rabbit2_Strapi_27563aeaf4_1BAzRM.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Your favorite agents are now integrated in Android Studio](https://developer.android.com/blog/posts/ai-agents-android-studio-integration.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/ai-agents-android-studio-integration.md.txt) Android Studio Rabbit 2 is now stable and ready for you to use in production. This release includes key features to improve your development such as Bring Your Own Agent, new XR Emulator features, a LeakCanary update, a new agent skills manager tool, AI code review, and more.
  [Matthew Warner](https://developer.android.com/blog/authors/matthew-warner.md.txt) • 3 min read
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- [![View Fahd Imtiaz's profile](https://developer.android.com/static/blog/assets/Fahd_Imtiaz_259fcb7c47_Z2vO4ST.webp)](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt)[![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt) 22 Sep 2026 22 Sep 2026 ![](https://developer.android.com/static/blog/assets/Googlebook_Blog_Strapi_4a4a7d3291_Z1ReCnu.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Land your apps on Googlebook with adaptive development](https://developer.android.com/blog/posts/land-your-apps-on-googlebook-with-adaptive-development.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/land-your-apps-on-googlebook-with-adaptive-development.md.txt) Googlebook introduces a new category of laptops built on a shared Android foundation. High-performance hardware from partners such as HP, Dell, Lenovo, Acer, and Asus, combines mobile convenience with desktop power.
  [Fahd Imtiaz](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt), [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt) • 4 min read
  - [#Googlebook](https://developer.android.com/blog/topics/googlebook.md.txt)
  - [#Adaptive development](https://developer.android.com/blog/topics/adaptive-development.md.txt)
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - +1 ↩
- 3 Authors 09 Sep 2026 09 Sep 2026 ![](https://developer.android.com/static/blog/assets/Introducing_Fast_and_Reliable_Wireless_Debugging_Strapi_cf55ad145b_2vFLdh.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Introducing Fast and Reliable Wireless Debugging with Android Debug Bridge (ADB) Wi-Fi 2.0](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/introducing-fast-and-reliable-wireless-debugging-with-android-debug-bridge-adb-wi-fi-2-0.md.txt) Wireless debugging on Android is now faster, more reliable, and easier to set up than ever. With ADB Wi-Fi 2.0, we've introduced a new server stack and smarter network handling to directly address developer feedback around usability gaps.
  [Steven Jenkins](https://developer.android.com/blog/authors/steven-jenkins.md.txt), [Sherif Eid](https://developer.android.com/blog/authors/sherif-eid.md.txt), [Fabien Sanglard](https://developer.android.com/blog/authors/fabien-sanglard.md.txt) • 1 min read
  - [#Wireless Debugging](https://developer.android.com/blog/topics/wireless-debugging.md.txt)
  - [#ADB Wi-Fi 2.0](https://developer.android.com/blog/topics/adb-wi-fi-2-0.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)