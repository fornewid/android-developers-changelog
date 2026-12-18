---
title: https://developer.android.com/identity/age-signals/use-with-play
url: https://developer.android.com/identity/age-signals/use-with-play
source: md.txt
---

> Documentation index: https://developer.android.com/identity/age-signals/llms.txt

If you distribute your app on Google Play and through other distribution
channels---such as alternative app stores or sideloading---integrate both the [Play
Age Signals API](https://developer.android.com/google/play/age-signals/overview) and the [Android Age Signals API](https://developer.android.com/identity/age-signals.md.txt).

> [!IMPORTANT]
> **Important:** Don't query both APIs for the same user. For apps installed from Google Play, the Play Age Signals API is authoritative and provides store-specific signals such as significant change approvals and custom age ranges.

If the Play Age Signals API returns a valid response---including
[`AgeSignalsStatus.NOT_SHARED`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsStatus.md.txt#NOT_SHARED())---treat that result as final and don't fall
back to the Android Age Signals API. Use the Android Age Signals API only when
Play reports [`AgeSignalsErrorCode.APP_NOT_OWNED`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#APP_NOT_OWNED()),
[`AgeSignalsErrorCode.PLAY_STORE_NOT_FOUND`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#PLAY_STORE_NOT_FOUND()), or
[`AgeSignalsErrorCode.API_NOT_AVAILABLE`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#API_NOT_AVAILABLE())---or when it returns
[`AgeSignalsErrorCode.PLAY_STORE_VERSION_OUTDATED`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#PLAY_STORE_VERSION_OUTDATED()) for a non-Play install
on Play Store versions earlier than `52.2.25` (see [Option 2](https://developer.android.com/identity/age-signals/use-with-play.md.txt#universal-apk)).

## Choose an integration approach

You can support both APIs using either of the following approaches:

- **Product flavors**: Build separate APKs for each distribution channel, with each variant compiling only its respective Age Signals library. This approach works well if you already maintain store-based flavor dimensions (for example, for different billing integrations).
- **Universal APK**: Bundle both libraries in a single APK, call the Play Age Signals API first at runtime, and fall back to the Android Age Signals API only when Play doesn't own the installation or isn't available. This approach avoids doubling your build variants and CI matrix.

## Option 1: Use product flavors

You can use [product flavors](https://developer.android.com/build/build-variants.md.txt#product-flavors) to compile only the Play Age Signals SDK for
your Play variant and only the Android Age Signals library for your non-Play
variant.

### Configure `build.gradle.kts`

Define a flavor dimension and two flavors in your app module's
`build.gradle.kts` file:

```kotlin
android {
    // Other Android configuration omitted for brevity.
    flavorDimensions += "provider"
    productFlavors {
        create("androidAgeSignals") {
            dimension = "provider"
        }
        create("playAgeSignals") {
            dimension = "provider"
        }
    }
}
```

Assign each library dependency to its matching flavor:

```kotlin
dependencies {
    "androidAgeSignalsImplementation"("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    "androidAgeSignalsImplementation"("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
    "playAgeSignalsImplementation"("com.google.android.play:age-signals:0.0.6")
}
```

### Define a unified interface and per-flavor implementations

Define an SDK-agnostic response type and interface in `src/main` so the rest of
your app doesn't depend directly on either library:


```kotlin
sealed interface UnifiedAgeSignalsResponse {
    data class AgeRange(
        val lowerAgeBound: Int,
        val upperAgeBound: Int?,
    ) : UnifiedAgeSignalsResponse
    data object NotShared : UnifiedAgeSignalsResponse
    data object VerificationRequired : UnifiedAgeSignalsResponse
    data class Error(val cause: Throwable) : UnifiedAgeSignalsResponse
}

interface UnifiedAgeSignals {
    val providerName: String
    suspend fun getAgeSignals(activity: Activity): UnifiedAgeSignalsResponse
}
```

<br />

Implement `UnifiedAgeSignals` and bind it with [Hilt](https://developer.android.com/training/dependency-injection/hilt-android.md.txt) in each flavor's
source set. For example, in `src/androidAgeSignals`:


```kotlin
// AndroidUnifiedAgeSignals.kt
class AndroidUnifiedAgeSignals @Inject constructor(
    @ApplicationContext context: Context,
) : UnifiedAgeSignals {
    private val manager = AgeSignalManager.create(context)
    override val providerName = "Android Age Signals (androidx.credentials.agesignals)"

    override suspend fun getAgeSignals(activity: Activity): UnifiedAgeSignalsResponse {
        return try {
            val response = manager.getAgeRange(
                context = activity,
                request = GetAgeRangeRequest(),
            )
            UnifiedAgeSignalsResponse.AgeRange(
                lowerAgeBound = response.lowerAgeBound,
                upperAgeBound = response.upperAgeBound,
            )
        } catch (e: CancellationException) {
            throw e
        } catch (e: GetAgeRangeException) {
            UnifiedAgeSignalsResponse.Error(e)
        }
    }
}

// AgeSignalsModule.kt
@Module
@InstallIn(SingletonComponent::class)
abstract class AgeSignalsModule {
    @Binds
    @Singleton
    abstract fun bindAgeSignals(impl: AndroidUnifiedAgeSignals): UnifiedAgeSignals
}
```

<br />

Organize your source sets as follows:

```text
app/src/
├── main/java/com/example/agesignals/
│   └── UnifiedAgeSignals.kt        # Shared interface and response model
├── androidAgeSignals/java/com/example/agesignals/
│   ├── AndroidUnifiedAgeSignals.kt # androidx.credentials.agesignals implementation
│   └── AgeSignalsModule.kt         # Binds AndroidUnifiedAgeSignals
└── playAgeSignals/java/com/example/agesignals/
    ├── PlayUnifiedAgeSignals.kt    # com.google.android.play:age-signals implementation
    └── AgeSignalsModule.kt         # Binds PlayUnifiedAgeSignals
```

## Option 2: Build a universal APK

When bundling both APIs in a single APK, follow the flow guidance in [Design the
age signals flow](https://developer.android.com/identity/age-signals#design-flow) to keep the user experience consistent regardless of which
API fulfills the request.

Call the Play Age Signals API first when requesting age signals, and fall back
to the Android Age Signals API only when Play reports that it can't serve the
install:

- **No side effects for installs Play doesn't own** : When Play rejects an install it doesn't own, [`requestAgeSignalsAccess`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/AgeSignalsManager.md.txt#requestAgeSignalsAccess(com.google.android.play.agesignals.AgeSignalsAccessRequest)) returns `APP_NOT_OWNED` before showing consent UI, triggering payload resyncs, or recording in Play Store settings that your app requested the user's age.
- **Authoritative and always current**: Unlike local installer metadata or a process-lifetime cached decision, evaluating per request reflects live Play library ownership and handles users signing in or out mid-session.
- **Broad Play Store version support** : Calling `requestAgeSignalsAccess` directly works on Play Store `52.2.25` and later without an extra round-trip.

> [!CAUTION]
> **Caution:** Don't use [`PackageManager.getInstallSourceInfo`](https://developer.android.com/reference/kotlin/android/content/pm/PackageManager.md.txt#getInstallSourceInfo(kotlin.String)) (such as checking whether `installingPackageName == "com.android.vending"`) as your primary ownership check. Local installer metadata isn't authoritative---it can misclassify OEM preloads updated by Play, device-to-device restores, and Play license-tester sideloads.

Use `PackageManager.getInstallSourceInfo`---or [`getInstallerPackageName`](https://developer.android.com/reference/kotlin/android/content/pm/PackageManager.md.txt#getInstallerPackageName(kotlin.String)) on
Android 10 (API level 29) and lower---only as a last-resort tiebreaker when
`requestAgeSignalsAccess` returns `PLAY_STORE_VERSION_OUTDATED` on Play Store
versions earlier than `52.2.25`.

### Route requests from Play to Android

In your Play implementation (`PlayUnifiedAgeSignals`), call
`requestAgeSignalsAccess` (followed by [`checkAgeSignals`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/AgeSignalsManager.md.txt#checkAgeSignals(com.google.android.play.agesignals.AgeSignalsRequest)) when access is
granted), catch [`AgeSignalsException`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/AgeSignalsException.md.txt) without swallowing coroutine
cancellation, and return `UnifiedAgeSignalsResponse.Error(e)` with the original
exception preserved as `cause`.

Bind a stateless `UniversalAgeSignals` wrapper in Hilt that injects both
implementations using [`dagger.Lazy`](https://dagger.dev/api/latest/dagger/Lazy.html) and delegates to the
Android provider according to the Play error code:

- **Fall back to Android** : Delegate to `AndroidUnifiedAgeSignals` when Play returns `APP_NOT_OWNED`, `PLAY_STORE_NOT_FOUND`, or `API_NOT_AVAILABLE` (for example, on form factors where the Play Age Signals API isn't enabled).
- **Handle outdated Play Store versions** : When Play returns `PLAY_STORE_VERSION_OUTDATED` (Play Store earlier than `52.2.25`), check installer metadata (including [`getUpdateOwnerPackageName`](https://developer.android.com/reference/kotlin/android/content/pm/InstallSourceInfo.md.txt#getUpdateOwnerPackageName()) on Android 14 (API level 34) and higher) only as a tiebreaker---return the Play error for Play-owned installs, and fall back to Android for non-Play installs.
- **Propagate other Play errors** : Return transient errors (such as [`CANNOT_BIND_TO_SERVICE`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#CANNOT_BIND_TO_SERVICE())) and non-retryable errors (such as [`DEVICE_NOT_SUPPORTED`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#DEVICE_NOT_SUPPORTED()) and [`SDK_VERSION_OUTDATED`](https://developer.android.com/google/play/age-signals/reference/kotlin/com/google/android/play/agesignals/model/AgeSignalsErrorCode.md.txt#SDK_VERSION_OUTDATED())) as-is so your caller can handle them according to [Play Age Signals error handling](https://developer.android.com/google/play/age-signals/handle-errors.md.txt) instead of silently misrouting Play-owned installs. Android Age Signals is also unavailable on unsupported form factors such as Wear OS, Android TV, and Android Auto.


```kotlin
import android.app.Activity
import android.content.Context
import android.os.Build
import com.google.android.play.agesignals.AgeSignalsException as PlayAgeSignalsException
import com.google.android.play.agesignals.model.AgeSignalsErrorCode
import dagger.Binds
import dagger.Lazy
import dagger.Module
import dagger.hilt.InstallIn
import dagger.hilt.android.qualifiers.ApplicationContext
import dagger.hilt.components.SingletonComponent
import javax.inject.Inject
import javax.inject.Singleton

class UniversalAgeSignals @Inject constructor(
    private val play: Lazy<PlayUnifiedAgeSignals>,
    private val android: Lazy<AndroidUnifiedAgeSignals>,
    @ApplicationContext private val context: Context,
) : UnifiedAgeSignals {
    override val providerName: String =
        "Universal (Play-first with Android fallback)"

    override suspend fun getAgeSignals(activity: Activity): UnifiedAgeSignalsResponse {
        val playResponse = play.get().getAgeSignals(activity)
        val playError = (playResponse as? UnifiedAgeSignalsResponse.Error)
            ?.cause as? PlayAgeSignalsException
            ?: return playResponse

        return when (playError.errorCode) {
            AgeSignalsErrorCode.APP_NOT_OWNED,
            AgeSignalsErrorCode.PLAY_STORE_NOT_FOUND,
            AgeSignalsErrorCode.API_NOT_AVAILABLE ->
                android.get().getAgeSignals(activity)

            AgeSignalsErrorCode.PLAY_STORE_VERSION_OUTDATED ->
                if (isInstalledOrUpdatedByPlay(context)) {
                    playResponse
                } else {
                    android.get().getAgeSignals(activity)
                }

            else -> playResponse
        }
    }
}

@Suppress("DEPRECATION")
private fun isInstalledOrUpdatedByPlay(context: Context): Boolean {
    val pm = context.packageManager
    val packageName = context.packageName
    return runCatching {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            val info = pm.getInstallSourceInfo(packageName)
            val updateOwner =
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
                    info.updateOwnerPackageName
                } else {
                    null
                }
            if (updateOwner != null && updateOwner != "com.android.vending") {
                false
            } else {
                info.installingPackageName == "com.android.vending" ||
                    updateOwner == "com.android.vending"
            }
        } else {
            pm.getInstallerPackageName(packageName) == "com.android.vending"
        }
    }.getOrDefault(false)
}

@Module
@InstallIn(SingletonComponent::class)
abstract class AgeSignalsModule {
    @Binds
    @Singleton
    abstract fun bindAgeSignals(impl: UniversalAgeSignals): UnifiedAgeSignals
}
```

<br />

Injecting both implementations with `dagger.Lazy` defers instantiating either
SDK manager until the first `getAgeSignals` call, so injecting
`UniversalAgeSignals` performs no Play Store IPC at startup and avoids
initializing the Android provider on Play-owned installs.

> [!NOTE]
> **Note:** Play can also return `APP_NOT_OWNED` for Play-installed apps when no Google Account is signed in. Fall back to the Android Age Signals API (which also throws [`GetAgeRangeUnavailableException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException.md.txt) while signed out) rather than prompting the user to reinstall from Google Play; once the user signs in, Play-installed apps return to Play on the next request.

## Next steps

- [Test age signals with Android](https://developer.android.com/identity/age-signals/test.md.txt): Verify both your unit-level gating logic and on-device integration behavior.
- [Play Age Signals overview](https://developer.android.com/google/play/age-signals/overview.md.txt): Review Play-specific features such as significant change notifications and revoked approvals.