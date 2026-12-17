---
title: https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot
url: https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot
source: md.txt
---

> Documentation index: https://developer.android.com/security/fraud-prevention/verified-financial-calls/llms.txt

This page describes how to resolve common issues when integrating verified
financial calls with Google Play services. Some symptoms can have multiple
causes, so verify both your app configuration and onboarding status before
debugging backend logic.

This document discusses the following topics:

- [Before you troubleshoot](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt#before-you-troubleshoot)
- [Service and verification errors](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt#service-and-verification-errors)
- [Call handling behavior](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt#call-handling-behavior)

## Before you troubleshoot

Before investigating code or backend issues, verify the following prerequisites:

- Your test device runs Android 11 (API level 30) and higher with Google Play services.
- Your banking app is installed on the device and signed in with an active test account.
- Your app package name and test phone numbers are enrolled with Google through the [Verified financial calls interest form](https://forms.gle/TmzgWxQu9KCVJtEq7).
- The feature is turned on in **Settings \> Security and privacy \> More security
  and privacy**.

## Service and verification errors

Issues in this section occur when Google Play services can't bind to your
[`AbstractBankCallVerificationService`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/AbstractBankCallVerificationService)
or doesn't receive a verdict in time.

### Verification requests time out

**Error**:

[`CallVerificationEvent.EVENT_TYPE_VERDICT_TIMEOUT`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationEvent)
received in `onEvent`.

**Causes**:

Causes can include one of the following:

- `onVerifyCall` performs network or I/O work synchronously on the `Binder` thread.
- Your backend lookup latency exceeds the Google Play services verdict timeout.

**Fix**:

- Offload all backend requests inside `onVerifyCall` to a background thread, and invoke `VerdictSubmitter.submit` when the lookup completes.
- Optimize your backend verification endpoint to respond within the verdict timeout.
- If your backend can't determine call legitimacy in time, submit [`CallVerificationVerdict.inconclusive`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationVerdict) rather than letting the request time out.

### Google Play services doesn't invoke your service

**Symptom**:

`onVerifyCall` isn't called when a test device receives an incoming call from a
registered outbound number.

**Causes**:

Causes can include one of the following:

- The service declaration in `AndroidManifest.xml` omits `android:exported="true"`, omits the required permission, or uses an incorrect intent filter action.
- Your app package name or the incoming phone number isn't enrolled with Google yet.
- The incoming number is registered on the Android Do Not Originate (DNO) list as an inbound-only number, which Google Play services terminates on device without invoking your app.

**Fix**:

- In `AndroidManifest.xml`, verify that your service sets `android:exported="true"`, specifies `android:permission="com.google.android.gms.fraudprotect.permission.CALL_VALIDATION_SERVICE"`, and declares an `<intent-filter>` for `com.google.android.gms.fraudprotect.ACTION_VERIFY_CALL`.
- Confirm with your Google onboarding contact that your package name and outbound numbers are active and not listed as inbound-only on the Android DNO list.

### User phone number suffixes list is empty

**Symptom**:

The `userPhoneNumbersSuffixes` parameter passed to `onVerifyCall` is an empty
list.

**Cause**:

The device or SIM can't determine the user's phone numbers, so Google Play
services passes an empty list.

**Fix**:

- Guard your lookup logic against an empty `userPhoneNumbersSuffixes` list so your service doesn't throw an exception.
- If your backend can verify the call using the signed-in customer account alone, proceed with that check. Otherwise, submit `CallVerificationVerdict.inconclusive` so a legitimate call isn't terminated.

## Call handling behavior

This section explains expected device behavior when Android ends a confirmed
spoofed call.

### Spoofed call rings briefly or ends after being answered

**Symptom**:

A confirmed spoofed call rings briefly or connects for a moment before Android
terminates it.

**Cause**:

Google Play services receives notification of an incoming call once the device
enters the ringing state rather than before the device rings. If the user
answers before your app returns `CallVerificationVerdict.notLegit`, Android ends
the active call as soon as the verdict arrives.

**Fix**:

No code change is required; this is expected behavior. Keep your backend
verification latency low so spoofed calls terminate as early during ringing as
possible. For details on what users see when a call ends, see
[Protect yourself from likely scam calls](https://support.google.com/android/answer/17080867).

## Additional resources

- [About verified financial calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls.md.txt)
- [Plan your call spoofing protection](https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan.md.txt)
- [Submit and manage inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt)
- [Verify outbound calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls.md.txt)