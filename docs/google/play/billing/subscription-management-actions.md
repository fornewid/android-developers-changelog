---
title: https://developer.android.com/google/play/billing/subscription-management-actions
url: https://developer.android.com/google/play/billing/subscription-management-actions
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/llms.txt

Users typically manage their Google Play subscriptions from the Google Play
subscriptions center. Using the Google Play Billing Library, your app can
allow users to perform subscription management actions directly from within
your app, such as canceling, restoring, or consenting to a price step-up.

When you use this feature, you present the available actions in your app's UI.
When the user selects an action, your app launches a Google Play-owned dialog to
complete the action. You control when and where the flow starts, while Google
Play controls the dialog and its content.

## Choose a subscription management method

Your app has three ways to handle subscription management:

| Method | Do users need to leave your app to manage their subscription? | Who designs the entry point |
|---|---|---|
| **Subscription management actions** | No | You (you build the UI) |
| **[In-app messaging](https://developer.android.com/google/play/billing/subscriptions.md.txt#in-app-messaging)** | No | Google Play (snackbar) |
| **[Deep link](https://developer.android.com/google/play/billing/subscriptions.md.txt#link-specific)** | Yes | You (link), then the Google Play subscriptions center |

With in-app messaging, you choose when to call `showInAppMessages()`, and Google
Play decides whether a message is needed. Use the deep link as a fallback when
`getAvailableSubscriptionManagementActions()` returns an empty set for a
purchase or the flow returns `FEATURE_NOT_SUPPORTED`.

> [!NOTE]
> **Note:** After a subscription management action completes or your app receives an in-app messaging response, call `queryPurchasesAsync()` to get the latest available actions for the purchase. You don't need to block subscription management actions while an in-app message might be displayed.

## Prerequisites

Before implementing subscription management actions, ensure that you meet the
following requirements:

- Your app uses Google Play Billing Library version 9.2.1 or higher. To update the dependency, see [Add the Google Play Billing Library
  dependency](https://developer.android.com/google/play/billing/integrate#dependency).
- You have an existing subscription integration with a connected [`BillingClient`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt) and [`PurchasesUpdatedListener`](https://developer.android.com/reference/com/android/billingclient/api/PurchasesUpdatedListener.md.txt).
- You have a purchase token for the subscription you want to manage.

> [!NOTE]
> **Note:** Subscription management actions are supported only on phone and tablet form factors.

> [!CAUTION]
> **Caution:** Your app controls the entry point to the cancellation flow. Make sure users can find and start cancellation, as required by [Google Play's subscriptions policy](https://support.google.com/googleplay/android-developer/answer/9900533).

## Definitions

- **Subscription management action:** An operation a user can perform on an existing subscription, represented by [`SubscriptionManagementAction`](https://developer.android.com/reference/com/android/billingclient/api/SubscriptionManagementActionFlowParams.SubscriptionManagementAction).
- **Available actions:** The actions you can offer for a particular purchase, returned by [`getAvailableSubscriptionManagementActions()`](https://developer.android.com/reference/com/android/billingclient/api/Purchase.md.txt#getAvailableSubscriptionManagementActions()). This set includes only actions that the subscription is eligible for and that the Play Store on the device supports.
- **Supported actions:** The actions supported by the Play Store on the device, returned by [`getSupportedSubscriptionManagementActions()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#getSupportedSubscriptionManagementActions()). Available actions already account for supported actions, so most apps don't need to call this method.
- **Cancel:** Turns off auto-renewal. The user retains access until the end of the current billing period. When your app launches the `CANCEL` action, the Google Play cancellation flow might include the same retention steps that users see in the subscriptions center, such as a pause offer or a cancellation survey. To avoid duplicating these steps, don't add your own retention steps before you launch the flow.
- **Restore:** Undoes a cancellation before the subscription expires. This is **not** restoring purchases on a new device. Expired subscriptions cannot be restored; you must launch a new purchase using [`launchBillingFlow()`](https://developer.android.com/reference/com/android/billingclient/api/BillingClient.md.txt#launchBillingFlow(android.app.Activity,com.android.billingclient.api.BillingFlowParams)).
- **Price step-up:** Consent to move from one offer phase to a higher-priced phase ([for example, free trial to paid in South Korea](https://developer.android.com/google/play/billing/lifecycle/subscriptions.md.txt#price-stepup-consent)), represented by the `CONFIRM_PRICE_STEP_UP` action.

## Implement subscription management actions

To implement subscription management actions, query and display the actions
available for each subscription, and launch the Google Play flow when the user
selects an action. Then handle the flow response and process the resulting
purchase updates. The following sections describe each step.

### 1. Query available actions for a subscription

To determine which actions are available for a specific subscription, retrieve
the [`Purchase`](https://developer.android.com/reference/com/android/billingclient/api/Purchase.md.txt) object using `queryPurchasesAsync()`.

For each `Purchase`, call `getAvailableSubscriptionManagementActions()`. This
returns the actions you can offer for this specific subscription. The set
includes only actions that the subscription is eligible for and that the Play
Store on the device supports, so you don't need to call
`getSupportedSubscriptionManagementActions()` or compare the two sets. You also
don't need to check the Google Play Store version on the device, because the
Google Play Billing Library handles Play Store compatibility for you.

The set reflects the current state of each subscription, so different
subscriptions can return different actions. For example, an auto-renewing
subscription can include `CANCEL`, while a canceled subscription that hasn't
expired yet can include `RESTORE` instead. If the set is empty, don't show in-app
action buttons for that subscription. Show the
[subscriptions center deep link](https://developer.android.com/google/play/billing/subscriptions.md.txt#link-specific) instead.

### Kotlin

```kotlin
fun loadManagementActions() {
    val params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build()

    billingClient.queryPurchasesAsync(params) { billingResult, purchases ->
        if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
            for (purchase in purchases) {
                // Actions that this specific subscription is eligible for,
                // based on its current state.
                val availableActions = purchase.availableSubscriptionManagementActions
                if (availableActions.isEmpty()) {
                    // No in-app actions for this subscription. Show a deep
                    // link to the Google Play subscriptions center instead.
                    showSubscriptionsCenterLink(purchase)
                } else {
                    displayManagementActions(purchase, availableActions)
                }
            }
        }
    }
}
```

### Java

```java
void loadManagementActions() {
    QueryPurchasesParams params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build();

    billingClient.queryPurchasesAsync(params, (billingResult, purchases) -> {
        if (billingResult.getResponseCode() == BillingClient.BillingResponseCode.OK) {
            for (Purchase purchase : purchases) {
                // Actions that this specific subscription is eligible for,
                // based on its current state.
                Set<SubscriptionManagementAction> availableActions =
                    purchase.getAvailableSubscriptionManagementActions();
                if (availableActions.isEmpty()) {
                    // No in-app actions for this subscription. Show a deep
                    // link to the Google Play subscriptions center instead.
                    showSubscriptionsCenterLink(purchase);
                } else {
                    displayManagementActions(purchase, availableActions);
                }
            }
        }
    });
}
```

> [!NOTE]
> **Note:** If the user changes their subscription on another device, your `PurchasesUpdatedListener` receives an `onPurchasesUpdated()` callback with the updated `Purchase` object and its current set of available actions. Use this callback to refresh your management UI, as described in [Process purchase updates](https://developer.android.com/google/play/billing/subscription-management-actions.md.txt#process-updates).

### 2. Display available actions

Render a button or menu item only for actions present in the set returned by
`getAvailableSubscriptionManagementActions()`. The set can include the following
actions:

- `CANCEL`
- `RESTORE`
- `CONFIRM_PRICE_STEP_UP`

> [!NOTE]
> **Note:** Prepaid plans never return actions, so the set is always empty for them.

### 3. Launch the flow

To launch the flow, build a [`SubscriptionManagementActionFlowParams`](https://developer.android.com/reference/com/android/billingclient/api/SubscriptionManagementActionFlowParams)
object and pass it to `launchSubscriptionManagementActionFlow()`. Call this
method on the main thread, and pass a non-null
`SubscriptionManagementActionFlowResponseListener`. If the listener is `null`,
the flow doesn't launch and your app doesn't receive a response.

You must provide the purchase token and the specific action. `build()` throws an
`IllegalArgumentException` if you don't set an action and a purchase token. For a
[subscription with add-ons](https://developer.android.com/google/play/billing/subscription-with-addons.md.txt), set the product ID of the base item.

Use the purchase token from a `Purchase` object returned by
`queryPurchasesAsync()`.

Disable your action button while a flow is open, and re-enable it when your
`SubscriptionManagementActionFlowResponseListener` is called.

If your local purchase state is stale---for example, the user already canceled
the subscription on another device---Google Play shows a dialog that tells the
user the action isn't available. When the user dismisses the dialog, your
listener receives `BillingResponseCode.USER_CANCELED`, and your
`PurchasesUpdatedListener` receives an `onPurchasesUpdated()` callback with the
latest set of available actions. You don't need to show your own error message.

### Kotlin

```kotlin
fun launchManagementAction(
    activity: Activity,
    purchase: Purchase,
    action: SubscriptionManagementAction
) {
    val params = SubscriptionManagementActionFlowParams.newBuilder()
        .setSubscriptionManagementAction(action)
        .setPurchaseToken(purchase.purchaseToken)
        .setProductId(purchase.products.first())
        .build()

    // Disable the action button here; re-enable it in the listener.
    billingClient.launchSubscriptionManagementActionFlow(activity, params) { response ->
        when (response.billingResult.responseCode) {
            BillingClient.BillingResponseCode.OK -> {
                // Action completed successfully. Wait for onPurchasesUpdated().
            }
            BillingClient.BillingResponseCode.USER_CANCELED -> {
                // The user backed out of the dialog, or the action was no longer
                // available because local purchase state was stale. Don't show an
                // error. Refresh your UI when onPurchasesUpdated() delivers the
                // latest available actions.
            }
            BillingClient.BillingResponseCode.FEATURE_NOT_SUPPORTED -> {
                // Device doesn't support the flow. Fall back to deep link.
            }
            BillingClient.BillingResponseCode.SERVICE_DISCONNECTED -> {
                // Reconnect to Play Billing and let the user retry.
            }
            BillingClient.BillingResponseCode.SERVICE_UNAVAILABLE,
            BillingClient.BillingResponseCode.ERROR -> {
                // A temporary problem occurred. Let the user try again.
            }
            else -> {
                // Other errors.
            }
        }
    }
}
```

### Java

```java
void launchManagementAction(
    Activity activity, Purchase purchase, SubscriptionManagementAction action) {
    SubscriptionManagementActionFlowParams params =
        SubscriptionManagementActionFlowParams.newBuilder()
            .setSubscriptionManagementAction(action)
            .setPurchaseToken(purchase.getPurchaseToken())
            .setProductId(purchase.getProducts().get(0))
            .build();

    // Disable the action button here; re-enable it in the listener.
    billingClient.launchSubscriptionManagementActionFlow(activity, params, response -> {
        int responseCode = response.getBillingResult().getResponseCode();
        if (responseCode == BillingClient.BillingResponseCode.OK) {
            // Action completed successfully. Wait for onPurchasesUpdated().
        } else if (responseCode == BillingClient.BillingResponseCode.USER_CANCELED) {
            // The user backed out of the dialog, or the action was no longer
            // available because local purchase state was stale. Don't show an
            // error. Refresh your UI when onPurchasesUpdated() delivers the
            // latest available actions.
        } else if (responseCode == BillingClient.BillingResponseCode.FEATURE_NOT_SUPPORTED) {
            // Device doesn't support the flow. Fall back to deep link.
        } else if (responseCode == BillingClient.BillingResponseCode.SERVICE_DISCONNECTED) {
            // Reconnect to Play Billing and let the user retry.
        } else if (responseCode == BillingClient.BillingResponseCode.SERVICE_UNAVAILABLE
            || responseCode == BillingClient.BillingResponseCode.ERROR) {
            // A temporary problem occurred. Let the user try again.
        } else {
            // Other errors.
        }
    });
}
```

### 4. Handle the response

The `SubscriptionManagementActionFlowResponseListener` is invoked on the main UI
thread with a `SubscriptionManagementActionFlowResponse`. Read the result with
`getBillingResult()` and handle the response.

### 5. Process purchase updates

When an action completes successfully, Google Play shows its own confirmation to
the user (a toast message for `CANCEL` and `RESTORE`, or a confirmation screen
for `CONFIRM_PRICE_STEP_UP`), so you don't need to show a separate success
message. Your `PurchasesUpdatedListener` also receives a callback with the
updated `Purchase` object.

- The purchase token stays the same for every action, including `RESTORE`. The callback updates the existing purchase; it doesn't create a new one.
- `isAutoRenewing()` changes after a cancel or restore action. After a successful cancel, `isAutoRenewing()` returns `false`. After a successful restore, it returns `true`.
- `getAvailableSubscriptionManagementActions()` reflects the new state (for example, after a successful cancel, `RESTORE` might become available).
- **Do not re-grant or re-acknowledge** the purchase if you already know the purchase token. Make your purchase handling idempotent by purchase token.
- For a successful cancellation, the user retains their entitlement until the end of the billing period. Don't revoke access immediately.
- The `purchases` list passed to `onPurchasesUpdated()` can be `null` or empty. In that case, call `queryPurchasesAsync()` to get the latest purchases.

The following example shows how to recognize updates to existing purchases.
For new purchases, follow the steps in
[Detect and process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process).

### Kotlin

```kotlin
private val purchasesUpdatedListener =
    PurchasesUpdatedListener { billingResult, purchases ->
        if (billingResult.responseCode != BillingClient.BillingResponseCode.OK) {
            // Handle the error.
            return@PurchasesUpdatedListener
        }
        if (purchases.isNullOrEmpty()) {
            // The list can be null or empty. Query the latest purchases.
            refreshPurchases()
        } else {
            handlePurchases(purchases)
        }
    }

private fun refreshPurchases() {
    val params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build()

    billingClient.queryPurchasesAsync(params) { billingResult, purchases ->
        if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
            handlePurchases(purchases)
        }
    }
}

private fun handlePurchases(purchases: List<Purchase>) {
    for (purchase in purchases) {
        if (purchase.purchaseState != Purchase.PurchaseState.PURCHASED) continue
        // isKnownPurchaseToken() checks the purchase tokens that your app
        // has already processed, for example, tokens stored on your backend.
        if (isKnownPurchaseToken(purchase.purchaseToken)) {
            // Existing subscription changed, for example by a management action.
            // Refresh your UI from purchase.availableSubscriptionManagementActions.
            // Don't grant entitlement or acknowledge again.
        } else {
            // New purchase. Verify it, grant entitlement, and acknowledge it.
        }
    }
}
```

### Java

```java
private final PurchasesUpdatedListener purchasesUpdatedListener =
    (billingResult, purchases) -> {
        if (billingResult.getResponseCode() != BillingClient.BillingResponseCode.OK) {
            // Handle the error.
            return;
        }
        if (purchases == null || purchases.isEmpty()) {
            // The list can be null or empty. Query the latest purchases.
            refreshPurchases();
        } else {
            handlePurchases(purchases);
        }
    };

private void refreshPurchases() {
    QueryPurchasesParams params = QueryPurchasesParams.newBuilder()
        .setProductType(BillingClient.ProductType.SUBS)
        .build();

    billingClient.queryPurchasesAsync(params, (billingResult, purchases) -> {
        if (billingResult.getResponseCode() == BillingClient.BillingResponseCode.OK) {
            handlePurchases(purchases);
        }
    });
}

private void handlePurchases(List<Purchase> purchases) {
    for (Purchase purchase : purchases) {
        if (purchase.getPurchaseState() != Purchase.PurchaseState.PURCHASED) continue;
        // isKnownPurchaseToken() checks the purchase tokens that your app
        // has already processed, for example, tokens stored on your backend.
        if (isKnownPurchaseToken(purchase.getPurchaseToken())) {
            // Existing subscription changed, for example by a management action.
            // Refresh your UI from purchase.getAvailableSubscriptionManagementActions().
            // Don't grant entitlement or acknowledge again.
        } else {
            // New purchase. Verify it, grant entitlement, and acknowledge it.
        }
    }
}
```

## Backend and Real-Time Developer Notifications

Actions completed through this flow send the same
[Real-Time Developer Notifications (RTDNs)](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#sub) as actions completed in the
Google Play subscriptions center. When your backend receives an RTDN, call
[`purchases.subscriptionsv2.get`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) to get the latest subscription status and
update your backend state.

## Testing

To test subscription management actions, see
[Test subscription management actions](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#subscription-management-actions).