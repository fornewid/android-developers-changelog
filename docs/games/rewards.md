---
title: https://developer.android.com/games/rewards
url: https://developer.android.com/games/rewards
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

Play Games Rewards are in-game items that can be distributed to your players as
incentives and rewards to drive increased engagement from the Google Play Games
platform through experiences like [Quests](https://support.google.com/googleplay/answer/11534416) and Social Challenges.

There are two types of Play Games Rewards:

- **Single Use Rewards**: These are high-value, unique rewards that are
  restricted to a single-use quantity per player. These types of rewards will
  be used for single-use experiences like Quests.

  Examples:
  - Cosmetic items like skins, avatars or profile badges.
  - Exclusive items like characters or weapons.
- **Repeatable Rewards**: These are lower-value, repeatable rewards that
  are issued in a larger volume and players can redeem more than once.

  Examples:
  - In-game currency like coins, gems or event tokens.
  - Performance boosters like temporary XP boosts, multipliers.
  - Energy refills or consumable resources.

## Play Games Rewards requirements

> [!NOTE]
> **Note:** The Google Play Billing Library is used to process the Play Games Reward. However, developers are not required to use the Google Play Billing system for processing payments. Developers using alternative billing solutions will need to create SKUs in Play Console and integrate with PBL in order to grant Play Games Rewards.

The following are requirements for Play Games Rewards:

- Rewards need to be available for every player in the published regions for your game.
- Rewards need to be meaningful or desirable for players.
- Developers need to create or nominate SKUs in Play Console to be used as Play Games Rewards.
- Developers need to integrate with the [out of app purchase flow](https://developer.android.com/google/play/billing/integrate.md.txt#process) using the Play Billing Library to give users in the game rewards that have been granted. Developers are responsible for ensuring the rewards are granted to the right in-game identity.

## Integrate Play Games Rewards

Add, manage, and deliver Play Games Rewards one-time product offers used by
Google Play as incentives to drive engagement for your game.

### Add a Play Game Reward

Play Games Rewards (for both single use and repeatable rewards) are one-time
product offers that have been created with the purpose of being distributed by
Google Play. Once created, Google Play will use these offers as incentives and
rewards to drive increased engagement for your game.

To create a one-time product offer for Play Games Rewards, complete these
steps:

1. In the [Google Play Console](https://play.google.com/console/u/0/developers), select a game.
2. Navigate to **Monetize with Play** \> **Products** \> **One-time products**.
3. Select one or more available one-time products from the list that represents the entitlement you want to associate and create a new offer that represents the Play Games Rewards for your game.
   1. If you don't have any one-time products showing in this list, then you must first create some by navigating to **Monetize with Play** \> **Products** \> **One time products** and [follow these instructions](https://support.google.com/googleplay/android-developer/answer/16430488).

### Remove a Play Games Reward

If you no longer want a SKU to be available to be used as a reward:

1. Go to **Monetize with Play** \> **Products \> One-time products**.
2. Select the specific SKU and associated "Play Game Reward" offer and make that offer inactive.

### Ensure a Play Games Reward is delivered in game

Play will grant a player a Play Games Reward after they have successfully
completed an engagement mechanism, such as a Quest, for your game. At that point
your game needs to acknowledge the one-time product once the player has claimed
their Play Games Reward. This should be done using the
[out of app purchase flow](https://developer.android.com/google/play/billing/integrate.md.txt#process) for both single use and repeatable rewards.

You can integrate with the out of app purchase flow and test
the flow once Play Game Rewards have been created.

1. Ensure you have integrated with the [out of app purchase flow](https://developer.android.com/google/play/billing/integrate.md.txt#process) in your game.
2. When your game starts, or is foregrounded, it should check if the player has any unacknowledged Play Games Rewards. For more information, follow instructions to call [`queryPurchasesAsync`](https://developer.android.com/google/play/billing/integrate.md.txt#process). Games should check and grant rewards immediately.
3. Follow the rest of the [out of app purchase flow](https://developer.android.com/google/play/billing/integrate.md.txt#process) instructions to [verify the purchase](https://developer.android.com/google/play/billing/integrate.md.txt#verifying-purchase), [grant the entitlement to the user](https://developer.android.com/google/play/billing/integrate.md.txt#granting-entitlement), [notify the user](https://developer.android.com/google/play/billing/integrate.md.txt#notifying-user), and notify Google that the [purchase was processed](https://developer.android.com/google/play/billing/integrate.md.txt#notifying-google).
4. Users have up to 3 days to open the game and claim the reward. After 3 days the reward will no longer be available.

**Important**: If you support multiple in-game identities, you must ensure that
your game also prompts the user to decide which in-game identity such reward
should be delivered to. Users will only be shown these rewards if their PGS ID
and Play Billing account match.

### Handle Play Games Rewards on your backend

To detect and separate Play Games Rewards from paid one-time purchases on your
backend server, use [real-time developer notifications](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#one-time) (RTDN) and the
Google Play Developer API:

- **Enable one-time product RTDNs** : In the Google Play Console, [enable real-time developer notifications](https://developer.android.com/google/play/billing/getting-ready.md.txt#enable-rtdn) and select **Get all
  notifications for subscriptions and one-time products** . When Google Play grants a reward, your Cloud Pub/Sub topic receives a `OneTimeProductNotification` with `notificationType` set to `3` (`ONE_TIME_PRODUCT_REWARDED`), rather than `1` (`ONE_TIME_PRODUCT_PURCHASED`). If you don't acknowledge a reward within 3 days, Google Play revokes the entitlement and sends `ONE_TIME_PRODUCT_CANCELED` (`2`).
- **Use `purchaseToken` as your unique key** : Play Games Rewards grants don't generate an `orderId` in client [`Purchase`](https://developer.android.com/reference/com/android/billingclient/api/Purchase.md.txt) objects or [`purchases.productsv2.getproductpurchasev2`](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.productsv2/getproductpurchasev2) responses. Key database idempotency on `purchaseToken` rather than `orderId`, and keep reward fulfillment separate from paid purchase revenue and payer accounting.
- **Verify offer details on the server** : Call `purchases.productsv2.getproductpurchasev2` with the `purchaseToken` to verify entitlement state and inspect `productLineItem[].productOfferDetails.offerId` if you share a product ID between paid offers and reward offers.

## Test Play Games Rewards

For more information on how to test the Play Games Rewards flow, see
[Test Rewards](https://developer.android.com/games/test-rewards.md.txt).