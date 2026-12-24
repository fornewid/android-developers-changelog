---
title: https://developer.android.com/blog/posts/gratitude-saw-25-higher-retention-for-widget-users
url: https://developer.android.com/blog/posts/gratitude-saw-25-higher-retention-for-widget-users
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

# Gratitude saw 25% higher retention for widget users

3 min read ![](https://developer.android.com/static/blog/assets/AANDDM_Gratitude_2000x1000_7d5a00e6c2_1gGbqL.webp) 08 May 2026 [![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)[![View Ash Nohe's profile](https://developer.android.com/static/blog/assets/ash_32bd9f9ed7_1SuI5e.webp)](https://developer.android.com/blog/authors/ash-nohe.md.txt) [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt) \& [Ash Nohe](https://developer.android.com/blog/authors/ash-nohe.md.txt) Practicing gratitude may decrease symptoms of depression and anxiety, and improve mental health and life satisfaction¹. Consistent gratitude practice may lead to sustained improvements that last months². The mindfulness app [Gratitude](https://play.google.com/store/apps/details?id=com.northstar.gratitude) encourages consistency through micro daily journaling, affirmations, and vision boards. The app has over 6 million downloads, 150 thousand 5 star ratings, and 100 million journal entries logged.

Developers Divij Gupta and Narendra Aanjna developed widgets for each of their app's core user journeys. Their goal was to meet users in their everyday moments without requiring the overhead of a full app session.

By surfacing interactive journaling prompts, affirmations, vision board images and metrics directly on the user's home screen, the team lowered the barrier to entry for daily reflection and reported **a 25% increase in retention** for widget users and **\~1K weekly journal entries from widgets**. This increase in user loyalty translates to tangible health outcomes for the users: consistent habit formations that support long-term mental well-being.

*"Widgets helped us make the app more present in users' daily routines by providing quick inspiration, reminders, and reflections directly on the home screen. This increased engagement and made it easier for users to stay consistent with their mindfulness practices." -- Divij Gupta*
![](https://developer.android.com/static/blog/assets/AANDDM_Gratitude_01_5480b69b77_1D9tms.webp)

### The Challenge: modernize without decreasing retention

While the impact of widgets was clear, Gratitude's original XML-based RemoteViews implementation created technical debt. As the app's design system evolved toward Material 3, the legacy widgets became increasingly difficult to align with the modern UI. Every visual update required manual XML overhead and brittle workarounds, slowing developer velocity.
![](https://developer.android.com/static/blog/assets/AANDDM_Gratitude_02_bf11ffc3b7_ZHniCi.webp)

### The Solution Part 1: migrating from XML to Jetpack Glance

To modernize their widgets, the team turned to [Jetpack Glance](https://developer.android.com/develop/ui/compose/glance.md.txt).

They first consulted the [Widgets on Android](https://developer.android.com/design/ui/widget) design page and [canonical widget layouts](https://developer.android.com/design/ui/mobile/guides/widgets/layouts.md.txt) to understand best practices for displaying information within a limited amount of space.

Then, they migrated their widget suite to Jetpack Glance. This declarative framework enabled the developers to move from planning to shipping in **less than a month** , **saving about 50% development time**, and saw two additional advantages:

- Replacing restrictive XML layouts with declarative code made the codebase easier to read, maintain, and reduced developer effort.
- Jetpack Glance allowed the team to more easily implement [dynamic colors](https://developer.android.com/develop/ui/compose/glance/theme.md.txt), flexible [resizing](https://developer.android.com/develop/ui/compose/glance/build-ui.md.txt#sizemode.exact), and expanded configuration options. These features ensure the widgets harmonize with a user's unique home screen layout.

![](https://developer.android.com/static/blog/assets/AANDDM_Gratitude_03_f177cefe5d_ZF0eB8.webp)

The following GIF shows two Gratitude widgets and adaptive resizing:
![](https://developer.android.com/static/blog/assets/Gratitude_Adaptive_Widgets_fb927de278_Z2gqtal.webp)

While Glance simplified the UI, the team noted that testing across various OEM launchers was also essential to ensure layout consistency across devices.

The team also implemented [Generated Widget Previews](https://developer.android.com/develop/ui/compose/glance/generated-previews.md.txt) so users can see personalized previews. They noted that testing Generated Previews could be slow, as the previews are rate limited to preserve battery. To bypass the rate limiting for testing, use the adb command:

`adb shell device_config put systemui generated_preview_api_reset_interval_ms 0`

All of their efforts have made the Gratitude widget [high quality and differentiated](https://developer.android.com/docs/quality-guidelines/widget-quality.md.txt).

### The Solution Part 2: promote new widgets in-app

The developers then used [in-app widget pinning](https://developer.android.com/develop/ui/compose/glance/pin-in-app.md.txt) to increase widget discoverability and widget installs. Asking users to install widgets at a contextually relevant moment within the app helps users find their widgets without needing to go through the system widget picker. The following GIF shows Gratitude's bottom sheet to add widgets from within the app:

The team also refactored widget packages, which changed widget receiver paths and caused widgets to be deleted from users' home screens. Using previously stored user flags to identify widget users, they triggered another `requestPinGlanceAppWidget` prompt inviting widget users to use the new modernized widgets.

**Developer Tip:** To maintain widget installs while migrating from RemoteViews to Jetpack Glance, ensure your `GlanceAppWidgetReceiver` uses the same class name and package as your previous `AppWidgetProvider` in the Android Manifest. If a new class name or package location is required, follow the Gratitude's lead by using in-app pinning to help users restore their widgets.

The strategy is working, as **10% of total DAU** have adopted widgets.

### Conclusion

This Gratitude story shows that widgets can be tools for habit formation. By implementing quick actions to self-reflect right from the home screen, the team improved user loyalty. Gratitude reduced technical debt and modernized their widgets by adopting Jetpack Glance, and prompted users to add widgets within their app.

*"Our experience with Jetpack Glance has been excellent. The Compose-based approach feels much more modern, flexible, and aligned with the way we build the rest of our UI today. It allows us to express widget layouts more naturally, reuse familiar Compose components, and iterate on UI changes much faster. Many of the UI constraints we previously faced with RemoteViews are no longer an issue, which made it easier to build widgets that better match our app's design and experience."* -- Divij Gupta

### Getting Started

To get started with Jetpack Glance and learn about the technologies mentioned in this post, see these guides:

- [Jetpack Glance Overview](https://developer.android.com/develop/ui/compose/glance.md.txt)
- [Widgets on Android](https://developer.android.com/design/ui/widget) design page
- [Canonical widget layouts](https://developer.android.com/design/ui/mobile/guides/widgets/layouts.md.txt)
- [Generated Widget Previews](https://developer.android.com/develop/ui/compose/glance/generated-previews.md.txt)
- [Widget Quality Tiers](https://developer.android.com/docs/quality-guidelines/widget-quality.md.txt)
- [In-app widget pinning](https://developer.android.com/develop/ui/compose/glance/pin-in-app.md.txt)
- [Dynamic colors](https://developer.android.com/develop/ui/compose/glance/theme.md.txt)
- [Resizing](https://developer.android.com/develop/ui/compose/glance/build-ui.md.txt#sizemode.exact)
- [Configuration activities](https://developer.android.com/codelabs/glance#3)

See other widget case studies:

- [Google's Contacts app created a new widget 25% faster using Jetpack Glance](https://android-developers.googleblog.com/2023/10/googles-contacts-app-created-new-widget-faster-using-jetpack-glance.html)
- [SoundCloud uses Jetpack Glance to build Liked Tracks widget in just 2 weeks](https://android-developers.googleblog.com/2025/02/soundcloud-uses-jetpack-glance-to-build-liked-tracks-widget-in-just-2-weeks.html)

1: Diniz, G., Korkes, L., Tristão, L. S., Pelegrini, R., Bellodi, P. L., \& Bernardo, W. M. (2023). The effects of gratitude interventions: a systematic review and meta-analysis. einstein (Sao Paulo)., 21, eRW0371. <https://doi.org/10.31744/einstein_journal/2023RW0371>

2: Bohlmeijer, E., Kraiss, J., Schotanus-Dijkstra, M., \& ten Klooster, P. (2022). Gratitude as mood mediates the effects of a 6-weeks gratitude intervention on mental well-being: post hoc analysis of a randomized controlled trial. Front. Psychol., 12, 799447. <https://doi.org/10.3389/fpsyg.2021.799447>
Written by:

-

  ## [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)

  ###### Staff Developer Advocate

  [read_more
  View profile](https://developer.android.com/blog/authors/amrit-sanjeev) ![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp) ![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)
-

  ## [Ash Nohe](https://developer.android.com/blog/authors/ash-nohe.md.txt)

  ###### Sr. Android Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ash-nohe) ![View Ash Nohe's profile](https://developer.android.com/static/blog/assets/ash_32bd9f9ed7_1SuI5e.webp) ![View Ash Nohe's profile](https://developer.android.com/static/blog/assets/ash_32bd9f9ed7_1SuI5e.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Ultrahumanx_Gi_AS_Banner_1612731319_1Eiopn.webp) [![View Amrit Sanjeev's profile](https://developer.android.com/static/blog/assets/Amrit_Sanjeev_5215e0d7cc_1hSg6a.webp)](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/trevor-johns.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Ultrahuman launches features 15% faster with Gemini in Android Studio](https://developer.android.com/blog/posts/ultrahuman-launches-features-faster-with-gemini-in-android-studio.md.txt)

  [Amrit Sanjeev](https://developer.android.com/blog/authors/amrit-sanjeev.md.txt), [Trevor Johns](https://developer.android.com/blog/authors/trevor-johns.md.txt)


  Ultrahuman is a consumer health-tech startup that provides daily well-being insights to users based on biometric data from the company's wearables, like the RING Air and the M1 Live Continuous Glucose Monitor (CGM).
  January 8, 2026 2 min read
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