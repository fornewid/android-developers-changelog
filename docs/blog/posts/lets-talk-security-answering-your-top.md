---
title: https://developer.android.com/blog/posts/lets-talk-security-answering-your-top
url: https://developer.android.com/blog/posts/lets-talk-security-answering-your-top
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Community](https://developer.android.com/blog/categories/community.md.txt)

# Let's talk security: Answering your top questions about Android developer verification

2 min read ![](https://developer.android.com/static/blog/assets/lets_Talk_Security_3e0a595955_ZQycm0.webp) 30 Sep 2025 [![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt) Director, Product Management, Android App Safety Android recently [announced](https://android-developers.googleblog.com/2025/08/elevating-android-security.html) [developer verification](https://developer.android.com/developer-verification), an extra layer of security that deters bad actors and makes it harder for them to spread harm.

Developer feedback is essential as we build this process. One of the most important themes we hear from the developer community is the need for more lead time to adapt to changes, which is why we announced this requirement more than a year before it takes effect. This extended timeline allows you to ask questions, provide feedback that will help shape the final process, and prepare for the new requirement, ensuring a smooth transition for your workflow.

<br />

We're committed to answering your top questions, which you can find regularly updated in our [guides](https://developer.android.com/developer-verification/guides.md.txt) and [FAQ](https://support.google.com/android-developer-console/answer/16561738), and we've compiled the most frequent answers below. For a deeper discussion on developer identification, check out our conversation on [Android Developer Backstage](https://www.youtube.com/watch?v=A7DEhW-mjdc&feature=youtu.be).

[Video](https://www.youtube.com/watch?v=A7DEhW-mjdc)

### Does this mean sideloading is going away on Android?

Absolutely not. Sideloading is fundamental to Android and it is not going away. Our new developer identity requirements are designed to protect users and developers from bad actors, not to limit choice. We want to make sure that if you download an app, it's truly from the developer it claims to be published from, regardless of where you get the app. Verified developers will have the same freedom to distribute their apps directly to users through sideloading or through any app store they prefer.

### How does developer verification impact my use of Android Studio?

We are working to ensure these changes don't have an impact on your day-to-day workflow so you can continue building your apps as smoothly as possible. Participating in developer verification **will not affect your experience in** [**Android Studio**](https://developer.android.com/studio.md.txt)**, the official IDE for Android app development.** You will continue to be able to build and run an app even if your identity is not verified. Android Studio is unaffected because deployments performed with [adb](https://developer.android.com/tools/adb.md.txt), which Android Studio uses behind the scenes to push builds to devices, is unaffected. You can continue to develop, debug, and test your app locally by deploying to both emulators and physical devices, just as you do now.

#### Making APKs available to your test team

If your team's current test process relies on distributing APKs to testers for installation using methods other than [adb](https://developer.android.com/tools/adb.md.txt), you will need to verify your identity and register the package. This also applies if you make APKs available to your test teams through [Google Play Internal Testing](https://play.google.com/console/about/internal-testing/), [Firebase App Distribution](https://firebase.google.com/docs/app-distribution), or similar solutions through other distribution partners.

### Do I still need to register my apps if I'm only distributing to a limited number of users?

We recommend you register. It's a simple, one-time process that will allow anyone to download and install your app. However, if you prefer not to, we are also introducing a free developer account type that will allow teachers, students, and hobbyists to distribute apps to a limited number of devices without needing to provide a government ID.

If you're interested in a limited distribution account, we want to [hear from you](https://goo.gle/verification-feedback-survey) to shape the experience.

### What can I do to prepare for developer verification?

The best way to get ready and stay updated is to sign up for [early access](https://goo.gle/android-verification-early-access). We'll start sending invitations in October.

We recommend you participate in developer verification because, even though verification is not required to develop apps with Android Studio, you will need it to distribute apps to certified Android devices. Apps installed through enterprise management tools on managed devices will also be installable without being registered.

Please let us know if you have any [feedback or questions](https://goo.gle/Android-verification-feedback) about the verification requirements.
- [#Android](https://developer.android.com/blog/topics/android.md.txt)
- [#identity](https://developer.android.com/blog/topics/identity.md.txt)
Written by:

-

  ## [Matthew Forsythe](https://developer.android.com/blog/authors/matthew-forsythe.md.txt)

  ###### Director, Product Management

  [read_more
  View profile](https://developer.android.com/blog/authors/matthew-forsythe) ![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp) ![View Matthew Forsythe's profile](https://developer.android.com/static/blog/assets/matthew_9c798f0c1d_1FlQLe.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_155_Strapi_1_f48145e2db_Z2jyq4w.webp) [![View Florina Muntenescu's profile](https://developer.android.com/static/blog/assets/unnamed_27_1d76df3c3b_2gwEzo.webp)](https://developer.android.com/blog/authors/florina-muntenescu.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Developing for Today: 50+ New Developer Sessions on Building Apps Today](https://developer.android.com/blog/posts/building-apps-developer-sessions.md.txt)

  [Florina Muntenescu](https://developer.android.com/blog/authors/florina-muntenescu.md.txt)


  Over 900 attendees joined our event spaces for a keynote about our outlook on the future, demo sessions, dozens of workshops, a hackathon, and for community discussions focused on ideas and feedback on Android platform.
  November 2, 2026 1 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Now_In_Android121_f4ff784252_ZG9AcL.webp) [![View Daniel Galpin's profile](https://developer.android.com/static/blog/assets/dgalpin_30033d2d42_16cSIX.webp)](https://developer.android.com/blog/authors/daniel-galpin.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Now in Android #121](https://developer.android.com/blog/posts/now-in-android-121.md.txt)

  [Daniel Galpin](https://developer.android.com/blog/authors/daniel-galpin.md.txt)


  Compose 1.9, Media 3 1.8, QPR2 Beta 1, Narwhal Feature Drop, and more!
  October 20, 2025 9 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
  - [#Android Studio](https://developer.android.com/blog/topics/android-studio.md.txt)
  - [#Now In Android](https://developer.android.com/blog/topics/now-in-android.md.txt)
  - [#Compose](https://developer.android.com/blog/topics/compose.md.txt)
  - +2 ↩
- ![](https://developer.android.com/static/blog/assets/1216_ABL_187_Aura_feature_drop_moment_x_Catalyst_Program_03_b07bcbc389_Z2vv8DY.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Bryan Dellorusso's profile](https://developer.android.com/static/blog/assets/bryan_9de7407503_d30Ca.webp)](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Meet the developers shaping the next wave of Android XR apps](https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Bryan Dellorusso](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt)


  Google Play now features more than 200 differentiated Made for XR apps and games for immersive experiences, and several Catalyst Program teams are right in the middle of that momentum.
  December 17, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/Inside_Android_Skills_Built_for_deprecation_Strapi_V01_8f34b79673_Z25NBy7.webp) [![View Jose Alcérreca's profile](https://developer.android.com/static/blog/assets/jose_21a476d0ec_Z19ypoX.webp)](https://developer.android.com/blog/authors/jose-alcerreca.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Inside Android Skills - Built for deprecation](https://developer.android.com/blog/posts/inside-android-skills-built-for-deprecation.md.txt)

  [Jose Alcérreca](https://developer.android.com/blog/authors/jose-alcerreca.md.txt)


  We released the official Android Skills in April. This blog post covers the feedback we received and explains the philosophy and methodology behind the project.
  August 6, 2026 4 min read
  - [#AI-assisted coding](https://developer.android.com/blog/topics/ai-assisted-coding.md.txt)
  - [#Android Skills](https://developer.android.com/blog/topics/android-skills.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)