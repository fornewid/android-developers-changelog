---
title: https://developer.android.com/quality/core-value/app-eligibility
url: https://developer.android.com/quality/core-value/app-eligibility
source: md.txt
---

> Documentation index: https://developer.android.com/quality/core-value/llms.txt

This page describes the eligibility criteria for apps to use the Inline Install
API. In addition to meeting the criteria, developers must [integrate the
API](https://developer.android.com/distribute/marketing-tools/inline-installs) and accept the [Terms of
Service in Play Console](https://play.google/inline-installs/terms-of-service/).
These criteria and terms may be updated from time to time.

## Inline Install API eligibility criteria

To qualify for access to this premium growth tool, you must provide a
high-quality and trustworthy user experience, and you must be a developer in
good standing on Google Play. In addition, the app that is to be installed must
also be of sufficiently high quality.

The following table describes all of the criteria to be met:

| Criteria | Definition |
|---|---|
| Both caller-app and app that is to be installed are high-quality apps. | Google Play cares about app quality and uses various signals to evaluate users' experience of your app. Apps are only eligible for the Inline Install API if they meet a minimum quality bar. You can read more about how we evaluate the following: 1. [Play's definition of quality](https://developer.android.com/quality) 2. Requirements for [core value engagement metrics](https://developer.android.com/quality/core-value/user-metrics.md.txt) 3. [Technical quality](https://developer.android.com/google/play/vitals.md.txt) requirements, including more detail on [ANRs](https://developer.android.com/google/play/vitals/anr.md.txt) and [crashes](https://developer.android.com/google/play/vitals/crash.md.txt) You can also see [Android vitals overview](https://play.google.com/console/u/0/developers/app/vitals/metrics/overview) to learn how Play is evaluating your app's quality and which quality recommendations to prioritize next. |
| Caller-app meets eligibility criteria for premium growth tools. | All app categories are eligible for the Inline Install API, as long as other premium growth tool criteria are met. See [Google Play Premium growth tools](https://google.play/business/guides/premium-growth-tools) to learn more about these eligibility criteria. |
| Caller-app ensures appropriate use of the Inline Install API. | Google Play wants to provide users with contextual and seamless journeys. If we see that the Inline Install API is inappropriately used, we may revoke use. |
| Caller-app complies with the Ad UI requirements. | Your app must comply with the [Ad UI requirements](https://developer.android.com/quality/core-value/app-eligibility.md.txt#ui-reqs). |

## Ad UI requirements

In accordance with the [Play Ads Policy](https://support.google.com/googleplay/android-developer/answer/9857753) and [App Promotion
Policy](https://support.google.com/googleplay/android-developer/answer/9899004), every invocation of the Inline Install experience
requires an informed user action. The following table lists requirements that
must be met to be eligible to use the Inline Install API. These requirements may
be updated on an ongoing basis to ensure a good user experience.

| Criteria | Definition |
|---|---|
| Compliance with Play Ads policies | Ads must comply with [Play Ads policies](https://support.google.com/googleplay/android-developer/answer/9857753), including their requirements for Deceptive Ads and Disruptive Ads. |
| Informed user action | Additional requirements for the size and position of the close button, aligned with the [Play Better Ads Experience Policy](https://support.google.com/googleplay/android-developer/answer/9857753#better-ads) and inspired by the [IAB New Ad Experience Guidelines (PDF)](https://www.iab.com/wp-content/uploads/2019/04/IABNewAdPortfolio_AdExperience_CBA_Guide.pdf). For all ad experiences or ad units that fully or partially obstruct the app content (for example, full-screen ads), you must follow these requirements for the size and position of the close button: - A close button must be presented clearly in the top right or left corner (locale-specific) with a minimum clickable area of 50x50 dp. For more information about IAB creative guidelines, see the [IAB New Ad Portfolio](https://iabtechlab.com/standards/iab-new-ad-portfolio-guidelines/). - When a user clicks the close button, they must be returned to their previous task without entering the Play Inline Install experience. |
| Informed user action | Additional requirements to invoke the Play Inline Install API: - You must not automatically invoke the Play Inline Install experience---you can only invoke the experience in response to the user's tap on a call to action. - Exception: Play Ads policy-compliant full-screen rewarded video ads, where the user has opted into the ad experience. - If the ad can be mistaken by a user for a playable ad (for example, a linear video depicting a playable ad experience), a separate click to action is required before invoking the Play Inline Install experience. |