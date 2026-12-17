---
title: Test age signals with Android  |  Identity  |  Android Developers
url: https://developer.android.com/identity/age-signals/test
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Design & Plan](https://developer.android.com/design)
* [Security](https://developer.android.com/security)
* [Identity](https://developer.android.com/identity)
* [Guides](https://developer.android.com/identity/credential-manager)

Send feedback

# Test age signals with Android Stay organized with collections Save and categorize content based on your preferences.



You can test your Android Age Signals integration in two ways:

* **Unit tests**: Inject a fake [`AgeSignalManager`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager) to verify your
  feature-gating decision logic.
* **On-device integration tests**: Supply a debug-only
  [`AgeSignalProvider`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalProvider) to exercise your full runtime flow on a device or
  emulator without modifying production call sites.

## Test decision logic with unit tests

Inject a fake implementation of `AgeSignalManager` into your [`ViewModel`](/reference/kotlin/androidx/lifecycle/ViewModel) or
repository to verify how your app handles responses and errors.

### Recommended test cases

Cover the following scenarios in your unit test suite:

* **Age ranges and boundaries**: Test each age range your app gates on (for
  example, 0 to 12, 13 to 15, 16 to 17, and 18 and older) and boundary ages
  around every threshold. Verify that `upperAgeBound == null` is handled as an
  open-ended upper limit without crashing.
* **Assurance tiers**: Test [`ASSURANCE_TIER_A`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_A()), [`ASSURANCE_TIER_B`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_B()),
  [`ASSURANCE_TIER_UNSPECIFIED`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_UNSPECIFIED()), and an unrecognized integer value to
  confirm forward-compatible degradation.
* **Exceptions**: Test [`GetAgeRangeUnavailableException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException),
  [`GetAgeRangeProviderConfigurationException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeProviderConfigurationException),
  [`GetAgeRangeInterruptedException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeInterruptedException) (verifying bounded retries),
  [`GetAgeRangeUnknownException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnknownException), and an unexpected runtime exception.

### Implement a fake `AgeSignalManager`

When implementing a fake `AgeSignalManager`, override both [`getAgeRange`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#getAgeRange(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest))
and [`getAgeRangeAsync`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#getAgeRangeAsync(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest,android.os.CancellationSignal,java.util.concurrent.Executor,androidx.core.os.OutcomeReceiverCompat)). The default `getAgeRange` implementation
instantiates [`CancellationSignal`](/reference/kotlin/android/os/CancellationSignal), which throws a not-mocked error in
local JVM unit tests.

The following example shows a fake `AgeSignalManager` for JVM and instrumented
unit tests:

```
import android.content.Context
import android.os.CancellationSignal
import androidx.core.os.OutcomeReceiverCompat
import androidx.credentials.agesignals.AgeSignalManager
import androidx.credentials.agesignals.GetAgeRangeRequest
import androidx.credentials.agesignals.GetAgeRangeResponse
import androidx.credentials.agesignals.exceptions.GetAgeRangeException
import java.util.concurrent.Executor

class FakeAgeSignalManager : AgeSignalManager {
    private var nextResult: Result<GetAgeRangeResponse>? = null

    override fun getAgeRangeAsync(
        context: Context,
        request: GetAgeRangeRequest,
        cancellationSignal: CancellationSignal?,
        executor: Executor,
        callback: OutcomeReceiverCompat<GetAgeRangeResponse, GetAgeRangeException>,
    ) {
        val result = checkNotNull(nextResult) {
            "nextResult must be configured before calling getAgeRange"
        }
        if (cancellationSignal?.isCanceled == true) return
        executor.execute {
            result.fold(
                onSuccess = { callback.onResult(it) },
                onFailure = { error ->
                    if (error is GetAgeRangeException) {
                        callback.onError(error)
                    } else {
                        throw error
                    }
                },
            )
        }
    }

    override suspend fun getAgeRange(
        context: Context,
        request: GetAgeRangeRequest,
    ): GetAgeRangeResponse =
        checkNotNull(nextResult) {
            "nextResult must be configured before calling getAgeRange"
        }.getOrThrow()

    fun setNextAgeRangeResponse(ageRangeResponse: GetAgeRangeResponse) {
        nextResult = Result.success(ageRangeResponse)
    }

    fun setNextAgeRangeException(ageRangeException: Exception) {
        nextResult = Result.failure(ageRangeException)
    }
}

FakeAgeSignalManager.kt
```

Use the fake in a unit test to verify open-ended adult ranges and other cases:

```
@RunWith(AndroidJUnit4::class)
class AgeGateViewModelTest {
    private val fakeAgeSignalManager = FakeAgeSignalManager()
    private val viewModel = AgeGateViewModel(fakeAgeSignalManager)
    private val fakeContext: Context = ApplicationProvider.getApplicationContext()

    @Test
    fun adult_handlesNullUpperBoundWithoutCrash() = runTest {
        // Open-ended 18+ range: upperAgeBound == null
        fakeAgeSignalManager.setNextAgeRangeResponse(
            GetAgeRangeResponse(18, null, GetAgeRangeResponse.ASSURANCE_TIER_A)
        )
        viewModel.resolveAgeRange(fakeContext)
        assertThat(viewModel.uiState.value).isEqualTo(
            UiState.Verified(
                lowerAgeBound = 18,
                upperAgeBound = null,
                assuranceTier = GetAgeRangeResponse.ASSURANCE_TIER_A,
            )
        )
    }
}

AgeGateViewModelTest.kt
```

## Run integration tests with a placeholder `AgeSignalProvider`

Because [`AgeSignalManager.create`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#create(android.content.Context)) discovers providers through your app's
merged `AndroidManifest.xml`, you can supply a custom `AgeSignalProvider` for
on-device QA and instrumentation tests without changing your production call
sites.

### Create a separate library module

Create a small Android library module (for example, `:simulated-provider`) that
depends on `androidx.credentials.agesignals:agesignals`. Isolating the provider
in its own module keeps test-only code and manifest metadata out of production
builds.

### Implement `AgeSignalProvider`

Implement `AgeSignalProvider` with a public constructor that accepts a single
`Context` parameter:

```
class SimulatedAgeSignalProvider(private val context: Context) : AgeSignalProvider {
    override fun isAvailable(): Boolean = true

    override fun onGetAgeRange(
        context: Context,
        request: GetAgeRangeRequest,
        cancellationSignal: CancellationSignal?,
        executor: Executor,
        callback: OutcomeReceiverCompat<GetAgeRangeResponse, GetAgeRangeException>,
    ) {
        executor.execute {
            // Return a GetAgeRangeResponse or pass a GetAgeRangeException to onError().
            callback.onResult(
                GetAgeRangeResponse(
                    lowerAgeBound = 13,
                    upperAgeBound = 15,
                    assuranceTier = GetAgeRangeResponse.ASSURANCE_TIER_B,
                )
            )
        }
    }
}

SimulatedAgeSignalProvider.kt
```

### Register the provider in the manifest

`AgeSignalManager` discovers providers by scanning `<service>` elements for the
`androidx.credentials.agesignals.AGE_SIGNAL_PROVIDER_KEY` metadata key. Create a
minimal placeholder `Service` subclass in `:simulated-provider` to hold the
metadata (it isn't started or bound at runtime):

```
class SimulatedAgeSignalMetadataHolder : Service() {
    override fun onBind(intent: Intent?): IBinder? = null
}

SimulatedAgeSignalProvider.kt
```

Declare that `<service>` in `:simulated-provider/src/main/AndroidManifest.xml`:

```
<service
    android:name="com.example.identity.agesignals.SimulatedAgeSignalMetadataHolder"
    android:enabled="true"
    android:exported="false">
    <meta-data
        android:name="androidx.credentials.agesignals.AGE_SIGNAL_PROVIDER_KEY"
        android:value="com.example.identity.agesignals.SimulatedAgeSignalProvider" />
</service>

AndroidManifest.xml
```

**Important:** Because `AgeSignalManager` instantiates the provider class by name
using reflection, add an [R8 keep rule](/topic/performance/app-optimization/add-keep-rules) for `SimulatedAgeSignalProvider` if
you enable R8 optimizations on debug or QA builds:

```
-keep class com.example.identity.agesignals.SimulatedAgeSignalProvider {
    public <init>(android.content.Context);
}
```

### Swap the provider in `build.gradle.kts`

`AgeSignalManager` allows only one active provider in the merged manifest. If
both the Google Play services provider and your placeholder provider are
present, `getAgeRange` fails with `GetAgeRangeProviderConfigurationException`.

Use a Gradle property to swap the provider dependency for debug builds and
disable `release` variants so the placeholder provider can't be shipped to
production:

```
val simulateAgeSignals =
    providers.gradleProperty("simulateAgeSignals").map { it.toBoolean() }.getOrElse(false)

androidComponents {
    // Prevent accidental release builds when the simulated provider is enabled.
    beforeVariants(selector().withBuildType("release")) { variant ->
        if (simulateAgeSignals) variant.enable = false
    }
}

dependencies {
    implementation("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    if (simulateAgeSignals) {
        implementation(project(":simulated-provider"))
    } else {
        implementation("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
    }
}
```

[Previous

arrow\_back

Use with Play Age Signals](/identity/age-signals/use-with-play)







Send feedback