---
title: Implement age signals with Android  |  Identity  |  Android Developers
url: https://developer.android.com/identity/age-signals/implement
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Design & Plan](https://developer.android.com/design)
* [Security](https://developer.android.com/security)
* [Identity](https://developer.android.com/identity)
* [Guides](https://developer.android.com/identity/credential-manager)

Send feedback

# Implement age signals with Android Stay organized with collections Save and categorize content based on your preferences.



This guide explains how to add the Android Age Signals API to your app, request
a user's age range, interpret the response, and handle exceptions.

## Prerequisites

The Android Age Signals API requires Android 7.0 (API level 24) or higher
(`minSdk` 24) and Google Play services version 26.44 or later. It supports
phones, foldables, and tablets.

Add the Android Age Signals Jetpack dependencies to your app module's
`build.gradle` or `build.gradle.kts` file:

### Groovy

```
dependencies {
    implementation "androidx.credentials.agesignals:agesignals:1.0.0-alpha01"
    implementation "androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01"
}
```

### Kotlin

```
dependencies {
    implementation("androidx.credentials.agesignals:agesignals:1.0.0-alpha01")
    implementation("androidx.credentials.agesignals:agesignals-provider-play-services:1.0.0-alpha01")
}
```

**Note:** On devices where the service isn't available, calling [`getAgeRange`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#getAgeRange(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest))
throws [`GetAgeRangeUnavailableException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException) (or
[`GetAgeRangeProviderConfigurationException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeProviderConfigurationException) if Google Play services is
missing or outdated). To test end-to-end flows before launch, see
[Test age signals with Android](/identity/age-signals/test).

## Create an `AgeSignalManager`

Create an [`AgeSignalManager`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager) instance by calling
[`AgeSignalManager.create`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#create(android.content.Context)) with your application `Context`:

```
val manager = AgeSignalManager.create(applicationContext)

AgeSignalsImplement.kt
```

## Request age signals

When calling `getAgeRange`, pass your foreground `Activity` context and launch
the request from a UI-scoped coroutine such as [`rememberCoroutineScope`](/reference/kotlin/androidx/compose/runtime/rememberCoroutineScope.composable#rememberCoroutineScope(kotlin.Function0)) or
[`LaunchedEffect`](/reference/kotlin/androidx/compose/runtime/LaunchedEffect.composable#LaunchedEffect(kotlin.Any,kotlin.coroutines.SuspendFunction1)) in Compose, or [`lifecycleScope`](/reference/kotlin/androidx/lifecycle/package-summary#(androidx.lifecycle.LifecycleOwner).lifecycleScope()) in an `Activity`.

If you call the API from Java, use [`getAgeRangeAsync`](/reference/androidx/credentials/agesignals/AgeSignalManager#getAgeRangeAsync(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest,android.os.CancellationSignal,java.util.concurrent.Executor,androidx.core.os.OutcomeReceiverCompat)) with an optional
[`CancellationSignal`](/reference/android/os/CancellationSignal), an [`Executor`](/reference/java/util/concurrent/Executor), and an
[`OutcomeReceiverCompat`](/reference/androidx/core/os/OutcomeReceiverCompat) callback.

**Important:** Your app must be in the foreground when making the request;
otherwise, the API throws `GetAgeRangeUnavailableException`.

Don't launch `getAgeRange` from [`viewModelScope`](/reference/kotlin/androidx/lifecycle/package-summary#(androidx.lifecycle.ViewModel).viewModelScope()). Because `viewModelScope`
outlives the `Activity`, the request keeps running after a configuration change
and holds an `Activity` that has been destroyed. Don't call `getAgeRange` inside
[`repeatOnLifecycle(RESUMED)`](/reference/kotlin/androidx/lifecycle/package-summary#(androidx.lifecycle.LifecycleOwner).repeatOnLifecycle(androidx.lifecycle.Lifecycle.State,kotlin.coroutines.SuspendFunction1)) or [`onResume`](/reference/kotlin/android/app/Activity#onResume()) either. If an age signal
provider displays system UI, your `Activity` pauses and resumes, which can
cancel or retrigger the request.

The following example triggers an age-range request from a Compose button:

```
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

AgeSignalsImplement.kt
```

The [`ViewModel`](/reference/kotlin/androidx/lifecycle/ViewModel) calls `getAgeRange` and maps the response or exception
into UI state:

```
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

AgeSignalsImplement.kt
```

## Interpret results

A successful [`GetAgeRangeResponse`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse) contains the following fields:

* [`lowerAgeBound`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#lowerAgeBound()): The inclusive lower bound for the user's age.
* [`upperAgeBound`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#upperAgeBound()): The inclusive upper bound for the user's age, or
  `null` when the range is open-ended (for example, 18 and older).
* [`assuranceTier`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#assuranceTier()): An integer constant defined on `GetAgeRangeResponse`
  that indicates the assurance level of the age signal:
  + [`ASSURANCE_TIER_A`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_A()): The user provided their age information to the
    age provider. The age provider might or might not have confirmed this
    information.
  + [`ASSURANCE_TIER_B`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_B()): The user's age is managed by a parent or
    guardian.
  + [`ASSURANCE_TIER_UNSPECIFIED`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#ASSURANCE_TIER_UNSPECIFIED()): The assurance tier isn't specified
    or shared, which can occur due to local regulations.

By default, the API returns four standard age ranges: 0 to 12, 13 to 15, 16 to
17, and 18 and older. Because returned ranges can vary by jurisdiction, compare
`lowerAgeBound` and `upperAgeBound` against your app's thresholds rather than
hardcoding specific ranges. Treat a `null` `upperAgeBound` as open-ended.

Handle unrecognized `assuranceTier` values so your app degrades safely if
additional constants are introduced.

## Handle exceptions

Calling `getAgeRange` can throw any subclass of [`GetAgeRangeException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeException).
The following table lists each exception and whether you can retry the request:

| Exception | Transient | Description |
| --- | --- | --- |
| [`GetAgeRangeUnavailableException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException) | No | The user's age range is unavailable—for example, the primary Google Account is outside a supported jurisdiction, has no date of birth on file, no Google Account is signed in, the app isn't in the foreground, or the device uses an unsupported form factor such as Wear OS, Android TV, or Android Auto. |
| [`GetAgeRangeInterruptedException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeInterruptedException) | Yes | The retrieval flow was interrupted before completion, such as by a temporary service interruption. |
| [`GetAgeRangeProviderConfigurationException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeProviderConfigurationException) | No | No active age signal provider is configured or available on the device—for example, a missing Play services provider dependency, outdated Google Play services, or a device without Google Play services. |
| [`GetAgeRangeUnknownException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnknownException) | No | An unexpected or unrecognized error occurred while retrieving the age range. |

Because `GetAgeRangeInterruptedException` is transient, you can retry the
request with a bounded backoff strategy. For all other exceptions, fall back to
your own mechanisms for verifying that the user meets age requirements.

## Next steps

* [Use with Play Age Signals](/identity/age-signals/use-with-play): Support both APIs if you distribute your app
  on Google Play and through other channels.
* [Test age signals with Android](/identity/age-signals/test): Write unit tests and on-device
  integration tests for your age-gating logic.

[Previous

arrow\_back

Overview](/identity/age-signals)

[Next

Use with Play Age Signals

arrow\_forward](/identity/age-signals/use-with-play)







Send feedback