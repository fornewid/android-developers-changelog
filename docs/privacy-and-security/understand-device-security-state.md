---
title: https://developer.android.com/privacy-and-security/understand-device-security-state
url: https://developer.android.com/privacy-and-security/understand-device-security-state
source: md.txt
---

Your app is only as secure as its underlying OS. To mitigate risk, your app
should gate security-sensitive operations with a real-time assessment of the
device's security posture, determining whether the device, especially its core
system components, is fully updated and protected against vulnerabilities
published in the [Android Security Bulletin](https://source.android.com/docs/security/bulletin). Visibility into the device
security state helps you establish safeguards before your app executes
high-risk operations.

[AndroidX Security State](https://developer.android.com/reference/kotlin/androidx/security/state/package-summary.md.txt) is a Jetpack library that provides unified access
to the security state of an Android-powered device. It combines AOSP APIs and
Android public vulnerability feeds to provide a comprehensive, precise,
and actionable device security status beyond just the
Security Patch Level (SPL).

> [!NOTE]
> **Note:** The Security State library evaluates software patch compliance and update availability. To assess hardware-backed device authenticity, detect device tampering, or verify app licensing, use the [Play Integrity API](https://developer.android.com/google/play/integrity) in conjunction with this library.

## Architectural overview

The following diagram illustrates how the AndroidX Security State library
unifies on-device platform properties, interprocess communication (IPC)
update providers, and public vulnerability feeds into a single,
cohesive set of APIs.

![The AndroidX Security State library unifies on-device platform properties, IPC update providers, and public vulnerability feeds into a set of unified APIs](https://developer.android.com/static/privacy-and-security/images/device-security-state-architecture.png "architectural-overview")

## Security patch states and components

The primary advantage of using the **Security State** library is its ability to
provide the Security Patch Level (SPL) at a granular, component level. Over the
years, Android has introduced more modules to [Google Play system updates
(Project Mainline)](https://source.android.com/docs/core/ota/modular-system) which are updated using Google Play independently
of the standard [system over-the-air (OTA) updates](https://source.android.com/docs/core/ota), providing critical
security fixes on a different cadence.

Similarly, while the security patch level usually mandates the minimum required
[Generic Kernel Image (GKI)](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image) version, kernel updates can actually move
ahead of the system schedule. These
kernel-specific fixes may not be fully captured by the system's primary
SPL string.

To improve transparency, the security state library provides an **effective
patch level** for all three components individually:

- **System ([`COMPONENT_SYSTEM`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#COMPONENT_SYSTEM())):** Represents the standard OS and system security status derived from the standard security patch level field.
- **System Mainline Modules ([`COMPONENT_SYSTEM_MODULES`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#COMPONENT_SYSTEM_MODULES())):** Represents the modular system components' (Google Play system updates) security status, derived from specific module release versions.
- **Kernel ([`COMPONENT_KERNEL`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#COMPONENT_KERNEL())):** Represents the security status of the device kernel, derived directly from the Kernel version string.

Depending on the component, the library provides up to 3 dimensions of patch
level information:

- **Device SPL (DSPL):** The current patch level of individual components running on the device, queried synchronously without network requests. System and Mainline report calendar dates ([`DateBasedSecurityPatchLevel`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.DateBasedSecurityPatchLevel.md.txt)), while the Kernel reports its release version ([`VersionedSecurityPatchLevel`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.VersionedSecurityPatchLevel.md.txt), for example, `5.15.148`).
- **Published SPL (PSPL):** The baseline officially published in the [Android
  Security Bulletin](https://source.android.com/docs/security/bulletin) and Open Source Vulnerabilities (OSV) database reports. Your app can evaluate compliance by comparing dates or version strings provided by Device SPL.
- **Available SPL (ASPL):** Indicates whether a device has pending updates available from update providers, queried asynchronously using IPC. The Android Google Play system update feature provides availability for Mainline modules, and OEM OTA clients provide availability for System updates. Because kernel updates are bundled into the operating system image, kernel update availability is evaluated using `COMPONENT_SYSTEM`.

### Gate security-sensitive features

You can combine information from Device SPL (DSPL), Available SPL (ASPL), and
Published SPL (PSPL) to make contextual determinations for gating
security-sensitive features. For example, you can compare DSPL alongside ASPL to
determine whether a newer security patch is available that the user has not yet
installed, prompting them to update before initiating sensitive operations such
as payments or credential enrollment. You can also use `areCvesPatched()` to
verify whether specific, high-risk vulnerabilities have been remediated on the
device before invoking vulnerable subsystems, such as checking for critical NFC
or Bluetooth vulnerabilities before authorizing proximity-based payments or data
sharing.

### Platform version considerations

Certain security state capabilities depend on underlying platform architecture
and are unavailable on lower versions of Android:

- **Android 11 (API level 30) and higher:** Full support for all components, including bulletin-published kernel LTS versions and update availability (ASPL) queries.
- **Android 10 (API level 29):** Supports system and system module patch levels; however, bulletin-published kernel versions are unavailable because Generic Kernel Image (GKI) tracking and kernel LTS targets in the Android Security Bulletin began in Android 11---on-device kernel version can still be read locally.
- **Android 9 (API level 28) and older:** In addition to Android 10 limitations, modular system components (Project Mainline) did not exist before Android 10. Calling `getDeviceSecurityPatchLevel(COMPONENT_SYSTEM_MODULES)` safely falls back to the baseline Unix epoch date (1970-01-01) when system module SPLs are unavailable.

## Understand update availability and Available SPL (ASPL)

Determining a device's security posture requires knowing whether pending
security updates are available for individual components. Android devices
receive security updates through multiple distinct delivery mechanisms such as
[system over-the-air (OTA) updates](https://source.android.com/docs/core/ota) and [Google Play system updates](https://source.android.com/docs/core/ota/modular-system)
for modular components.

Before your app can retrieve the ASPL for a given component, the
corresponding update provider must publish that information. To coordinate
across these different update sources, client applications use the
[AndroidX Security State](https://developer.android.com/reference/kotlin/androidx/security/state/package-summary.md.txt) library to query security state, while on-device
update clients use the companion [AndroidX Security State Provider](https://developer.android.com/reference/kotlin/androidx/security/state/provider/package-summary.md.txt)
library to [publish their Available Security Patch Level (ASPL)](https://developer.android.com/privacy-and-security/publish-device-security-state.md.txt).

Google provides update information for Mainline modules to all GMS Android
devices, as well as system OTA information for devices using the Google OTA
client (GOTA).

The following diagram illustrates how client applications use the AndroidX
Security State library to query security posture across both Google Play system
updates and system OTA updates:

![Client applications use the AndroidX Security State library to query security posture across both Google Play system updates and system OTA updates](https://developer.android.com/static/privacy-and-security/images/device-security-state.png "security-state")

## Add dependencies

To add a dependency on AndroidX Security State, you must include the [Google
Maven repository](https://maven.google.com/web/index.html#androidx.security:security-state:1.1.0) in your project. Add the dependency to your
app's `build.gradle.kts` or `build.gradle` file:

### Kotlin

```kotlin
// Kotlin DSL (build.gradle.kts)
dependencies {
    implementation("androidx.security:security-state:1.1.0")
}
```

### Groovy

```groovy
// Groovy DSL (build.gradle)
dependencies {
    implementation "androidx.security:security-state:1.1.0"
}
```

### Declared permissions matrix

| Target APIs | Permissions Required in [`AndroidManifest.xml`](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt) | Operational Notes |
|---|---|---|
| [`getDeviceSecurityPatchLevel()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#getDeviceSecurityPatchLevel(kotlin.String)) | **None** | Reads local [native system properties](https://source.android.com/docs/core/architecture/configuration/sysprops-apis) and package metadata synchronously. |
| [`fetchAvailableSecurityPatchLevel()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#fetchAvailableSecurityPatchLevel(kotlin.String,kotlin.Long)) [`queryAllAvailableUpdates()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#queryAllAvailableUpdates(kotlin.Long)) | **None** | Communicates using on-device IPC. The library only queries trusted components on the device (requiring update providers to hold the privileged [`READ_PRIVILEGED_PHONE_STATE`](https://source.android.com/docs/core/permissions/perms-allowlist) permission), so your app can be confident in the authenticity of the information it receives. |
| [`createVulnerabilityReportUrl()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#createVulnerabilityReportUrl(android.net.Uri)) [`loadVulnerabilityReport()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#loadVulnerabilityReport(kotlin.String)) [`getPublishedSecurityPatchLevel()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#getPublishedSecurityPatchLevel(kotlin.String)) [`areCvesPatched()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#areCvesPatched(kotlin.collections.List)) [`isDeviceFullyUpdated()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#isDeviceFullyUpdated()) | [`android.permission.INTERNET`](https://developer.android.com/develop/connectivity/network-ops/connecting.md.txt) | Required to fetch public OSV reports. Once loaded into memory using [`loadVulnerabilityReport()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#loadVulnerabilityReport(kotlin.String)), querying methods execute locally without network access. |

> [!NOTE]
> **Note:** On Android 11 (API level 30) and higher, the library's AAR manifest [automatically merges](https://developer.android.com/build/manage-manifests.md.txt) the required [`<queries>`](https://developer.android.com/guide/topics/manifest/queries-element.md.txt) intent filter declarations (`androidx.security.state.provider.UPDATE_INFO_SERVICE`) into your app's manifest, so no manual [package visibility](https://developer.android.com/training/package-visibility.md.txt) configuration is needed.

## Initialize the library

Initialize [`SecurityPatchState`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt) with an Android [`Context`](https://developer.android.com/reference/android/content/Context.md.txt):

### Kotlin

```kotlin
import androidx.security.state.SecurityPatchState

val securityPatchState = SecurityPatchState(context)
```

### Java

```java
import androidx.security.state.SecurityPatchState;

SecurityPatchState securityPatchState = new SecurityPatchState(context);
```

Initializing with `context` alone provides immediate access to offline device
patch levels without network dependencies. (Update availability queries
communicate asynchronously with on-device providers).

If your app evaluates CVE compliance and already loaded an OSV vulnerability
report into memory, Kotlin callers can pass the JSON string directly to
the constructor in Kotlin:

```kotlin
val securityPatchState = SecurityPatchState(context, vulnerabilityReportJsonString = jsonString)
```

In Java, or when loading reports asynchronously after startup, initialize with
context and call `securityPatchState.loadVulnerabilityReport(jsonString)`.

## Check device patch levels

Query on-device patch levels synchronously:

### Kotlin

```kotlin
val deviceSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
val mainlineSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM_MODULES)
val kernelVersion = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_KERNEL)

// Gatekeeping check: compare against a required baseline patch date
val requiredSpl = SecurityPatchState.DateBasedSecurityPatchLevel.fromString("2026-01-01")
if (deviceSpl < requiredSpl) {
    // Restrict access to sensitive features or guide user to update
}
```

### Java

```java
SecurityPatchState.SecurityPatchLevel deviceSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM);
SecurityPatchState.SecurityPatchLevel mainlineSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM_MODULES);
SecurityPatchState.SecurityPatchLevel kernelVersion = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_KERNEL);

// Gatekeeping check: compare against a required baseline patch date
SecurityPatchState.SecurityPatchLevel requiredSpl = SecurityPatchState.DateBasedSecurityPatchLevel.fromString("2026-01-01");
if (deviceSpl.compareTo(requiredSpl) < 0) {
    // Restrict access to sensitive features or guide user to update
}
```

## Check for pending system updates

Apps can evaluate pending update availability by communicating
asynchronously with trusted on-device update providers,
most commonly Google Play system updates and OEM OTA clients:

- [`fetchAvailableSecurityPatchLevel()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#fetchAvailableSecurityPatchLevel(kotlin.String,kotlin.Long)): Returns effective Available SPL for a specified component (falling back to current Device SPL if no newer update is available) that can be used to compare against Device SPL and Published SPL.
- [`queryAllAvailableUpdates()`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#queryAllAvailableUpdates(kotlin.Long)): Discovers all trusted update providers on the device and returns granular [`UpdateCheckResult`](https://developer.android.com/reference/kotlin/androidx/security/state/UpdateCheckResult.md.txt) along with metadata about the source and freshness of the data.

> [!TIP]
> **Tip:** If an update provider times out or reports no pending updates, `fetchAvailableSecurityPatchLevel()` automatically falls back to returning the on-device patch level (`getDeviceSecurityPatchLevel()`), ensuring your app always receives a valid posture. However, because this fallback hides whether a device is genuinely up to date or whether the provider timed out or has a stale cache, compliance-sensitive apps (such as banking app or [enterprise Device Policy Controller (DPC)](https://developer.android.com/work/dpc/build-dpc.md.txt)) should use `queryAllAvailableUpdates` to inspect `lastCheckTimeMillis` and verify update freshness.

### Example 1: Prompt users for pending updates

Use `fetchAvailableSecurityPatchLevel()` to prompt users when security updates
are available (for example, by launching
[`Settings.ACTION_SYSTEM_UPDATE_SETTINGS`](https://developer.android.com/reference/android/provider/Settings.md.txt#ACTION_SYSTEM_UPDATE_SETTINGS)):

### Kotlin

```kotlin
import androidx.lifecycle.lifecycleScope
import androidx.security.state.SecurityPatchState
import kotlinx.coroutines.launch

// Pattern A: Prompt users for pending updates (with automatic offline fallback)
lifecycleScope.launch {
    val currentSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
    val availableSpl = securityPatchState.fetchAvailableSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
    if (availableSpl > currentSpl) {
        // Prompt the user to install pending updates in system settings
    }
}
```

### Java

In Java, asynchronous methods return a [`ListenableFuture`](https://developer.android.com/develop/background-work/background-tasks/asynchronous/listenablefuture.md.txt) and route
callbacks using [`ContextCompat.getMainExecutor()`](https://developer.android.com/reference/androidx/core/content/ContextCompat.md.txt#getMainExecutor(android.content.Context)):

```java
import androidx.core.content.ContextCompat;
import androidx.security.state.SecurityPatchState;
import androidx.security.state.SecurityPatchState.SecurityPatchLevel;
import com.google.common.util.concurrent.FutureCallback;
import com.google.common.util.concurrent.Futures;
import com.google.common.util.concurrent.ListenableFuture;

// Pattern A: Prompt users for pending updates (with automatic offline fallback)
SecurityPatchLevel currentSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM);
ListenableFuture<SecurityPatchLevel> availableSpl = securityPatchState.fetchAvailableSecurityPatchLevelAsync(
    SecurityPatchState.COMPONENT_SYSTEM,
    SecurityPatchState.UPDATE_INFO_SERVICE_BINDING_TIMEOUT_MS
);

Futures.addCallback(availableSpl, new FutureCallback<SecurityPatchLevel>() {
    @Override
    public void onSuccess(SecurityPatchLevel available) {
        if (available.compareTo(currentSpl) > 0) {
            // Prompt the user to install pending updates in system settings
        }
    }

    @Override
    public void onFailure(Throwable t) {
        // Handle timeout or IPC communication error
    }
}, ContextCompat.getMainExecutor(context));
```

### Example 2: Inspect detailed provider status

Use `queryAllAvailableUpdates()` to inspect individual providers, timestamps,
and [`UpdateInfo`](https://developer.android.com/reference/kotlin/androidx/security/state/UpdateInfo.md.txt) records:

### Kotlin

```kotlin
import androidx.lifecycle.lifecycleScope
import androidx.security.state.SecurityPatchState
import kotlinx.coroutines.launch

// Pattern B: Inspect detailed provider status
lifecycleScope.launch {
    val updateResults = securityPatchState.queryAllAvailableUpdates()
    for (result in updateResults) {
        val provider = result.providerPackageName
        val lastCheck = result.lastCheckTimeMillis
        val updates = result.updates // List<UpdateInfo>
    }
}
```

### Java

```java
import androidx.core.content.ContextCompat;
import androidx.security.state.SecurityPatchState;
import androidx.security.state.UpdateCheckResult;
import androidx.security.state.UpdateInfo;
import com.google.common.util.concurrent.FutureCallback;
import com.google.common.util.concurrent.Futures;
import com.google.common.util.concurrent.ListenableFuture;
import java.util.List;

// Pattern B: Inspect detailed provider status
ListenableFuture<List<UpdateCheckResult>> updateResults = securityPatchState.queryAllAvailableUpdatesAsync(
    SecurityPatchState.UPDATE_INFO_SERVICE_BINDING_TIMEOUT_MS
);

Futures.addCallback(updateResults, new FutureCallback<List<UpdateCheckResult>>() {
    @Override
    public void onSuccess(List<UpdateCheckResult> results) {
        for (UpdateCheckResult result : results) {
            String provider = result.getProviderPackageName();
            long lastCheck = result.getLastCheckTimeMillis();
            List<UpdateInfo> updates = result.getUpdates();
        }
    }

    @Override
    public void onFailure(Throwable t) {
        // Handle error
    }
}, ContextCompat.getMainExecutor(context));
```

> [!NOTE]
> **Note:** `queryAllAvailableUpdates()` connects to all discovered update providers concurrently using [bound services](https://developer.android.com/develop/background-work/services/bound-services.md.txt) to minimize latency, returning a list of [`UpdateCheckResult`](https://developer.android.com/reference/kotlin/androidx/security/state/UpdateCheckResult.md.txt) objects. The services are unbound immediately after the call to free up system resources.

## Verify vulnerability resolution and check CVEs

To evaluate CVE mitigations, check overall update compliance, or inspect
Published Security Patch Levels (PSPL), your app must first obtain and load an
OSV vulnerability report, as detailed in the
[API reference for SecurityPatchState](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt#loadVulnerabilityReport(kotlin.String)).

### Kotlin

```kotlin
// Load vulnerability report
val reportUrl = SecurityPatchState.createVulnerabilityReportUrl()
// ... download JSON string from reportUrl ...
securityPatchState.loadVulnerabilityReport(jsonString)

// Check overall update compliance against published bulletin
val isFullyUpdated = securityPatchState.isDeviceFullyUpdated()

val cves = listOf("CVE-2019-9501", "CVE-2020-3699", "CVE-2024-0016")
val isPatched = securityPatchState.areCvesPatched(cves)

// Get a list of all patched CVEs for a specific component and SPL
val deviceSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
val patchedSystemCVEs = securityPatchState.getPatchedCves(SecurityPatchState.COMPONENT_SYSTEM, deviceSpl)

// Inspect published SPL and kernel LTS target versions from the bulletin
val publishedSystemSpl = securityPatchState.getPublishedSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM)
val kernelLtsTargets = securityPatchState.getPublishedSecurityPatchLevel(SecurityPatchState.COMPONENT_KERNEL)
```

### Java

```java
// Load vulnerability report
Uri reportUrl = SecurityPatchState.createVulnerabilityReportUrl();
// ... download JSON string from reportUrl ...
securityPatchState.loadVulnerabilityReport(jsonString);

// Check overall update compliance against published bulletin
boolean isFullyUpdated = securityPatchState.isDeviceFullyUpdated();

List<String> cves = Arrays.asList("CVE-2019-9501", "CVE-2020-3699", "CVE-2024-0016");
boolean isPatched = securityPatchState.areCvesPatched(cves);

// Get a list of all patched CVEs for a specific component and SPL
SecurityPatchState.SecurityPatchLevel deviceSpl = securityPatchState.getDeviceSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM);
Map<SecurityPatchState.Severity, Set<String>> patchedSystemCVEs =
    securityPatchState.getPatchedCves(SecurityPatchState.COMPONENT_SYSTEM, deviceSpl);

// Inspect published SPL and kernel LTS target versions from the bulletin
List<SecurityPatchState.SecurityPatchLevel> publishedSystemSpl =
    securityPatchState.getPublishedSecurityPatchLevel(SecurityPatchState.COMPONENT_SYSTEM);
List<SecurityPatchState.SecurityPatchLevel> kernelLtsTargets =
    securityPatchState.getPublishedSecurityPatchLevel(SecurityPatchState.COMPONENT_KERNEL);
```

> [!CAUTION]
> **Caution:** The methods `isDeviceFullyUpdated()`, `areCvesPatched()`, `getPatchedCves()`, and `getPublishedSecurityPatchLevel()` require an OSV report to be loaded into memory. If called prior to `loadVulnerabilityReport()`, they throw an `IllegalStateException`.

### Load vulnerability reports

1. **Local Caching \& WorkManager Refresh:** Cache the downloaded JSON in app-private [internal storage](https://developer.android.com/training/data-storage/app-specific.md.txt#internal) and schedule a periodic background task with [`WorkManager`](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started.md.txt) (for example, every 24-48 hours) to refresh it. Although Android Security Bulletins are published monthly, the values `SecurityPatchState` returns are only as current as the loaded report, so a 24-48 hour refresh picks up new bulletins promptly without downloading on every launch. On app launch, load the report from the local cache on a background thread rather than waiting on the network.
2. **Background Threading:** Invoke `loadVulnerabilityReport()` on a background thread ([`Dispatchers.IO`](https://developer.android.com/kotlin/coroutines.md.txt) in Kotlin or an `Executor` in Java) to avoid blocking the main UI thread while parsing CVE records.
3. **Kernel LTS Evaluation:** Calling `getPatchedCves(COMPONENT_KERNEL, ...)` throws an `IllegalArgumentException`, and `areCvesPatched()` does not evaluate kernel CVEs. Instead, evaluate kernel security by comparing the device's kernel version against the [Android Common Kernel LTS targets](https://source.android.com/docs/core/architecture/kernel/android-common) returned by `getPublishedSecurityPatchLevel(COMPONENT_KERNEL)` matching its major and minor branch (e.g. comparing a `5.15.140` kernel against the `5.15.159` target).

## Additional resources

For more information about device security state, see the following resources:

### Documentation

- [Publish device security state](https://developer.android.com/privacy-and-security/publish-device-security-state.md.txt)
- [Android Security Bulletins](https://source.android.com/docs/security/bulletin)
- [Modular system components](https://source.android.com/docs/core/ota/modular-system)
- [Generic Kernel Image (GKI)](https://source.android.com/docs/core/architecture/kernel/generic-kernel-image)
- [Supplemental security patches](https://source.android.com/docs/security/overview/supplemental-security-patches)
- [Play Integrity API](https://developer.android.com/google/play/integrity)
- [Open Source Vulnerabilities (OSV) database](https://osv.dev/)
- [Security State 1.1.0 release notes](https://developer.android.com/jetpack/androidx/releases/security.md.txt#security-state-1.1.0)

### API reference

- [`SecurityPatchState`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.md.txt)
- [`SecurityPatchLevel`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityPatchState.SecurityPatchLevel.md.txt)
- [`UpdateCheckResult`](https://developer.android.com/reference/kotlin/androidx/security/state/UpdateCheckResult.md.txt)
- [`UpdateInfo`](https://developer.android.com/reference/kotlin/androidx/security/state/UpdateInfo.md.txt)
- [`SecurityStateManagerCompat`](https://developer.android.com/reference/kotlin/androidx/security/state/SecurityStateManagerCompat.md.txt)