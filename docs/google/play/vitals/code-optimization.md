---
title: https://developer.android.com/google/play/vitals/code-optimization
url: https://developer.android.com/google/play/vitals/code-optimization
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/vitals/llms.txt

DEX code optimization is an Android vitals finding that helps you monitor and
improve your app's compilation quality, size, and performance. Optimizing and
obfuscating your code using [R8](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt) or alternative tools (such as
ProGuard-compatible optimizers or secondary DEX post-processors) reduces your
app's DEX size, improves runtime performance, and minimizes its memory
footprint.

DEX, or [Dalvik Executable](https://source.android.com/docs/core/runtime/dex-format), files contain the compiled code used
to run your app. This typically includes Java and Kotlin code, as opposed to
compiled C++ code or `.so` files.

Android vitals reports DEX code optimization metrics for all apps and games, but
only enforces thresholds for apps and games that meet specific size
requirements.

## Detect the problem

Android vitals can alert you [in Play Console](https://support.google.com/googleplay/android-developer/answer/9844486) when your app's DEX code
optimization, shrinking, or obfuscation levels don't meet the minimum
[defined percentages](https://developer.android.com/google/play/vitals.md.txt#dex_code_optimization).

### How optimization scores are calculated

For Android App Bundles built with a patched release of AGP and R8 that
includes valid optimization metadata (AGP 8.11.2+, 8.12.3+, 8.13.0+, or
9.0.0+), Play Console reads your shrinking, optimization, and obfuscation
percentages from the bundled `r8.json` file and evaluates each against the 25%
minimum threshold. Use one of these patched AGP releases (or update R8
independently) so Play Console can read your `r8.json` statistics. For affected
versions, see [R8 version stats overflow](https://developer.android.com/google/play/vitals/code-optimization.md.txt#r8-overflow).

For standalone APKs, app bundles built with earlier AGP or R8 versions, or
artifacts processed by an alternative optimizer where `r8.json` statistics
aren't available, Android vitals estimates obfuscation percentages as a proxy
using the app bundle's `mapping.txt` file (if included) or DEX heuristics. For
standalone APKs, Android vitals always uses DEX heuristics.

### Total DEX size minimums

Play Console can surface informational code optimization recommendations for
smaller artifacts, while the 25% bad behavior threshold applies only when your
uploaded app bundle or APK meets the uncompressed DEX size floor:

- **Apps**: Artifact contains at least 10 MB of uncompressed DEX code
- **Games**: Artifact contains at least 50 MB of uncompressed DEX code

### Measure code optimization locally

To measure your app bundle's uncompressed DEX size and get the optimization,
shrinking, and obfuscation percentages that match the findings in Android
vitals, run [`android analyze`](https://developer.android.com/tools/agents/android-cli/commands/analyze.md.txt):

```bash
android analyze <yourapp>.aab
```

## Fix the problem

To address low DEX code optimization scores, review the recommendations based
on your build system and optimizer:

### R8

To improve your R8 DEX code optimization scores, see the guidance at
[Improve R8 optimization](https://developer.android.com/topic/performance/app-optimization/enable-app-optimization.md.txt#improve-r8-optimization), and use the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt) to
understand how your keep rules affect your optimization, shrinking, and
obfuscation scores (for detailed definitions of these metrics, see
[Understand the report](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt#understand-report)).

If you use the Android Gradle Plugin (AGP), you can also use the
[R8 Analyzer skill](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt#skill-title_r8-configuration-analyzer) to get additional guidance on optimizing your app's keep
rules. If you use Bazel, you also have access to the R8 Configuration Analyzer;
see the [`rules_android` R8 optimization documentation](https://github.com/bazelbuild/rules_android/tree/main/docs/r8-optimization.md#r8-configuration-analyzer).

> [!NOTE]
> **Note:** The app optimization scores in Android vitals may differ from the scores returned by the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt). This is because the R8 Configuration Analyzer scores reflect the initial evaluation of the keep rules before optimizations. To get the values that match Android vitals, use [`android analyze`](https://developer.android.com/tools/agents/android-cli/commands/analyze.md.txt).

### R8 version stats overflow

Certain R8 versions can overflow the statistics in `r8.json` for large apps: R8
8.10.x earlier than 8.10.33, 8.11.x earlier than 8.11.23, 8.12.x earlier than
8.12.19, 8.13.x earlier than 8.13.4, and R8 9.0.0. This includes AGP 8.10.0 and
8.10.1, 8.11.0 and 8.11.1, and 8.12.0 to 8.12.2. Android vitals ignores
`r8.json` statistics from these versions and, for obfuscation, falls back to
heuristics.

> [!CAUTION]
> **Caution:** Upgrading from an affected AGP or R8 version to a patched release (AGP 8.11.2+, 8.12.3+, 8.13.0+, or 9.0.0+) can surface a previously hidden bad behavior threshold finding in Play Console if shrinking or optimization is disabled or below 25%. Before releasing an upgrade, confirm your R8 configuration keeps shrinking and optimization enabled and run [`android analyze`](https://developer.android.com/tools/agents/android-cli/commands/analyze.md.txt) locally to verify your scores.

To fix this, do one of the following:

- **Upgrade AGP** to 8.11.2+, 8.12.3+, 8.13.0+, or 9.0.0+.
- **Update R8** to the latest release from Google Maven, as shown in [For AGP 9.2 and earlier](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt#agp-9-2-earlier).

### Non-R8 optimizers and DEX post-processors

If your build pipeline uses custom build tools or secondary DEX post-processors,
take the following steps to improve your app's optimization:

- Open your app bundle in Android Studio and view it in the [APK Analyzer](https://developer.android.com/studio/debug/apk-analyzer.md.txt).
- Select all of [the `.dex` files](https://developer.android.com/studio/debug/apk-analyzer.md.txt#view_dex_files).
- Pay close attention to the files with the largest size as you toggle the "Deobfuscate names" button (note: this requires you to [load a `mapping.txt` file](https://developer.android.com/studio/debug/apk-analyzer.md.txt#load_proguard_mappings)). If you find some of those files stay large while obfuscated, it's likely they're affected by package-wide keep rules.
- Look either in your `proguard-rules.pro` file, `configuration.txt`, or the equivalent for your optimizer if you're not using R8, and search for keep rules that match the packages that aren't getting obfuscated. For example, if `com.foo.` is a large package in your DEX files, look for keep rules of the format `-keep class com.foo.**` or `-keep class com.foo.bar.**`.
- Keep in mind that library consumer keep rules might not be as straightforward to identify. If you suspect a library consumer rule is impacting optimization, you can inspect the library directly using `android analyze <library>.aar`, or validate it by adding the library to a standalone sample app using a recent version of AGP and inspecting it with the [R8 Configuration Analyzer](https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer.md.txt).