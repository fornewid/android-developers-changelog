---
title: https://developer.android.com/google/play/billing/test/regions-and-promos
url: https://developer.android.com/google/play/billing/test/regions-and-promos
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

Before launching regional pricing, production payment flows, or promotional
campaigns, validate how your app handles regional Play Country overrides, real
payment methods, and promo code redemptions across entry points.

## Test the purchase experience in different regions

You can use [Play Billing Lab](https://developer.android.com/google/play/billing/test/setup.md.txt#play-billing-lab) with a [license tester](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) account to override
your Play Country and test regional pricing, currency formatting, and offer
eligibility from any physical location:

1. Register the test Google Account as a license tester in Google Play Console.
2. Sign in to the Play Billing Lab app with the same license tester account.
3. Select the target country in Play Billing Lab and apply the change.
4. Launch the purchase flow in your app to verify the regional experience.

![Play Billing Lab screen for selecting and applying a Play Country override.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-country.png) **Figure 1.** Override Play Country to test regional purchase experiences.

> [!NOTE]
> **Note:** Don't use Gmail accounts created specifically for testing to make real-money purchases on Google Play, including in other apps or digital storefronts such as Google Books.

## Test the purchase experience using real payment methods

You can test the purchase experience with real payment methods using [Play
Billing Lab](https://developer.android.com/google/play/billing/test/setup#play-billing-lab) to bypass certain purchase-flow risk signals and validate live
forms of payment.

> [!NOTE]
> **Note:**
>
> - You need permission to access this feature. Contact your Google Play Business Development manager to opt in.
> - Enabling real payment methods disables all other license tester features and Play Billing Lab configurations. Request a [refund](https://support.google.com/googleplay/android-developer/answer/2741495) for each test purchase, or Google Play charges a [service fee](https://support.google.com/googleplay/android-developer/answer/11131145).
> - Purchases made with real payment methods aren't test purchases. Their Real-time developer notifications go to your default topic, not your license test topic, and have `is_test_purchase` set to "false" when a test topic is configured.

To test real payment methods:

1. Register the Google Account user as a [license tester](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers).
2. Sign in to the Play Billing Lab app with the same user.
3. Enable real payment methods in the Play Billing Lab app.
4. Restart your app and launch the purchase flow.

## Test promo codes

You can use Google Play Console to [create promo codes](https://support.google.com/googleplay/android-developer/answer/6321495) for testing
one-time products and subscriptions. For more information about promo code
limits and availability, see [Play Console Help](https://support.google.com/googleplay/android-developer/answer/6321495#zippy=%2Cstep-review-promo-code-limits-and-availability).

Test promo code redemptions across each of the following entry points:

- **In-app purchase dialog:** Enter the promo code directly in the Google Play purchase sheet launched from your app.
- **Google Play Store app:** Redeem the promo code from the Play Store app menu.
- **Google Play web store:** Redeem the promo code at [play.google.com/store](https://play.google.com/store) using the **Redeem** option.

Across those surfaces, verify at least the following app-state scenarios:

- **Redemption before app installation:** Redeem the code before installing your app, then install and launch your app to confirm it detects and grants the item.
- **Redemption while your app is in the foreground:** Redeem the code on a second device (or on the web) while your app is open on the test device, testing across different screens in your app.
- **Redemption in [multi-window mode](https://developer.android.com/develop/adaptive-apps/guides/support-multi-window-mode.md.txt):** Display both your app and the Google Play Store app side by side when redeeming the code.

In every scenario, confirm that your app detects the redeemed entitlement,
acknowledges or consumes the purchase appropriately, and notifies the user.