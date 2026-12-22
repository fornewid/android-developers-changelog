---
title: https://developer.android.com/games/playgames/native-pc/faq
url: https://developer.android.com/games/playgames/native-pc/faq
source: md.txt
---

> Documentation index: https://developer.android.com/games/playgames/native-pc/llms.txt

<br />

This document answers common questions about SDKs and publishing for Google Play Games on PC.

## Monetization

1. Why does my purchase flow fail with Error Code 6 after adding a new billing or licensing key?

   Newly generated licensing keys in the Google Play Console experience a
   multi-hour caching and propagation delay in the commerce backend before
   Google Play's internal caches synchronize across all serving environments.
   Even though your game client can query product details successfully,
   purchase requests will fail with Error Code 6 until synchronization
   completes. Allow several hours after uploading or updating your licensing
   key before testing purchases.
2. Can I use the purchase flow without a backend server?

   From a security perspective, Google recommends using a backend server.

   For more information, see [Process without a backend server](https://developer.android.com/games/playgames/native-pc/billing.md.txt#process-no-backend).

   > [!NOTE]
   > **Note:** To process purchases without a backend server, you need special permissions. If your game requires these permissions, contact your Google partner.

3. Are existing API-based payment systems allowed after integrating the Google Play Games on PC SDK?

   All payments must be handled by Google Play Games on PC SDK using the
   Google Play Billing. You cannot use your existing API-based payment method
   in the same game.
4. How can we consume purchases in developer mode?

   Consume purchase in the developer mode within 3 minutes, otherwise the
   purchase will be refunded.
5. Are recurring payments or subscriptions supported?

   Not for the immediate future although you are welcome to provide specific
   use cases for us to add into our future roadmap.
6. What is the Billing Error in my purchase calls?

   [BillingError](https://developer.android.com/games/playgames/native-pc/reference/namespace/google/play/billing.md.txt#billingerror) is the response of the payment result. LaunchPurchaseFlow
   will return immediately without blocking but you must listen to the callback
   in order to know when it has finished and to capture the result.
7. How can I use client-side purchase verification?

   We recommend using server-side purchase and its verification process.
   Processing purchases from your client app requires your game to be on an
   allowlist. Please contact your Google Partner if your game requires access.
   For more information, see [Process without a backend server](https://developer.android.com/games/playgames/native-pc/billing.md.txt#process-no-backend).
8. What are the API limits for querying product details?

   The maximum number of products that can be queried in a single call to the
   [`QueryProductDetails`](https://developer.android.com/games/playgames/native-pc/reference/class/google/play/billing/billing-client.md.txt#queryproductdetails) API is 50. If you exceed this limit, you must
   split the request into multiple calls.
9. Why do product queries or purchase flows fail with internal errors when
   loading many product SKUs?

   > [!IMPORTANT]
   > **Important:** If your game encounters payment failures or `BillingError` errors---such as `BillingError::kError` in C++, `BillingError.Error` in C#, or `INTERNAL` and `UNAUTHENTICATED` errors in Google Desktop Services logs---when querying your catalog or initiating purchases, check your product query implementation first. Smaller test catalogs often succeed in developer mode while full production catalogs fail if requests are not properly batched and throttled.

   Querying too many product SKUs at once or calling `QueryProductDetails` in
   C++ or `QueryProductDetailsAsync` in Unity consecutively too many times in a
   short period---for example, dispatching dozens of batch calls in a tight loop
   or creating a new `BillingClient` instance per batch---can overload local
   IPC and backend connections. When those connections reset, product detail
   queries fail and your game can't obtain the offer tokens required to
   launch a purchase flow.

   To prevent these errors when loading your catalog, follow these practices:
   - **Follow the supported number of products per call:** Query no more than 50 products in a single `QueryProductDetails` or `QueryProductDetailsAsync` call, and cache the returned `ProductDetails` in memory instead of re-querying the full catalog repeatedly. For more information about supported batch limits and querying product details, see the preceding API limits question, [Show products available to
     buy](https://developer.android.com/games/playgames/native-pc/billing#show-products) for C++, and [Query product details](https://developer.android.com/games/playgames/native-pc/unity/billing.md.txt#query-details) for Unity.
   - **Avoid calling the APIs consecutively too many times in a short
     period:** Don't dispatch multiple product query batches simultaneously or back-to-back without pacing. Reuse a single `BillingClient` instance, serialize requests or limit concurrency to two or three in-flight calls at a time, and add a brief delay between consecutive batches.
   - **Update to the latest SDK:** Update your integration to the latest Google Play Games on PC SDK release, version 26.11.578.0 for C++ or 26.11.578.0 for Unity, from the [Play Games PC SDK downloads](https://developer.android.com/games/playgames/native-pc/downloads) page to ensure your client includes the latest billing and IPC stability improvements.
10. What parameters are required when calling Query Purchases or Launch Purchase
    Flow in the Billing Client?

    The function accepts `QueryPurchasesContinuation`, which is a function
    callback with the `std::function<void(QueryPurchasesResult)>` signature. The
    callback passes the result to you with all the `ProductPurchaseDetails`.
    This information is available in the SDK header files in the
    `includes/billing/models.h` file.

    The resulting `launch_purchase_flow_result` has `ok()` and `code()`
    functions. The `ok()` function returns whether the flow is successful. The
    `code()` function returns the `BillingError` enum
    (`includes/billing/enums.h`), which has 10 possible error cases, such as
    user canceled or network error.
11. Is a custom ordering supported for the Launch Purchase Flow in the Billing
    Client?

    In the current SDK design, there is no way to pass in your own payload.
    However, you can provide any combination of `obfuscated_account_id` and
    `obfuscated_profile_id`. You can provide none, just one, or both.

    The `offer_token` field is required and specifies the purchase offer that
    the user is attempting to buy in the checkout flow. For now, each SKU in
    Google Play has exactly one offer (for example, buy one item for $10). In
    the future, the Play billing team will provide support for multiple offers.

    To ensure metadata is associated in the case of purchase flow interruptions,
    store the metadata on your backend server prior to launching the purchase
    dialog and associate it with your user's account ID, the SKU being
    purchased, and the current timestamp. For more information, see
    [Associate a purchase with internal data](https://developer.android.com/google/play/billing/developer-payload.md.txt#associate).
12. What are the prerequisites for switching from Google billing with OAuth to
    the DLL-based Google billing?

    Games can continue to use the OAuth sign-in with Google to manage the
    signed-in account, but Google recommends that you stop using the legacy REST
    billing APIs. Switching from the REST billing APIs (with OAuth2 sign-in) to
    the SDK flow can be a feature-flagged operation, so both can coexist for a
    period of time while the game switches over.
13. When does a purchase open in the system browser instead of the in-game
    overlay?

    By default, [`LaunchPurchaseFlow`](https://developer.android.com/games/playgames/native-pc/reference/class/google/play/billing/billing-client.md.txt#launchpurchaseflow) in C++ and
    `LaunchPurchaseFlowAsync` in C# complete the purchase in-game using a
    WebView-based overlay without leaving the game client. If the user closes
    the overlay without paying, the callback immediately receives
    [`BillingError::kUserCanceled`](https://developer.android.com/games/playgames/native-pc/reference/namespace/google/play/billing.md.txt#billingerror) in C++ or `BillingError.UserCanceled` in
    C#.

    Google Play Games on PC falls back to opening the purchase flow in the
    system browser only when the in-game overlay can't be used or completed,
    such as in the following cases:
    - A purchase-verification or account re-authentication challenge can't be completed inside the overlay (for example, when the user selects another verification method).
    - The in-game overlay can't be started or displayed on the device.
    - A full-screen exclusive application prevents the overlay from displaying over the game window.

    When the purchase is handed off to the system browser, cancellation is
    reported on a best-effort basis. If the user cancels on the checkout page or
    closes the browser tab or window, the callback usually receives
    `kUserCanceled` (`BillingError.UserCanceled` in C#) within a few seconds.
    However, browser closure detection isn't guaranteed (for example, if the
    browser aborts the close signal, terminates unexpectedly, or the user leaves
    the tab open without paying). In those cases, the callback falls back to
    returning `kUserCanceled` after a timeout of about five minutes.

    Display an in-progress state while waiting for the callback, give the player
    a way to dismiss the waiting state in your UI, and handle any purchase that
    still completes (via the callback before the timeout, or by calling
    `QueryPurchases` on startup and when the game returns to the foreground).
14. Why does the in-game purchase overlay stay behind the game window or fall
    back to an external web browser?

    `LaunchPurchaseFlow` (C++) and `LaunchPurchaseFlowAsync` (C#) display an
    in-game WebView overlay above the game window. If Windows prevents the
    overlay from appearing above the game window in Z-order---for example, when an
    exclusive fullscreen app is active or when Google Desktop Services logs exit
    code `1615986697` (`0x60520009`) with `Overlay process exited due to failing
    to set foreground window`---Google Play Games on PC falls back to opening
    checkout in the system browser, which adds friction and increases
    cancellations and timeouts.

    This fallback typically happens for three Windows windowing reasons:
    - **Exclusive fullscreen mode:** Running the game in exclusive fullscreen mode bypasses Windows Desktop Window Manager (DWM) composition and prevents the overlay window from appearing above the game.
    - **Privilege elevation mismatch:** Running the game or launcher with administrator privileges prevents the standard-privilege (medium-integrity) purchase overlay from taking foreground focus under User Account Control (UAC) and User Interface Privilege Isolation (UIPI).
    - **Topmost window styles and focus loops:** Keeping `WS_EX_TOPMOST` or `HWND_TOPMOST` active on the game window, or calling `SetForegroundWindow` on the game window in a loop while checkout is active, forces the game above the overlay.

    To keep checkout in the in-game overlay, apply the fixes for your engine or
    packaging setup.

    **Unreal Engine**:
    - Use borderless windowed mode (`EWindowMode::WindowedFullscreen`) instead of exclusive fullscreen mode (`EWindowMode::Fullscreen`).
    - Set `FullscreenMode=1` in the `DefaultGameUserSettings.ini` file (`0` sets exclusive fullscreen and `1` sets `WindowedFullscreen`).
    - Release viewport mouse lock (`LockMouseToViewport`) before calling `LaunchPurchaseFlow`, and don't reclaim window focus while checkout is active.

    **Unity**:
    - Set **Player Settings \> Resolution and Presentation \> Fullscreen Mode** to **FullScreenWindow** (avoid `ExclusiveFullScreen`), or set `Screen.fullScreenMode = FullScreenMode.FullScreenWindow;` at runtime.
    - Unlock and show the cursor before calling `LaunchPurchaseFlowAsync` (`Cursor.lockState = CursorLockMode.None; Cursor.visible = true;`).

    **Win32, custom engines, and WAB packaging**:
    - Avoid running your game or launcher with administrator privileges. Keep `requestedExecutionLevel` set to `asInvoker` in your application manifest, and set `<launcher requiresElevation="false">` in the `play_publishing_config.xml` file when using [Installer Publishing](https://developer.android.com/games/playgames/native-pc/publish/developer-installed.md.txt).
    - Don't keep `WS_EX_TOPMOST` or `HWND_TOPMOST` active or call `SetForegroundWindow` on the game window in a loop during `LaunchPurchaseFlow`.
15. Does a user need to sign in separately for each game to make a purchase?

    The foreground account in Google Play Games is used for each game session,
    so you don't need to sign in again. The account that you use in Google Play
    Games when the game session starts is the account that API calls are issued
    as. The purchase flow will use this account automatically.
16. Can a game support both the PC SDK and legacy payment systems at the
    same time?

    The payment system operates under a dual-flow model depending on the game
    binary version. Users on legacy builds continue on the existing flow, and
    users on new builds transition to SDK-based payments. Users on both payment
    flows coexist during the transition period.

## Windows App Bundle

1. When submitting a WAB using a 3P launcher, is the game package required for
   review?

   You can just submit your installer and don't need to submit your entire game
   package, the reviewer will be able to download your game package using the
   installer.

   > [!NOTE]
   > **Note:** This guidance is specifically for developers using a 3P launcher to call your game.

2. Are there any limitations of WAB file size?

   For Installer Publishing, you can upload up to 10 GB file size for a WAB.
   For Play Managed Publishing, the maximum WAB file size limit is 200 GB.
3. Why isn't my game installing or appearing after I uploaded my WAB?

   If your game is being onboarded without a pre-existing PC version (a "first-
   time WAB"), the system may automatically place it into a Managed Publishing
   holding state. This happens because there is no existing baseline to update.
   To fully release the WAB and make the game available for installation, you
   must navigate to the Google Play Console and manually execute the
   [required publish action](https://developer.android.com/games/playgames/native-pc/publish/play-managed-installation.md.txt#send-review) (for example, click "Publish changes").
4. How do I upload the WAB for internal testing?

   In Google Play Console, go to **Test and release \> Testing \> Internal
   testing** , select the **Google Play Games on PC** track, configure up to
   100 testers, upload your `.wab` file, and click **Save and publish** .
   Testers must open the Play Console opt-in web link to
   accept the invite, and then install the build using
   `googleplaygames://deeplink/details?id=PACKAGE_NAME`, where `PACKAGE_NAME`
   is your app's package name.

   If your account hasn't been onboarded yet, email
   [google-play-games-pc@google.com](mailto:google-play-games-pc@google.com) for assistance with the
   next steps.
5. Where should the WAB package be uploaded?

   Upload the `.wab` package in Google Play Console on the
   **Google Play Games on PC** track under **Test and release \> Testing \>
   Internal testing** (for QA) or **Test and release \> Production** (for
   release). Use **Managed publishing** on the **Publishing overview** page to
   control when your approved release goes live. For step-by-step instructions,
   see [Play Managed Publishing](https://developer.android.com/games/playgames/native-pc/publish/play-managed-installation.md.txt#send-review).

## PC SDK

1. What are the differences between the Legacy API and
   Google Play Games on PC SDK?

   - The legacy API only offers billing functionality.
   - The PC SDK supports Google Desktop Service (GDS) and full PC features.
   - No browser-based Google Sign-in is required with the PC SDK.
2. Is there an alternative way to initialize the SDK by launching the game
   directly using the game launcher, without going through Google Play Games on PC?

   Your game must be launched through the Google Play Games on PC client. For
   more details, refer to this [developer document](https://developer.android.com/games/playgames/native-pc/setup.md.txt#step-4).
3. Does the PC SDK support multibyte characters in the PEM certification
   file?

   Yes, the SDK supports multibyte characters for certification.
4. How does the SDK handle Google Account sign-in for multiple instances or
   accounts?

   Each game launch in Google Play Games is treated as a "game session" and
   each "game session" can have an account associated with it. They can be
   different. So if you launch the game with account A, and then switch to
   account B and relaunch both can run at the same time.
5. Does the Play Install Referrer integration work with the PC SDK?

   The PC SDK (25.5.409.0 and higher) supports the Play Install Referrer API.
   For more information, see [Play Install Referrer API](https://developer.android.com/games/playgames/native-pc/install_referrer.md.txt).

## Launcher

1. If a player uses a 3P launcher instead of the Google Play Client, will their
   Play Games Services account sync automatically?

   For the SDK functions to operate, the game must be launched directly through
   the Google Play Games client. If another process, such as an installer or
   launcher application, initiates the game, then that process must itself be
   launched from the Google Play Games client. The game must pass all
   parameters received from the client to the client process.
2. How do I handle initialization if Google Play Games launches a third-party
   game launcher?

   You are not required to integrate the SDK directly into your launcher.
   However, you must pass all command-line arguments received by the launcher
   from the Google Play Games client directly to the spawned child process (the
   game executable). If initialization fails (for example, by returning
   `kActionRequiredShutdownClientProcess`), all processes including the
   launcher must be terminated so Google Play Games can attempt to recover and
   relaunch the game automatically. For more details, see
   [Step 5 in the setup guide](https://developer.android.com/games/playgames/native-pc/setup.md.txt#step-5).
3. How can I handle updates and maintenance to my game and launcher after it is
   in production?

   If you use [Play Managed Publishing](https://developer.android.com/games/playgames/native-pc/publish/play-managed-installation.md.txt), Google Play Games on PC
   automatically manages game updates when you publish a new `.wab` release.
   If you use [Installer Publishing](https://developer.android.com/games/playgames/native-pc/publish/developer-installed.md.txt), subsequent updates and maintenance
   must be implemented through your launcher, which must be capable of updating
   both the game and the launcher itself.
4. How does the installer receive the GPG session token for Auto-Play?

   GPG passes the session token using the `--g_session_token=<token>`
   command-line argument to the installer. To enable this, you must set
   `acceptsCommandLineArguments="true"` in your `play_publishing_config.xml`.

   The installer is responsible for extracting this token and using it to
   launch the game. If the token generation fails, GPG launches the installer
   without the token (fallback).
5. What are the requirements for distributing a third-party launcher on
   Google Play Games on PC?

   If you distribute a third-party launcher with your game on
   Google Play Games on PC, your installer and launcher must meet these
   requirements:
   - **Single-title and shared launcher scope:** Google recommends distributing a dedicated single-title (1:1) launcher with your game. If you use a shared multi-title (1:M) launcher, every title shown in it must also be distributed on Google Play Games on PC.
   - **Prohibited content and links:** Launchers installed through Google Play Games on PC must not distribute non-Play PC executables, link to third-party PC storefronts, or display external webstore or non-Play billing top-up links.
   - **Desktop and Start menu shortcuts:** Any desktop or Start menu shortcut that your installer or launcher creates must launch the game through Google Play Games on PC using `googleplaygames://launch/?pid=2&id=com.company.gamename`, rather than opening a standalone launcher executable directly.

   For more information, see
   [Third-party launcher requirements](https://developer.android.com/games/playgames/native-pc/publish/developer-installed.md.txt#third-party-launcher-requirements).

## Initialization

1. When I start a game using the Google Play Games app, does it sync my Google
   Account details?

   After launching the game through Google Play Games client, the account is
   automatically synchronized and there's no need to login through the Google
   Login process again.
2. Is it possible to reuse the initialization parameters multiple times?

   This is possible as long as the Google Play Games client is running and the
   login information is valid. However, in scenarios like the one described in
   the guide, all processes launched by the game must be terminated when the
   user closes the game or the game exits due to an SDK initialization failure,
   such as `kActionRequiredShutdownClientProcess`.
3. Is there any way to create a shortcut to open the game directly?

   You can use the following URI for opening the game directly:

   `googleplaygames://launch/?pid=2&id=com.company.gamename`

   The URI supports detecting whether the Google Play Games on PC client is
   opened. If the client is not open, the Google Play Games client opens before
   the game or launcher runs. You need to manage the game or launcher to
   prevent multiple instances from running.

   Desktop and Start menu shortcuts that an installer or third-party launcher
   creates must launch through Google Play Games on PC using
   `googleplaygames://launch/?pid=2&id=com.company.gamename`, rather than
   pointing directly to a standalone launcher executable.
4. Is there any way to verify the Google Play Games on PC installation without
   using the SDK?

   You can verify the installation status of Google Play Games on PC without
   integrating the SDK by checking for the presence of the following Windows
   Registry key:

   `HKEY_LOCAL_MACHINE\SOFTWARE\Google\Play Games Services`

   The presence of this key indicates that the Google Play Games services
   (required to run games on PC) are installed on the machine. If the key is
   missing, you should direct the user to the
   [Google Play Games on PC installation page](https://play.google.com/googleplaygames) to download and install the
   client.
5. Why does SDK initialization fail in developer mode?

   If `GooglePlayInitialize` (C++) or
   `GooglePlayInitialization.InitializeAsync` (C#) fails while running an
   unsigned build in developer mode, check the error details and verify the
   following:
   - **Restart the service after setting the early-access partner (EAP)
     GUID** : If initialization fails with `InitializationError::kError` (C++) or `InitializationError.Error` (C#) and the message `Internal error`, restart the **Google Play Games Services (VERSION)** service in Windows **Services** , or restart Windows. Restarting only the Google Play Games app window doesn't restart the service. For the internal service name and earlier installations, see [Enable early access](https://developer.android.com/games/playgames/native-pc/setup/developer_mode.md.txt#step-2). Also confirm that `EarlyAccessPartnerGuid` matches the GUID provided for your team.
   - **Verify the `manifest.xml` file location and contents** : Confirm that the `manifest.xml` file is in the same directory as the executable initializing the SDK. In Play mode inside the Unity Editor, that directory is the [Unity Editor folder](https://developer.android.com/games/playgames/native-pc/unity/developer_mode.md.txt#step-1). Also confirm that the file contains `<IsDeveloperMode>true</IsDeveloperMode>` directly under `<Application>` using lowercase `true`. A missing or invalid `manifest.xml` fails with `InitializationError::kError` (C++) or `InitializationError.Error` (C#) and an invalid or missing package name message. A missing or non-lowercase `<IsDeveloperMode>true</IsDeveloperMode>` tag fails with `InitializationError::kActionRequiredShutdownClientProcess` (C++) or `InitializationError.ActionRequiredShutdownClientProcess` (C#) once `EarlyAccessPartnerGuid` is synced.
   - **Verify your signed-in account** : Confirm that you're signed in to Google Play Games on PC. If no account is signed in, initialization fails with `InitializationError::kError` (C++) or `InitializationError.Error` (C#) and the message `No account available`. For full setup instructions, see the developer mode guide for [C++](https://developer.android.com/games/playgames/native-pc/setup/developer_mode.md.txt) or [Unity](https://developer.android.com/games/playgames/native-pc/unity/developer_mode.md.txt).
6. Why does SDK initialization succeed in developer mode but fail for players
   or on a non-EAP PC?

   Developer mode bypasses production signing and launch checks for local
   testing. A build that initializes in developer mode can still fail with
   `InitializationError::kError` (C++) or `InitializationError.Error` (C#) on a
   player's PC or on a test PC without early-access partner (EAP) configuration
   if the release build isn't set up for production verification.

   Check the following areas when troubleshooting a release build failure:
   - **Verify the release manifest and launch flow:** Confirm that the packaged `manifest.xml` file omits `<IsDeveloperMode>` and specifies the exact Play package name for your app. Launch the game through Google Play Games on PC. If you use a launcher or bootstrapper, verify that it forwards all command-line arguments to the executable that initializes the SDK.
   - **Check Authenticode signing and certificate registration (Installer
     Publishing):** Signing the executable and registering its certificate for your Play application are separate steps, and prior publication or a WAB upload alone doesn't prove runtime verification. Confirm that the executable initializing the SDK is signed with your production Authenticode certificate and that the full public X.509 certificate (not a bare public key) is registered for the matching Play application. For configuration details, see [Digitally sign your game](https://developer.android.com/games/playgames/native-pc/setup.md.txt#step-3).
   - **Inspect diagnostics before assuming a signing mismatch:** If diagnostic logs explicitly indicate a missing or mismatched signature, compare the Authenticode certificate on the executable initializing the SDK with the certificate registered for your Play application. Don't attribute every `PERMISSION_DENIED` failure to signing---permission errors can also come from other caller, package, or account checks, so review the specific diagnostic details before changing certificates.
   - **Reproduce and verify on a clean non-EAP PC:** Before releasing a build or fix to production, follow [Verify a release build without early-access partner
     configuration](https://developer.android.com/games/playgames/native-pc/checklist#verify-non-eap-release) in the launch checklist to test the signed release candidate through the Windows **Internal
     testing** track on a PC without EAP configuration.

## Testing

1. Are there any open testing or closed testing environments similar to the
   mobile?

   Google Play Console supports the **Internal testing** track (up to 100
   testers) for Windows on the **Google Play Games on PC** track, while closed
   and open testing tracks aren't supported on Windows.
2. How can I add new testers?

   Add and manage tester email lists directly on the
   **Google Play Games on PC** **Internal testing** track in
   Google Play Console (**Test and release \> Testing \> Internal testing** ).
   You can configure up to 100 testers separately from your Android testers.
   Testers accept the opt-in web link and install the build using
   `googleplaygames://deeplink/details?id=PACKAGE_NAME`.

## Pre-registration

1. Does Google Play Games on PC support pre-registration?

   Yes. You can enable Google Play Games on PC pre-registration in
   Google Play Console under **Test and release \> Pre-registration** on the
   **Supported devices** tab by adding a Windows app bundle (`.wab`) from your
   app's library, either alongside Android pre-registration or with only a
   Windows `.wab`. Target countries or regions, rewards, and the 90-day
   campaign window are shared with Android, and adding a Windows bundle to an
   active pre-registration campaign doesn't require a separate review.
   **Pre-registration testing** isn't supported for Windows; instead, use the
   Windows **Internal testing** track, which serves the internal `.wab` to
   opted-in testers even in pre-registration countries (use a non-tester
   account to verify the pre-registration listing). For step-by-step
   instructions, see [Set up pre-registration](https://developer.android.com/games/playgames/native-pc/publish/pre-registration.md.txt).
2. Does submitting my Windows production build for review stop
   pre-registration?

   No. Submitting a Windows `.wab` release for review on the **Production**
   track doesn't affect or end an active pre-registration campaign.
   Pre-registration ends and converts to production together for Android and
   Windows when you add your pre-registration countries to the default
   (Android) **Production** track (for multiplatform games) or the Windows
   **Production** track (for Windows-only games) and publish your release;
   updating only the Windows **Production** track on a multiplatform game
   doesn't end pre-registration. For more details, see
   [Set up pre-registration](https://developer.android.com/games/playgames/native-pc/publish/pre-registration.md.txt).

## Miscellaneous

1. Can I use a VPN?

   For developers requiring to test their game in [regions](https://support.google.com/googleplay/answer/11358071#zippy=%2Ccountryregion-availability) where Google Play Games on PC is not supported, we recommend that you use a VPN to
   acquire an IP address from a [supported region](https://support.google.com/googleplay/answer/11358071).

   Ensure that you enable [TUN mode](https://proprivacy.com/guides/tun-tap) on VPN. Guidance on enabling TUN mode
   and configuring the firewall can be found in the VPN provider's operating
   manual.

   After the TUN mode is enabled, [install](https://play.google.com/googleplaygames/?e=WebskySupportFCCInFCP::Arm_Launch) the Google Play Games on PC and
   the [emulator](https://developer.android.com/games/playgames/emulator.md.txt) for testing purposes.
2. How can I start developing for Google Play Games on PC in Unity or UE
   Editor?

   - Enable developer mode for [C++](https://developer.android.com/games/playgames/native-pc/setup/developer_mode.md.txt) or [Unity](https://developer.android.com/games/playgames/native-pc/unity/developer_mode.md.txt) and proceed with testing.
   - Add the `manifest.xml` and `.dll` files. For more information, see [developer document](https://developer.android.com/games/playgames/native-pc/setup.md.txt#prerequisites).
   - Register an [early access partner GUID](https://developer.android.com/games/playgames/native-pc/setup/developer_mode.md.txt#step-2) for testing purposes.
3. How can I use registry keys correctly?

   You should create registry keys based on the root hive. You can set the root
   hive as either `HKEY_LOCAL_MACHINE` or `HKEY_CURRENT_USER` depending on your
   purpose and the nature of the data. The `HKEY_LOCAL_MACHINE` hive is used as
   an example in the guidelines.
4. What are the requirements for Google's review of PC packages?

   PC packages undergo malware scanning, after which reviewers test only the
   game installation, successful startup, and uninstallation processes.
5. Is it necessary to integrate all APIs?

   Other APIs are not required, but they offer additional benefits.
   `google::play::billing` is required for in-app purchases and selling digital
   content. `google::play::install_referrer` is required for tracking referral
   data to help you understand which traffic sources send the most users to
   download your app. `google::play::games::integrity` is required to protect
   your app from bad actors by detecting potentially risky devices and unknown
   emulators.
6. Why are some game processes terminated when the Google Play Games client is
   closed, while others are not?

   Google doesn't control the sub processes or processes of the running game.
   The behavior depends on whether the game is an emulated Android game or a
   PC game. Emulated games are installed inside their own environment,
   so their behavior depends largely on emulator initialization and shutdown.
7. Should I use Google Play Games uninstallation capability or a custom
   uninstaller?

   Google recommends using our Google Play Games uninstallation capability.

## Further assistance

If you need further help not covered in this FAQ, please reach out to
[google-play-games-pc@google.com](mailto:google-play-games-pc@google.com)