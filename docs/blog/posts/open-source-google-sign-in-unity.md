---
title: https://developer.android.com/blog/posts/open-source-google-sign-in-unity
url: https://developer.android.com/blog/posts/open-source-google-sign-in-unity
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Powering Seamless Player Sign-In: Introducing the Open-Source Sign in with Google Plugin for Unity

1 min read ![](https://developer.android.com/static/blog/assets/ABL_Sign_in_with_Google_Plugin_for_Unity_Gaming_DESIGN_Header_and_metadata_V01_26433b75fe_Z260GOa.webp) 10 Nov 2026 [![View Michelle Martin's profile](https://developer.android.com/static/blog/assets/unnamed_29_8358471ffe_MSkhy.webp)](https://developer.android.com/blog/authors/michelle-martin.md.txt) [Michelle Martin](https://developer.android.com/blog/authors/michelle-martin.md.txt) Sr. Solutions Consultant, Users and Products, Core 3P identity With Unity powering over half of all mobile titles worldwide, first impressions matter. For game developers, a smooth, reliable player onboarding experience is essential to driving day-one retention and long-term engagement. Yet for years, developers looking to integrate Google authentication into Unity games often relied on deprecated sample bridges that struggled with modern Gradle build pipelines and AndroidX requirements.

Today, we are thrilled to announce the launch of the Sign in with Google Mobile Plugin for Unity, now open-source and publicly available on [GitHub.](https://github.com/googlesamples/siwg-mobile-unity-plugin)

Built specifically with modern engine requirements in mind---including full compatibility with Unity 6.5---this production-ready plugin replaces the legacy implementation with a first-party, high-performance authentication bridge.

### Key Highlights for Game Developers

- Streamlined Native Performance: By implementing lightweight, native-only bridges, the plugin minimizes runtime overhead, removes legacy baggage, and ensures predictable, responsive sign-in interactions across devices.
- Modern Security Standards: Integrates directly with Android's modern Credential Manager (Kotlin) and iOS's GIDSignIn (Objective-C++), giving players a fast, passwordless login experience while ensuring compliance with platform-level privacy and security standards.
- Editor-Integrated Configuration: Developers can configure their Web Client ID and iOS Reversed Client ID directly inside the engine editor via Window \> Google Sign-In Native \> Settings---eliminating messy manual manifest edits.
- Decoupled \& Backend-Agnostic: Rather than locking developers into a single backend stack, the plugin retrieves a signed Google ID Token (idToken) directly into your C# scripts via event callbacks. You can seamlessly hand off tokens to various Back end as a Service platforms, such as Firebase Authentication, Supabase, Auth0, etc... , or your own user management platform .
- Frictionless Setup: Integrate the plugin easily by downloading the pre-built .unitypackage

Whether you are an indie game developer prototyping your first title or an established studio optimizing player onboarding for your next global launch on Unity 6.5, getting started takes just minutes:

👉 Explore the Sign in with Google Plugin for Unity on the [GitHub repository](https://github.com/googlesamples/siwg-mobile-unity-plugin)
Written by:

-

  ## [Michelle Martin](https://developer.android.com/blog/authors/michelle-martin.md.txt)

  ###### Sr. Solutions Consultant, Users and Products

  [read_more
  View profile](https://developer.android.com/blog/authors/michelle-martin) ![View Michelle Martin's profile](https://developer.android.com/static/blog/assets/unnamed_29_8358471ffe_MSkhy.webp) ![View Michelle Martin's profile](https://developer.android.com/static/blog/assets/unnamed_29_8358471ffe_MSkhy.webp)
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