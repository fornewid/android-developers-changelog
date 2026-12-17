---
title: https://developer.android.com/security/fraud-prevention/verified-financial-calls
url: https://developer.android.com/security/fraud-prevention/verified-financial-calls
source: md.txt
---

> Documentation index: https://developer.android.com/security/fraud-prevention/verified-financial-calls/llms.txt

The verified financial calls feature helps financial institutions protect their
customers on Android from caller ID spoofing scams. Scammers often fake official
bank phone numbers, such as the customer service number on the back of a payment
card, to impersonate bank employees and trick customers into transferring funds
through Authorized Push Payment (APP) fraud.

Working with Google Play services, Android verifies incoming calls claiming to
come from your institution and automatically ends calls confirmed to be spoofed.
Because verification is mediated by the platform, your app protects users
without requesting broad call-log permissions.

> [!NOTE]
> **Note:** This documentation is for financial institutions and Android app developers. If you're looking for information about managing call protection settings on your own device, see [Protect yourself from likely scam calls](https://support.google.com/android/answer/17080867) in the Android Help Center.

This documentation covers the following areas:

- **[Plan your call spoofing protection](https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan.md.txt)** : Decide whether to adopt the Android Do Not Originate (DNO) list, the Fraud Protect API, or both, and plan your migration from `READ_CALL_LOG` ahead of the March 2027 Google Play Policy change.
- **[Submit and manage inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt)**: Register numbers that never place outbound calls on the Android DNO list so Android ends incoming calls spoofing those numbers automatically.
- **[Verify outbound calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls.md.txt)** : Integrate the `com.google.android.gms:play-services-fraudprotect` library so your app can validate incoming calls from outbound numbers in real time.
- **[Troubleshoot call verification issues](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt)**: Resolve common verification timeouts, service binding errors, and call-handling edge cases.

## Prerequisites

Before you start, confirm that you meet the following requirements:

- You represent a bank or financial institution with phone numbers you want to protect on Android.
- For outbound call verification, you maintain an Android banking app targeting users on devices that run Android 11 (API level 30) and higher with Google Play services.
- You have expressed interest in enrolling by submitting the [Verified financial calls interest form](https://forms.gle/TmzgWxQu9KCVJtEq7).

## Additional resources

- [Secure the environment](https://developer.android.com/security/fraud-prevention/environment.md.txt)
- [Secure sensitive activities](https://developer.android.com/security/fraud-prevention/activities.md.txt)
- [Secure user authentication](https://developer.android.com/security/fraud-prevention/authentication.md.txt)
- [Security checklist](https://developer.android.com/privacy-and-security/security-tips.md.txt)