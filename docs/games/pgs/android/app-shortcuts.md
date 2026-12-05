---
title: https://developer.android.com/games/pgs/android/app-shortcuts
url: https://developer.android.com/games/pgs/android/app-shortcuts
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

Play Games Services can automatically add [app shortcuts](https://developer.android.com/develop/ui/views/launch/shortcuts), for
example to let users choose which Play Games Services profile to use. Play Games
Services adds or removes these app shortcuts based on the number of accounts on
the device and game usage.

## Available shortcuts

**Profile switcher** : A shortcut for players to switch between different Play
Games profiles. For more information, see
[How to switch Play Games profiles](https://support.google.com/googleplay/answer/14754238).

## Manage the Play Games services populated app shortcuts

If your game actively uses app shortcuts, you can limit the number of app
shortcuts populated by Play Games Services. To do this, add a
[meta-data](https://developer.android.com/guide/topics/manifest/meta-data-element.md.txt) element to any
`"android.intent.category.LAUNCHER"` activity declaration, setting the
following:

- `android:name` to `"com.google.android.gms.games.APP_SHORTCUTS_MAX_NUMBER"`
- `android:value` to the maximum number of app shortcut slots that Play Games Services can use. Set this value to `"0"` to disable shortcuts populated by Play Games Services, which removes dynamic shortcuts and disables pinned shortcuts.

### Example

This example shows how to limit the maximum number of app shortcut slots that
Play Games Services can use to 2. Consider an [app manifest](https://developer.android.com/guide/topics/manifest/manifest-intro.md.txt)
that initially looks like the following:

```xml
<manifest ... >
    <application ... >
        <activity android:name=".ExampleActivity" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        ...
    </application>
    ...
</manifest>
```

To apply the limit, update the app manifest as follows:

```xml
<manifest ... >
    <application ... >
        <activity android:name=".ExampleActivity" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <meta-data
                android:name="com.google.android.gms.games.APP_SHORTCUTS_MAX_NUMBER"
                android:value="2" />
        </activity>
        ...
    </application>
    ...
</manifest>
```

The maximum number of app shortcut slots that Play Games Services can use is
limited to 2.

## Merged manifest component (`PlayGamesAppShortcutsActivity`)

Starting with `com.google.android.gms:play-services-games-v2:20.0.0`, the Play
Games Services SDK automatically merges the following transparent trampoline
activity into your app's manifest:

```xml
<activity
    android:name="com.google.android.gms.games.internal.v2.appshortcuts.PlayGamesAppShortcutsActivity"
    android:exported="true"
    android:theme="@style/Theme.Games.Transparent" />
```

### Why `android:exported="true"` is declared

`PlayGamesAppShortcutsActivity` is the entry point invoked by Android home
screen launchers, including device-manufacturer and third-party launchers, when
a player selects a Play Games Services app shortcut such as **Profile
switcher** . Declaring `android:exported="true"` provides consistent shortcut
launch compatibility across launchers.

### Security considerations

Automated security scanners might flag `PlayGamesAppShortcutsActivity` because
it sets [`android:exported="true"`](https://developer.android.com/guide/topics/manifest/activity-element.md.txt#exported) without a custom permission.
On Google Play-certified devices, this component enforces the following
safeguards:

- **No arbitrary intent redirection**: The activity doesn't forward caller-supplied intents, URIs, or actions.
- **Trusted destinations only** : Google Play services validates the calling package and returns only its own Profile switcher UI or a **Feature not
  available** dialog.
- **Safe game restart**: If the player confirms a profile switch, the activity restarts only your game's own launcher activity as declared in your app manifest.

### Override `android:exported` if required by security policy

Core Play Games Services features, such as Sign-In, Achievements, Leaderboards,
and Saved Games, do **not** require `PlayGamesAppShortcutsActivity` to be
exported.

If your security policy strictly prohibits `android:exported="true"` on this
activity, disable Play Games Services app shortcuts *and* override the merged
attribute using [manifest merger markers](https://developer.android.com/build/manage-manifests.md.txt#merge_rule_markers):

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application ... >
        <activity android:name=".ExampleActivity" ... >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <!-- 1. Disable Play Games Services app shortcuts -->
            <meta-data
                android:name="com.google.android.gms.games.APP_SHORTCUTS_MAX_NUMBER"
                android:value="0" />
        </activity>

        <!-- 2. Override the merged trampoline activity to non-exported -->
        <activity
            android:name="com.google.android.gms.games.internal.v2.appshortcuts.PlayGamesAppShortcutsActivity"
            android:exported="false"
            tools:replace="android:exported" />
    </application>
</manifest>
```

> [!CAUTION]
> **Caution:** Don't set `android:exported="false"` or remove `PlayGamesAppShortcutsActivity` with `tools:node="remove"` without also setting `com.google.android.gms.games.APP_SHORTCUTS_MAX_NUMBER` to `"0"`. Otherwise, players who tap an active shortcut might encounter a `SecurityException` or `ActivityNotFoundException` on some launchers.