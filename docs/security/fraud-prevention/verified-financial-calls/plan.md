---
title: https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan
url: https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan
source: md.txt
---

> Documentation index: https://developer.android.com/security/fraud-prevention/verified-financial-calls/llms.txt

Caller ID spoofing exploits legacy telephone network signaling that neither
carriers nor individual apps can reliably secure on their own. By planning your
verified financial calls integration, you can choose the right protection for
each phone number, preserve user privacy, and avoid interrupting legitimate
customer calls.

> [!NOTE]
> **Note:** The verified financial calls feature protects standard cellular phone calls. VoIP calls aren't supported.

Before you write code or submit phone numbers, consider the following
architectural and operational decisions.

## Choose the right protection for each phone number

The verified financial calls feature supports two complementary mechanisms.
Audit your institution's phone numbers first so you assign each number to the
right path:

- **Use the Android Do Not Originate (DNO) list for inbound-only numbers** : If
  a customer service number only receives calls and never places outbound calls
  to customers, submit it to the Android DNO list. Google Play services ends any
  incoming call from that number automatically without querying your app. To get
  started, see [Submit and manage inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt).

- **Use the Fraud Protect API for outbound numbers** : If your call centers or
  advisors place outbound calls to customers from a number, integrate the
  `com.google.android.gms:play-services-fraudprotect` library. When a customer
  receives a call from a registered outbound number, Google Play services asks
  your app in real time whether your institution is actually calling that user.
  To integrate the library, see [Verify outbound calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls.md.txt).

- **Combine both for complete coverage**: Many financial institutions start by
  registering inbound-only numbers on the Android DNO list for immediate
  coverage, and then integrate the Fraud Protect API for outbound lines.

The following table compares both options to help you scope your implementation:

| Factor | Android DNO list | Fraud Protect API |
|---|---|---|
| Supported phone numbers | Strictly inbound-only numbers never used for outbound calls. | Outbound numbers used to call customers. |
| App SDK integration required | No. Protection applies across supported devices that run Android even if your banking app isn't installed. | Yes (`com.google.android.gms:play-services-fraudprotect`). |
| Backend verification required | No. Google Play services ends spoofed calls on device. | Yes. Your app queries your backend to confirm an active outbound call. |
| Handling of spoofed calls | Automatically ended by Google Play services; your institution is notified. | Ended by Google Play services when your app submits `CallVerificationVerdict.notLegit`. |

## Migrate from READ_CALL_LOG

Some banking apps previously relied on a Google Play Policy exception for the
`READ_CALL_LOG` permission to detect spoofed calls. Because `READ_CALL_LOG`
exposes every call a user receives---including calls unrelated to your
bank---Google Play plans to revoke this exception in March 2027.

Adopt verified financial calls to replace `READ_CALL_LOG` with a
privacy-preserving design:

- **Minimize user data exposure**: Google Play services invokes your app only when an incoming call matches a phone number registered to your institution. Your app doesn't see calls from other callers.
- **Keep call termination under platform control**: Google Play services ends confirmed spoofed calls and notifies the user, which prevents apps from inadvertently terminating unrelated calls.

## Design backend verification for low latency and fail-open behavior

For outbound numbers, your app receives a verification request in
[`AbstractBankCallVerificationService`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/AbstractBankCallVerificationService)
as soon as an incoming call from a registered number begins ringing. Design your
client and backend lookup with the following safeguards:

- **Minimize backend verification latency** : If your backend lookup exceeds the Google Play services verdict timeout, Google Play services leaves the call uninterrupted and sends [`CallVerificationEvent.EVENT_TYPE_VERDICT_TIMEOUT`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationEvent) to your app.
- **Offload network requests from the `Binder` thread** : Google Play services invokes the `onVerifyCall` method on a `Binder` thread. Always dispatch network requests to a background thread so your app doesn't trigger Application Not Responding (ANR) errors.
- **Correlate calls using phone number suffixes** : Along with the E.164-formatted `incomingNumber`, Google Play services provides `userPhoneNumbersSuffixes`---a list of phone number suffixes associated with the SIMs on the user's device. Plan for cases where this list is empty because the device can't determine the user's phone number.
- **Fail open when legitimacy is uncertain** : Submit [`CallVerificationVerdict.notLegit`](https://developers.google.com/android/reference/com/google/android/gms/fraudprotect/CallVerificationVerdict) only when your backend confirms your institution isn't calling the customer. If the user isn't signed in, your backend is unreachable, or you can't determine legitimacy with confidence, return `CallVerificationVerdict.inconclusive` so legitimate calls aren't dropped.

## Account for device requirements and user experience

Plan customer communications and support documentation around how the verified
financial calls feature behaves on device:

- **Platform requirements**: Outbound call verification requires a device that runs Android 11 (API level 30) and higher with Google Play services, your participating banking app installed, and an active signed-in session. Android DNO list protection applies across supported devices that run Android 11 and higher with Google Play services, even if the user doesn't have your banking app installed.
- **Call termination timing**: Google Play services evaluates incoming calls once the device begins ringing, not before ringing starts. Depending on network latency and how quickly the user picks up, a confirmed spoofed call ends either while ringing or shortly after the user answers.
- **User notifications and settings** : Whenever Android ends a spoofed call, the device displays a Security and Privacy notification. Users with a participating app can manage the feature in **Settings \> Security and privacy
  \> More security and privacy** , where a **Learn more** link opens [Protect yourself from likely scam calls](https://support.google.com/android/answer/17080867) in the Android Help Center.

## Additional resources

- [About verified financial calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls.md.txt)
- [Submit and manage inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt)
- [Verify outbound calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls.md.txt)
- [Troubleshoot call verification issues](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt)