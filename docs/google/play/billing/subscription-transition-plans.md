---
title: https://developer.android.com/google/play/billing/subscription-transition-plans
url: https://developer.android.com/google/play/billing/subscription-transition-plans
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/llms.txt

Subscription transition plans let you offer auto-renewing subscriptions at
discounted or alternate rates to verified groups, such as students or other
affinity groups (for example, first responders) where ongoing eligibility
requires periodic re-verification. When a user's eligibility expires, you can
transition their subscription to a different base plan, such as a
standard-priced plan, without requiring them to cancel or repurchase.

## Division of responsibilities

Implementing transition plans is a shared workflow between your app's backend
and Google Play:

| Area | Your app and backend | Google Play |
|---|---|---|
| **Eligibility verification** | Verifies initial and ongoing eligibility (for example, using a third-party identity verification provider like SheerID). | Does not verify user's eligibility status directly. |
| **Catalog configuration** | Defines base plans and designates the fallback `transitionTargetConfig` through the Play Developer API or Play Console. | Enforces validation rules (such as matching billing periods and regional supersets). |
| **Purchasing** | Displays pre-purchase disclosures in your paywall UI. | Displays the fallback plan name and renewal price directly in the Google Play checkout cart. |
| **Transition scheduling** | Tells Google Play when a user's eligibility period is ending by calling `schedulePlanTransition`. | Sends a [`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) RTDN, sends advance warning emails to the user (30 days before renewal), and schedules the plan switch. |
| **Re-verification** | If the user re-verifies, calls `cancelPlanTransition` to keep the user on their discounted plan. | Sends a [`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) RTDN when canceled, or automatically moves non-reverified subscribers to the transition target base plan on their renewal date. |

## Student subscription plans

Offering discounted student subscription plans is one of the primary use cases
for transition plans.

Normally, subscription auto-renewing base plans renew indefinitely until the
user cancels or a payment fails. Historically, when a user's student status
expired, developers had to ask the user to cancel and repurchase a standard
plan, or trigger confusing price-increase alerts. With a **transition plan** ,
the subscription automatically moves to a designated fallback base plan (the
*transition target*) when eligibility expires, without requiring the user to
cancel or purchase a new subscription.

### Example

In this example, a user subscribes to a discounted student base plan ($4.99 per
month instead of the regular $9.99 per month) that requires annual eligibility
re-verification to either keep the discounted rate or automatically transition
to the standard plan.

The following diagram illustrates how this sample student plan transitions over
time:
![Student subscription transition plan lifecycle diagram](https://developer.android.com/static/images/google/play/billing/subscription-transition-lifecycle.png) **Figure 1.** Lifecycle stages and decision flow for a student subscription transition plan.

## Requirements and constraints

When configuring and managing transition plans, ensure your catalog and
integration comply with the following rules:

- **Auto-renewing base plans only** : Both the source base plan and the transition target base plan must be auto-renewing. Transition plans aren't supported for prepaid plans, installment subscriptions, or [subscriptions with add-ons](https://developer.android.com/google/play/billing/subscription-with-addons.md.txt).
- **Same application**: The source and target base plans must belong to the same Android application package. They can belong to the same subscription or different subscriptions within that app.
- **Same billing period**: The transition target base plan must have the exact same billing period (for example, 1 month) as the source base plan.
- **Regional coverage**: The transition target base plan must be available in at least all regions where the source base plan is available.
- **Backwards-compatible base plans**: The source base plan must not be configured as the backwards-compatible base plan.
- **Transition limits**: Each source base plan can have only one transition target base plan at a time, and a subscription purchase can transition only once in its lifetime.
- **Updates apply to new purchases only**: Updating or changing a base plan's transition target applies only to new purchases made after the update. Existing subscribers continue to transition to the target that was active when they subscribed.
- **Regional availability**: Transition plans are not supported in India, Israel, Korea, and Romania.

## Configure transition plans

You can automate your catalog setup by using the
[`monetization.subscriptions`](https://developers.google.com/android-publisher/api-ref/rest/v3/monetization.subscriptions) Google Play Developer API.

Auto-renewing base plans include a `transitionTargetConfig` object specifying
the target subscription and base plan:

```console
POST https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/subscriptions?productId=student-subscription&regionsVersion.version=2022/02
Content-Type: application/json

{
  "packageName": "com.example.app",
  "productId": "student-subscription",
  "listings": [
    {
      "languageCode": "en-US",
      "title": "Student Subscription",
      "description": "Discounted monthly plan for eligible students."
    }
  ],
  "basePlans": [
    {
      "basePlanId": "student-monthly",
      "autoRenewingBasePlanType": {
        "billingPeriodDuration": "P1M"
      },
      "regionalConfigs": [
        {
          "regionCode": "US",
          "newSubscriberAvailability": true,
          "price": {
            "currencyCode": "USD",
            "units": "4",
            "nanos": 990000000
          }
        }
      ],
      "transitionTargetConfig": {
        "productId": "premium-subscription",
        "basePlanId": "standard-monthly"
      }
    }
  ]
}
```

> [!NOTE]
> **Note:** New base plans are created in the `DRAFT` state. After the transition target base plan (`standard-monthly` in `premium-subscription` in this example) is `ACTIVE`, activate the new base plan by calling [`monetization.subscriptions.basePlans.activate`](https://developers.google.com/android-publisher/api-ref/rest/v3/monetization.subscriptions.basePlans/activate).

You can also configure transition plans using the Play Console. For more
information, see [Set up a transition plan](https://support.google.com/googleplay/android-developer/answer/14574271) in the
Play Console Help Center.

## Client-side integration (Play Billing Library)

To support subscription transition plans in your app, use the Google
Play Billing Library to query transition details, display the required
disclosures to users in your paywall, and launch the purchase flow.

> [!NOTE]
> **Note:** The `TransitionPlanDetails` object requires Google Play Billing Library 9.2.1 or higher.

### 1. Inspect transition plan details

When your app calls `queryProductDetailsAsync`, Google Play returns
`ProductDetails` containing `SubscriptionOfferDetails`. If a base plan or offer
has an associated transition plan, the offer details contain a
`TransitionPlanDetails` object.

`transitionDetails.title` is populated only for cross-product transitions (when
the target base plan belongs to a different subscription product). For
same-product transitions, `transitionDetails.title` is `null`, so you can fall
back to `productDetails.title` (or the base plan title):

```kotlin
val productList = listOf(
    QueryProductDetailsParams.Product.newBuilder()
        .setProductId("student-subscription")
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
)

val queryParams = QueryProductDetailsParams.newBuilder()
    .setProductList(productList)
    .build()

billingClient.queryProductDetailsAsync(queryParams) { billingResult, queryProductDetailsResult ->
    if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        for (productDetails in queryProductDetailsResult.productDetailsList) {
            productDetails.subscriptionOfferDetails?.forEach { offerDetails ->
                val transitionDetails = offerDetails.transitionPlanDetails
                if (transitionDetails != null) {
                    val targetProductId = transitionDetails.productId
                    val targetBasePlanId = transitionDetails.basePlanId
                    // Populated only for cross-product transitions; fall back to
                    // productDetails.title for same-product transitions.
                    val targetTitle = transitionDetails.title ?: productDetails.title
                    val targetPricingPhase = transitionDetails.pricingPhase

                    // Display the discounted offer along with clear disclosures
                    // regarding the fallback plan and price.
                }
            }
        }
    }
}
```

### 2. Show mandatory disclosures

Before a user initiates a purchase for a student or transition-enabled plan, you
must clearly and conspicuously disclose the following information in your app
UI:

- All initial eligibility criteria and periodic re-verification requirements.
- The pricing and billing period for both the discounted plan and the transition plan.
- Any changes in features, content, or entitlements if the user transitions to the new plan.

Google Play also displays the transition plan terms and renewal pricing directly
in the purchase cart before the user completes the transaction.

### 3. Launch the billing flow

Launching the purchase flow for a transition-enabled plan follows the standard
Play Billing Library flow. You don't need to pass any transition-specific
parameters to `BillingFlowParams`. Google Play automatically links the
configured transition target based on the selected `offerToken`:

```kotlin
val productDetailsParamsList = listOf(
    BillingFlowParams.ProductDetailsParams.newBuilder()
        .setProductDetails(selectedProductDetails)
        .setOfferToken(selectedOfferDetails.offerToken)
        .build()
)

val billingFlowParams = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(productDetailsParamsList)
    .build()

billingClient.launchBillingFlow(activity, billingFlowParams)
```

## Manage plan transitions on existing purchases

Use the Google Play Developer API to schedule, monitor, and cancel transitions
from your secure server backend.

### Schedule a plan transition

> [!IMPORTANT]
> **Important:** The `earliestTransitionEffectiveTime` must be at least 30 days and at most 397 days in the future, relative to the timestamp of the request. A timestamp outside of this range returns an error.

When an existing subscriber needs to re-verify eligibility, call
`purchases.subscriptionsv2.schedulePlanTransition`:

```console
POST https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{token}:schedulePlanTransition
Content-Type: application/json

{
  "productId": "student-subscription",
  "earliestTransitionEffectiveTime": "2026-10-15T00:00:00Z",
  "tentativeTransition": {},
  "etag": "ETAG_FROM_PREVIOUS_GET"
}
```

The `earliestTransitionEffectiveTime` is the earliest timestamp at which the
user's eligibility for their current plan expires. It doesn't schedule the
transition itself. Google Play sets the `expectedTransitionTime` to the first
billing renewal date that falls on or after the
`earliestTransitionEffectiveTime`, so the user keeps their current plan and
price for the remainder of the billing period they already paid for. When the
transition is scheduled, Google Play sends a
[`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) (`notificationType` `21`)
[RTDN](https://developer.android.com/google/play/billing/subscription-transition-plans.md.txt#rtdn).

A purchase can have only one active transition at a time. If the
`transitionState` is already `SCHEDULED` or `IN_PROGRESS`, a call to
`schedulePlanTransition` returns an error. To extend a user's eligibility after
they re-verify---for example, for another year---call `cancelPlanTransition` first,
and then call `schedulePlanTransition` again with the new
`earliestTransitionEffectiveTime`.

#### Tentative versus definite transitions

- **Tentative Transition (`tentativeTransition`)**: Use this mode when the user has an opportunity to remain on their current plan by taking an action, such as submitting student documentation during annual re-verification. If the user re-verifies, you can cancel the transition. If you don't cancel the transition before the deadline, the user transitions to the target plan.
- **Definite Transition (`definiteTransition`)**: Use this mode when the user can't remain on their current plan under any circumstance (for example, when a student graduates or reaches a maximum 4-year limit). Definite transitions can't be canceled.

### Cancel a tentative plan transition

> [!IMPORTANT]
> **Important:** A tentative transition can be canceled until Google Play generates the pending renewal order for the transition billing cycle. [Payment
> authorization](https://support.google.com/googleplay/answer/2476088) typically occurs 24 to 48 hours before the `expectedTransitionTime` (or up to 5 days before renewal in some regions).

If a user successfully re-verifies their student status before the deadline,
call `purchases.subscriptionsv2.cancelPlanTransition` to keep the user on their
discounted plan (which triggers a
[`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) RTDN):

```console
POST https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{token}:cancelPlanTransition
Content-Type: application/json

{
  "productId": "student-subscription",
  "etag": "ETAG_FROM_PREVIOUS_GET"
}
```

### Retrieve transition status

Call [`purchases.subscriptionsv2.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) to retrieve the current
transition state:

```console
GET https://androidpublisher.googleapis.com/androidpublisher/v3/applications/{packageName}/purchases/subscriptionsv2/tokens/{token}
```

For any purchase of a base plan that has a transition target, the returned
`SubscriptionPurchaseV2` response contains `planTransitionDetails` within
`autoRenewingPlan`, even before you schedule a transition. In that case,
`planTransitionDetails` contains only the `productId` and `basePlanId` of the
transition target, which Google Play populates from your catalog configuration.

The `transitionInfo` field is omitted until you schedule a transition. After you
call `schedulePlanTransition`, the response also includes `transitionInfo` with
the `transitionState` and the `expectedTransitionTime`. The `price` of the
target plan isn't returned while the `transitionState` is `SCHEDULED`. Google
Play adds the `price` when the transition enters the notification window and the
`transitionState` changes to `IN_PROGRESS`, as shown in the following example:

```json
{
  "lineItems": [
    {
      "productId": "student-subscription",
      "autoRenewingPlan": {
        "autoRenewEnabled": true,
        "planTransitionDetails": {
          "productId": "premium-subscription",
          "basePlanId": "standard-monthly",
          "transitionInfo": {
            "transitionState": "IN_PROGRESS",
            "price": {
              "currencyCode": "USD",
              "units": "9",
              "nanos": 990000000
            },
            "expectedTransitionTime": "2026-11-01T12:00:00Z"
          }
        }
      }
    }
  ],
  "etag": "AP4...=="
}
```

The `expectedTransitionTime` is read-only and set by Google Play, not by you. It
reflects the first billing renewal date on or after the
`earliestTransitionEffectiveTime` you sent in the `schedulePlanTransition`
request, so it's usually later than the time you requested. In the preceding
example, the requested `earliestTransitionEffectiveTime` of
`2026-10-15T00:00:00Z` falls in the middle of a billing period for a
subscription that renews on the first of each month, so Google Play sets the
`expectedTransitionTime` to the next renewal date, `2026-11-01T12:00:00Z`.

## Lifecycle interactions and edge cases

When managing transition plans in production, account for the following
lifecycle behaviors:

### Shifts in renewal dates (Account Hold and Pause)

The `expectedTransitionTime` represents the renewal date on which the user
transitions. If the user pauses their subscription or enters Account Hold due to
a payment decline, the billing renewal date shifts into the future.

Google Play automatically updates the `expectedTransitionTime` to align with the
new renewal date when the subscription resumes or recovers. You don't need to
reschedule the transition.

### Active offer pricing phases

If a user transitions while an offer pricing phase is active (for example, a
promotional introductory price or free trial), any remaining offer phases are
forfeited. The user transitions directly to the standard base plan price of the
target transition plan.

### Price changes on the transition target plan

If you update the price of the transition target base plan after a user has
subscribed to the student plan, the user is charged the active price of the
target plan as of the **first notification date** (30 days before their
transition renewal date). They aren't locked into the target plan's price from
when they originally signed up for the student plan.

### Concurrency and data freshness with etags

To prevent race conditions---such as scheduling a transition on a subscription
that was canceled or modified in another thread---pass the `etag` obtained from
your most recent `purchases.subscriptionsv2.get` call. If the purchase state has
changed on Google Play's backend, the call returns an
`HTTP 400 FAILED_PRECONDITION` error.

## Real-Time Developer Notifications (RTDN)

When a plan transition is scheduled, enters the notification window, or is
canceled, Google Play sends a [`SubscriptionNotification`](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) with
`notificationType` set to **`21`** (`SUBSCRIPTION_PLAN_TRANSITION_UPDATED`):

```json
{
  "version": "1.0",
  "packageName": "com.example.myapp",
  "eventTimeMillis": "1740000000000",
  "subscriptionNotification": {
    "version": "1.0",
    "notificationType": 21,
    "purchaseToken": "SUBSCRIPTION_PURCHASE_TOKEN"
  }
}
```

When receiving notification type `21`, query
[purchases.subscriptionsv2.get](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) to fetch the updated
`planTransitionDetails` and sync your database.

Google Play doesn't send notification type `21` when the transition executes at
the renewal date. Instead, it sends the standard renewal notification,
`SUBSCRIPTION_RENEWED` (`notificationType` **`2`**).

Google Play preserves the original `purchaseToken` through the transition, even
when the user transitions to a base plan in a different product. Google Play
doesn't issue a new purchase token and doesn't set `linkedPurchaseToken`, so
you should continue to use the existing token to identify the purchase.

After the transition executes, the contents of `lineItems` in the
`purchases.subscriptionsv2.get` response depend on whether the target base plan
is in the same product or a different product:

- **Same-product transition:** `lineItems` contains a single item. Its `offerDetails.basePlanId` is updated to the target base plan, and its `autoRenewingPlan.planTransitionDetails.transitionInfo.transitionState` is `COMPLETED`.
- **Cross-product transition:** `lineItems` contains two items:
  - The line item for the original product, which is now expired. Its `autoRenewingPlan.autoRenewEnabled` is `false`, and its `autoRenewingPlan.planTransitionDetails.transitionInfo.transitionState` is `COMPLETED`.
  - A new active line item for the target `productId` and `offerDetails.basePlanId`. Its `autoRenewingPlan.autoRenewEnabled` is `true`.

## What's next

- [Test transition plans](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#test-transition-plans)
- [About subscriptions](https://developer.android.com/google/play/billing/subscriptions.md.txt)
- [Subscription purchase lifecycle](https://developer.android.com/google/play/billing/lifecycle/subscriptions.md.txt)
- [Real-time developer notifications reference](https://developer.android.com/google/play/billing/rtdn-reference.md.txt)