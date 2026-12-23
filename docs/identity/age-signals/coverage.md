---
title: https://developer.android.com/identity/age-signals/coverage
url: https://developer.android.com/identity/age-signals/coverage
source: md.txt
---

> Documentation index: https://developer.android.com/identity/age-signals/llms.txt

The Android Age Signals API returns age ranges only for users whose primary
Google Account is in a supported country or region. For users outside supported
regions, [`getAgeRange`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/AgeSignalManager.md.txt#getAgeRange(android.content.Context,androidx.credentials.agesignals.GetAgeRangeRequest)) throws [`GetAgeRangeUnavailableException`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/exceptions/GetAgeRangeUnavailableException.md.txt).

> [!NOTE]
> **Note:** This page covers the Android Age Signals API (`androidx.credentials.agesignals`). If you distribute your app on Google Play, see [Regional age-related protections on Play](https://developer.android.com/distribute/age-appropriate-experiences/regional-protections.md.txt) for Play Age Signals API coverage.

## Supported countries and regions

The following table lists the countries and regions supported by the Android Age
Signals API, availability, and region-specific API behavior:

| Country or region | Availability | API behavior and notes |
|---|---|---|
| Brazil | Starting January 2027 | Returns standard age ranges (0 to 12, 13 to 15, 16 to 17, and 18 and older). Supports [`ASSURANCE_TIER_A`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_A()) and [`ASSURANCE_TIER_B`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_B()). Age range sharing is automatic for an eligible primary Google Account; no system consent prompt is shown. |
| United States (California) | Starting January 2027 | Returns standard age ranges (0 to 12, 13 to 15, 16 to 17, and 18 and older). Supports [`ASSURANCE_TIER_A`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_A()) and [`ASSURANCE_TIER_B`](https://developer.android.com/reference/kotlin/androidx/credentials/agesignals/GetAgeRangeResponse.md.txt#ASSURANCE_TIER_B()). Age range sharing is automatic for an eligible primary Google Account; no system consent prompt is shown. |

## Unsupported regions and form factors

When a user is outside the supported countries and regions listed in the
preceding table, or is on an unsupported form factor, calling `getAgeRange`
throws `GetAgeRangeUnavailableException`.