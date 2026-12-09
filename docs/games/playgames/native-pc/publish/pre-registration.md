---
title: Set up pre-registration for Google Play Games on PC  |  Play for Native PC  |  Android Developers
url: https://developer.android.com/games/playgames/native-pc/publish/pre-registration
source: html-scrape
---

* [Home](https://developer.android.com/)
* [Play for Native PC](https://developer.android.com/games/playgames/native-pc)
* [Guides](https://developer.android.com/games/playgames/native-pc/setup)

# Set up pre-registration for Google Play Games on PC Stay organized with collections Save and categorize content based on your preferences.



You can enable Google Play Games on PC pre-registration by linking a Windows app
bundle (`.wab`) in Google Play Console, either alongside Android
pre-registration or with only a Windows `.wab` (including for Windows-only
titles). Linking a Windows `.wab` enables pre-registration availability in the
Google Play Games on PC client; displaying the dedicated PC web details page on
Google Play web surfaces during pre-registration requires the allowlist
described in [Test and verify during pre-registration](#test-and-verify).

Pre-registration settings—including target countries and regions,
pre-registration rewards, and the 90-day campaign window—are shared between
Android and Windows. If your game already has an active Android
pre-registration campaign, adding a Windows `.wab` starts Windows
pre-registration in the same countries without requiring a separate review.

## Prerequisites

Before you configure Windows pre-registration in Play Console,
complete the following steps:

1. (Optional) If you also want Android pre-registration, set up Android
   pre-registration for your app or use an active Android pre-registration
   campaign. Android pre-registration isn't required—you can save
   pre-registration setup and start pre-registration with only a Windows
   `.wab`, including on draft apps. However, draft apps must complete required
   **Dashboard** setup tasks and roll out a release before you can send changes
   for review from **Publishing overview**.
2. In Play Console, go to **Test and release > Advanced settings
   > Platforms and form factors** and click **Add Windows** under **Windows
   (.wab)**.
3. Configure your PC hardware requirements (store listing assets are optional
   for opt-in), and publish at least one `.wab` release to the
   **Google Play Games on PC** **Internal testing** track (**Test and release >
   Testing > Internal testing**, or **Test and release > Internal testing** for
   Windows-only titles).
4. Return to **Test and release > Advanced settings > Platforms and form
   factors** and select **Opt-in to Google Play Games on PC** (which stays
   locked until PC hardware requirements are set and an active Windows `.wab`
   release exists). If **Managed publishing** is enabled, publish the platform
   opt-in change if required. For full setup steps, see
   [Play Managed Publishing](/games/playgames/native-pc/publish/play-managed-installation).

Until you opt in to Windows and publish a Windows internal testing release, the
**Windows app bundle** card on the **Pre-registration** page stays locked and
prompts you to complete those prerequisites first.

## Add a Windows app bundle to pre-registration

You link an existing `.wab` from your app's library (up to one `.wab` per card)
rather than uploading a new `.wab` directly on the **Pre-registration** page.

1. In Google Play Console, open your app and go to **Test and release >
   Pre-registration**.
2. Select the **Supported devices** tab and locate the **Windows app bundle**
   card.
3. Click **Add from library**, select a `.wab` file from the `.wab` files
   uploaded to your app (only the 10 most recent uploads are listed), and
   click **Add to pre-registration**.
4. Click **Save**. If Android pre-registration is already active, confirm the
   update in the **Update pre-registration?** dialog to apply the change
   immediately.
5. If you haven't started pre-registration yet, configure the **Countries /
   regions** and **Rewards** tabs. If the **Pre-registration testing** tab is
   visible, select **Pre-registration testing off** (unless you're testing
   Android pre-registration builds) and save, because Windows doesn't support
   pre-registration testing and **Start pre-registration** stays disabled
   until that option is set. Then click **Start pre-registration**, and send
   your changes for review from **Publishing overview** (for draft apps,
   complete required **Dashboard** setup tasks and roll out a release first to
   send changes for review).

## Test and verify during pre-registration

**Pre-registration testing** (Early Access) isn't supported for Windows. To test
your PC build during pre-registration, use the Windows **Internal testing**
track. Internal testing doesn't use per-track country targeting, and opted-in
testers receive the internal `.wab` build instead of the pre-registration
listing—even in countries where pre-registration is active. To verify the
public pre-registration listing, use an account that isn't opted in to Internal
testing.

After Windows pre-registration is active, verify the store listing in the
Google Play Games on PC client on Windows:

1. Open a browser address bar or press Windows logo key+R and enter
   `googleplaygames://deeplink/details?id=PACKAGE_NAME`, where `PACKAGE_NAME`
   is your app's package name.
2. Using an account that isn't opted in to Windows Internal testing, confirm
   that the game's details page in the Google Play Games on PC client displays
   the **Pre-register** option. PC hardware requirements aren't displayed in
   the client until a Windows **Production** release is published.

During pre-registration, the dedicated PC web details page on Google Play
(`play.google.com/pc-store/games/details?id=...`) requires Google to add your
game to an allowlist. Without allowlist access, web requests redirect to the
mobile Play Store page. If you need the dedicated PC web details page enabled
during pre-registration, contact your Google representative or email
[google-play-games-pc@google.com](mailto:google-play-games-pc@google.com).

## Launch to production

Submitting a Windows `.wab` release for review on the **Production** track
doesn't stop or modify an active pre-registration campaign.

Pre-registration ends and converts to production together for Android and
Windows when you add your pre-registration countries to the default (Android)
**Production** track (for multiplatform games) or the Windows **Production**
track (for Windows-only games) and publish your release. Updating only the
Windows **Production** track on a multiplatform game doesn't end
pre-registration.