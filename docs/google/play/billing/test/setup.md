---
title: https://developer.android.com/google/play/billing/test/setup
url: https://developer.android.com/google/play/billing/test/setup
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

Before testing purchase flows, configure license tester accounts and install
[Play Billing Lab](https://play.google.com/store/apps/details?id=com.google.android.apps.play.billingtestcompanion) so you can simulate transactions, payment declines, and
billing edge cases without incurring real charges.

## Configure license testers

To configure license testers in Google Play Console, see [Test in-app
billing with application licensing](https://support.google.com/googleplay/android-developer/answer/6062777).

Using license testers provides the following benefits:

- Ordinarily, the Google Play Billing Library is blocked for apps that aren't signed and uploaded to Google Play. License testers can bypass this check, meaning you can sideload apps for testing, even for apps using debug builds with debug signatures without uploading the new version of your app. The package name must match the app configured for Google Play, and the Google Account must be a license tester for the Google Play Console account.
- License testers have access to test payment methods that avoid charging testers real money for purchases. You can also use test payment methods to simulate specific situations, such as when a payment is declined. Figure 1 shows these test forms of payment within the purchase flow.
- License testers can [rapidly test subscription features](https://developer.android.com/google/play/billing/test/subscriptions.md.txt).
- Your backend can receive [Real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready.md.txt#configure-rtdn) for license test purchases on a [separate topic](https://developer.android.com/google/play/billing/getting-ready.md.txt#test-topic-routing) and identify them using the [`is_test_purchase`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#attributes) attribute.

![Purchase dialog showing test payment methods available to license testers.](https://developer.android.com/static/images/google/play/billing/test-payment-methods.png) **Figure 1.** License testers have access to test payment methods.

Keep the following details about the test purchase process in mind:

- Test purchases use the same app purchase flow as production purchases.
- Taxes aren't computed for test purchases.
- Google Play indicates a test purchase by displaying a notice across the center of the purchase dialog.

You can confirm the account making a purchase by expanding the purchase dialog:

- Test accounts must be signed in on the tester's Android-powered device.
- If the device has more than one account, Google Play makes the purchase with the account that downloaded the app.
- If none of the accounts downloaded the app, Google Play makes the purchase with the first account on the device.

You can test your integration on any Android-powered hardware device with the
current version of the Google Play Store app installed. For general information
about setting up a physical device for Android development, see [Run apps on a
hardware device](https://developer.android.com/studio/run/device).

> [!NOTE]
> **Note:**
>
> - While license testers are recommended for development and testing, ensure you also test your app using non-license tester accounts, either occasionally or when making large changes. Non-license testing helps ensure that your app doesn't rely on test-specific behavior such as accelerated renewal durations or always-enabled pause and resubscribe options.
> - Users in testing tracks can also be license testers for your app.

## Test pre-release builds with Google Play test tracks

Use Google Play [test tracks](https://support.google.com/googleplay/android-developer/answer/3131213) for pre-distribution validation, such as
allowing your QA team to qualify new releases. With test tracks, license testers
can install and evaluate unreleased versions of your app from Google Play, while
regular users can make real purchases using standard payment methods.

> [!NOTE]
> **Note:** Users incur actual charges for test track purchases unless the user is a license tester. Draft apps and internal test track releases are subject to [spend limits](https://developer.android.com/google/play/billing/test/setup.md.txt#spend-limits).

To test your Google Play Billing Library integration using test tracks:

1. Publish your app to a [test track](https://support.google.com/googleplay/android-developer/answer/3131213). After you publish an app to a testing track, it can take a few hours for the app to become available to testers.
2. Ensure each tester [opts in to your app's test](https://support.google.com/googleplay/android-developer/answer/3131213). On your test's opt-in URL, testers see an explanation of what it means to be a tester and a link to opt in.

## Spend limits for unpublished apps

Apps that are in the draft stage or published to the internal test track are
subject to spend limits.

Google Play enforces limits on the following:

- **Daily transactions:** The number of transactions a user can make per day across all unpublished apps.
- **Per-order value:** The maximum amount for an individual transaction.
- **Daily total spend:** The cumulative daily expenditure for a user across all unpublished apps.

These limits reset every 24 hours. If a user exceeds any of these limits while
testing your app, Google Play displays an error message in the purchase cart and
blocks the transaction.

> [!NOTE]
> **Note:** If your testing requires higher limits, publish your app to a [closed,
> open, or production track](https://support.google.com/googleplay/android-developer/answer/9859751).

## Install and use Play Billing Lab

Play Billing Lab is an Android companion app that helps you test your
integration with Google Play's billing system. You can download and install Play
Billing Lab from the [Google Play Store](https://play.google.com/store/apps/details?id=com.google.android.apps.play.billingtestcompanion).

Play Billing Lab lets you perform the following testing workflows:

- Change your [Play Country](https://support.google.com/googleplay/answer/7431675) from within Play Billing Lab and apply the setting to [test regional purchase experiences](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#regions) regardless of your physical location.
- [Test free trial or introductory offers](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#trial-offers) repeatedly with the same account.
- [Test subscription price changes](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#price-changes) without affecting other active subscribers.
- [Accelerate subscription state transitions](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#subscription-state-transition) to speed up renewals or move a test subscription into grace period or account hold with one tap.
- [Test with real payment methods](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#real-fop-testing) to bypass certain purchase flow risk signals.
- [Test out-of-app purchases](https://developer.android.com/google/play/billing/test/out-of-app.md.txt) to verify that your app and backend handle external entitlements.
- [Simulate `BillingResult` response codes](https://developer.android.com/google/play/billing/test-response-codes.md.txt) to test your app's error handling.

![Play Billing Lab home screen showing configuration cards.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-dashboard.png) **Figure 2.** Play Billing Lab Dashboard.

> [!NOTE]
> **Note:**
>
> - Sign in to Play Billing Lab using the same Google Account used for billing in your app, and make sure the account is registered as a license tester for the app under test. Play Country overrides, trial or introductory offer overrides, out-of-app purchase tests, and real payment method configurations expire after 2 hours.
> - If you encounter errors when applying changes in Play Billing Lab, sign in again and retry. If you notice a delay before configuration changes take effect---or if you perform testing on a second Android-powered device---manually clear the Google Play Store app cache on the test device after updating settings in Play Billing Lab.