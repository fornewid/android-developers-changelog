---
title: https://developer.android.com/google/play/billing/test
url: https://developer.android.com/google/play/billing/test
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/test/llms.txt

Test your billing integration throughout development to verify purchase flows,
entitlement delivery, error recovery, and backend synchronization before
launching to production users. Google Play provides a set of complementary
testing tools---including *license testers* , [*Play Billing Lab*](https://play.google.com/store/apps/details?id=com.google.android.apps.play.billingtestcompanion), and *Google
Play test tracks*---so you can validate scenarios at every stage of your release
cycle.

## Choose your testing tools by development stage

Use the following table to select the right testing mechanism for each phase of
development:

| Development stage | Recommended tool | Key capabilities |
|---|---|---|
| **Active local development** | [License testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) with sideloaded debug builds | Bypass Play Store upload and signature checks, use mock test payment cards (approve, decline, slow pending, chargeback) without real charges, and test accelerated subscription renewals. |
| **Feature and edge-case validation** | [Play Billing Lab](https://developer.android.com/google/play/billing/test/setup.md.txt#play-billing-lab) (with a license tester account) | Override Play Country, repeatedly test free trials, isolate subscription price changes, trigger grace period or account hold transitions on demand, test out-of-app purchases, and simulate `BillingResult` error codes. |
| **Pre-release QA** | [Google Play test tracks](https://developer.android.com/google/play/billing/test/setup.md.txt#test-tracks) (internal, closed, open) | Validate Play Store distribution and opt-in flows with your QA team using unreleased builds. |
| **Final production readiness** | [Non-license tester accounts](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) and [real payment methods](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#real-fop-testing) | Verify that your app doesn't rely on test-only renewal durations or license-tester-only behaviors (such as always-enabled pause and resubscribe options). |

## Testing guides

Follow these task-focused guides to configure your test environment and verify
each part of your integration:

### Set up your test environment

Configure test accounts, companion tools, and
distribution tracks before running purchase scenarios:

- [Configure license testers and test payment methods](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) to make free test purchases on sideloaded builds or test tracks.
- [Test pre-release builds on Google Play test tracks](https://developer.android.com/google/play/billing/test/setup.md.txt#test-tracks) and review [spend limits for unpublished apps](https://developer.android.com/google/play/billing/test/setup.md.txt#spend-limits).
- [Install and use Play Billing Lab](https://developer.android.com/google/play/billing/test/setup.md.txt#play-billing-lab) to configure account-level overrides and accelerate testing workflows.

### Test one-time products

Verify purchase processing, acknowledgement, and delayed or disputed payment
states:

- [Test consumable products](https://developer.android.com/google/play/billing/test/one-time.md.txt#consumable) and [non-consumable products](https://developer.android.com/google/play/billing/test/one-time.md.txt#non-consumable), including the 3-minute unacknowledged purchase refund behavior.
- [Test pending purchases](https://developer.android.com/google/play/billing/test/one-time.md.txt#pending-purchases) using slow test cards that approve or decline after a few minutes.
- [Test user-initiated chargebacks](https://developer.android.com/google/play/billing/test/one-time.md.txt#chargebacks) to verify refund review notifications and entitlement revocation.

### Test subscriptions

Validate recurring billing lifecycles, offers, and plan changes:

- [Review accelerated test renewal periods](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#renewals) and time-based feature durations.
- [Accelerate subscription
  state transitions](https://developer.android.com/google/play/billing/test/subscriptions#subscription-state-transition) in Play Billing Lab to test renewals, grace periods, and account hold.
- [Test free trials and introductory offers](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#trial-offers) repeatedly with a single account.
- [Test subscription price changes](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#price-changes), South Korea [price step-up consent](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#price-step-up-consent), and [retention offers](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#retention-offers).
- [Test subscription
  management actions](https://developer.android.com/google/play/billing/test/subscriptions#subscription-management-actions) (cancel, restore, and price step-up consent).
- [Test transition plans](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#test-transition-plans) and shortened test billing timelines.
- [Test pending transactions for prepaid plans](https://developer.android.com/google/play/billing/test/subscriptions.md.txt#pending-transactions) using slow test cards.
- Walk through [end-to-end subscription test
  cases](https://developer.android.com/google/play/billing/test/subscriptions#test-cases) for renewals, installments, recovery, and involuntary churn.

### Test out-of-app purchases

Verify that your app and backend detect and deliver entitlements purchased
outside your app:

- [Set up an out-of-app purchase test](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#configure-test) in Play Billing Lab and [manage active tests](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#change-active-test).
- Test [featured products](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#featured-products), [purchase recommendations](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#purchase-recommendations), [Play Games Rewards](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#play-games-rewards), and [agentic commerce in Gemini](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#agentic-commerce).
- [Test cross-sell purchases](https://developer.android.com/google/play/billing/test/out-of-app.md.txt#cross-sell) across a hosting app and an owning app.

### Test checkout, promo codes, and error handling

Validate regional configurations, live payment instruments, promotional
redemptions, and API failure recovery:

- [Test the purchase experience in different regions](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#regions) by overriding Play Country in Play Billing Lab.
- [Test with real payment methods](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#real-fop-testing) to bypass purchase-flow risk signals and validate production payment instruments.
- [Test promo codes](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#promo) across in-app dialogs, the Play Store app, web redemptions, and multi-window mode.
- [Test `BillingResult` response codes](https://developer.android.com/google/play/billing/test-response-codes.md.txt) using the Play Billing Lab Response Simulator to verify how your app handles Play Billing Library errors.