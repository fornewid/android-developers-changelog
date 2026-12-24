---
title: https://developer.android.com/blog/posts/ultrahuman-launches-features-faster-with-gemini-in-android-studio
url: https://developer.android.com/blog/posts/ultrahuman-launches-features-faster-with-gemini-in-android-studio
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

# Ultrahuman launches features 15% faster with Gemini in Android Studio

2 min read ![](https://developer.android.com/static/blog/assets/Ultrahumanx_Gi_AS_Banner_1612731319_1Eiopn.webp) 08 Jan 2026 [![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/trevor-johns.md.txt) [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt) \& [Trevor Johns](https://developer.android.com/blog/authors/trevor-johns.md.txt) [Ultrahuman](https://play.google.com/store/apps/details?id=com.ultrahuman.android) is a consumer health-tech startup that provides daily well-being insights to users based on biometric data from the company's wearables, like the [RING Air](https://www.ultrahuman.com/ring/buy/us/) and the [M1 Live](https://www.ultrahuman.com/m1/) Continuous Glucose Monitor (CGM). The Ultrahuman team leaned on [Gemini in Android Studio's](https://developer.android.com/gemini-in-android) contextually aware tools to streamline and accelerate their development process.

Ultrahuman's app is maintained by a lean team of just eight developers. They prioritize building features that their users love, and have a backlog of bugs and needed performance improvements that take a lot of time. The team needed to scale up their output of feature improvements, and also needed to handle their performance improvements, without increasing headcount. One of their biggest opportunities was reducing the amount of time and effort for their backlog: every hour saved on maintenance could be reinvested into working on features for their users.
![](https://developer.android.com/static/blog/assets/Ultrahumanx_Gi_AS_Image_01_645a0baed3_2rKFBi.webp)

**Solving technical hurdles and boosting performance with Gemini**

The team integrated Gemini in Android Studio to see if the AI enhanced tools could improve their workflow by handling many Android tasks. First, the team turned to the [Gemini chat](https://developers.google.com/gemini-code-assist/docs/use-gemini-code-assist-chat) inside Android Studio. The goal was to prototype a [GATT Server](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/gatt) implementation for their application's Bluetooth Low Energy (BLE) connectivity.
![](https://developer.android.com/static/blog/assets/arka_674b22b8fe_Z2o0uGN.webp)

As Ultrahuman's Android Development Lead, Arka, noted, "**Gemini helped us reach a working prototype in under an hour**---something that would have otherwise taken us several hours." The BLE implementation provided by Gemini worked perfectly for syncing large amounts of health sensor data while the app ran in the background, improving the data syncing process and saving battery life on both the user's Android phone and Ultrahuman's paired wearable device.

Beyond this core challenge, Gemini also proved invaluable for finding algorithmic optimizations in a custom open-source library, pointing to helpful documentation, assisting with code commenting, and analyzing crash logs. The Ultrahuman team also used [code completion](https://developer.android.com/studio/preview/gemini/ai-code-completion) to help them breeze through writing otherwise repetitive code, [Jetpack Compose Preview Generation](https://developer.android.com/studio/gemini/generate-compose-previews.md.txt) to enable rapid iteration during UI design, and [Agent Mode](https://developer.android.com/studio/gemini/agent-mode.md.txt) for managing complex, project-wide changes, such as rendering a new stacked bar graph that mapped to backend data models and UI models.
![](https://developer.android.com/static/blog/assets/arka2_812923fa66_2jkIwC.webp)

<br />

**Transforming productivity and accelerating feature delivery**

These improvements have saved the team dozens of hours each week. This reclaimed time is being used to deliver new features to Ultrahuman's beta users 10-15% faster. For example, the team built a new in-app AI assistant for users, powered by [Gemini 2.5 Flash](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash). The UI design, architecture, and parts of the user experience for this new feature were initially suggested by Gemini in Android Studio---showcasing a full-circle AI-assisted development process.

**Accelerate your Android development with Gemini**

Gemini's expert Android advice, closely integrated throughout Android Studio, helps Android developers spend less time digging through documentation and writing boilerplate code---freeing up more time to innovate.

Learn how [Gemini in Android Studio](http://d.android.com/gemini-in-android) can help your team resolve complex issues, streamline workflows, and ship new features faster.
Written by:

-

  ## [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)

  ###### Staff Developer Advocate

  [read_more
  View profile](https://developer.android.com/blog/authors/amrit-sanjeev) ![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp) ![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)
-

  ## [Trevor Johns](https://developer.android.com/blog/authors/trevor-johns.md.txt)

  ###### Staff Developer Programs Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/trevor-johns) ![](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg) ![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)
Continue reading
- ![](https://developer.android.com/static/blog/assets/AANDDM_Gratitude_2000x1000_7d5a00e6c2_1gGbqL.webp) [![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)[![View Ash Nohe's profile](https://developer.android.com/static/blog/assets/ash_32bd9f9ed7_1SuI5e.webp)](https://developer.android.com/blog/authors/ash-nohe.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Gratitude saw 25% higher retention for widget users](https://developer.android.com/blog/posts/gratitude-saw-25-higher-retention-for-widget-users.md.txt)

  [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt), [Ash Nohe](https://developer.android.com/blog/authors/ash-nohe.md.txt)


  The mindfulness app Gratitude encourages consistency through micro daily journaling, affirmations, and vision boards. The app has over 6 million downloads, 150 thousand 5 star ratings, and 100 million journal entries logged.
  May 8, 2026 3 min read
- ![](https://developer.android.com/static/blog/assets/ABL_159_Case_Study_Porter_uses_Profiling_Manager_Cover_01_9f0bb59a7b_1WLhDU.webp) [![View Alice Yuan's profile](https://developer.android.com/static/blog/assets/Alice_Yuan_552a4dd4ee_Z1cHgMW.webp)](https://developer.android.com/blog/authors/alice-yuan.md.txt)[![View Todd Burner's profile](https://developer.android.com/static/blog/assets/unnamed_33_b9a3b4bb69_Z2jRgu1.webp)](https://developer.android.com/blog/authors/todd-burner.md.txt)[![View Shaique Khan's profile](https://developer.android.com/static/blog/assets/dsc0_d020d7ac4e_Z24Wunu.webp)](https://developer.android.com/blog/authors/shaique-khan.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [How Porter cut user-perceived ANRs by 56% and memory use by 35% with ProfilingManager](https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager.md.txt)

  [Alice Yuan](https://developer.android.com/blog/authors/alice-yuan.md.txt), [Todd Burner](https://developer.android.com/blog/authors/todd-burner.md.txt), [Shaique Khan](https://developer.android.com/blog/authors/shaique-khan.md.txt)


  Before ProfilingManager, identifying subtle memory leaks caused by third-party frameworks or edge-case lifecycle behaviors often required weeks of manual trial and error.
  December 7, 2026 7 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
- ![](https://developer.android.com/static/blog/assets/1007_ABL_134_How_Smile_ID_Scaled_Identity_Verification_with_Camera_X_Strapi_788bf73f23_1N5Hb5.webp) [![View Donovan McMurray's profile](https://developer.android.com/static/blog/assets/Donovan_Mc_Murray_9413499dd8_1V0INl.webp)](https://developer.android.com/blog/authors/donovan-mcmurray.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [How SmileID Scaled Identity Verification to 18,000+ Android Device Types with CameraX](https://developer.android.com/blog/posts/smileid-camerax-android-identity-verification.md.txt)

  [Donovan McMurray](https://developer.android.com/blog/authors/donovan-mcmurray.md.txt)


  Identity verification apps for banking and SIM registration require clear, high-resolution face captures to detect spoofing and deepfakes. Capturing frames sharp enough for liveness and anti-spoofing checks, without crashing low-memory devices, is a common challenge for Android camera develope
  November 11, 2026 4 min read
  - [#Camera X](https://developer.android.com/blog/topics/camera-x.md.txt)
- ![](https://developer.android.com/static/blog/assets/ANDDM_Grab_Strapi_2000x1000_STATIC_1_dbb884ce74_22df0m.webp) [![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp)](https://developer.android.com/blog/authors/ajesh-pai.md.txt)[![View Nguyen Van Minh's profile](https://developer.android.com/static/blog/assets/IMG_3245_8f08f1277f_ZMBB6P.webp)](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Grab Reduces ANRs by 32% and improves startup time by 35% with R8 and Profile guided optimization](https://developer.android.com/blog/posts/grab-r8-profile-guided-optimization-anr-startup-time.md.txt)

  [Ajesh Pai](https://developer.android.com/blog/authors/ajesh-pai.md.txt), [Nguyen Van Minh](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  Grab is Southeast Asia's leading superapp, offering deliveries, mobility, and financial services to millions of users across eight countries through a single app.
  October 19, 2026 5 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)