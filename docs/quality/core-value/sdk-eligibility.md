---
title: https://developer.android.com/quality/core-value/sdk-eligibility
url: https://developer.android.com/quality/core-value/sdk-eligibility
source: md.txt
---

> Documentation index: https://developer.android.com/quality/core-value/llms.txt

This page describes the eligibility criteria for using the Inline Install API
for Advertising SDKs. These criteria are subject to change.

In addition to meeting these eligibility criteria, advertising SDKs must accept
the Terms of Service for the API. To accept the Terms of Service, fill out the
[interest form](https://docs.google.com/forms/d/e/1FAIpQLSdq7OVNxAA8NDtMyVWXN5189uwiFi9b_aOJKMeXzOFGTkao1w/viewform). After your application has been reviewed and deemed
eligible for the API, we will provide you with the Terms of Service for you to
accept. After you accept the Terms of Service and meet all eligibility criteria,
we will notify you that you can [integrate the API](https://developer.android.com/distribute/marketing-tools/inline-installs-sdk.md.txt).

> [!NOTE]
> **Note:** Even if your SDK has successfully passed the review process and been allowlisted for the Inline Install API, the Inline Install experience may not be available because of [app eligibility criteria](https://developer.android.com/quality/core-value/app-eligibility.md.txt). In that case, the call redirects to the standard Play Store App deep link page. More information is provided in the technical onboarding.

## SDK eligibility criteria

To qualify for access to this premium growth tool, you must provide a
high-quality and trustworthy user experience, and you must be a developer in
good standing on Google Play. In addition, the app that is to be installed must
be of sufficiently high quality.

The following table describes all of the criteria to be met:

| Criteria | Definition |
|---|---|
| The ad SDK is categorized appropriately in Play SDK Console. | Your SDK must offer display or video ads monetization for app publishers. This corresponds to an SDK category of *Advertising Platform* or *Rewarded Videos* in Play SDK Console. |
| The ad SDK meets active app and user usage install thresholds, according to Google Play's data. | - Your SDK must be used by 100+ apps that have at least 1,000 app installs. - Your SDK must have 100M+ installs across all its client apps. **Note:** Installs are only counted on devices that have been turned on at least once in the last 30 days. |
| The ad SDK promotes a safe, secure, and high-quality user experience. | You must meet the following criteria: - You must register on [Play SDK Console](https://play.google.com/sdk-console/about/), which includes a commitment that your SDK will not cause apps to violate [Play Developer Policies](https://play.google/developer-content-policy/). - You must provide publicly accessible documentation of your SDK's Data Safety Labels and Privacy Policy, and you must provide links to them on your *SDK Details* page in Play SDK Console. - Your SDK must have no outstanding Play Developer Policy violations. - Your SDK must comply with the [Ad UI Requirements](https://developer.android.com/quality/core-value/sdk-eligibility.md.txt#ui-reqs). |
| The ad SDK accepts the API Terms of Service. | You must accept the legally binding Google Play Inline Install (Ad SDK Version) Terms of Service that are shared with you after initial eligibility checks. |

> [!WARNING]
> **Warning:** Ad SDKs must only use the Inline Install API according to the API Terms of Service. Google Play wants to provide users with contextual and seamless journeys. If we see that the Inline Install API is inappropriately used, we may revoke access. It's your responsibility as the SDK provider to ensure that the implementation of your SDK is aligned with the criteria in the table.

## Ad UI requirements

In accordance with the [Play Ads Policy](https://support.google.com/googleplay/android-developer/answer/9857753) and [App Promotion
Policy](https://support.google.com/googleplay/android-developer/answer/9899004), all invocation of the Inline Install experience requires
an explicit user action. The following table lists requirements that must be met
to be eligible to use the Inline Install API. These requirements may be updated
on an ongoing basis to ensure a good user experience.

|---|---|
| Compliance with Play Ads policies | Ads must comply with [Play Ads policies](https://support.google.com/googleplay/android-developer/answer/9857753), including requirements for Deceptive Ads and Disruptive Ads. |
| Explicit user action | Additional requirements for the close button [aligned with the Play Better Ads Experience Policy](https://support.google.com/googleplay/android-developer/answer/9857753#:~:text=of%20common%20violations-,Better,-ad%20experiences) and inspired by the [IAB New Ad Experience Guidelines](https://www.iab.com/wp-content/uploads/2019/04/IABNewAdPortfolio_AdExperience_CBA_Guide.pdf): For all ad experiences or ad units that interrupt normal app use or gameplay (for example, full-screen ads), you must follow these requirements for the size and position of the close button: - A close button must be presented clearly in the top right or top left corner (locale specific) with a minimum clickable area of 50x50 dp. For more information about IAB creative guidelines, see the [IAB New Ad Portfolio](https://iabtechlab.com/standards/iab-new-ad-portfolio-guidelines/). - When a user clicks the close button, they must be returned to their previous task without entering the Play Inline Install experience. |
| Explicit user action | Additional requirements to invoke the Play Inline Install API: - You may not automatically invoke the Play Inline Install experience---you may only invoke the experience in response to the user's click to action. - Exception: Play Ads policy-compliant full-screen rewarded video ads, where the user has opted into the ad experience. - If the ad can be mistaken by a user for a playable ad (for example, a linear video depicting a playable ad experience), a separate click to action is required before invoking the Play Inline Install experience. |