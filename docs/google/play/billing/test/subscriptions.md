---
title: https://developer.android.com/google/play/billing/test/subscriptions
url: https://developer.android.com/google/play/billing/test/subscriptions
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

The initial purchase flows for one-time products and subscriptions are similar,
but subscriptions require validating recurring lifecycle events---such as
successful or declined renewals, grace periods, account hold, offers, and price
changes. To test renewals and payment failures, use the **Test card, always
approves** and **Test card, always declines** payment methods available to
[license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers), alongside [Play Billing Lab](https://developer.android.com/google/play/billing/test/setup.md.txt#play-billing-lab).

> [!CAUTION]
> **Caution:** Resubscribe and pause features are always enabled for license tester accounts, even when disabled in Google Play Console. Test these features with license testers, confirm that they work, and then enable them in the console for all users. To test your app's behavior when these features are disabled, use a non-license-tester account.

As with one-time products, verify that your app or backend properly acknowledges
new subscription purchases as described in [Process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process). For purchases
from license testers, Google Play refunds the purchase after 3 minutes if your
app doesn't acknowledge it, and sends a cancellation email. You can also check
the **Orders** tab in Google Play Console to verify whether an order was
refunded after 3 minutes.

## Renewal periods

Test subscriptions renew much faster than production subscriptions so you can
verify recurring billing behavior without waiting days or months. Test
subscriptions renew a maximum of **six times**, not counting free trials and
introductory periods.

The following table lists approximate test renewal durations for each production
billing period. Because event timestamps can vary slightly, always query the
Google Play Developer API to inspect the current subscription status after each
expiration timestamp.

| Production subscription period | Test subscription renewal |
|---|---|
| 1 week | 5 minutes |
| 1 month | 5 minutes |
| 3 months | 10 minutes |
| 6 months | 15 minutes |
| 1 year | 30 minutes |

Time-based subscription features---such as free trials, grace periods, and account
hold---are also shortened for license testers:

| Feature | Test period |
|---|---|
| Account hold | 10 minutes |
| Free trial | 3 minutes |
| Grace period | 5 minutes |
| Introductory price period | Same as subscription test period |
| Pause (1 month) | 5 minutes |
| Pause (2 months) | 10 minutes |
| Pause (3 months) | 15 minutes |
| Price step-up consent period (South Korea `KR` region only) | 3 minutes |
| Purchase acknowledgement | 5 minutes |

## Accelerate subscription state transitions

Instead of waiting for scheduled test renewal intervals, you can use [Play
Billing Lab](https://developer.android.com/google/play/billing/test/setup#play-billing-lab) with a license tester account to trigger renewals immediately or
move an active test subscription into grace period or account hold to test
[payment decline](https://developer.android.com/google/play/billing/subscriptions.md.txt#payment-declines) recovery:

1. Open Play Billing Lab and tap **Manage** on the **Subscription settings** card in the **Dashboard**.
2. Select the active test subscription that you want to update.
3. Open the **Subscription state** menu.
4. Select the target state to trigger the transition.

![Play Billing Lab Subscription settings screens showing state transition controls.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-subscription-state-transition.png) **Figure 1.** Accelerate test subscription state transitions in Play Billing Lab.

Keep the following behaviors in mind when using subscription state transitions:

- You must acknowledge the test subscription before using the state transition controls.
- When you move a test subscription into grace period or account hold, Google Play automatically switches your test payment method to decline. When you restore the subscription, Google Play switches the test payment method back to automatic approval.
- State transitions can take a few seconds to complete.
- While a state transition is in progress, the subscription price change tool in Play Billing Lab is unavailable.
- If you trigger a renewal while a price change is in effect, Google Play applies the new price if the user has accepted it. If the new price requires user acceptance and the user hasn't agreed yet, Google Play cancels the subscription.

## Test trial offers

With the Play Billing Lab trial offer feature, a license tester can redeem free
trial or introductory offers an unlimited number of times without creating new
test accounts. Select the **Test free trial or introductory offer** checkbox in
Play Billing Lab and apply the change before starting the purchase flow.
![Play Billing Lab checkbox to enable repeated free trial or introductory offer testing.](https://developer.android.com/static/images/google/play/billing/trial-offers-testing.png) **Figure 2.** Enable repeated free trial and introductory offer testing.

## Test price changes

You can use Play Billing Lab and a license tester account to test [subscription
price changes](https://developer.android.com/google/play/billing/price-changes) for a single tester without affecting active subscribers:

1. Tap **Manage** on the **Subscription settings** card in the Play Billing Lab **Dashboard**.
2. Choose the active test subscription that you want to update.
3. Enter the new price.
4. Select or clear the **User opt-out** checkbox to test opt-out or opt-in price increases.
5. Tap **Apply**.

![Play Billing Lab screen for applying a test subscription price change.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-price-change.png) **Figure 3.** Simulate a subscription price change in Play Billing Lab.

After you apply the change, Google Play schedules the new price starting from
the next renewal for that license tester only. All license tester rules apply to
the test subscription, allowing you to validate downstream notifications and
backend handling.

Keep the following timing rules in mind when planning price-change tests:

- Because test renewal intervals are short, a cohort price migration initiated from Google Play Console might not register before a license tester's subscription renews. When testing console-initiated migrations, defer billing by at least one hour after triggering the price change so notifications and emails have time to fire.
- Price decreases don't have an advance notification period; Google Play notifies users soon after cohort migration in both production and test environments.
- For price increases, Google Play calculates test notification times using the same relative rules as production increases:
  - Google Play charges the new price at the first billing anniversary following the mandatory notification period.
  - Notification times are calculated backward from the first charge date at the new price.
  - Google Play sends the final notification 1 minute before the charge, regardless of billing period.

The following table lists test billing periods and advance notification windows:

| Production base plan billing period | Test billing period | Test notification period (opt-in and 30-day opt-out regions) | Test notification period (60-day opt-out regions) |
|---|---|---|---|
| 1 week | 5 minutes | 5 minutes | 10 minutes |
| 1 month | 5 minutes | 5 minutes | 10 minutes |
| 3 months | 10 minutes | 3 minutes | 6 minutes |
| 6 months | 15 minutes | 2 minutes | 4 minutes |
| 1 year | 30 minutes | 3 minutes | 6 minutes |

## Test price step-up consent

> [!NOTE]
> **Note:** Price step-up consent applies only to subscriptions in South Korea (`KR`).

You can retrieve pending price step-up consent details from the
[`purchases.subscriptionsv2.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) endpoint. Google Play sends two push and
email notifications to affected users (including license testers) before the
step-up takes effect:

| Notification schedule | Test notification timing (before step-up) |
|---|---|
| First notification | 3 minutes |
| Second (final) notification | 1 minute |

## Subscription management actions

Use [license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) to test [subscription management actions](https://developer.android.com/google/play/billing/subscription-management-actions.md.txt). License
testers can sideload debug builds of your app and use test payment methods, so
you can buy a test subscription without being charged. Test subscriptions also
[renew faster](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#renewals) than production subscriptions, so a canceled test
subscription expires within minutes.

For each scenario in the following table, start from the state described, launch
the flow from your app, and verify the results.

| Scenario | Starting state | Expected result |
|---|---|---|
| Cancel a subscription | An active, auto-renewing subscription that includes `CANCEL` in its available actions. | - Your listener receives `BillingResponseCode.OK`. - Your `PurchasesUpdatedListener` receives the updated `Purchase` with the same purchase token. - `isAutoRenewing()` returns `false`. - The available actions can include `RESTORE`. - The user keeps access until the end of the billing period. |
| Restore a subscription | A canceled subscription that hasn't expired yet and includes `RESTORE` in its available actions. | - Your listener receives `BillingResponseCode.OK`. - Your `PurchasesUpdatedListener` receives the updated `Purchase` with the same purchase token. - `isAutoRenewing()` returns `true`. |
| Consent to a price step-up | A subscription in South Korea with a pending price step-up that includes `CONFIRM_PRICE_STEP_UP` in its available actions. For more information, see [Price step-up consent](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#price-step-up-consent). | - Your listener receives `BillingResponseCode.OK`. - Your `PurchasesUpdatedListener` receives the updated `Purchase`, and the available actions reflect the new state. |
| User backs out of the dialog | Any subscription with at least one available action. Launch the flow, and then dismiss the dialog without completing the action. | - Your listener receives `BillingResponseCode.USER_CANCELED`. - The subscription doesn't change. - Your app doesn't show an error. |
| Stale purchase state | An active subscription. Cancel it from the Google Play subscriptions center, and then launch the `CANCEL` action from your app before your app refreshes its purchases. | - Google Play shows a dialog that says the action isn't available. - Your listener receives `BillingResponseCode.USER_CANCELED`. - Your `PurchasesUpdatedListener` receives the latest available actions, and your UI updates to match. |
| Expired subscription | A canceled test subscription that has reached the end of its billing period. | - Your app doesn't show in-app action buttons for the subscription. - To resubscribe, the user starts a new purchase. |
| No available actions | A purchase whose available actions are empty, such as a prepaid plan. | - Your app shows the [subscriptions center deep link](https://developer.android.com/google/play/billing/subscriptions.md.txt#link-specific) instead of in-app action buttons. |

For every scenario that changes the subscription, also verify the following:

- Your app doesn't grant entitlement or acknowledge the purchase again.
- Your backend receives an RTDN, and `purchases.subscriptionsv2.get` returns the new subscription state.

## Test transition plans

You can test transition plans using Google Play license testers. For test
accounts, billing and notification intervals are shortened to allow rapid
verification:

| Actual base plan billing period | Test billing period | Test notification period |
|---|---|---|
| 1 week | 5 minutes | 5 minutes |
| 1 month | 5 minutes | 5 minutes |
| 3 months | 10 minutes | 3 minutes |
| 6 months | 15 minutes | 2 minutes |
| 1 year | 30 minutes | 3 minutes |

### Transition plan test requirements

- When calling `schedulePlanTransition` for a license tester, the `earliestTransitionEffectiveTime` must be at least **10 minutes** in the future.
- Initial transition notifications are sent at the start of the test notification window, and final confirmation emails are sent 1 minute before the transition takes effect.
- The cancellation window for tentative transitions is also shortened. For license testers, you can call `cancelPlanTransition` up to **1 minute** before the `expectedTransitionTime`.

### Transitions with short test billing periods

For base plans with a 1-week or 1-month billing period, the test billing period
is 5 minutes, but the `earliestTransitionEffectiveTime` must be at least 10
minutes in the future. Google Play sets the `expectedTransitionTime` to the
first billing renewal that falls on or after the
`earliestTransitionEffectiveTime`, so the test subscription renews at least once
at its original price before the transition takes effect. This behavior is
expected and doesn't mean that `schedulePlanTransition` failed.

The following table shows the timeline for a 1-month base plan when a license
tester purchases the subscription at 12:00 pm and you immediately schedule a
transition with an `earliestTransitionEffectiveTime` of 12:10 pm:

| Time | System event | Expected testing outcome |
|---|---|---|
| 12:00 pm | Subscription starts. You call `schedulePlanTransition` with an `earliestTransitionEffectiveTime` of 12:10 pm. | Google Play sends a [`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) (type 21) RTDN. `purchases.subscriptionsv2.get` returns `transitionInfo` with a `transitionState` of `SCHEDULED` and an `expectedTransitionTime` of 12:10 pm. |
| 12:05 pm | Subscription renews and the 5-minute notification window starts. | The renewal is charged at the **original** price, not the transition target price. `transitionState` changes to `IN_PROGRESS`, and Google Play sends a [`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) (type 21) RTDN and the initial transition notification. |
| 12:09 pm | Final confirmation email is sent. | The tester receives the confirmation email 1 minute before the transition. |
| 12:10 pm | Subscription renews and the transition takes effect. | The renewal is charged at the transition target plan's price, `transitionState` changes to `COMPLETED`, and Google Play sends a [`SUBSCRIPTION_RENEWED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) (type 2) RTDN. |

> [!NOTE]
> **Note:** If you schedule the transition later in the billing period, the `earliestTransitionEffectiveTime` can fall after the next renewal, which pushes the `expectedTransitionTime` to a subsequent renewal. For example, if you schedule the transition at 12:04 pm with an `earliestTransitionEffectiveTime` of 12:14 pm, the subscription renews at the original price at 12:05 pm and 12:10 pm, and transitions at 12:15 pm.

## Test retention offers

Google Play displays active [retention offers](https://developer.android.com/google/play/billing/retention-offers.md.txt) in the cancellation flow and
evaluates eligibility rules---such as minimum paid subscription duration---in real
calendar time. To test retention offers with a [license tester](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) account, use
one of the following approaches:

- **Per-user retention offer:** Create and activate a per-user retention offer by setting `targeting` to a `retentionPerUserRule` object. After the license tester purchases the base plan, call [`purchases.subscriptionsv2.activateOfferTargeting`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/activateoffertargeting) from your backend with the license tester's `purchaseToken` and the retention offer's `offerId`. Google Play shows per-user retention offers only to targeted subscriptions, so production users can't see the test offer.
- **Cohort retention offer:** In a non-production test app or on a test base plan that production users can't access, create and activate a cohort retention offer by setting `targeting` to a `retentionRule` object with `minDuration` set to `P0D` (0 days). Because the offer requires no minimum paid duration, the license tester can open the cancellation flow immediately after purchasing the test base plan.

For either method, open the Google Play Store app, go to **Payments \&
subscriptions \> Subscriptions** , select the subscription, and tap **Cancel
subscription** to verify the offer in the cancellation flow. For step-by-step
instructions and troubleshooting tips, see [Test retention offers](https://developer.android.com/google/play/billing/retention-offers.md.txt#test).

## Test pending transactions for prepaid plans

You should test that pending transactions are handled correctly and entitlements
are updated accordingly when the purchase state becomes `PURCHASED`. License
testers have access to two test instruments for delayed forms of payment where
the payment automatically completes or cancels after a couple of minutes.

1. Make a purchase with a delayed form of payment **Slow test card, declines
   after a few minutes**, as shown in figure 4. Restart the app and validate
   that the purchase hasn't been granted.

   ![Purchase dialog with Slow test card, declines after a few minutes selected.](https://developer.android.com/static/images/google/play/billing/test-delayed-payment-methods-decline.png) **Figure 4.** Test a purchase with a declined slow test card.
2. Make a purchase with a delayed form of payment **Slow test card, approves
   after a few minutes**, as shown in figure 5. Wait a few minutes and validate
   that the purchase has been granted.

   ![Purchase dialog with Slow test card, approves after a few minutes selected.](https://developer.android.com/static/images/google/play/billing/test-delayed-payment-methods-approve.png) **Figure 5.** Test a purchase with an approved slow test card.

For implementation details, see [Handle subscription pending transactions](https://developer.android.com/google/play/billing/subscriptions.md.txt#pending).

## Subscription test cases

> [!TIP]
> **Tip:** Rather than waiting for scheduled test timers and manually switching payment methods in the Play Store, you can use Play Billing Lab to [accelerate
> subscription state transitions](https://developer.android.com/google/play/billing/test/subscriptions#subscription-state-transition) into renewal, grace period, or account hold on demand. The timelines in the expandable section below document the natural clock progression of license-tester subscriptions for reference.

Expand the following section to view end-to-end timeline scenarios for verifying
your subscription lifecycle handling.
<button type="button" class="button-red button expand-control">Show/Hide</button>

### Monthly subscription

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:05 |   | Subscription renews |   |
| 12:10 |   | Subscription renews |   |
| 12:15 |   | Subscription renews |   |
| 12:20 |   | Subscription renews |   |
| 12:25 |   | Subscription renews |   |
| 12:30 |   | Subscription renews |   |
| 12:35 |   | Subscription ends (after 6 renewals) | User loses access to in-app subscription content |

### Monthly subscription with free trial

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription starts with free trial |   |
| 12:03 |   | Subscription renews |   |
| 12:08 |   | Subscription renews |   |
| 12:13 |   | Subscription renews |   |
| 12:18 |   | Subscription renews |   |
| 12:23 |   | Subscription renews |   |
| 12:28 |   | Subscription renews |   |
| 12:33 |   | Subscription ends (after 6 renewals) | User loses access to in-app subscription content |

### Installment subscription with an initial 12-month commitment period, followed by automatic monthly renewals

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app payment plan subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription starts |   |
| 12:05 |   | Successful installment payment |   |
| 12:10 |   | Successful installment payment |   |
| 12:15 |   | Successful installment payment |   |
| 12:20 |   | Successful installment payment |   |
| 12:25 |   | Successful installment payment |   |
| 12:30 |   | Successful installment payment |   |
| 12:35 |   | Successful installment payment |   |
| 12:40 |   | Successful installment payment |   |
| 12:45 |   | Successful installment payment |   |
| 12:50 |   | Successful installment payment |   |
| 12:55 |   | Successful installment payment |   |
| 1:00 |   | Subscription renews (monthly auto-renewals) |   |
| 1:05 |   | Successful installment payment |   |
| 1:10 |   | Successful installment payment |   |
| 1:15 |   | Successful installment payment |   |
| 1:20 |   | Successful installment payment |   |
| 1:25 |   | Successful installment payment |   |
| 1:30 |   | Subscription ends (after 6 renewals) | User loses access to in-app subscription content |

### Installment subscription with an initial 6-month commitment period, followed by automatic renewal for the same duration (6 months)

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app payment plan subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription starts |   |
| 12:05 |   | Successful installment payment |   |
| 12:10 |   | Successful installment payment |   |
| 12:15 |   | Successful installment payment |   |
| 12:20 |   | Successful installment payment |   |
| 12:25 |   | Successful installment payment |   |
| 12:30 |   | Subscription renews (repeating initial commitment period) |   |
| 12:35 |   | Successful installment payment |   |
| 12:40 |   | Successful installment payment |   |
| 12:45 |   | Successful installment payment |   |
| 12:50 |   | Successful installment payment |   |
| 12:55 |   | Successful installment payment |   |
| 1:00 |   | Subscription ends (after 6 renewals) | User loses access to in-app subscription content |

### Yearly subscription with intro price

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started at intro price |   |
| 12:30 |   | Subscription renews at regular price |   |
| 1:00 |   | Subscription renews |   |
| 1:30 |   | Subscription renews |   |
| 2:00 |   | Subscription renews |   |
| 2:30 |   | Subscription renews |   |
| 3:00 |   | Subscription renews |   |
| 3:30 |   | Subscription ends (after 6 renewals) | User loses access to in-app subscription content |

### Monthly subscription with grace period; user recovers

| Time | User action | System event |
|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |
| 12:01 | Go to the Google Play app, **Payments \& subscriptions \> Subscriptions**, select your test subscription, and change the payment method to "Test instrument, always declines" |   |
| 12:05 |   | Subscription payment declines and user enters grace period |
| 12:08 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always approves" | Subscription recovers and exits grace period |
| 12:10 |   | Subscription renews |
| 12:15 |   | Subscription renews |
| 12:20 |   | Subscription renews |
| 12:25 |   | Subscription renews |
| 12:30 |   | Subscription renews |
| 12:35 |   | Subscription renews |
| 12:40 |   | Subscription ends (after 6 renewals) |

### Monthly subscription with grace period and account hold; user involuntarily churns

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:01 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always declines" |   |   |
| 12:05 |   | Payment declined; enter grace period |   |
| 12:10 |   | Exit grace period; enter account hold | User loses access to in-app subscription content |
| 12:20 |   | Subscription is canceled due to involuntary churn |   |

### Yearly subscription with grace period and account hold; user recovers during account hold

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:01 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always declines" |   |   |
| 12:30 |   | Payment declined; enter grace period |   |
| 12:35 |   | Exit grace period; enter account hold | User loses access to in-app subscription content |
| 12:45 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always approves" | Subscription recovers, renews, and exits account hold | User regains access to in-app subscription content |
| 1:15 |   | Subscription renews |   |
| 1:45 |   | Subscription renews |   |
| 2:15 |   | Subscription renews |   |
| 2:45 |   | Subscription renews |   |
| 3:15 |   | Subscription renews |   |
| 3:45 |   | Subscription ends (after 6 renewals) |   |

### Yearly subscription with grace period and account hold; user involuntarily churns

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:01 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always declines" |   |   |
| 12:30 |   | Payment declined; enter grace period |   |
| 12:35 |   | Exit grace period; enter account hold | User loses access to in-app subscription content |
| 12:45 |   | Subscription is canceled due to involuntary churn |   |

### Monthly subscription with account hold and no grace period; user recovers

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:01 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always declines" |   |   |
| 12:05 |   | Payment declined; enter account hold | User loses access to in-app subscription content |
| 12:15 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always approves" | Subscription recovers, renews, and exits account hold | User regains access to in-app subscription content |
| 12:20 |   | Subscription renews |   |
| 12:25 |   | Subscription renews |   |
| 12:30 |   | Subscription renews |   |
| 12:35 |   | Subscription renews |   |
| 12:40 |   | Subscription renews |   |
| 12:45 |   | Subscription ends (after 6 renewals) |   |

### Monthly subscription with account hold and no grace period; user involuntarily churns

| Time | User action | System event | Expected testing outcome |
|---|---|---|---|
| 12:00 pm | Sign up for an in-app subscription using your licensed test account and the payment method "Test instrument, always approves" | Subscription started |   |
| 12:01 | Go to **Payments \& subscriptions \> Subscriptions** in the Google Play app, select your test subscription, and change the payment method to "Test instrument, always declines" |   |   |
| 12:05 |   | Payment declined; enter account hold | User loses access to in-app subscription content |
| 12:15 |   | Subscription is canceled due to involuntary churn |   |