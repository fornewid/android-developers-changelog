---
title: https://developer.android.com/blog/posts/health-connect-jetpack-v1-1-0-is-now-available
url: https://developer.android.com/blog/posts/health-connect-jetpack-v1-1-0-is-now-available
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Health Connect Jetpack v1.1.0 is now available!

2 min read ![](https://developer.android.com/static/blog/assets/health_Connect1_49b5a00627_Z1LaQc.webp) 03 Nov 2025 [![View Brenda Shaw's profile](https://developer.android.com/static/blog/assets/Brenda_Shaw_eaa3b6d259_Z1RcuMg.webp)](https://developer.android.com/blog/authors/brenda-shaw.md.txt) [Brenda Shaw](https://developer.android.com/blog/authors/brenda-shaw.md.txt) Technical Writer, Devices \& Services Partner Engineering Health Connect is Android's on-device platform designed to simplify connectivity between health and fitness apps, allowing developers to build richer experiences with secure, centralized data. Today, we're thrilled to announce three major updates that empower you to create more intelligent, connected, and nuanced applications: the stable release of the Health Connect Jetpack library 1.1.0 and the expanded device type support.

## Health Connect Jetpack Library 1.1.0 is Now Stable

We are excited to announce that the Health Connect Jetpack library has reached its 1.1.0 stable release. This milestone provides you with the confidence and reliability needed to build production-ready health and fitness experiences at scale.

Since its inception, Health Connect has grown into a robust platform supporting over 50 different data types across activity, sleep, nutrition, medical records, and body measurements. The journey to this stable release has been marked by significant advancements driven by developer feedback. Throughout the alpha and beta phases, we introduced critical features like background reads for continuous data monitoring, historical data sync to provide users with a comprehensive long-term view of their health, and support for critical new data types like Personal Health records, Exercise Routes, Training Plans, and Skin Temperature. This stable release encapsulates all of these enhancements, offering a powerful and dependable foundation for your applications.

## Expanded Device Type Support

Accurate data representation is key to building trust and delivering precise insights. To that end, we have significantly expanded the list of supported device types in Health Connect. This will be available in **1.2.0-alpha02**. When data is written to the platform, specifying the source device is crucial metadata that helps data readers understand its context and quality.

The newly [supported device types](https://developer.android.com/health-and-fitness/guides/health-connect/develop/metadata#device-type) include:

- **Consumer Medical Device:** For over-the-counter medical hardware like Continuous Glucose Monitors (CGMs) and Blood Pressure Cuffs.
- **Glasses:** For smart glasses and other head-mounted optical devices.
- **Hearables:** For earbuds, headphones, and hearing aids with sensing capabilities.
- **Fitness Machine:** For stationary equipment like treadmills and indoor cycles, as well as outdoor equipment like bicycles.

This expansion ensures data is represented more accurately, allowing you to build more nuanced experiences based on the specific hardware used to record it.

## What's Next?

We encourage all developers to upgrade to the stable 1.1.0 Health Connect Jetpack library to take full advantage of these new features and improvements.

- Learn more in the official documentation and [release notes](https://developer.android.com/jetpack/androidx/releases/health-connect.md.txt).
- Provide feedback and report issues on our [public issue tracker](https://issuetracker.google.com/issues/new?component=1676744&template=2072671).

We are committed to the continued growth of the Health Connect platform. We can't wait to see the incredible experiences you build!
Written by:

-

  ## [Brenda Shaw](https://developer.android.com/blog/authors/brenda-shaw.md.txt)

  ###### Technical Writer

  [read_more
  View profile](https://developer.android.com/blog/authors/brenda-shaw) ![View Brenda Shaw's profile](https://developer.android.com/static/blog/assets/Brenda_Shaw_eaa3b6d259_Z1RcuMg.webp) ![View Brenda Shaw's profile](https://developer.android.com/static/blog/assets/Brenda_Shaw_eaa3b6d259_Z1RcuMg.webp)
Continue reading
- [![View Burak Nehbit's profile](https://developer.android.com/static/blog/assets/burak_nehbit_avatar_4bf186d8f0_Glrxx.webp)](https://developer.android.com/blog/authors/burak-nehbit.md.txt) 09 Dec 2026 09 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_177_02_6ea1088ef1_Z1Xrfcq.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Migrate your Views UI to Jetpack Compose with Android Studio](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/migrate-views-ui-to-jetpack-compose.md.txt) Jetpack Compose is how Android UI gets built today. More than 72% of the top 1,000 apps use it in production, and at Google I/O 2026 we announced that Android is Compose first: our team is dedicated to supporting your Compose development, while the Views toolkit is in maintenance mode.
  [Burak Nehbit](https://developer.android.com/blog/authors/burak-nehbit.md.txt) • 4 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
- [![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) 08 Dec 2026 08 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_172_ML_Kit_Decision_API_b0f8041067_2hNSIt.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api.md.txt) Today, we're launching the ML Kit Decisions API (Alpha). Built on Gemini Nano 4 (built on Gemma 4) and Android AICore.
  [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt) • 7 min read
  - [#ML Kit](https://developer.android.com/blog/topics/ml-kit.md.txt)
- [![View Matthew McCullough's profile](https://developer.android.com/static/blog/assets/matthew_mccullough_dc22050a18_51Njy.webp)](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) 04 Dec 2026 04 Dec 2026 ![](https://developer.android.com/static/blog/assets/ABL_178_The_First_Beta_of_Android_18_DESIGN_Header_and_metadata_6c20f654c2_13fsc9.webp) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [The first beta of Android 18](https://developer.android.com/blog/posts/the-first-beta-of-android-18.md.txt)

  [arrow_forward](https://developer.android.com/blog/posts/the-first-beta-of-android-18.md.txt) Today we're releasing the first beta of Android 18, continuing our work to build a platform that prioritizes privacy, security, and refined performance. This build kicks off our biweekly Android 18 Beta release cycle, running in parallel with the conclusion of the Android 17 QPR3 Beta program.
  [Matthew McCullough](https://developer.android.com/blog/authors/matthew-mccullough.md.txt) • 13 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#beta](https://developer.android.com/blog/topics/beta.md.txt)
  - [#Android 18](https://developer.android.com/blog/topics/android-18.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)