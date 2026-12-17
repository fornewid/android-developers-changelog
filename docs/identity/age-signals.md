---
title: Android Age Signals overview  |  Identity  |  Android Developers
url: https://developer.android.com/identity/age-signals
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Design & Plan](https://developer.android.com/design)
* [Security](https://developer.android.com/security)
* [Identity](https://developer.android.com/identity)
* [Guides](https://developer.android.com/identity/credential-manager)

Send feedback

# Android Age Signals overview Stay organized with collections Save and categorize content based on your preferences.



The Android Age Signals API ([`androidx.credentials.agesignals`](/reference/kotlin/androidx/credentials/agesignals/package-summary)) provides
privacy-safe, device-level age signals to help you make decisions about feature
availability and deliver age-appropriate experiences in your app.

The Android Age Signals API is a signal to help you provide age-appropriate
experiences, not a standalone compliance solution. Use this signal alongside
your own age-assurance mechanisms and other information you have about the
user's age.

## Choose which Age Signals API to use

Google provides two Age Signals APIs:

* **Android Age Signals API**: A device-level age signal API provided through
  Jetpack (`androidx.credentials.agesignals`).
* **Play Age Signals API**: A store-level age signal API provided through
  Google Play.

Use the following table to determine which API to integrate based on how you
distribute your app:

| App distribution channel | API to use |
| --- | --- |
| Only on Google Play | Only [Play Age Signals API](/google/play/age-signals/overview). |
| Only outside Google Play (other app stores or sideloading) | Only Android Age Signals API. |
| Both on and outside Google Play | Both APIs. See [Use with Play Age Signals](/identity/age-signals/use-with-play) for integration patterns. |

## Design the age signals flow

Follow these practices when designing your age-range request flow:

* Call [`getAgeRange`](/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager#getAgeRange(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest)) when the user first attempts to use the relevant app
  or feature.
* Cache the minimum information required in your app. For example, if the API
  returns a signal confirming that the user is eligible for your feature,
  cache only their eligibility rather than their age range.
* If the user is in an age range that isn't eligible for the feature, consider
  a periodic refresh, such as every 6 to 12 months.
* Offer a **Refresh age signal** option on the age-gated feature or in your
  app's settings so users can manually re-request their age signal.

## Understand the API responses

The Android Age Signals API exposes `getAgeRange` (and [`getAgeRangeAsync`](/reference/androidx/credentials/agesignals/AgeSignalManager#getAgeRangeAsync(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest,android.os.CancellationSignal,java.util.concurrent.Executor,androidx.core.os.OutcomeReceiverCompat))
for Java callers) to request a user's age range. When available, the API returns
a [`GetAgeRangeResponse`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse) containing an inclusive [`lowerAgeBound`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#lowerAgeBound()), an
inclusive [`upperAgeBound`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#upperAgeBound()) (or `null` for an open-ended range such as 18
and older), and an [`assuranceTier`](/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse#assuranceTier()).

When the API can't provide an age signal for the user—for example, if the user
is outside a supported jurisdiction—it throws
[`GetAgeRangeUnavailableException`](/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException). For details on all response fields and
exceptions, see [Implement age signals with Android](/identity/age-signals/implement).

## Multi-account behavior and regional availability

The Android Age Signals API evaluates age based on the birthdate of the primary
Google Account on the device.

For information about API behavior in different jurisdictions, see the [Android
Age Signals Help Center](https://support.google.com/android?p=android_age_signal).

## Next steps

* [Implement age signals with Android](/identity/age-signals/implement): Add the Jetpack dependencies,
  request age ranges, and handle responses and exceptions.
* [Use with Play Age Signals](/identity/age-signals/use-with-play): Support both APIs if you distribute your app
  on Google Play and through other channels.
* [Test age signals with Android](/identity/age-signals/test): Verify your decision logic with unit
  tests and test runtime behavior with a placeholder provider.

[Next

Implement age signals with Android

arrow\_forward](/identity/age-signals/implement)







Send feedback