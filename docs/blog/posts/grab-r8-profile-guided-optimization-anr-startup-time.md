---
title: https://developer.android.com/blog/posts/grab-r8-profile-guided-optimization-anr-startup-time
url: https://developer.android.com/blog/posts/grab-r8-profile-guided-optimization-anr-startup-time
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

# Grab Reduces ANRs by 32% and improves startup time by 35% with R8 and Profile guided optimization

5 min read ![](https://developer.android.com/static/blog/assets/ANDDM_Grab_Strapi_2000x1000_STATIC_1_dbb884ce74_22df0m.webp) 19 Oct 2026 3 Authors [Ajesh Pai,](https://developer.android.com/blog/authors/ajesh-pai.md.txt) [Nguyen Van Minh,](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt) [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) Grab is Southeast Asia's leading superapp, offering deliveries, mobility, and financial services to millions of users across eight countries through a single app. With a 10-year-old codebase containing over 10 million lines of code and hundreds of third-party libraries built using a hybrid Bazel and Gradle setup, the Grab team faced three growing challenges: high Application Not Responding (ANR) rates, an app size that kept growing as the superapp added new services, and a startup time that was slowly increasing year over year. By enabling R8 optimization, refining keep rules, and implementing Baseline Profiles and Startup Profiles, Grab reduced its user-perceived ANR rate by 32%, cut app download size by \~30%, and improved startup time by 35%.

## **Eliminating Post-Release ANR Spikes for a Smoother User Experience**

Prior to optimizing its build process, Grab faced cold start delays and App Not Responding (ANR) spikes immediately following new updates, primarily driven by the overhead of reading many DEX files during app initialization.

While [Google Play's Cloud Profiles](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt#cloud-profiles) provided optimization for standard flows across the overall user base, they don't optimize all the initialization paths required for Grab's critical user journeys---such as initializing Dagger dependency graphs during app launch. For code paths not covered in the initial distribution, devices relied on [JIT compilation](https://developer.android.com/about/versions/nougat/android-7.0.md.txt#jit_aot) and local background optimization over subsequent days. Implementing a custom[Baseline Profile](https://developer.android.com/topic/performance/baselineprofiles/overview.md.txt) resolved this by providing these critical user journeys directly into Google Play's Cloud Profiles, expanding their optimization coverage so that these key paths were compiled to machine code immediately at installation
![](https://developer.android.com/static/blog/assets/ANDDM_Grab_Inline_Quote_ALT_c3acc32799_Z1obrOp.webp)

"We consistently experienced ANR rate spikes with every weekly app release," explains Nguyen Van Minh, Lead Software Engineer on Grab's Passenger App Core team.

To eliminate ANR's and improve startup times, Grab implemented R8 optimizations, Baseline Profiles, and Startup Profiles. Profile guided optimization alongside the R8 optimizer delivered an immediate 12% cold start improvement from R8 and an additional 15% from Baseline Profiles---achieving a 27% faster startup time and effectively eliminating the post-release ANR spikes.

Grab executed this app optimization across three strategic phases: enabling R8 optimization in compat mode, transitioning to R8 Full Mode, and then refining keep rules with Configuration Analyzer and adding CI/CD governance.

### **Phase 1: Enabling R8 Optimization (Shipped 2025)**

In this first stage, Grab moved away from the legacy default Proguard file to adopt proguard-android-optimize.txt, which enables R8 optimizations. Because the codebase was over a decade old and contains more than 10 million lines of code, enabling the optimizer required addressing legacy configurations and reflection usage.

To maximize the impact of this phase, Grab released the R8 Compat mode enabled app update with Baseline Profiles and Startup Profiles. This combined effort resulted in an immediate 25% reduction in User-Perceived ANR rates, a 16% reduction in app download size, and an overall 27% improvement in cold start times.

### **Phase 2: R8 Full Mode \& Migration (Shipped 2026)**

Launched nine months after the first rollout, this phase shifted the app into [R8 Full Mode](https://developer.android.com/topic/performance/app-optimization/full-mode.md.txt), which unlocked further optimizations. While standard libraries like Retrofit, Firebase, and Jetpack Compose worked seamlessly with R8 using their built-in rules, migrating the rest of the massive codebase was achieved by resolving specific reflection-heavy code paths:

To migrate to R8 Full mode, the team adopted the [consumer keep rules from the latest Gson](https://developer.android.com/topic/performance/app-optimization/library-optimization.md.txt) release to ensure seamless JSON parsing. They also addressed optimization challenges with Java dynamic proxies, which use reflection to generate interface implementations at runtime. Because R8 cannot detect this runtime usage during compilation, it strips or renames the necessary classes, causing the application to crash. Rather than applying broad exceptions that would bloat the app size, the team isolated the specific classes relying on reflection and implemented highly targeted keep rules, preserving both app stability and optimization efficiency

Ultimately, R8 Full Mode delivered massive, compounding improvements, including an additional 14% reduction in app download size, an extra 10% improvement in startup time, and another 10% decrease in user-perceived ANRs. Following the migration to R8 Full Mode, Grab's codebase achieved these [R8 Optimization scores](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt#understand-report).

- Optimization Score: 72%
- Shrinking Score: 73%
- Obfuscation Score: 79.6%

These scores provided feedback on the R8 configuration and the need for refining keep rules to maximize R8 optimization.

### **Phase 3: Keep-Rule Refinement**

In the final phase of their optimization journey, Grab is focusing toward establishing long-term codebase health, continuous performance monitoring, and strict compilation governance. To systematically measure rule hygiene and prevent configuration regressions across ongoing release cycles, the team is integrating the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt#understand-report) into their evaluation workflow. This tool provides deep visibility into how effectively Grab's keep rules allow R8 to optimize, shrink, and obfuscate the application.

By building on the foundation of R8 Full Mode and methodically trimming legacy keep rules, Grab is unlocking substantial improvements across all three core dimensions evaluated by the analyzer:

- Optimization Score: is increasing from 72% to 78.2%
- Shrinking Score: is increasing from 73% to 79.1%
- Obfuscation Score: is increasing from 79.6% to 81.7%

Beyond boosting these diagnostic scores, this dedicated keep-rule refinement phase is yielding an additional \~3.6% reduction in app download size. More importantly, tracking these metrics is giving the engineering team the objective data needed to implement automated pre-merge CI guardrails ensuring that newly introduced code adheres to strict keep-rule standards and that hard-won performance gains remain protected over time.

## **Outcomes**

Key performance improvements following the R8 optimizer rollout:

| Optimization Phase | ANRs | Size | Cold Start |
|---|---|---|---|
| Phase 1: R8 Optimizer (Shipped 2025) | \~25% reduction | 16% reduction | \~27% improvement |
| Phase 2: R8 Full Mode (Shipped 2026) | 10% reduction | 14% reduction | 10% improvement |
| Keep-Rule Optimization | - | 3.6% reduction | - |
| Overall (Cumulative) | \~32.5% reduction | \~30.4% reduction | \~35% improvement |

## **Technical Challenges**

Enabling the R8 optimizer across Grab's decade-old codebase introduced key technical hurdles at scale:

- **Testing:** A decade of accumulated reflection created edge cases under full optimization. Because exhaustive testing across millions of LOC was impossible, the team took an incremental, high-priority approach--- specifically focusing testing on the code covered by the keep rules being narrowed, and iteratively refining those rules to target only the specific classes, methods, or fields required for reflection to maximize R8 optimization
- **Build latency and hybrid architecture:** Grab's hybrid build system (Bazel for debug, Gradle for R8 release builds) meant experimental R8 changes required up to 2 hours in remote CI. To bridge the feedback gap, Grab aligned its daily QA builds to match production R8 behavior and automated the collection of key CI build artifacts like mapping.txt, configuration.txt for streamlined investigation.
- **Slow debugging cycles:** Tracing root causes across hundreds of optimized classes placed a heavy burden on a lean team. Grab resolved this by automating mapping file uploads to Firebase Crashlytics via Gradle and bundling deobfuscation mappings for the Play Console, enabling instant, accurate symbol resolution for runtime issues

## **Long-Term Code Impact with R8**

Beyond immediate performance gains, enabling the R8 optimizer yielded a permanent structural advantage for Grab's massive codebase. At Grab, the team used the open-source tool [app-sizer](https://github.com/grab/app-sizer) to measure the impact of R8 and observed that R8 permanently lowered how much every line of code in the app costs in download size.
![](https://developer.android.com/static/blog/assets/ANDDM_Grab_Inline_Metric_62758be722_2nf419.webp)

In the era of AI-assisted development, where code volume expands rapidly, this optimization is even more important. Without R8, code expansion proportionally increases the download size. R8 ensures that the same rate of code expansion maintains a drastically reduced memory footprint.

Note: Methodology: app-sizer's Kotlin/Java contribution to app download size (representative device), divided by production Kotlin LOC (cloc; main source sets only; test, mock, and sample modules excluded).

## **Keep Rule Management and Guardrails**

To prevent rule degradation and maintain R8 optimizations over time, Grab is planning to integrate automated pre-merge guardrails directly into their CI pipeline. Under this policy, new keep rules are strictly restricted with any additional rules requiring explicit justification and review. The team at Grab tracks R8 optimization scores in CI. Building on this, the team is planning to use these metrics as a continuous feedback loop, so regressions are caught before merge and optimization gains are preserved across every release cycle.
![](https://developer.android.com/static/blog/assets/R8_rules_score_1_e7079d63a0_Hm8c2.webp)

*Figure 1: CI dashboard tracking R8 shrinking, optimization, and obfuscation scores over time in Grab builds to proactively spot and prevent regressions across releases.*

## **Conclusion**

Faced with the challenges of a massive, maturing codebase, Grab's Pax App Core team proactively tackled increasing startup times and post-release performance spikes by implementing Baseline Profiles and continuously improving the R8 Configuration. The team reduced user-perceived ANRs by \~32.5%, cut app download size by \~30.3%, and improved cold start time by \~35%, while fundamentally improving how efficiently their codebase scales.

These optimizations delivered a faster, more stable superapp experience for millions of users across Southeast Asia, while giving Grab's engineers the tools to build features faster without the penalty of rapid download size bloat.

To get started and learn more about R8, visit[](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt)- [d.android.com/r8](http://d.android.com/r8).
- [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
Written by:

-

  ## [Ajesh Pai](https://developer.android.com/blog/authors/ajesh-pai.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/ajesh-pai) ![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp) ![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp)
-

  ## [Nguyen Van Minh](https://developer.android.com/blog/authors/nguyen-van-minh.md.txt)

  ###### Software Engineer, Grab

  [read_more
  View profile](https://developer.android.com/blog/authors/nguyen-van-minh) ![View Nguyen Van Minh's profile](https://developer.android.com/static/blog/assets/IMG_3245_8f08f1277f_ZMBB6P.webp) ![View Nguyen Van Minh's profile](https://developer.android.com/static/blog/assets/IMG_3245_8f08f1277f_ZMBB6P.webp)
-

  ## [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)

  ###### Product Marketing Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/tracy-agyemang) ![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp) ![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Copy_of_ANDDM_TINDER_Strapi_d8536aec8a_1WnFNT.webp) [![View Ajesh Pai's profile](https://developer.android.com/static/blog/assets/Ajesh_R_Pai_fc75c62777_1XcV4X.webp)](https://developer.android.com/blog/authors/ajesh-pai.md.txt)[![View Ulises Uriel Verduzco Díaz 's profile](https://developer.android.com/static/blog/assets/IMG_20260209_160438_447c913f52_Z4U8v9.webp)](https://developer.android.com/blog/authors/ulises-uriel-verduzco-diaz.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Tinder cuts app cold starts by 47% with new R8 Configuration Analyzer](https://developer.android.com/blog/posts/tinder-cuts-app-cold-starts-by-47-with-new-r8-configuration-analyzer.md.txt)

  [Ajesh Pai](https://developer.android.com/blog/authors/ajesh-pai.md.txt), [Ulises Uriel Verduzco Díaz](https://developer.android.com/blog/authors/ulises-uriel-verduzco-diaz.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  Tinder is on a mission to power and inspire real connections by making meeting easy and fun for every new generation of singles.
  August 18, 2026 4 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/ANDDM_Passkeys_Strapi_2fc9df18a8_Z28fFzY.webp) [![View Niharika Arora's profile](https://developer.android.com/static/blog/assets/niharika_2910f6d612_Z1FQFmj.webp)](https://developer.android.com/blog/authors/niharika-arora.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)[![View Mayank Manuja 's profile](https://developer.android.com/static/blog/assets/Mayank_c77d54db57_Z2pYX6y.webp)](https://developer.android.com/blog/authors/mayank-manuja.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [How WhatsApp Upgraded to Secure, Seamless Sign-In for 1 Billion Users with Passkeys](https://developer.android.com/blog/posts/how-whats-app-upgraded-to-secure-seamless-sign-in-for-1-billion-users-with-passkeys.md.txt)

  [Niharika Arora](https://developer.android.com/blog/authors/niharika-arora.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt), [Mayank Manuja](https://developer.android.com/blog/authors/mayank-manuja.md.txt)


  WhatsApp is the world's largest messaging platform, serving billions of users globally. It is the default communication tool for people across diverse regions, connecting users through private, reliable, and secure messaging.
  August 27, 2026 8 min read
  - [#Passkeys](https://developer.android.com/blog/topics/passkeys.md.txt)
- ![](https://developer.android.com/static/blog/assets/AANDDM_KARROT_Strapi_eed79b0e1b_276PBK.webp) [![View Thomas Ezan's profile](https://developer.android.com/static/blog/assets/thomas_ezan_d29c7508d0_Z14J7zk.webp)](https://developer.android.com/blog/authors/thomas-ezan.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Gemini and Firebase AI Logic enabled Karrot to increase sales with a translation feature built in under 2 weeks](https://developer.android.com/blog/posts/gemini-and-firebase-ai-logic-enabled-karrot-to-increase-sales-with-a-translation-feature.md.txt)

  [Thomas Ezan](https://developer.android.com/blog/authors/thomas-ezan.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  Karrot is a hyperlocal, community-driven peer-to-peer marketplace app that enables users to buy, sell, and trade items with other verified users. Since launching in South Korea in 2015, the platform has expanded into global markets, amassing over 43 million registered users.
  May 4, 2026 2 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/monzo_boosts_performance_aff3a37917_1dhX7d.webp) [![View Ben Weiss's profile](https://developer.android.com/static/blog/assets/1_1_U4_K_Lr4r_A_Kx_Pq0_Crp_L3vr_Q_a4d1920594_2fRTbq.webp)](https://developer.android.com/blog/authors/ben-weiss.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Case Studies](https://developer.android.com/blog/categories/case-studies.md.txt)

  ## [Monzo boosts performance metrics by up to 35% with a simple R8 update](https://developer.android.com/blog/posts/monzo-boosts-performance-metrics-by-up-to-35-with-a-simple-r8-update.md.txt)

  [Ben Weiss](https://developer.android.com/blog/authors/ben-weiss.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  Monzo is a UK digital bank with 15 million customers and growing. As the app scaled, the engineering team identified app startup time as a critical area for improvement but worried it would require significant changes to their codebase.
  March 30, 2026 2 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)