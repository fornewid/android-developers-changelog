---
title: https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers
url: https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers
source: md.txt
---

> Documentation index: https://developer.android.com/security/fraud-prevention/verified-financial-calls/llms.txt

The Android Do Not Originate (DNO) list protects phone numbers that your
customers use to call you but that your institution never uses to place outbound
calls. Whenever an incoming call on a supported device spoofs a number on this
list, Google Play services terminates the call automatically without querying
your app. Protection applies across supported devices that run Android 11 (API
level 30) and higher with Google Play services, even if the user doesn't have
your banking app installed.

Follow this guide to complete two tasks:

- [Enroll and submit inbound-only phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt#enroll-and-submit)
- [Update or remove phone numbers](https://developer.android.com/security/fraud-prevention/verified-financial-calls/inbound-numbers.md.txt#update-or-remove)

> [!CAUTION]
> **Caution:** Don't submit a phone number that any team, call center, or automated dialer at your institution uses for outbound calls. Any incoming call displaying a number on the Android DNO list ends automatically.

## Enroll and submit inbound-only phone numbers

To protect inbound-only phone numbers on Android, complete the following steps:

1. Audit your telephony and call-center routing to confirm that each candidate phone number is strictly inbound-only and never appears as the caller ID on outbound calls.
2. Format each phone number in E.164 format (for example, `+15550100123`).
3. Open the [Verified financial calls interest form](https://forms.gle/TmzgWxQu9KCVJtEq7), enter your organization details, and submit the form to begin onboarding.
4. When Google contacts your team, complete number ownership verification and provide your list of inbound-only numbers.
5. Wait for confirmation that your numbers are active on the Android DNO list.

After activation, Google Play services automatically ends spoofed calls
appearing to originate from your registered inbound-only numbers.

## Update or remove phone numbers

Use this procedure to add inbound-only numbers or to remove a number before you
repurpose it for outbound calls:

1. Before you start placing outbound calls from any number registered on the Android DNO list, initiate a removal request through your Google onboarding contact.
2. Specify each phone number in E.164 format along with the requested action (add or remove) and your target timeline.
3. Wait for written confirmation from Google that the removal has propagated before you place outbound calls from that number.

## Additional resources

- [About verified financial calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls.md.txt)
- [Plan your call spoofing protection](https://developer.android.com/security/fraud-prevention/verified-financial-calls/plan.md.txt)
- [Verify outbound calls](https://developer.android.com/security/fraud-prevention/verified-financial-calls/outbound-calls.md.txt)
- [Troubleshoot call verification issues](https://developer.android.com/security/fraud-prevention/verified-financial-calls/troubleshoot.md.txt)