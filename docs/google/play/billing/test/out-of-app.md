---
title: https://developer.android.com/google/play/billing/test/out-of-app
url: https://developer.android.com/google/play/billing/test/out-of-app
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

Google Play can promote your one-time products and subscriptions on surfaces
outside of your app, such as your app's details page in the Google Play Store
and Gemini. You manage these promotions on the [Merchandising and
optimization](https://support.google.com/googleplay/android-developer/answer/16973687) page in Google Play Console. Because users can purchase
these products without opening your app, your app and backend must detect and
deliver out-of-app purchases reliably.

You can use [Play Billing Lab](https://developer.android.com/google/play/billing/test/setup.md.txt#play-billing-lab) to test the end-to-end experience for
entitlements acquired outside your app without configuring merchandising and
optimization settings in advance. To use Play Billing Lab, sign in with a
[license tester](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) account for the app under test.

## Set up and run an out-of-app purchase test

To run an out-of-app purchase test, configure the test in Play Billing Lab,
acquire the product on a supported surface, and verify that your app and backend
handle and deliver the entitlement.

### Step 1: Configure the test in Play Billing Lab

1. Register the test Google Account as a license tester in Google Play Console.
2. Open the Google Play Store app and sign in with that license tester account.
3. Open the Play Billing Lab app and sign in with the same account.
4. Select the **Out-of-app purchases** test card.
5. Optional: Select your test country and apply the change in Play Billing Lab. If you don't select a country, Play Billing Lab uses the Play Country associated with your license tester account.
6. Enter your app's package name, select the product type (**One-time product** or **Subscription**), and enter the product ID (SKU) that you want to test.
7. Select the purchase option, base plan, or offer that you want to test. Play Billing Lab shows only offers for which your license tester account is currently eligible.
8. Tap **Start test**.

> [!NOTE]
> **Note:** An out-of-app purchase test remains active for 2 hours. After it expires, reconfigure the test. To modify or clear an active test earlier, see [Change or
> stop an active test](https://developer.android.com/google/play/billing/test/out-of-app#change-active-test).

### Step 2: Acquire the out-of-app product

Complete a test purchase on one of the supported surfaces:

- [Featured products](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#featured-products)
- [Purchase recommendations](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#purchase-recommendations) (after abandoning a cart or completing a purchase)
- [Play Games Rewards](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#play-games-rewards)
- [Agentic commerce](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#agentic-commerce) (Gemini)

> [!NOTE]
> **Note:** Your license tester account must be eligible to purchase the configured item. For non-consumable items, the account must not already own the product. For consumable items, consume any existing purchases before starting the test.

### Step 3: Handle and deliver the entitlement

Verify that your app detects the out-of-app purchase and delivers the item to
the user, and confirm that your backend receives
[Real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready.md.txt#configure-rtdn) (RTDN) and acknowledges the purchase.
For implementation requirements, see [Process purchases](https://developer.android.com/google/play/billing/integrate.md.txt#process).

## Featured products

> [!NOTE]
> **Note:** Featured products are supported only for one-time products.

1. Open the Google Play Store app and verify that you're signed in with the same license tester account used in Play Billing Lab. If the Play Store app was already open, force-stop or close and reopen it.
2. Navigate to your app's details page in the Play Store.
3. Verify that the configured item appears on the details page.
4. Select the item and complete the test purchase.

![Four screens showing the purchase flow for featured products: the featured product card on the app details page, the buy bottom sheet, payment processing, and payment success prompting the user to open the app.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-featured-products.png) **Figure 1.** Featured product purchase flow.

## Purchase recommendations

> [!NOTE]
> **Note:** Purchase recommendations are supported only for one-time products. They appear inside your app in the Play Billing overlay after you initiate a purchase.

**After abandoning a cart:**

1. Restart your app.
2. Initiate a purchase flow for a one-time product in your app.
3. Dismiss or abandon the purchase cart dialog without completing the transaction.
4. Verify that the abandoned-cart purchase recommendation appears.
5. Accept the recommendation and complete the purchase.

![Five screens showing an abandoned-cart purchase recommendation: dismissing the initial cart, viewing a recommended item, opening the new cart, processing payment, and completing the purchase.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-purchase-recommendation.png) **Figure 2.** Purchase recommendation (abandoned cart) purchase flow.

**After a successful purchase:**

1. Restart your app.
2. Initiate a purchase flow for a one-time product in your app.
3. Complete the purchase.
4. Check for the purchase recommendation after the payment successful screen.
5. Accept the recommendation and complete the purchase.

![Four screens showing a purchase recommendation after a successful purchase. The first screen shows the cart for the item the user intends to purchase, with the user tapping the button to buy. The second screen shows payment success. The third screen shows a recommendation for another item, with the user tapping the button to continue. The fourth screen shows the cart for the recommended item, with the user tapping the button to complete the purchase.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-post-purchase-recommendation.png) **Figure 3.** Purchase recommendation (after a successful purchase) purchase flow.

## Play Games Rewards

> [!NOTE]
> **Note:** [Play Games Rewards](https://developer.android.com/games/rewards.md.txt) are supported only for one-time products.

In Play Billing Lab, tap **Grant Reward** to simulate Google Play granting the
reward to the user. Your app must [process](https://developer.android.com/google/play/billing/integrate.md.txt#process) existing rewards before Google
Play can grant additional rewards.
![Three screens showing Play Games Rewards testing: selecting Grant Reward, successful reward grant, and an error state when attempting to grant again before processing the first reward.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-games-rewards-testing.png) **Figure 4.** Play Games Rewards testing flow.

## Agentic commerce

> [!NOTE]
> **Note:** Agentic commerce in Gemini supports both one-time products and subscriptions.

Users can discover and purchase in-app products directly from Gemini responses.
While an out-of-app purchase test is active, Gemini surfaces the product and
offer configured in Play Billing Lab at top priority for your license tester
account:

1. Open the Gemini app and sign in with the same license tester account used in Play Billing Lab and the Google Play Store.
2. Enter a prompt that includes `@Google Play` and expresses clear purchase intent, such as `@Google Play buy <product name> for <app name>`. While the test is active, the specific product and app names in the prompt don't change which test product Gemini returns, though using valid names is recommended.
3. Verify that Gemini displays a card with the product and offer configured in Play Billing Lab.
4. Tap the card to open the Google Play purchase bottom sheet in Gemini.
5. Review the price, test payment method, and offer details, and complete the purchase.

![Three screens showing agentic commerce in Gemini: entering an @Google Play purchase prompt, viewing Gemini's product card response, and completing checkout in the Google Play bottom sheet.](https://developer.android.com/static/images/google/play/billing/play-billing-lab-agentic-commerce.png) **Figure 5.** Agentic commerce purchase flow in Gemini.

If Gemini doesn't display your configured test product, verify the following:

- Your prompt includes `@Google Play`. Without it, Gemini might not invoke Google Play.
- Your prompt includes a purchase keyword such as *buy* , *purchase* , *get* , or *order* . Informational prompts such as `what is <app name>` don't surface products.
- You're signed in to Gemini, the Google Play Store, and Play Billing Lab with the exact same license tester account.
- Your test hasn't expired. In Play Billing Lab, confirm that the test status is still **Active**, or start a new test if it expired.

## Change or stop an active test

While an out-of-app purchase test is active, you can't edit the package name,
product ID, offer, or test country directly. To change any of these settings:

1. In Play Billing Lab, tap **View** on the active **Out-of-app purchases** card.
2. Tap **Edit** next to the setting that you want to change.
3. When prompted, tap **Stop test**. Play Billing Lab stops the active test and clears the test inputs.
4. Enter your updated settings and tap **Start test**.

If you attempt to edit the test country from the **Configuration settings** card
while an out-of-app purchase test is active, Play Billing Lab also prompts you
to stop the active test first.

To end an active test without starting a new one, tap **Clear test** on the
**Out-of-app purchase** screen. Play Billing Lab removes the test configuration
and restores standard Google Play behavior.

## Test cross-sell purchases

Test [cross-sell](https://developer.android.com/google/play/billing/cross-sell.md.txt) purchases with [license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) the same way that you
test other Google Play's billing system purchases, keeping the following in mind:

- **License testers:** License testers that you configure for your developer account apply to all apps in that account, including both the owning app and the hosting app.
- **Testing tracks:** Upload both the owning app and the hosting app to at least an internal testing track in your developer account. Google Play requires this to verify that cross-sell is authorized between the two apps.
- **Test payment methods:** License testers can use test payment methods for cross-sell purchases, the same as for other purchases.
- **Owning app installation:** The owning app doesn't need to be installed on the test device for you to test checkout in the hosting app.