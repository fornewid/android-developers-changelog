---
title: https://developer.android.com/games/playgames/native-pc/unity/developer_mode
url: https://developer.android.com/games/playgames/native-pc/unity/developer_mode
source: md.txt
---

> Documentation index: https://developer.android.com/games/playgames/native-pc/unity/llms.txt

In order to successfully initialize the SDK inside of a game several
requirements must be satisfied. These include:

- Running from a digitally signed game executable

- Launching the game executable from Google Play Games

These can be burdensome for developers that are actively building their game
inside of a game editor or code IDE as they require packaging \& publishing the
game for release.

To provide a better development workflow the SDK offers a developer
mode. When enabled, the developer mode allows the SDK to function inside
of the Unity Editor. The SDK can be initialized without
requiring the executable to be digitally signed or launched from Google Play
Games.

## Prerequisites

- Complete [Integrate with Unity](https://developer.android.com/games/playgames/native-pc/unity/unity_start.md.txt).

- Obtain an early-access partner (EAP) GUID. This is a secret key that allows
  your development team to use the SDK from within the Unity Editor
  without needing to package or digitally sign your game executable or launch it
  from Google Play Games.

> [!NOTE]
> **Note:** Work with your Google Partner to get an early-access partner GUID for your development team. **Prepared to start onboarding?** Reach out by email to [google-play-games-pc@google.com](mailto:google-play-games-pc@google.com). The onboarding specialists will assist you with the next steps.

## **Step 1**: Enable developer mode in the manifest

> [!WARNING]
> **Warning:** Remove the `<IsDeveloperMode>` tag before you package or publish your game. Local success in developer mode doesn't validate production code signing or Authenticode certificate registration. Before publishing, validate your signed release candidate by following [Verify a release build without early-access partner
> configuration](https://developer.android.com/games/playgames/native-pc/checklist#verify-non-eap-release) in the launch checklist.

Enable developer mode for your application by setting `IsDeveloperMode` to
`true` inside of your application's `manifest.xml`.

```xml
<?xml version="1.0" encoding="utf-8"?>
<Manifest version="1">
   <Application>
     <PackageName>com.example.package</PackageName>
\<IsDeveloperMode\>true\</IsDeveloperMode\>
   </Application>
</Manifest>
```

When you run your game in Play mode inside the Unity Editor, your game runs
inside the Unity Editor process. Place the `manifest.xml` file in the same
folder as `Unity.exe` (for example,
`C:\Program Files\Unity\Hub\Editor\UNITY_VERSION\Editor\manifest.xml`, where
`UNITY_VERSION` is your installed Unity Editor version).

> [!NOTE]
> **Note:** This file applies to the Unity Editor installation, not to a single project. Update or remove it when you switch projects.

## **Step 2**: Enable early access

> [!WARNING]
> **Warning:** The early access partner GUID is a secret. Don't share this value.

Enable early access on the device where you are testing by setting the
`EarlyAccessPartnerGuid` string value under the
`HKLM\Software\Google\Play Games Services\EarlyAccessPartnerGuid` registry key.

This can be done either using the Windows Registry Editor, or from an admin cmd
terminal with the command:

    C:\> reg add "HKLM\Software\Google\Play Games Services" /v EarlyAccessPartnerGuid /t REG_SZ /d EAP GUID

After you add or update the `EarlyAccessPartnerGuid` value, restart the
**Google Play Games Services (VERSION)** service in Windows **Services** , where
`VERSION` is the installed service version, or restart Windows. Restarting only
the Google Play Games app window doesn't restart the service.

> [!NOTE]
> **Note:** The internal Windows service name is `GooglePlayGamesServices-VERSION`. On earlier installations, both the display name and the internal service name are `Google Play Games Services`.

If SDK initialization fails in developer mode, see the
[FAQ](https://developer.android.com/games/playgames/native-pc/faq.md.txt#Initialization).

## **Step 3**: Sign into Google Play Games for PC

When developer mode is enabled, the SDK uses the account signed into
[Google Play Games for PC](https://play.google.com/googleplaygames) when making API
calls. If multiple accounts are signed in, the active account will be used.

If your game has not been publicly released (has never published to the
production release track inside of the Play Console), we recommend using a
Google Account that has joined your game's internal testing group. Internal
testers will have access to your game before release which is required for some
SDK APIs to function. For example, completing a purchase with Play Billing. You
may manage your app's internal testers inside of the
[Play Console](https://google.play/business/internal-testing/).

## Next steps

Add Google Play PC features to your app:

- Sell digital goods with [Play Billing](https://developer.android.com/games/playgames/native-pc/unity/billing.md.txt)
- Measure your marketing with [Play Install Referrer](https://developer.android.com/games/playgames/native-pc/unity/install_referrer.md.txt)
- Protect your game with [Play Integrity for PC](https://developer.android.com/games/playgames/native-pc/unity/integrity.md.txt)

Before you publish your game, validate your production-signed release candidate
on a PC without EAP configuration by following
[Verify a release build without early-access partner
configuration](https://developer.android.com/games/playgames/native-pc/checklist#verify-non-eap-release).