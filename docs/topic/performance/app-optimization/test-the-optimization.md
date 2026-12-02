---
title: https://developer.android.com/topic/performance/app-optimization/test-the-optimization
url: https://developer.android.com/topic/performance/app-optimization/test-the-optimization
source: md.txt
---

After enabling app optimization, validate that your app is working as intended.

To test the optimization locally:

- **Verify that R8 is optimizing your build** : Run [`android analyze`](https://developer.android.com/tools/agents/android-cli/commands/analyze.md.txt) on your release AAB or APK---for example, `android analyze app-release.aab`---to confirm R8 full mode and check uncompressed DEX size. For release AABs, it also reports shrinking, optimization, and obfuscation ratios from `r8.json`. These ratios require at least AGP 8.11.2 on 8.11, 8.12.3 on 8.12, 8.13.0 on 8.13, or 9.0.0. To find broad, subsumed, or unnecessary keep rules before shipping, use the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt). It requires at least AGP 9.3.0 or R8 9.3.7-dev. R8 Configuration Analyzer scores reflect initial keep-rule evaluation before optimizations, whereas `android analyze` reports final artifact values that match Android vitals.
- **Measure performance gains using benchmarks** : To test performance locally, [benchmark your app](https://developer.android.com/topic/performance/benchmarking/benchmarking-overview.md.txt) before and after enabling app optimization.
- **Test your app's critical user journeys (CUJs)** : Make sure that all CUJs work as expected, for example, test whether users can sign in and do other important tasks. To test your release app build, use [UI Automator](https://developer.android.com/training/testing/other-components/ui-automator.md.txt).

To test your app in production:

- **Track app performance metrics** : Use [Android vitals](https://developer.android.com/google/play/vitals.md.txt) on the Play Console, and through the Google Play Developer Reporting API.
- **Release app updates with staged rollouts** : If your keep rules apply to rarely used code, it can be difficult to test them locally. Use [staged
  rollouts](https://support.google.com/googleplay/android-developer/answer/6346149) to test your changes with a set of early users. Pay attention to the crash regressions that might be due to issues with keep rules. For more information on how to identify crashes caused by R8, see [Troubleshoot
  the optimization](https://developer.android.com/topic/performance/app-optimization/troubleshoot-the-optimization).