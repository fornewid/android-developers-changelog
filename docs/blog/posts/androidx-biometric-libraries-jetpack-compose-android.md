---
title: https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android
url: https://developer.android.com/blog/posts/androidx-biometric-libraries-jetpack-compose-android
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Introducing the Refreshed AndroidX Biometric Libraries: Built for Jetpack Compose and Modern Android

2 min read ![](https://developer.android.com/static/blog/assets/ABL_170_Refreshed_Android_X_Biometric_Libraries_Blog_DESIGN_Header_and_metadataai_17a76cfc68_Z9IsWh.webp) 15 Dec 2026 [![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp)](https://developer.android.com/blog/authors/irene-ang.md.txt)[![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp)](https://developer.android.com/blog/authors/austin-delgado.md.txt) [Irene Ang](https://developer.android.com/blog/authors/irene-ang.md.txt) \& [Austin Delgado](https://developer.android.com/blog/authors/austin-delgado.md.txt) With Android, we are continually investing in making high-trust authentication effortless for both users and developers. Biometric authentication---fingerprint and face unlock---is a fast, low-friction gateway for protecting sensitive user journeys such as financial transactions, passkey sign-in, and account recovery. Today, we are thrilled to announce the release of the refreshed [AndroidX Biometric](https://developer.android.com/jetpack/androidx/releases/biometric.md.txt) (**version 1.4.0** ) and the brand-new [AndroidX Biometric Compose](https://developer.android.com/jetpack/androidx/releases/biometric.md.txt) (**version 1.4.0**) libraries, redesigned from the ground up for modern Android app development.

Whether you build banking, fintech, e-commerce, or consumer applications, you rely on the AndroidX Biometric library to provide backward compatibility and consistent behavior across Android OS releases and device manufacturers. Rather than managing OS version differences or hardware-specific quirks yourself, the library provides a single, reliable interface---now modernized for Jetpack Compose, seamless configuration changes, and the latest Android security capabilities.

## What's Changed

When BiometricPrompt was first introduced, Android UIs were predominantly built with Fragments on single-screen phones. Since then, Android development has evolved significantly: with Jetpack Compose becoming the standard for building UIs; users regularly move across foldables and split-screen layouts; and newer Android releases support richer, more customizable authentication prompts.

To match how developers build apps today, we rebuilt the library into two focused artifacts---[androidx.biometric:biometric](https://developer.android.com/reference/kotlin/androidx/biometric/package-summary.md.txt) and [androidx.biometric:biometric-compose](https://developer.android.com/reference/kotlin/androidx/biometric/compose/package-summary.md.txt)---delivering three major improvements:

- **First-class Jetpack Compose and modern Activity support:** You can now trigger authentication directly from any composable or ComponentActivity, eliminating FragmentActivity wrappers and duplicate dialog bugs. Your callback also receives a single, clear final result (Success, Error, or CustomFallbackSelected) instead of three separate callback methods.
- **Compile-time safety and multi-form factor continuity:** Redesigned request builders help prevent incompatible option combinations---such as pairing cryptographic keys with weak biometrics---at compile time rather than crashing at runtime. Prompts also stay connected automatically across screen rotations, foldable transitions, and split-screen mode.
- **Richer prompt content and custom fallback options:** Apps can now display bulleted vertical lists inside the prompt body and offer up to four custom fallback buttons with icons (such as password or QR code) that return a dedicated selection result. Version 1.4.0 also expands cryptographic support (KeyAgreement and PresentationSession) and adds automatic Wear OS credential handling.

Rather than stitching together custom workarounds, developers can combine these capabilities to build seamless, high-converting authentication flows. For example, a banking or payment app can display a biometric prompt with a bulleted transaction summary and custom recovery options (such as verifying with a password or QR code) before authorizing a wire transfer---confident that even if the user unfolds their device or rotates their screen mid-checkout, the authentication callback will complete smoothly.

## Get Started

The refreshed AndroidX Biometric libraries are built for easy, incremental adoption. Existing BiometricPrompt implementations continue to work alongside the new APIs, so you can try the new launchers on a single screen without migrating your entire app at once. If your project previously used the experimental biometric-ktx artifact, you can now remove that dependency---all Kotlin support is built directly into the core and Compose libraries.

- **Jetpack Compose Developers:** Add the new [AndroidX Biometric Compose](https://developer.android.com/reference/kotlin/androidx/biometric/compose/package-summary.md.txt) library (androidx.biometric:biometric-compose:1.4.0) to trigger authentication directly from your composables.
- **Activity \& Fragment Developers:** Upgrade to [AndroidX Biometric](https://developer.android.com/reference/kotlin/androidx/biometric/package-summary.md.txt) (androidx.biometric:biometric:1.4.0) to adopt the new Activity Result-style launcher and compile-time safe request builders.
- **Release Notes \& Documentation:** Check out the official [AndroidX Biometric Release Notes](https://developer.android.com/jetpack/androidx/releases/biometric.md.txt) for dependency declarations, complete changelogs, and API signatures.

We value your feedback! Please try out the libraries and share your thoughts or report any issues on the public [Android Issue Tracker](https://issuetracker.google.com/issues/new?component=559537&template=1214425).
- [#Android X](https://developer.android.com/blog/topics/android-x.md.txt)
Written by:

-

  ## [Irene Ang](https://developer.android.com/blog/authors/irene-ang.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/irene-ang) ![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp) ![View Irene Ang's profile](https://developer.android.com/static/blog/assets/unnamed_35_b07a3afb30_ZO3dCX.webp)
-

  ## [Austin Delgado](https://developer.android.com/blog/authors/austin-delgado.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/austin-delgado) ![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp) ![View Austin Delgado's profile](https://developer.android.com/static/blog/assets/image_10_c89504c38f_Z1CgfRp.webp)
Continue reading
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
- ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, Gentle Monster and Warby Parker Intelligent Eyewear collections are available for purchase.
  December 10, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)