---
title: https://developer.android.com/blog/posts/android-developer-verification-rolling-out-to-all-developers-on-play-console-and-android-developer-console
url: https://developer.android.com/blog/posts/android-developer-verification-rolling-out-to-all-developers-on-play-console-and-android-developer-console
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Android developer verification: Rolling out to all developers on Play Console and Android Developer Console

3 min read ![](https://developer.android.com/static/blog/assets/android_Verification2_40caaf2e67_Z10Vf7G.webp) 30 Mar 2026 [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) Director, Product Management, Android App Safety **Sep 29, 2026:**

**To clarify, rollout details have been updated since this post was published. On September 30, 2026, developer verification protections will begin rolling out to** [**participating stores**](https://developer.android.com/developer-verification/guides.md.txt)**in select regions on certified Android devices. In 2027, we'll expand this globally.**

**Find the latest guidance and timeline at** [**developer.android.com/developer-verification**](https://developer.android.com/developer-verification)**.**

*** ** * ** ***

Android is for everyone. It's built on a commitment to an open and safe platform. Users should feel confident installing apps, no matter where they get them from. However, our recent analysis found over **90 times** more malware from sideloaded sources than on Google Play. So as an extra layer of security, we are rolling out Android developer verification to help prevent malicious actors from hiding behind anonymity to repeatedly spread harm. Over the past several months, we've worked closely with the community to improve the design so we account for the many ways people use Android to balance openness with safety.

## Start your verification today

Today, we're starting to **roll out Android developer verification to all developers** in both the new Android Developer Console and Play Console. This allows you to complete your verification and register your apps before user-facing changes begin later this year.

- If you only distribute apps outside of Google Play, you can create an account in [Android Developer Console](https://android.google.com/developerconsole) today.
- If you're on Google Play, check your [Play Console](https://play.google.com/console/u/0/developers/android-developer-verification) account for updates over the next few weeks. If you've already verified your identity here, then you're likely already set.

## Most of your users' download experience will not change at all

While verification tools are rolling out now, the experience for users downloading your apps will not change until later this year. The user side protections will first go live in Brazil, Indonesia, Singapore, and Thailand this September, before expanding globally in 2027. We've shared this timeline early to ensure you have ample time to complete your verification.

Following this deadline, for the vast majority of users, the experience of installing apps will stay exactly the same. It's only when a user tries to install an unregistered app that they'll require ADB or [advanced flow](https://android-developers.googleblog.com/2026/03/android-developer-verification.html), helping us keep the broader community safe while preserving the flexibility for our power users.
![](https://developer.android.com/static/blog/assets/large_260327_ABL_13_1a8285830e_Z1aK3qo.webp) Developers can still choose where to distribute their apps. Most users' download experience will not change

## Tailoring the verification experience to your feedback

To balance the need for safety with our commitment to openness, we've improved the verification experience based on your feedback. We've streamlined the developer experience to be more integrated with existing workflows and maintained choice for power users.

- **For Android Studio developers:** In the next two months, you'll see your app's registration status right in Android Studio when you generate a signed App Bundle or APK.

![](https://developer.android.com/static/blog/assets/Developer_Verification_Android_Studio_1_547620b4c6_16OoDN.webp) You'll see your app's registration status in Android Studio when you generate a signed App Bundle or APK.

- **For Play developers:** If you've completed Play Console's developer verification requirements, your identity is already verified and we'll automatically register eligible Play apps for you. In the rare case that we are unable to register your apps for you, you will need to follow the manual app claim process. Over the next couple of weeks, more details will be provided in the Play Console and through email. Also, you'll be able to register apps you distribute outside of Play in the Play Console too.

![](https://developer.android.com/static/blog/assets/large_unnamed_06d7b7a6d2_1vhLH1.webp) The Android developer verification page in your Play Console will show the registration status for each of your apps.

- **For students and hobbyists:** To keep Android accessible to everyone, we're building a free, no government ID required, limited distribution account so you can share your work with up to 20 devices. You only need an email account to get started. [Sign up for early access](https://google.qualtrics.com/jfe/form/SV_4N7NGE06NjJJdl4). We'll send invites in June.
- **For power users:** We are maintaining the choice to install apps from any source. You can use the new [advanced flow](https://android-developers.googleblog.com/2026/03/android-developer-verification.html) for sideloading unregistered apps or continue using ADB. This maintains choice while protecting vulnerable users.

## What's next?

We're rolling this out carefully and working closely with developers, users, and our partners. In April, we'll introduce Android Developer Verifier, a new Google system service that will be used to check if an app is registered to a verified developer.

- **April 2026:** Users will start to see Android Developer Verifier in their Google Systems services settings.
- **June 2026:** Early access: Limited distribution accounts for students and hobbyists.
- **August 2026:**
  - [Limited distribution accounts](https://developer.android.com/developer-verification/guides/limited-distribution.md.txt) launch globally.
  - [Advanced flow](https://android-developers.googleblog.com/2026/03/android-developer-verification.html) for power users launches globally.
- **September 30, 2026:** Apps must be registered by verified developers in order to be installed and updated on certified Android devices in Brazil, Indonesia, Singapore, and Thailand. Unregistered apps can be sideloaded with ADB or advanced flow.
- **2027 and beyond:** We will roll out this requirement globally.

We're committed to an Android that is both open and safe. Check out our [developer guides](https://developer.android.com/developer-verification) to get started today.
Written by:

-

  ## [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)

  ###### Director, Product Management

  [read_more
  View profile](https://developer.android.com/blog/authors/matthew-forsythe) ![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp) ![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_139_Android_developer_verification_Going_global_together_Strapi_01_png_12aa1e5aae_ZkNaef.webp) [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Expanding Android developer verification in 2027](https://developer.android.com/blog/posts/android-developer-verification-2027.md.txt)

  [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)


  After over a year of joint preparation with industry leaders, regional partners, app distributors, and Android communities, our user protections successfully went live on September 30 for participating stores across Brazil, Indonesia, Singapore, and Thailand.
  November 19, 2026 2 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_2x_325a484212_KDejo.webp) [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android developer verification: Building a safer ecosystem together](https://developer.android.com/blog/posts/android-developer-verification-building-a-safer-ecosystem-together.md.txt)

  [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)


  Last year, we introduced Android developer verification to strengthen ecosystem security and stop malicious actors from hiding behind anonymity to release harmful apps.
  June 18, 2026 2 min read
- ![](https://developer.android.com/static/blog/assets/android_Verification2_b4044e9b89_ZkItcl.webp) [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Android developer verification: Balancing openness and choice with safety](https://developer.android.com/blog/posts/android-developer-verification-balancing-openness-and-choice-with-safety.md.txt)

  [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)


  Android proves you don't have to choose between an open ecosystem and a secure one. Since announcing updated verification requirements, we've worked with the community to ensure these protections are robust yet respectful of platform freedom.
  March 19, 2026 2 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/251210_Header_v01_de706a19ce_11Dc1K.webp) [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)[![View Ron Aquino's profile](https://developer.android.com/static/blog/assets/unnamed_18_8bd07de9bd_ZRiq2s.webp)](https://developer.android.com/blog/authors/ron-aquino.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Building a safer Android and Google Play, together](https://developer.android.com/blog/posts/building-a-safer-android-and-google-play-together.md.txt)

  [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt), [Ron Aquino](https://developer.android.com/blog/authors/ron-aquino.md.txt)


  Earlier this year, we reiterated our commitment to keeping Android and Google Play safe for everyone and maintaining a thriving environment where users can trust the apps they download and your business can flourish.
  December 11, 2025 3 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)