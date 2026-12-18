---
title: https://developer.android.com/identity/age-signals/implement
url: https://developer.android.com/identity/age-signals/implement
source: md.txt
---

> Documentation index: https://developer.android.com/identity/age-signals/llms.txt

This guide explains how to add the Android Age Signals API to your app, request
a user's age range, interpret the response, and handle exceptions.

## Prerequisites

The Android Age Signals API requires Android 7.0 (API level 24) or higher
(`minSdk` 24) and Google Play services version 26.44 or later. It supports
phones, foldables, and tablets.

Add the Android Age Signals Jetpack dependencies to your app module's
`build.gradle` or `build.gradle.kts` file:

### Groovy

```groovy
dependencies {
    implementation "androidx.credentials.agesignals:agesignals:1.0.0-alpha01"
    implementation "androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    implementation("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
}
```

> [!NOTE]
> **Note:** On devices where the service isn't available, calling [`getAgeRange`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager.md.txt#getAgeRange(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest)) throws [`GetAgeRangeUnavailableException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException.md.txt) (or [`GetAgeRangeProviderConfigurationException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeProviderConfigurationException.md.txt) if Google Play services is missing or outdated). To test end-to-end flows before launch, see [Test age signals with Android](https://developer.android.com/identity/age-signals/test.md.txt).

## Create an `AgeSignalManager`

Create an [`AgeSignalManager`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager.md.txt) instance by calling
[`AgeSignalManager.create`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager.md.txt#create(android.content.Context)) with your application `Context`:


```kotlin
val manager = AgeSignalManager.create(applicationContext)
```

<br />

## Request age signals

When calling `getAgeRange`, pass your foreground `Activity` context and launch
the request from a UI-scoped coroutine such as [`rememberCoroutineScope`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/rememberCoroutineScope.composable.md.txt#rememberCoroutineScope(kotlin.Function0)) or
[`LaunchedEffect`](https://developer.android.com/reference/kotlin/androidx/compose/runtime/LaunchedEffect.composable.md.txt#LaunchedEffect(kotlin.Any,kotlin.coroutines.SuspendFunction1)) in Compose, or [`lifecycleScope`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#(androidx.lifecycle.LifecycleOwner).lifecycleScope()) in an `Activity`.

If you call the API from Java, use [`getAgeRangeAsync`](https://developer.android.com/reference/androidx/credentials/agesignals/AgeSignalManager.md.txt#getAgeRangeAsync(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest,android.os.CancellationSignal,java.util.concurrent.Executor,androidx.core.os.OutcomeReceiverCompat)) with an optional
[`CancellationSignal`](https://developer.android.com/reference/android/os/CancellationSignal.md.txt), an [`Executor`](https://developer.android.com/reference/java/util/concurrent/Executor.md.txt), and an
[`OutcomeReceiverCompat`](https://developer.android.com/reference/androidx/core/os/OutcomeReceiverCompat.md.txt) callback.

> [!IMPORTANT]
> **Important:** Your app must be in the foreground when making the request; otherwise, the API throws `GetAgeRangeUnavailableException`.

Don't launch `getAgeRange` from [`viewModelScope`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#(androidx.lifecycle.ViewModel).viewModelScope()). Because `viewModelScope`
outlives the `Activity`, the request keeps running after a configuration change
and holds an `Activity` that has been destroyed. Don't call `getAgeRange` inside
[`repeatOnLifecycle(RESUMED)`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#(androidx.lifecycle.LifecycleOwner).repeatOnLifecycle(androidx.lifecycle.Lifecycle.State,kotlin.coroutines.SuspendFunction1)) or [`onResume`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onResume()) either. If an age signal
provider displays system UI, your `Activity` pauses and resumes, which can
cancel or retrigger the request.

The following example triggers an age-range request from a Compose button:


```kotlin
val activity = checkNotNull(LocalActivity.current)
val coroutineScope = rememberCoroutineScope()

Button(
    onClick = {
        coroutineScope.launch {
            viewModel.resolveAgeRange(activity)
        }
    }
) {
    Text("Continue")
}
```

<br />

The [`ViewModel`](https://developer.android.com/reference/kotlin/androidx/lifecycle/ViewModel.md.txt) calls `getAgeRange` and maps the response or exception
into UI state:


```kotlin
// UiState definition omitted for brevity.
class AgeGateViewModel(
    private val ageSignalManager: AgeSignalManager,
) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Unresolved)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    suspend fun resolveAgeRange(
        activityContext: Context,
        forceRefresh: Boolean = false,
    ) {
        if (_uiState.value is UiState.Loading ||
            (!forceRefresh && _uiState.value is UiState.Verified)
        ) {
            return
        }
        _uiState.value = UiState.Loading
        try {
            val response = ageSignalManager.getAgeRange(
                context = activityContext,
                request = GetAgeRangeRequest(),
            )
            _uiState.value = UiState.Verified(
                lowerAgeBound = response.lowerAgeBound,
                upperAgeBound = response.upperAgeBound,
                assuranceTier = response.assuranceTier,
            )
        } catch (e: CancellationException) {
            _uiState.value = UiState.Unresolved
            throw e
        } catch (e: GetAgeRangeException) {
            _uiState.value = when (e) {
                is GetAgeRangeInterruptedException ->
                    UiState.RetryableError(e.message)
                is GetAgeRangeUnavailableException,
                is GetAgeRangeProviderConfigurationException,
                is GetAgeRangeUnknownException -> UiState.Unavailable
                else -> UiState.Unavailable
            }
        }
    }
}
```

<br />

## Interpret results

A successful [`GetAgeRangeResponse`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt) contains the following fields:

- [`lowerAgeBound`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#lowerAgeBound()): The inclusive lower bound for the user's age.
- [`upperAgeBound`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#upperAgeBound()): The inclusive upper bound for the user's age, or `null` when the range is open-ended (for example, 18 and older).
- [`assuranceTier`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#assuranceTier()): An integer constant defined on `GetAgeRangeResponse` that indicates the assurance level of the age signal:
  - [`ASSURANCE_TIER_A`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_A()): The user provided their age information to the age provider. The age provider might or might not have confirmed this information.
  - [`ASSURANCE_TIER_B`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_B()): The user's age is managed by a parent or guardian.
  - [`ASSURANCE_TIER_UNSPECIFIED`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_UNSPECIFIED()): The assurance tier isn't specified or shared, which can occur due to local regulations.

By default, the API returns four standard age ranges: 0 to 12, 13 to 15, 16 to
17, and 18 and older. Because returned ranges can vary by jurisdiction, compare
`lowerAgeBound` and `upperAgeBound` against your app's thresholds rather than
hardcoding specific ranges. Treat a `null` `upperAgeBound` as open-ended.

Handle unrecognized `assuranceTier` values so your app degrades safely if
additional constants are introduced.

## Handle exceptions

Calling `getAgeRange` can throw any subclass of [`GetAgeRangeException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeException.md.txt).
The following table lists each exception and whether you can retry the request:

| Exception | Transient | Description |
|---|---|---|
| [`GetAgeRangeUnavailableException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException.md.txt) | No | The user's age range is unavailable---for example, the primary Google Account is outside a supported jurisdiction, has no date of birth on file, no Google Account is signed in, the app isn't in the foreground, or the device uses an unsupported form factor such as Wear OS, Android TV, or Android Auto. |
| [`GetAgeRangeInterruptedException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeInterruptedException.md.txt) | Yes | The retrieval flow was interrupted before completion, such as by a temporary service interruption. |
| [`GetAgeRangeProviderConfigurationException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeProviderConfigurationException.md.txt) | No | No active age signal provider is configured or available on the device---for example, a missing Play services provider dependency, outdated Google Play services, or a device without Google Play services. |
| [`GetAgeRangeUnknownException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnknownException.md.txt) | No | An unexpected or unrecognized error occurred while retrieving the age range. |

Because `GetAgeRangeInterruptedException` is transient, you can retry the
request with a bounded backoff strategy. For all other exceptions, fall back to
your own mechanisms for verifying that the user meets age requirements.

## Next steps

- [Use with Play Age Signals](https://developer.android.com/identity/age-signals/use-with-play.md.txt): Support both APIs if you distribute your app on Google Play and through other channels.
- [Test age signals with Android](https://developer.android.com/identity/age-signals/test.md.txt): Write unit tests and on-device integration tests for your age-gating logic.