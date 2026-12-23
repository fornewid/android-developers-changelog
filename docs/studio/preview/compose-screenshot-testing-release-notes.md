---
title: https://developer.android.com/studio/preview/compose-screenshot-testing-release-notes
url: https://developer.android.com/studio/preview/compose-screenshot-testing-release-notes
source: md.txt
---

> Documentation index: https://developer.android.com/studio/preview/llms.txt

> [!WARNING]
> **Experimental:** Compose Preview Screenshot Testing is still in development. Its features and APIs are subject to change substantially during the alpha phase. Report any feedback and issues through the [issue tracker](https://issuetracker.google.com/issues/new?component=192708&template=840533).

### 0.0.1-alpha18

This release aligns default preview rendering with Android Studio, adds
stricter `@Preview` validation, expands TV and right-to-left (RTL) support,
and includes performance and stability fixes:

- **Default preview device, theme, and transparency** : Compose previews without a `device` parameter now render on the Android Studio default preview device (`pixel_5`, 392x850 dp at 440 dpi) instead of `medium_phone` (411x914 dp at 420 dpi) and preserve the base default theme (`Theme.Material3.DayNight.NoActionBar` or its Material fallback). Previews rendered without decorations and without `showBackground = true` also keep undrawn areas transparent instead of filling them with opaque `#FAFAFA`. Existing reference images for device-less previews or previews that don't fill their canvas might change.
- **Stricter `@Preview` parameter validation** : The renderer validates `@Preview` parameters before rendering, rejecting unknown `device` catalog IDs, names, or parents with closest-match suggestions instead of falling back to the default phone. Validation also checks `device` syntax, `apiLevel`, `locale`, `backgroundColor`, `fontScale`, `uiMode`, and `wallpaper`, and formats failures as structured validation errors.
- **TV, `uiMode`, RTL, and API-level rendering** : TV previews now default to night mode unless `uiMode` specifies night bits, and a night-only `uiMode` preserves the device UI mode type (such as TV, Wear OS, Cars, desktop, or XR) instead of resetting to `NORMAL`. The renderer also reads `android:supportsRtl` from `AndroidManifest.xml` to support RTL layouts in RTL locales (for example, `ar` and `he`), and resolves the Layoutlib API level from bundled `build.prop` instead of hardcoding API level 33.
- **Discovery, diagnostics, and stability** : Preview discovery now recognizes Kotlin Multiplatform `@Preview` and `@PreviewParameter` annotations (`org.jetbrains.compose.ui.tooling.preview`). This release also prevents case-only filename collisions on macOS and Windows, preserves root error details when exception messages are blank, adds hints for unsupported Android system services, avoids macOS rendering deadlocks, fixes resource precedence and unresolved external resource IDs, and improves PNG encoding and rendering speed.

This release also includes the following bug fixes:

| Issue | Description |
|---|---|
| [issue #586088080](https://issuetracker.google.com/issues/586088080) | Preserved the method name in output image filenames when `@Preview(name = ...)` contains a dot (`.`), preventing silent overwrites between methods in the same class. When a reference image is missing, the engine detects the legacy filename and suggests renaming or re-recording it. |
| [issue #574322345](https://issuetracker.google.com/issues/574322345) | Disposed completed `RenderTask` instances and cleared render-thread event loop state between previews, preventing native memory from growing across a module's screenshot test run. |

### 0.0.1-alpha17

This release stops publishing the legacy standalone Gradle plugin, runs
Layoutlib callbacks before capturing screenshots, and adds diagnostic,
performance, and bug fixes:

- **Standalone Gradle plugin discontinued** : Starting with `0.0.1-alpha17`, `com.android.compose.screenshot` is no longer published. Only `screenshot-validation-junit-engine`, `screenshot-validation-api`, and `compose-preview-renderer` are published. To continue configuring and running screenshot tests, migrate to Android Gradle Plugin (AGP) test suites. For migration steps, see [Screenshot testing with test suites](https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites.md.txt).
- **Layoutlib callback execution** : The renderer executes Layoutlib callbacks before capturing screenshots to match Android Studio's static Compose Preview behavior. `LaunchedEffect`, focus requests, animations, and popups run before capture, and callback state is cleared between previews. Reference images might change, and exceptions from `LaunchedEffect` fail the affected screenshot.
- **Improved failure diagnostics** : Image comparison failure messages append the difference percentage to the first summary line using `Locale.US` formatting, reporting non-zero values below 0.01% as `<0.01%`. Rendering failure messages also include summaries and hints for known Compose preview issues, such as missing `CompositionLocal` values or `ViewModel` instantiation, and preview creation failures are reported per screenshot instead of aborting the render call.
- **Default renderer configuration** : The standalone renderer initializes its base configuration with a Material 3 DayNight theme when available, falling back to `@android:style/Theme.Material.Light.NoActionBar`, along with green wallpaper for dynamic color extraction and default system UI settings.

This release also includes the following fixes and improvements:

| Issue | Description |
|---|---|
| [issue #562777844](https://issuetracker.google.com/issues/562777844) | Added support for `PreviewParameterProvider.getDisplayName` in reference image filenames, test IDs, and test display names. Duplicate names include the index suffix, and blank or omitted names fall back to the numeric index. Regenerate or rename existing reference images for providers that return custom names. |
| [issue #567993824](https://issuetracker.google.com/issues/567993824) | Reduced repeated `R` class resolution work per render task and stopped mapping framework `R` classes into `RES_AUTO` compiled IDs, improving multi-module rendering speed and preventing name collisions with framework resources. |
| [issue #533463984](https://issuetracker.google.com/issues/533463984) | Prevented a `NullPointerException` when reading unreadable reference or preview images during updates, and detected unfetched Git LFS pointer files during both updates and validation with instructions to install Git LFS and run `git lfs pull`. |

### 0.0.1-alpha16

This release introduces support for AGP test suites, HTML test report
improvements, and bug fixes:

- **Test suites integration** : Added support for running Compose preview screenshot tests with [Android Gradle Plugin (AGP) test suites](https://developer.android.com/reference/tools/gradle-api/9.5/com/android/build/api/dsl/AgpTestSuite.md.txt). To learn how to configure and run screenshot test suites, see [Screenshot testing with test suites](https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites.md.txt).
- **HTML test report enhancements**: Added a header metadata card showing test case details (name, method, preview, variant, suite, and status badge) and an error summary box categorizing failures (such as missing reference images or dimension mismatches) with quick copy-to-clipboard functionality.
- **Dynamic visual diffs**: Visual diffs now use a continuous gradient from subtle highlights for minor pixel shifts to high-contrast emphasis for major differences, preventing nested component changes from being obscured.

This release also includes the following bug fixes:

| Issue | Description |
|---|---|
| [issue #513276596](https://issuetracker.google.com/issues/513276596) | Help ensure that Layoutlib rendering errors fail screenshot tests immediately instead of failing silently or creating blank reference images. |

### 0.0.1-alpha15

This release includes the following bug fixes:

| Issue | Description |
|---|---|
| [issue #500417360](https://issuetracker.google.com/issues/500417360) | Fixed an initialization crash (`NoClassDefFoundError`) when running previews with Kotlin 2.1+ due to a missing `kotlin-stdlib` dependency in the `Layoutlib` framework's isolated class loader. |
| [issue #384188032](https://issuetracker.google.com/issues/384188032) | Fixed a rendering crash when inflating a `ViewHolder` object inside a Composable `AndroidView` factory. |
| [issue #351302272](https://issuetracker.google.com/issues/351302272) | Resolved drawable resource loading failures inside previews where resources reside in sibling or dependent project modules. |
| [issue #482664893](https://issuetracker.google.com/issues/482664893) | Ensured that validation tasks fail appropriately when screenshot tests throw exceptions, rather than incorrectly succeeding with a stale screenshot. |
| [issue #497675618](https://issuetracker.google.com/issues/497675618) | Supported instrumentation of composable classes by JVM coverage agents (such as JaCoCo). |
| [issue #498545960](https://issuetracker.google.com/issues/498545960) | Stripped internal filenames (for example, `ImageVerifier.kt`) from JUnit console error stack traces to clarify debugging output. |
| [issue #385613865](https://issuetracker.google.com/issues/385613865) | Removed absolute path usage for images in the test results XML file, replacing them with relative paths. |
| [issue #513276596](https://issuetracker.google.com/issues/513276596) | Ensured rendering failures correctly fail the screenshot test tasks rather than passing silently with a blank screenshot. |
| [issue #340639802](https://issuetracker.google.com/issues/340639802) | Resolved preview method resolution conflicts where tests were incorrectly matched to matching fully-qualified method names in the main sourceset. |

### 0.0.1-alpha14

This release includes the following bug fixes and performance improvements:

| Issue | Description |
|---|---|
| [issue #469819154](https://issuetracker.google.com/issues/469819154) | Fixed memory leaks in the Compose renderer. |
| [issue #470058578](https://issuetracker.google.com/issues/470058578) | Fixed UI freezes and memory errors when updating reference images. |
| [issue #422412664](https://issuetracker.google.com/issues/422412664) | Fixed "command line exceeds operating system limits" errors on Windows and GitHub Actions. |
| [issue #437223807](https://issuetracker.google.com/issues/437223807) | Fixed resource and asset resolution issues in multi-module projects. |
| [issue #464899800](https://issuetracker.google.com/issues/464899800) | Fixed a Gradle plugin conflict caused by a naming collision in `version.properties`. |
| [issue #482433854](https://issuetracker.google.com/issues/482433854) | Fixed initialization errors for composables using `kotlin-reflect` or serialization. |

### 0.0.1-alpha13

This release introduces:

- Compatibility with JDK 17 or higher.
- Bug fixes and improved integration with Android Studio.

### 0.0.1-alpha12

This release introduces:

- Compatibility with Android Gradle Plugin (AGP) 9.0.
- Support for running screenshot tests on JDK 24 and higher.
- Support to configure maximum heap size.
- Fixed rendering failures and improved test stability.
- Enhanced the reporting to include percentage difference and other metadata related to new and reference images.

### 0.0.1-alpha11

This release introduces:

- Compatibility with Android Gradle Plugin (AGP) 8.13.
- Added support for parsing XML drawables with decimal values regardless of the host machine's locale.
- For a host machine using JDK 24 or higher, compatible JDK (11-23) will be picked up, provided one is installed.

### 0.0.1-alpha10

This release introduces:

- From this version, you must mark all of your preview functions with the
  `@PreviewTest` annotation. Previews without the annotation won't be executed.

- Reference image directory is changed from
  `{module}/src/{variant}/screenshotTest/reference` to
  `{module}/src/screenshotTest{Variant}/reference`. This is to make sure those
  generated reference images won't be part of the production code, and to be
  aligned with the [directory structure](https://developer.android.com/studio/test/advanced-test-setup.md.txt#create-instrumented-test-for-build-variant) of other test types.

- The `{variant}PreviewScreenshotRender` task is removed. Image rendering is
  migrated into JUnit Test Engine.

- The `update{Variant}ScreenshotTest` task will compare new rendering images to
  reference images before updating. It will only update images that have
  differences greater than a specified threshold. The `--updateFilter`
  command-line flag was removed.

### 0.0.1-alpha06

This release introduces:

Image Difference Threshold: This new global threshold setting lets you gain
finer control over screenshot comparisons. To configure, update your
module's build.gradle.kts:

```kotlin
    testOptions {
        screenshotTests {
            imageDifferenceThreshold = 0.0001f // 0.01%
        }
    }
```

This threshold will be applied to all screenshot tests defined in the module.

- Bug Fixes: Some Compose Renderer bugs and added support for empty compose.
- Performance Enhancements: Image diffing algorithm was updated to be faster.