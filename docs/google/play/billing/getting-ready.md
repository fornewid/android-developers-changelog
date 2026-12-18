---
title: https://developer.android.com/google/play/billing/getting-ready
url: https://developer.android.com/google/play/billing/getting-ready
source: md.txt
---

> Documentation index: https://developer.android.com/google/play/billing/llms.txt

> [!NOTE]
> **Note:** Before reading this document, make sure you've read through the [Play Console Help Center documentation](https://support.google.com/googleplay/android-developer/topic/3450769), which describes critical purchase-related concepts, as well as how to create and configure your products for sale.

This document lists and describes the setup steps you need to take before you
can sell products in your app. At a high level, this setup includes creating a
developer account, creating and configuring the products you want to sell,
and enabling and configuring the APIs that you use to sell and manage your
products. This document also describes how to configure Real-time developer
notifications to be notified whenever the status of a product changes.

## Set up a Google Play developer account

To publish your apps and games on Google Play, use the
[Google Play Console](https://developer.android.com/distribute/console). You also use the Google Play Console to
manage your billing-related products and settings.

To access the Google Play Console, you need to
[set up a Google Play Developer Account](https://support.google.com/googleplay/android-developer/answer/6112435).

To sell paid apps and in-app purchases on Google Play, you must also set
up a profile in the [Google Payments Center](https://pay.google.com) and then link that profile to
your Google Play developer account. To learn how to link your profile to your
account, or to learn how to check if you already have a linked account and
profile, see
[Link a Google Play developer account to your payments profile](https://support.google.com/googleplay/android-developer/answer/3092739).

## Enable billing-related features in the Google Play Console

Once you've set up a developer account, you must publish a version of your
app that includes the Google Play Billing Library. This step is required
to enable billing-related features in the Google Play Console,
such as configuring the products you want to sell.

### Add library dependency

To integrate Google Play's billing system, first add a dependency to the
Google Play Billing Library in your app. This library provides access to
Android APIs that connect you to Google Play. From there,
you can access purchase information, query for updates about purchases,
prompt a user to make new purchases, and more.

The Google Play Billing Library is available from
[Google's Maven repository](https://developer.android.com/build/remote-repositories.md.txt#google-maven). Add the dependency to your app's `build.gradle`
file as shown:

### Groovy

```groovy
dependencies {
    def billing_version = "9.2.1"

    implementation "com.android.billingclient:billing:$billing_version"
}
```

### Kotlin

```kotlin
dependencies {
    val billing_version = "9.2.1"

    implementation("com.android.billingclient:billing:$billing_version")
}
```

If you're using Kotlin, the Play Billing Library KTX module contains
Kotlin extensions and coroutines support that enable you to write
idiomatic Kotlin when using Google Play's billing system. To include these
extensions in your project, add the following dependency to your app's
`build.gradle` file as shown:

### Groovy

```groovy
dependencies {
    def billing_version = "9.2.1"

    implementation "com.android.billingclient:billing-ktx:$billing_version"
}
```

### Kotlin

```kotlin
dependencies {
    val billing_version = "9.2.1"

    implementation("com.android.billingclient:billing-ktx:$billing_version")
}
```

The Kotlin code examples found on this page leverage KTX where
possible.

### Upload your app

Once you've added the library to your app, build and publish your
app. For this step, [create your app](https://support.google.com/googleplay/android-developer/answer/113469) and then publish to any track,
including the [internal test track](https://support.google.com/googleplay/android-developer/answer/3131213).

> [!NOTE]
> **Note:** Purchases made in apps published to the internal test track or in the draft stage are subject to [spend limits](https://developer.android.com/google/play/billing/test/setup.md.txt#spend-limits).

## Create and configure your products

After enabling Google Play Billing features for your app, you need to
configure products to sell.

The steps to create one-time products and subscriptions are similar.
For each product, you need to provide a unique product ID, a title,
a description, and pricing information. Subscriptions have additional
required information, such as selecting whether it's an auto-renewing or prepaid
renewal type for the base plan.

The Google Play Console provides a web interface that you can use to
manage your products.

- To create and configure one-time products, see [Create a managed product](https://support.google.com/googleplay/android-developer/answer/1153481).
  Note that the Google Play Console refers to one-time products as
  *managed products*.

- To create and configure subscriptions, see [Create a subscription](https://support.google.com/googleplay/android-developer/answer/140504).

As an alternative to the web interface, you can also manage your products by
using the [`inappproducts`](https://developers.google.com/android-publisher/api-ref/rest/v3/inappproducts) REST resource for in-app products and the
[`monetization.subscriptions`](https://developers.google.com/android-publisher/api-ref/rest/v3/monetization.subscriptions) REST resource for subscription products in
the Google Play Developer API.

## Configure the Google Play Developer API

The Google Play Developer API is a server-to-server API that complements
the Google Play Billing Library on Android. This API provides functionality
not available in the Google Play Billing Library, such as securely
verifying purchases and issuing refunds to your users.

As part of integrating Google Play's billing system into your app, you must
configure access to the Google Play Developer API through the Google Play
Console. For instructions, see
[Getting Started with Google Play Developer API](https://developers.google.com/android-publisher/getting_started).

Once you've configured access to the Google Play Developer API, be sure
that you've granted the **View financial data** permission, which is needed to
access billing-related functionality. For information on best practices,
along with more information on configuring permissions, see
[Add developer account users and manage permissions](https://support.google.com/googleplay/android-developer/answer/2528691).

## Configure Real-time developer notifications

Real-time developer notifications (RTDN) is a mechanism to receive
notifications from Google whenever there is a change in a user's entitlement
within your app. RTDN uses [Google Cloud Pub/Sub](https://cloud.google.com/pubsub/docs/overview), which
lets you receive data that is either pushed to a URL that you set or is polled
using a [client library](https://cloud.google.com/pubsub/docs/reference/libraries). These notifications let you react immediately
to subscription state changes, avoiding the need to poll the
Google Play Developer API. Note that inefficient use of the
Google Play Developer API can lead to API quota restrictions.

> [!NOTE]
> **Note:** You must call the [Google Play Developer API](https://developers.google.com/android-publisher/api-ref/rest/v3/purchases.subscriptionsv2/get) after receiving Real-time developer notifications to get the complete status and update your own backend state. These notifications tell you only that the purchase state changed. They do not give you complete information about the purchase.

[Cloud Pub/Sub](https://cloud.google.com/pubsub/) is a fully-managed real-time messaging service that you can
use to send and receive messages between independent applications. Google Play
uses Cloud Pub/Sub to publish push notifications on topics to which you
subscribe.

To receive notifications, you need to create a backend server to
consume the messages sent to your topic. Your server can then consume
these messages by responding to HTTPS requests to a registered endpoint
or by using the [Cloud Pub/Sub Client Libraries](https://cloud.google.com/pubsub/docs/reference/libraries). These libraries are
available in a variety of languages. More information can also be found in the
[Create a Pub/Sub subscription](https://developer.android.com/google/play/billing/getting-ready.md.txt#create-sub) section in this document.

### Determine pricing and quotas

For details on pricing and quotas, refer to [pricing](https://cloud.google.com/pubsub/pricing) and [quotas](https://cloud.google.com/pubsub/quotas).

#### Estimate data usage

The data portion of the subscription notification is approximately
1KB of data per request. Each publish and pull requires a separate
request, or approximately 2KB of data per notification. The number
of notifications per month depends on your billing cycle and your
users' behavior. You should expect *at least* one notification for
each user during a billing cycle.

### Setup Cloud Pub/Sub

To enable Real-time developer notifications, you must first set up
Cloud Pub/Sub using your own Google Cloud project and then enable the
notifications for your app.

To use Cloud Pub/Sub, you must have a Google Cloud project with the Cloud
Pub/Sub API enabled. If you are not familiar with Google Cloud and Cloud
Pub/Sub, see the [Quickstart guide](https://cloud.google.com/pubsub/docs/quickstart-console).

> [!NOTE]
> **Note:** You must configure Real-time developer notifications for *each* Android app separately. This means that you can choose to use the same Google Cloud project as the one used to access the Play Developer API, or you can create a new Google Cloud project for each app. If you have multiple apps, you must use the same Google Cloud Console project for the Google Play Developer API, but you can use different Google Cloud Console projects for each individual app.

### Create a topic

To start receiving notifications, you must create a [topic](https://cloud.google.com/pubsub/architecture#the_basics_of_a_publishsubscribe_service) to which Google
Play should publish the notifications. To create a topic, follow the
instructions in [Create the topic](https://cloud.google.com/pubsub/docs/quickstart-console#create_a_topic).

Optionally, you can create a second topic to receive notifications only for
purchases made by [license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers). This keeps notifications for test
purchases out of your production pipeline. If you create a test topic, follow
the steps in the following sections for that topic as well.

### Create a Pub/Sub subscription

To receive messages published to a topic, you must create a Pub/Sub
subscription to that topic. To create a Pub/Sub subscription, do the
following:

1. Read the [Cloud Pub/Sub Subscriber Guide](https://cloud.google.com/pubsub/subscriber) to determine whether to configure the subscription as either a *push subscription* or a *pull
   subscription* .
   - A push subscription allows Cloud Pub/Sub to send notifications to your secure backend by issuing HTTPS requests.
   - A pull subscription requires your secure backend server to initiate requests to the Cloud Pub/Sub server to retrieve messages.
2. Follow the instructions in [Add a subscription](https://cloud.google.com/pubsub/docs/quickstart-console#add_a_subscription) to create a subscription.

> [!NOTE]
> **Note:** Pull subscriptions are commonly used to optimize resource utilization when a large number of messages are processed, which generally don't apply to RTDN. If you are unsure whether to start with push or pull, we suggest you use push, as it is generally easier to implement. See [Pull or push delivery](https://cloud.google.com/pubsub/docs/subscriber#push_pull) to help decide whether a push or pull subscription is best for your app.

### Grant publish rights on your topic

[Cloud Pub/Sub](https://cloud.google.com/pubsub/) requires that you grant Google Play privileges to publish
notifications to your topic. If you use a separate topic for license test
purchases, grant these privileges on both topics.

1. Open the [Google Cloud Console](https://console.cloud.google.com/).
2. Select your project, and then click **Pub/Sub** in the left-hand navigation.
3. Find your topic, and open the permissions details.

   ![accessing configuration for the permissions topic](https://developer.android.com/static/images/google/play/billing/permissions-link.png) **Figure 1.** Accessing configuration for the *Permissions* topic.
4. Add the service account
   `google-play-developer-notifications@system.gserviceaccount.com`, and
   grant it the role of **Pub/Sub Publisher**.

   ![adding google play service account as pub/sub publisher](https://developer.android.com/static/images/google/play/billing/add-service-account.png) **Figure 2.** Adding Google Play service account as Pub/Sub publisher.
5. Click **Save** to complete the topic set up.

   ![A configured Cloud Pub/Sub topic in Google Cloud Console.](https://developer.android.com/static/images/google/play/billing/configured-topic.png) **Figure 3.** A configured topic.

> [!NOTE]
> **Note:** If your organization's [domain restricted sharing](https://cloud.google.com/resource-manager/docs/organization-policy/domain-restricted-sharing#how-drs-works) configuration prevents you from granting publish permissions, you must [add an exception](https://cloud.google.com/resource-manager/docs/organization-policy/restricting-domains#configure-exceptions) for the Google Play service account.

### Enable Real-time developer notifications for your app

To enable Real-time developer notifications for your app, do the following:

1. Open the [Google Play Console](https://play.google.com/console/).
2. Select your app.
3. Go to **Monetize with Play \> Monetization setup**.
4. Go to the **Real-time developer notifications** section at the top of
   the page.

   ![Real-time developer notifications section in Play Console.](https://developer.android.com/static/images/google/play/billing/rtdn-section.png) **Figure 4.** Real-time developer notifications section.
5. Select **Enable real-time notifications**.

6. Under **Notification content**, choose which notification types you'd like
   to receive.

   - **Subscriptions and voided purchases only** - receive real-time developer notifications related to subscriptions and voided purchases. You won't receive notifications for one-time product purchases.
   - **Subscriptions, voided purchases, and all one-time products** - receive notifications for all subscription and voided purchase events. You'll also receive one-time product events, such as `ONE_TIME_PRODUCT_PURCHASED`, `ONE_TIME_PRODUCT_CANCELED`, and `ONE_TIME_PRODUCT_REWARDED`. See [One-time purchase lifecycle](https://developer.android.com/google/play/billing/lifecycle/one-time.md.txt) to learn more about these events.
7. In the **Default topic name** field, enter the full Cloud Pub/Sub topic name
   that you configured earlier. The topic name should be in the format of
   `projects/{project_id}/topics/{topic_name}` where `project_id` is the
   unique identifier for your project, and `topic_name` is the name of the
   topic created earlier.

8. Click **Send test notification** to send a test message. Performing a test
   publish helps to ensure that everything is set up and configured properly.
   If the test publish succeeds, a message is displayed stating that the test

   publish was successful. If you have attached a subscription for this topic,

   you should receive the test message.

   For a pull subscription, go to the subscription in Cloud Console, click
   **View Messages** , and proceed to pull messages. You should acknowledge any
   message you have pulled to avoid repeated delivery by Cloud Pub/Sub. For a
   [push subscription](https://cloud.google.com/pubsub/docs/push), check if the test message is delivered to your
   push endpoint. A successful response code will serve as a message
   acknowledgement.

   If the publish fails, an error is shown. Ensure that the topic name is
   correct and that the
   `google-play-developer-notifications@system.gserviceaccount.com` service
   account has **Pub/Sub Publisher** access to the topic.
9. Optional: To send notifications for license test purchases to a separate
   topic, do the following:

   1. Select **Use the dedicated routing topic below for license test
      purchases**.
   2. Enter the full name of your test topic, in the same `projects/{project_id}/topics/{topic_name}` format.
   3. Click the **Send test notification** button next to the test topic field to verify that Google Play can publish to it.
10. Click **Save changes**.

#### Notification routing for license test purchases

When you set a dedicated topic for license test purchases, Google Play routes
notifications as follows:

- Notifications for purchases made by [license testers](https://developer.android.com/google/play/billing/test/setup.md.txt#license-testers) with test payment methods go to the test topic.
- All other notifications go to the default topic, including purchases that license testers make with [real payment methods](https://developer.android.com/google/play/billing/test/regions-and-promos.md.txt#real-fop-testing).
- If Google Play can't publish to the test topic, for example because of missing permissions, it retries delivery to the test topic. It doesn't send these notifications to the default topic.

If you don't set a test topic, all notifications go to the default topic and
don't include the `is_test_purchase` message attribute. When you set a test
topic, notifications sent to either topic include the `is_test_purchase`
attribute, which you can use to tell test purchases apart. For details, see the
[Real-time developer notifications reference guide](https://developer.android.com/google/play/billing/rtdn-reference.md.txt#attributes).

### Verifying your configuration

To receive Real-time developer notifications, you should create a secure
backend server to consume the messages sent to your Cloud Pub/Sub topic.

You can test your configuration by using the **Send test notification** button
in the Google Play Console as described in the previous section. If you
have not configured a backend server to consume notifications, you can use the
`gcloud` command line tool to verify the configuration. For instructions on
processing messages using `gcloud`, see
[Pull the message from the subscription](https://cloud.google.com/pubsub/docs/quickstart-console#pull_the_message_from_the_subscription).

## Next steps

- [Integrate the library into your app](https://developer.android.com/google/play/billing/integrate.md.txt)