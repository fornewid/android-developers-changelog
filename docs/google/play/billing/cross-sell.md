---
title: https://developer.android.com/google/play/billing/cross-sell
url: https://developer.android.com/google/play/billing/cross-sell
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/llms.txt

By default, Google Play's billing system restricts one-time products and
subscriptions so they can only be queried and sold within the Android app
(`packageName`) that defines them in the Google Play Console.

**Cross-sell** lets an authorized **hosting app** query, display, and sell
products that belong to another **owning app**:

- **Owning app:** The app where the one-time product or subscription is created, priced, and managed in the Google Play Console. The owning app is the merchant of record for the product, receives [Real-time developer notifications (RTDN)](https://developer.android.com/google/play/billing/rtdn-reference.md.txt) events, and handles server-side purchase verification, acknowledgment or consumption, and entitlement delivery.
- **Hosting app:** The app where the user is browsing and initiating checkout. The hosting app queries the owning app's catalog, displays the product details, and launches the Google Play's billing system purchase flow on behalf of the owning app.

For example, a developer publishes both a jogging app and a yoga app, and offers
a "Fit and relaxed" subscription in the jogging app that unlocks premium content
in both apps. With cross-sell, users of the yoga app (the hosting app) can
subscribe to the "Fit and relaxed" subscription without leaving the yoga app,
even though the subscription is defined in the jogging app (the owning app).

Key benefits of cross-sell include:

- **Multi-app ecosystems:** Let users purchase multi-app subscription bundles across sibling apps without duplicating product catalogs.
- **Sibling app distribution:** Surface catalog items from your other apps directly within your app's checkout experience.
- **Native fulfillment:** Process transactions using Google Play's billing system security, payment processing, and server-side RTDN.
- **Cross-app subscription replacement:** Let users upgrade, downgrade, or switch from a subscription in one sibling app to a subscription in another, using the standard [replacement modes](https://developer.android.com/google/play/billing/subscriptions.md.txt#replacement-modes).

## Considerations and eligibility

Before you integrate cross-sell, review the following requirements and
limitations:

- **Developer account eligibility:** Cross-sell supports selling products across apps managed by the same developer account. Both the owning app and the hosting app must belong to that account.
- **Play Billing Library version:** Only the hosting app must use Google Play Billing Library version 9.2.1 or higher. The owning app can continue to use an earlier Google Play Billing Library version, and it doesn't need to be installed on the user's device for the user to complete a cross-sell purchase in the hosting app.
- **Catalog pricing:** Pricing is governed strictly by the **owning app** in the Google Play Console. A hosting app can't apply custom markups or override the owning app's regional prices.
- **Server-side purchase processing required:** Cross-sell purchases behave
  differently in the hosting app and the owning app when you call
  [`queryPurchasesAsync()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#queryPurchasesAsync(com.android.billingclient.api.QueryPurchasesParams,%20com.android.billingclient.api.PurchasesResponseListener)):

  - **Hosting app:** `queryPurchasesAsync()` doesn't return cross-sell purchases.
  - **Owning app:** `queryPurchasesAsync()` returns cross-sell purchases as out-of-app purchases. As with other purchases made outside your app, call `queryPurchasesAsync()` in the owning app when it starts and when it resumes. For details, see [Detect and process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process).

  Because the owning app might not be installed or opened soon after the
  purchase, you must still verify, grant entitlements for, and acknowledge or
  consume cross-sell purchases on your backend server using RTDN and the
  Google Play Developer API for timely fulfillment.

## Request cross-sell authorization

Cross-sell is authorized separately for each pair of owning app and hosting
app. You can't currently configure cross-sell authorization yourself in the
Google Play Console. To enable cross-sell between an owning app and a
hosting app, contact your Google Play partner manager.

## Add the Play Billing Library dependency

Add Google Play Billing Library version 9.2.1 or higher to your hosting
app's `build.gradle` file:

```kotlin
dependencies {
    val billingVersion = "9.2.1"
    implementation("com.android.billingclient:billing:$billingVersion")
    // Optional: Kotlin extensions and coroutines support
    implementation("com.android.billingclient:billing-ktx:$billingVersion")
}
```

## Query cross-sell products

To display cross-sell products in your hosting app, first check that the
user's device supports cross-sell, and then query the product details from the
owning app's catalog.

### Check that cross-sell is supported

Not every device supports cross-sell. Before you query cross-sell products, we
recommend checking for support by calling
[`isFeatureSupported()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#isFeatureSupported(java.lang.String)) with
`BillingClient.FeatureType.CROSS_SELL`. If the response code is
`BillingResponseCode.FEATURE_NOT_SUPPORTED`, hide your cross-sell
merchandising UI and don't query cross-sell products.

### Kotlin

```kotlin
val billingResult = billingClient.isFeatureSupported(BillingClient.FeatureType.CROSS_SELL)
if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
    // Cross-sell is supported. Query cross-sell products.
} else {
    // Cross-sell isn't supported. Hide cross-sell merchandising UI.
}
```

### Java

```java
BillingResult billingResult =
    billingClient.isFeatureSupported(BillingClient.FeatureType.CROSS_SELL);
if (billingResult.getResponseCode() == BillingClient.BillingResponseCode.OK) {
    // Cross-sell is supported. Query cross-sell products.
} else {
    // Cross-sell isn't supported. Hide cross-sell merchandising UI.
}
```

### Query products from the owning app

To fetch one-time products or subscriptions that belong to an external owning
app, call [`setProductPackageName()`](https://developer.android.com/reference/com/android/billingclient/api/QueryProductDetailsParams.Builder.md.txt#setProductPackageName(java.lang.String))
on [`QueryProductDetailsParams.Builder`](https://developer.android.com/reference/com/android/billingclient/api/QueryProductDetailsParams.Builder.md.txt)
and pass the owning app's `packageName`.

The package name applies to every product in the request, so each query can
return products from only one owning app. To display your hosting app's own
products alongside cross-sell products, make a separate
`queryProductDetailsAsync()` call without `setProductPackageName()`.

When you specify `setProductPackageName()`, each returned
[`ProductDetails`](https://developer.android.com/reference/com/android/billingclient/api/ProductDetails.md.txt)
object includes seller branding metadata that you can use in your merchandising
UI:

- `getPackageName()`: The package name of the owning app (for example, `"com.fitness.jogging"`).
- `getPackageDisplayName()`: The localized app title of the owning app (for example, `"Jogging Studio"`).
- `getIconUrl()`: The URL of the owning app's icon.

The following example shows how to query a subscription owned by another app:

### Kotlin

```kotlin
val productList = listOf(
    QueryProductDetailsParams.Product.newBuilder()
        .setProductId("premium_workout_bundle")
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
)

val params = QueryProductDetailsParams.newBuilder()
    .setProductList(productList)
    .setProductPackageName("com.fitness.jogging") // Owning app package name
    .build()

billingClient.queryProductDetailsAsync(params) { billingResult, queryProductDetailsResult ->
    if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
        for (details in queryProductDetailsResult.productDetailsList) {
            val ownerPackage = details.packageName // e.g., "com.fitness.jogging"
            val brandName = details.packageDisplayName // e.g., "Jogging Studio"
            val iconUrl = details.iconUrl // e.g., "https://..."
            // Render merchandising UI with owning app branding
        }
    }
}
```

### Java

```java
ImmutableList<QueryProductDetailsParams.Product> productList = ImmutableList.of(
    QueryProductDetailsParams.Product.newBuilder()
        .setProductId("premium_workout_bundle")
        .setProductType(BillingClient.ProductType.SUBS)
        .build()
);

QueryProductDetailsParams params = QueryProductDetailsParams.newBuilder()
    .setProductList(productList)
    .setProductPackageName("com.fitness.jogging") // Owning app package name
    .build();

billingClient.queryProductDetailsAsync(params, (billingResult, queryProductDetailsResult) -> {
    if (billingResult.getResponseCode() == BillingClient.BillingResponseCode.OK) {
        for (ProductDetails details : queryProductDetailsResult.getProductDetailsList()) {
            String ownerPackage = details.getPackageName(); // e.g., "com.fitness.jogging"
            String brandName = details.getPackageDisplayName(); // e.g., "Jogging Studio"
            String iconUrl = details.getIconUrl(); // e.g., "https://..."
            // Render merchandising UI with owning app branding
        }
    }
});
```

## Launch the purchase flow

When launching the purchase flow for a cross-sell product, we strongly
recommend attaching an obfuscated user identifier by calling
[`setObfuscatedAccountId()`](https://developer.android.com/reference/com/android/billingclient/api/BillingFlowParams.Builder.md.txt#setObfuscatedAccountId(java.lang.String))
on [`BillingFlowParams.Builder`](https://developer.android.com/reference/com/android/billingclient/api/BillingFlowParams.Builder.md.txt).

A cross-sell purchase is initiated from the hosting app, but the product
catalog and backend notifications belong to the owning app. Neither RTDN nor
the Google Play Developer API identifies the hosting app, so the
obfuscated account ID is the recommended way for your backend to link the
purchase to the right user account. When you choose this value:

- Use an identifier that your backend can resolve to the same user account in both the hosting app and the owning app, such as a hashed version of the user's internal account ID.
- Don't include personally identifiable information (PII), such as an email address, in plain text.

Your backend reads this value from the `obfuscatedExternalAccountId` field of
the Google Play Developer API response when it
[processes the purchase](https://developer.android.com/google/play/billing/cross-sell.md.txt#process-purchases). For more information, see
[Attach user identifiers](https://developer.android.com/google/play/billing/integrate.md.txt#user-identifiers).

### Kotlin

```kotlin
val billingFlowParams = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(
        listOf(
            BillingFlowParams.ProductDetailsParams.newBuilder()
                .setProductDetails(productDetails)
                .setOfferToken(selectedOfferToken)
                .build()
        )
    )
    .setObfuscatedAccountId(hashedUserInternalId) // Strongly recommended for backend attribution
    .build()

billingClient.launchBillingFlow(activity, billingFlowParams)
```

### Java

```java
BillingFlowParams billingFlowParams = BillingFlowParams.newBuilder()
    .setProductDetailsParamsList(
        ImmutableList.of(
            BillingFlowParams.ProductDetailsParams.newBuilder()
                .setProductDetails(productDetails)
                .setOfferToken(selectedOfferToken)
                .build()
        )
    )
    .setObfuscatedAccountId(hashedUserInternalId) // Strongly recommended for backend attribution
    .build();

billingClient.launchBillingFlow(activity, billingFlowParams);
```

### Replace a subscription from a sibling app

After cross-sell is authorized between the owning app and the hosting app, you
can replace a user's existing subscription in one app with a subscription from
the other. Because `queryPurchasesAsync()` in the hosting app doesn't return
purchases from the sibling app, retrieve the old subscription's `purchaseToken`
from your shared backend. Then pass it to
[`setOldPurchaseToken()`](https://developer.android.com/reference/com/android/billingclient/api/BillingFlowParams.SubscriptionUpdateParams.Builder.md.txt#setOldPurchaseToken(java.lang.String)) on
[`SubscriptionUpdateParams.Builder`](https://developer.android.com/reference/com/android/billingclient/api/BillingFlowParams.SubscriptionUpdateParams.Builder.md.txt), set a standard
[replacement mode](https://developer.android.com/google/play/billing/subscriptions.md.txt#replacement-modes), and add the `SubscriptionUpdateParams` to your
`BillingFlowParams`.

### Merchant of record and payment routing

During checkout, Google Play handles merchant attribution and routing as
follows:

- **Merchant routing:** Purchase funds route to the merchant account of the **owning app**.
- **EEA and UK transactions:** For transactions in the European Economic Area (EEA) and the United Kingdom (UK), Google Commerce Ltd remains the Merchant of Record.

## Process cross-sell purchases on your server

> [!CAUTION]
> **Caution:** Cross-sell purchases completed in a hosting app are **not** returned by subsequent calls to `queryPurchasesAsync()` in the hosting app. The owning app's `queryPurchasesAsync()` calls return them as out-of-app purchases, but the owning app might not run soon after the purchase. You must process, verify, and acknowledge or consume cross-sell purchases on your backend server using [Real-time developer notifications (RTDN)](https://developer.android.com/google/play/billing/rtdn-reference.md.txt) and the [Google Play Developer API](https://developers.google.com/android-publisher).

When a user completes a cross-sell purchase in the hosting app:

1. **Immediate client callback:** If the hosting app is active, its
   [`PurchasesUpdatedListener.onPurchasesUpdated()`](https://developer.android.com/reference/com/android/billingclient/api/PurchasesUpdatedListener.md.txt#onPurchasesUpdated(com.android.billingclient.api.BillingResult,%20java.util.List%3Ccom.android.billingclient.api.Purchase%3E))
   callback receives the purchase result and `purchaseToken`. Send the
   `purchaseToken` and the owning app's package name
   (`ProductDetails.getPackageName()`) to your backend so it can verify the
   purchase and grant access immediately, instead of waiting for the RTDN.
   Don't grant entitlements in the hosting app until your backend confirms the
   purchase.

   > [!IMPORTANT]
   > **Important:** Don't call [`acknowledgePurchase()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#acknowledgePurchase(com.android.billingclient.api.AcknowledgePurchaseParams,com.android.billingclient.api.AcknowledgePurchaseResponseListener)) or [`consumeAsync()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#consumeAsync(com.android.billingclient.api.ConsumeParams,com.android.billingclient.api.ConsumeResponseListener)) from the hosting app for a cross-sell purchase. These calls aren't supported for cross-sell purchases and fail. You must acknowledge or consume cross-sell purchases from your backend using the Google Play Developer API.

2. **Real-time developer notifications (RTDN):** Google Play sends an RTDN event
   (`OneTimeProductNotification` or `SubscriptionNotification`) to the Cloud
   Pub/Sub topic configured for the **owning app**.

3. **Backend verification and entitlement:** Your backend server must query the
   Google Play Developer API using the **owning app's** `packageName` and
   the `purchaseToken`:

   - For one-time products, call [`purchases.products.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.products/get).
   - For subscriptions, call [`purchases.subscriptionsv2.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get). Use the `obfuscatedExternalAccountId` field in the response to match the purchase to the user's account and grant entitlements.
4. **Acknowledge or consume within 3 days:** Acknowledge non-consumable
   one-time products ([`purchases.products.acknowledge`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.products/acknowledge))
   and subscriptions ([`purchases.subscriptions.acknowledge`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptions/acknowledge)),
   or consume consumable products ([`purchases.products.consume`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.products/consume))
   from your backend using the **owning app's** `packageName` within three
   days so the purchase isn't automatically refunded. For details, see
   [Detect and process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process) and
   [One-time product purchase lifecycle](https://developer.android.com/google/play/billing/lifecycle/one-time.md.txt#process).

### Handle later purchase lifecycle events

After the initial purchase, all later lifecycle events for a cross-sell
purchase route only to the owning app. These events include pending purchase
completions, subscription renewals, cancellations, refunds, and voided
purchases. Google Play sends the RTDN events for them to the Cloud Pub/Sub topic
configured for the **owning app** , and the hosting app isn't involved. Handle
these events on your backend by calling the Google Play Developer API
with the owning app's `packageName`, the same way that you handle purchases
made in the owning app.

## Test your cross-sell integration

To learn how to set up license testers, testing tracks, and test payment
methods for cross-sell purchases, see [Test cross-sell purchases](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#cross-sell).

## Financial reporting and order management

Cross-sell purchases are associated with the **owning app** where the product is
published, while retaining attribution for the **hosting app** that initiated
the sale:

| Report or system | Attributed app package | Details |
|---|---|---|
| **Earnings report and payouts** | Owning app and hosting app | Revenue and payouts settle to the owning app's merchant account. The **Package ID** column records the hosting app's package name, and the hosting app will show up in the `selling_app_package_name` column. |
| **Order management** | Owning app and hosting app | Orders are managed under the owning app in the Google Play Console and record the initiating hosting app. |