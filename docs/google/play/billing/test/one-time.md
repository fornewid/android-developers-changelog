---
title: https://developer.android.com/google/play/billing/test/one-time
url: https://developer.android.com/google/play/billing/test/one-time
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

Use a [license tester](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) account and mock test payment instruments to validate
one-time product purchases, purchase acknowledgement, delayed payment methods,
and chargeback handling.

## Test consumable products

When testing consumable products, verify the following scenarios:

- **Approved purchase:** Complete a purchase where the user receives the item. With a license tester account, select the **Test instrument, always
  approves** payment method.
- **Declined payment:** Attempt a purchase where the payment method fails to be charged, and confirm that your app doesn't grant the item. With a license tester account, select the **Test instrument, always declines** payment method.
- **Repeat purchases:** Consume the item and verify that the user can purchase the same product multiple times.

Verify that your app or backend properly acknowledges purchases as described in
[Process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process). For purchases made by license testers, Google Play
automatically refunds the purchase after 3 minutes if your app doesn't
acknowledge it, and sends a cancellation email to the tester. You can also check
the **Orders** tab in Google Play Console to see whether an order was
refunded after 3 minutes.

## Test non-consumable products

Test non-consumable products using the same approval and decline scenarios as
consumables, and additionally verify that your app prevents the user from
purchasing an already-owned non-consumable item again. Verify purchase
acknowledgement for both non-consumables and consumables (when applicable),
since your processing logic for the two product types differs.

> [!NOTE]
> **Note:** To run multiple test purchases for the same non-consumable product with a single account, [refund and revoke the test purchase in
> Google Play Console](https://support.google.com/googleplay/android-developer/answer/2741495).

## Test pending purchases

Verify that your app handles pending
transactions properly and grants entitlements only after the purchase state
becomes `PURCHASED`. License testers have access to two delayed-payment test
instruments that automatically approve or cancel a couple of minutes after
checkout:

1. Make a purchase with the delayed payment method **Slow test card, declines
   after a few minutes**, as shown in figure 1. Restart your app and verify
   that the entitlement hasn't been granted, both while the transaction is
   pending and after it declines.

   ![Purchase dialog with Slow test card, declines after a few minutes selected.](https://developer.android.com/static/images/google/play/billing/test-delayed-payment-methods-decline.png) **Figure 1.** Test a purchase with a declined slow test card.
2. Make a purchase with the delayed payment method **Slow test card, approves
   after a few minutes**, as shown in figure 2. Confirm that the item isn't
   granted while pending, wait a few minutes for approval, and then verify that
   your app and backend grant the entitlement.

   ![Purchase dialog with Slow test card, approves after a few minutes selected.](https://developer.android.com/static/images/google/play/billing/test-delayed-payment-methods-approve.png) **Figure 2.** Test a purchase with an approved slow test card.

For implementation details, see [Handle pending transactions](https://developer.android.com/google/play/billing/integrate.md.txt#pending). To test
pending transactions for subscription prepaid plans, see [Test pending
transactions for prepaid plans](https://developer.android.com/google/play/billing/test/subscriptions#pending-transactions).

## Test user-initiated chargebacks

License testers have access to a test instrument that simulates a user-initiated
chargeback so you can verify your backend's refund-review and revocation logic:

1. Make a purchase using the test instrument **Test card, approves then charges
   back**, as shown in figure 3.
2. Verify that your backend detects the delivered test purchase and subsequent chargeback through your configured notification surfaces. For example, confirm that your backend receives a [`PendingRefundReviewNotification`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#pending-refund-review) moments after completing the purchase.

![Purchase dialog with Test card, approves then charges back selected.](https://developer.android.com/static/images/google/play/billing/charge-then-charge-back-test-instrument.png) **Figure 3.** Test a purchase with a test card that approves and then charges back.