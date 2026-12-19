---
title: https://developer.android.com/google/play/billing/rtdn-reference
url: https://developer.android.com/google/play/billing/rtdn-reference
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/llms.txt

This document lists and describes the types of [Real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready.md.txt#configure-rtdn) that you can receive from
Google Play.

> [!NOTE]
> **Note:** You must call the [Google Play Developer API](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) after receiving Real-time developer notifications to get the complete status and update your own backend state. These notifications tell you only that the purchase state changed. They do not give you complete information about the purchase.

## Encoding

Each publish made to a Cloud Pub/Sub topic contains a single base64-encoded data
field and a map of message attributes.

```json
{
  "message": {
    "attributes": {
      "is_test_purchase": "false"
    },
    "data": "eyAidmVyc2lvbiI6IHN0cmluZywgInBhY2thZ2VOYW1lIjogc3RyaW5nLCAiZXZlbnRUaW1lTWlsbGlzIjogbG9uZywgIm9uZVRpbWVQcm9kdWN0Tm90aWZpY2F0aW9uIjogT25lVGltZVByb2R1Y3ROb3RpZmljYXRpb24sICJzdWJzY3JpcHRpb25Ob3RpZmljYXRpb24iOiBTdWJzY3JpcHRpb25Ob3RpZmljYXRpb24sICJ0ZXN0Tm90aWZpY2F0aW9uIjogVGVzdE5vdGlmaWNhdGlvbiB9",
    "messageId": "136969346945"
  },
  "subscription": "projects/myproject/subscriptions/mysubscription"
}
```

> [!NOTE]
> **Note:** The `messageId` field is a unique identifier for the notification. However, it's recommended that you check the uniqueness of these IDs to avoid processing duplicate notifications and making redundant backend API calls, which helps optimize your API quota usage.

> [!CAUTION]
> **Caution:** Google Play may add new fields to the notification data and new message attributes over time. Don't strictly parse the Cloud Pub/Sub message or the decoded `DeveloperNotification`. Make sure your backend accepts messages that contain fields or attributes it doesn't recognize, for example by configuring your JSON parser to ignore unknown fields.

### Message attributes

If you set a [dedicated topic for license test purchases](https://developer.android.com/google/play/billing/getting-ready.md.txt#test-topic-routing),
notifications include the following message attribute:

| Attribute | Value | Description |
|---|---|---|
| is_test_purchase | string | "true" if the notification relates to a license test purchase (one paid with a test payment method), or "false" otherwise. |

When you set a test topic, this attribute is present on all purchase-related
notifications sent to either topic. It isn't present on `testNotification`
messages, or on any notifications if you don't set a test topic.

You can use this attribute to identify test purchases without decoding the
message data, for example with [Cloud Pub/Sub subscription
filters](https://cloud.google.com/pubsub/docs/subscription-message-filter). To select test purchases, require
`attributes.is_test_purchase = "true"`. Because some messages don't include
the attribute, filters for production traffic should also accept messages
without it, for example
`NOT attributes:is_test_purchase OR attributes.is_test_purchase != "true"`.

After you decode the base64-encoded data field, the `DeveloperNotification`
contains the following fields:

```json
{
  "version": string,
  "packageName": string,
  "eventTimeMillis": long,
  "oneTimeProductNotification": OneTimeProductNotification,
  "subscriptionNotification": SubscriptionNotification,
  "voidedPurchaseNotification": VoidedPurchaseNotification,
  "pendingRefundReviewNotification": PendingRefundReviewNotification,
  "testNotification": TestNotification
}
```

These fields are described in the following table.

| Property name | Value | Description |
|---|---|---|
| version | string | The version of this notification. Initially, this is "1.0". This version is distinct from other version fields. |
| packageName | string | The package name of the application that this notification relates to (for example, \`com.some.thing\`). |
| eventTimeMillis | long | The timestamp when the event occurred, in milliseconds since the Epoch. |
| subscriptionNotification | SubscriptionNotification | If this field is present, then this notification is related to a subscription, and this field contains additional information related to the subscription. Note that this field is mutually exclusive with pendingRefundReviewNotification, oneTimeProductNotification, voidedPurchaseNotification, and testNotification. |
| oneTimeProductNotification | OneTimeProductNotification | If this field is present, then this notification is related to a one-time purchase, and this field contains additional information related to the purchase. Note that this field is mutually exclusive with pendingRefundReviewNotification, subscriptionNotification, voidedPurchaseNotification, and testNotification. |
| voidedPurchaseNotification | VoidedPurchaseNotification | If this field is present, then this notification is related to a voided purchase, and this field contains additional information related to the voided purchase. Note that this field is mutually exclusive with pendingRefundReviewNotification, oneTimeProductNotification, subscriptionNotification, and testNotification. |
| pendingRefundReviewNotification | PendingRefundReviewNotification | If this field is present, this notification relates to a chargeback request for which you can suggest a resolution. Respond to this notification by calling the \`ReviewRefund\` API. Note that this field is mutually exclusive with subscriptionNotification, oneTimeProductNotification, voidedPurchaseNotification, and testNotification. |
| testNotification | TestNotification | If this field is present, then this notification is related to a test publish. These are sent only through the Google Play Developer Console. Note that this field is mutually exclusive with pendingRefundReviewNotification, oneTimeProductNotification, subscriptionNotification, and voidedPurchaseNotification. |

## SubscriptionNotification

A `SubscriptionNotification` contains the following fields:

```json
{
  "version": string,
  "notificationType": int,
  "purchaseToken": string
}
```

| Property name | Value | Description |
|---|---|---|
| version | string | The version of this notification. Initially, this is "1.0". This version is distinct from other version fields. |
| notificationType | int | The notificationType for a subscription can have the following values: - (1) SUBSCRIPTION_RECOVERED - A subscription was recovered from account hold or resumed from pause. - (2) SUBSCRIPTION_RENEWED - An active subscription was renewed. - (3) SUBSCRIPTION_CANCELED - A subscription was either voluntarily or involuntarily cancelled. For voluntary cancellation, sent when the user cancels. - (4) SUBSCRIPTION_PURCHASED - A new subscription was purchased. - (5) SUBSCRIPTION_ON_HOLD - A subscription has entered account hold (if enabled). - (6) SUBSCRIPTION_IN_GRACE_PERIOD - A subscription has entered grace period (if enabled). - (7) SUBSCRIPTION_RESTARTED - User has restored their subscription from **Play \> Account \> Subscriptions** or from within your app. The subscription was canceled but had not expired yet when the user restores. For more information, see [Restore prior to expiration](https://developer.android.com/google/play/billing/lifecycle/subscriptions.md.txt#restore). - (8) SUBSCRIPTION_PRICE_CHANGE_CONFIRMED (DEPRECATED) - A subscription price change has successfully been confirmed by the user. - (9) SUBSCRIPTION_DEFERRED - A subscription's recurrence time has been extended. - (10) SUBSCRIPTION_PAUSED - A subscription has been paused. - (11) SUBSCRIPTION_PAUSE_SCHEDULE_CHANGED - A subscription pause schedule has been changed. - (12) SUBSCRIPTION_REVOKED - A subscription has been revoked from the user before the expiration time. - (13) SUBSCRIPTION_EXPIRED - A subscription has expired. - (17) SUBSCRIPTION_ITEMS_CHANGED - An item in a subscription bundle has been changed. - (18) SUBSCRIPTION_CANCELLATION_SCHEDULED - A cancellation for an installment subscription has been scheduled to take effect at the end of the commitment period. - (19) SUBSCRIPTION_PRICE_CHANGE_UPDATED - A subscription item's price change details are updated. - (20) SUBSCRIPTION_PENDING_PURCHASE_CANCELED - A pending transaction of a subscription has been canceled. - (21) SUBSCRIPTION_PLAN_TRANSITION_UPDATED - A subscription plan transition was scheduled, entered the in-progress notification window, or was canceled (for example, when you schedule a [subscription plan transition](https://developer.android.com/google/play/billing/subscription-transition-plans.md.txt) or when a user accepts a [retention offer](https://developer.android.com/google/play/billing/retention-offers.md.txt)). This notification isn't sent when the transition takes effect at renewal; in that case, Google Play sends SUBSCRIPTION_RENEWED (2) and preserves the existing purchase token. - (22) SUBSCRIPTION_PRICE_STEP_UP_CONSENT_UPDATED - A subscription's [consent period for price step-up](https://developer.android.com/google/play/billing/lifecycle/subscriptions.md.txt#price-stepup-consent) has begun or the user has provided consent for the price step-up. This RTDN is sent only for subscriptions in a region where price step-up is required. |
| purchaseToken | string | The token provided to the user's device when the subscription was purchased. |

### Example

Here's an example of a notification for a new subscription purchase:

```json
{
  "version":"1.0",
  "packageName":"com.some.thing",
  "eventTimeMillis":"1503349566168",
  "subscriptionNotification":
  {
    "version":"1.0",
    "notificationType":4,
    "purchaseToken":"PURCHASE_TOKEN"
  }
}
```

## OneTimeProductNotification

> [!NOTE]
> **Note:** A `OneTimeProductNotification` is sent only if you've chosen to receive one-time product purchase events. For more information, see [Enable real-time
> developer notifications for your app](https://developer.android.com/google/play/billing/getting-ready#enable-rtdn "Real-time developer notifications").

A `OneTimeProductNotification` contains the following fields:

```json
{
  "version": string,
  "notificationType": int,
  "purchaseToken": string,
  "sku": string
}
```

| Property Name | Value | Description |
|---|---|---|
| version | string | The version of this notification. Initially, this will be "1.0". This version is distinct from other version fields. |
| notificationType | int | The type of notification. It can have the following values: - (1) ONE_TIME_PRODUCT_PURCHASED - A one-time product was successfully purchased by a user. - (2) ONE_TIME_PRODUCT_CANCELED - A one-time product purchase or granted reward has been canceled or revoked. - (3) ONE_TIME_PRODUCT_REWARDED - A one-time product entitlement was granted to a user through [Play Games Rewards](https://developer.android.com/games/rewards.md.txt). This notification is sent only when you select **Subscriptions, voided purchases, and all one-time products** in the Google Play Console. If a reward isn't acknowledged within three days, Google Play revokes the entitlement and sends `ONE_TIME_PRODUCT_CANCELED`. |
| purchaseToken | string | The token provided to the user's device when the user made the purchase or received the reward. |
| sku | string | The one-time product ID (for example, "sword_001"). |

> [!NOTE]
> **Note:** Play Games Rewards grants don't generate an `orderId` in client [`Purchase`](https://developer.android.com/reference/com/android/billingclient/api/Purchase.md.txt) objects or [`purchases.productsv2.getproductpurchasev2`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.productsv2/getproductpurchasev2) responses. Use `purchaseToken` as your unique identifier, and handle `ONE_TIME_PRODUCT_REWARDED` notifications separately from paid purchase revenue and payer accounting.

For more information about handling Play Games Rewards on your backend and
testing with Play Billing Lab, see [Handle Play Games Rewards](https://developer.android.com/google/play/billing/lifecycle/one-time.md.txt#rewards)
and [Test Rewards](https://developer.android.com/games/test-rewards.md.txt).

### Examples

Here's an example of a notification for a new one-time purchase:

```json
{
  "version":"1.0",
  "packageName":"com.some.thing",
  "eventTimeMillis":"1503349566168",
  "oneTimeProductNotification":
  {
    "version":"1.0",
    "notificationType":1,
    "purchaseToken":"PURCHASE_TOKEN",
    "sku":"my.sku"
  }
}
```

Here's an example of a notification for a Play Games Rewards grant:

```json
{
  "version":"1.0",
  "packageName":"com.some.thing",
  "eventTimeMillis":"1503349566168",
  "oneTimeProductNotification":
  {
    "version":"1.0",
    "notificationType":3,
    "purchaseToken":"PURCHASE_TOKEN",
    "sku":"my.sku"
  }
}
```

## VoidedPurchaseNotification

A `VoidedPurchaseNotification` contains the following fields:

| Property Name | Value | Description |
|---|---|---|
| `purchaseToken` | `string` | The token associated with the purchase that has been voided. This information is provided to the developer when a new purchase occurs. |
| `orderId` | `string` | The unique order ID associated with the transaction that has been voided. For one time purchases, this represents the only order ID generated for the purchase. For auto-renewing subscriptions, a new order ID is generated for each renewal transaction. |
| `productType` | `int` | The `productType` for a voided purchase can have the following values: - (1) `PRODUCT_TYPE_SUBSCRIPTION` - A subscription purchase has been voided. - (2) `PRODUCT_TYPE_ONE_TIME` - A one-time purchase has been voided. |
| `refundType` | `int` | The `refundType` for a voided purchase can have the following values: - (1) `REFUND_TYPE_FULL_REFUND` - The purchase has been fully voided. - (2) `REFUND_TYPE_QUANTITY_BASED_PARTIAL_REFUND` - The purchase has been partially voided by a quantity-based partial refund, applicable only to multi-quantity purchases. A purchase can be partially voided multiple times. Note when the remaining total quantity of a multi-quantity purchase is refunded, the `refundType` will be `REFUND_TYPE_FULL_REFUND`. |

### Example

Here's an example of a notification for a new voided purchase:

```json
{
  "version":"1.0",
  "packageName":"com.some.app",
  "eventTimeMillis":"1503349566168",
  "voidedPurchaseNotification":
  {
    "purchaseToken":"PURCHASE_TOKEN",
    "orderId":"GS.0000-0000-0000",
    "productType":1
    "refundType":1
  }
}
```

### Consuming VoidedPurchaseNotification

When your RTDN client receives a `VoidedPurchaseNotification`, note the
following information:

- **`packageName`**: Identifies the app.
- **`eventTimeMillis`**: Informs you of the time the status change occurred.
- **`purchaseToken`**: The token provided to the user's device when the product was purchased.
- **`orderId`**: Identifies the order associated with the voided transaction.
- **`productType`**: Indicates if the voided purchase was an in-app purchase or a subscription.
- **`refundType`**: Specifies the type of refund that voided the purchase.

> [!TIP]
> **Tip:** If you only need to locate the right purchase and order for entitlement adjustments, the information provided in the `VoidedPurchaseNotification` is sufficient. For additional data about voided purchases, use the [Google Play
> Voided Purchases API](https://developers.google.com/android-publisher/voided-purchases). This API provides a pull model for retrieving voided purchase data within a specified timestamp range.

> [!NOTE]
> **Note:** For partially voided multi-quantity purchases, the `refundableQuantity` field provided by [`purchases.productsv2`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.productsv2) contains the remaining number of purchased products that have not been voided.

## PendingRefundReviewNotification

A `PendingRefundReviewNotification` is sent when a user requests a chargeback
for a purchase, and the request requires developer review. When you
receive this notification, you should evaluate the request and provide a refund
suggestion and purchase usage evidence within 24 hours by calling the
[`ReviewRefund`](https://developers.google.com/android-publisher/api-ref/rest/v3/orders/reviewrefund) API.

> [!NOTE]
> **Note:** Pending reviews support only `CHARGEBACK` as the refund reason.

A `PendingRefundReviewNotification` contains the following fields:

```json
{
  "version": string,
  "pendingRefundToken": string,
  "orderId": string,
  "refundReason": int,
  "obfuscatedAccountId": string,
  "obfuscatedProfileId": string
}
```

| Property name | Value | Description |
|---|---|---|
| version | string | The version of this notification. Initially, this is "1.0". This version is distinct from other version fields. |
| pendingRefundToken | string | A unique token that identifies the pending refund request under review. Pass this token when calling the [ReviewRefund API](https://developers.google.com/android-publisher/api-ref/rest/v3/orders/reviewrefund). |
| orderId | string | The order ID of the purchase that is subject to the pending refund review. |
| refundReason | int | The reason for the refund request. Pending reviews support only `CHARGEBACK` (7) as a refund reason. Your code should handle new reasons as they become available. |
| obfuscatedAccountId | string | (If applicable) The obfuscated developer-specified user account ID that was supplied when the purchase was made. |
| obfuscatedProfileId | string | (If applicable) The obfuscated developer-specified profile ID that was supplied when the purchase was made. |

### Example

Here's an example of a pending refund review notification:

```json
{
  "version":"1.0",
  "packageName":"com.some.thing",
  "eventTimeMillis":"1503350156918",
  "pendingRefundReviewNotification":
  {
    "version":"1.0",
    "pendingRefundToken":"example-token",
    "orderId":"GPA.1234-5678-9012-34567",
    "refundReason":7,
    "obfuscatedAccountId":"user-account-id",
    "obfuscatedProfileId":"user-profile-id"
  }
}
```

## TestNotification

Google Play sends a `TestNotification` when you click **Send test
notification** for the default topic or the license test topic in the
[Google Play Console](https://developer.android.com/google/play/billing/getting-ready.md.txt#enable-rtdn "Real-time developer notifications"). Test notifications don't include
the `is_test_purchase` attribute.

A `TestNotification` contains the following fields:

```json
{
  "version": string
}
```

| Property name | Value | Description |
|---|---|---|
| version | string | The version of this notification. Initially, this is "1.0". This version is distinct from other version fields. |

### Example

Here's an example of a test notification:

```json
{
  "version":"1.0",
  "packageName":"com.some.thing",
  "eventTimeMillis":"1503350156918",
  "testNotification":
  {
    "version":"1.0"
  }
}
```