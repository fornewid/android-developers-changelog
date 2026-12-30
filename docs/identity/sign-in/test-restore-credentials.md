---
title: https://developer.android.com/identity/sign-in/test-restore-credentials
url: https://developer.android.com/identity/sign-in/test-restore-credentials
source: md.txt
---

> Documentation index: https://developer.android.com/identity/sign-in/llms.txt

The [Restore Credentials](https://developer.android.com/identity/sign-in/restore-credentials.md.txt) feature within Credential Manager provides a
frictionless transition for users moving to a new device. While testing the
feature, you can use either of the following approaches:

- **Separate devices**: Use a source device to perform the backup and a separate target device to perform the restore, or use two separate Android Studio emulators.
- **Single device**: Use one physical device or an Android Studio emulator. After the app backs up its data, uninstall and reinstall the app, and then perform the restore.

This guide describes how to test Restore Credentials without two physical phones
or factory resets, using automated tests or Android Studio's Backup and Restore
tooling. It also describes what to verify on real devices before you release
your app.

## Choose a testing method

Use automated tests for repeatable checks and continuous integration (CI). Use
Android Studio for one-off manual checks or when your project can't use
automated tests yet, and verify a restore on real devices before you release
your app:

| Testing method | Devices required | Best for | Key caveats |
|---|---|---|---|
| [**Automated tests**](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt#automated-testing) (recommended for CI) | 1 or 2 connected emulators or devices | Repeatable checks on your development machine and in CI | Alpha. Requires Android Gradle plugin (AGP) 9.5.0-alpha06 or later (9.5.0 or later recommended), Gradle 9.6.0 or later, two `android.experimental.*` flags, and command-line execution (no Android Studio editor support yet). The `CLOUD_ENCRYPTED` mode requires `android:allowBackup="true"`, doesn't check the Google Account or screen lock during restore, and still restores `isCloudBackupEnabled = false` keys; use `DEVICE_TO_DEVICE` if `android:allowBackup="false"`. |
| [**Android Studio Backup and Restore**](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt#use-android-studio) | 1 or 2 emulators or devices | Projects that can't use AGP 9.5.0-alpha06 or later yet, and one-off manual checks | Runs the same simulated backup and restore as automated tests, so it has the same caveats (use **Device to Device** if `android:allowBackup="false"`). |
| [**Real devices**](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt#real-devices) | 2 physical devices | A final check of your release build before launch | Manual. In most restore flows, the target device must be new or factory reset. |

## Prerequisites

To use automated tests or Android Studio, verify the following prerequisites.
The Android 12 (API level 31) and Google Play services 25.22.34 minimums apply
only to automated tests and Android Studio's Backup and Restore feature; Restore
Credentials itself, including [real-device testing](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt#real-devices), supports Android 9 (API
level 28) or higher and Google Play services version 24.22 (`242200000`) or
higher:

- A [virtual device](https://developer.android.com/studio/run/managing-avds.md.txt) or physical device running Android 12 or higher with a **Google Play** system image (not a bare AOSP or Google APIs-only image).
- Google Play services version 25.22.34 (version code `252234000`) or higher. Devices running API level 36.1 or higher require version 26.33.30 (`263330000`) or higher, and apps using the WebAuthn `largeBlob` extension require version 26.43.10 (`264310000`) or higher. To check the installed version, run `adb shell dumpsys package com.google.android.gms | grep -E
  "versionCode|versionName" | head -n 2` (the first pair is the active version). If a new **Google Play** emulator bundles a lower version, update it from the Play Store or **Extended controls \> Google Play \> Update** and rerun the command.
- When creating cloud-enabled keys (`isCloudBackupEnabled = true`, the default): a Google Account signed in on the test device or emulator, Android backup turned on, and a PIN, pattern, or password screen lock configured under **Settings \> Security** (unlocked after boot) so cloud end-to-end encryption (E2EE) is active and Credential Manager doesn't throw [`E2eeUnavailableException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/E2eeUnavailableException.md.txt).
- A [debuggable build](https://developer.android.com/studio/debug.md.txt) of your app, such as the default `debug` build variant (`isDebuggable = true` in Kotlin DSL).

## Run automated tests (recommended for CI)

[Automated backup and restore tests](https://developer.android.com/studio/preview/backup-restore-testing.md.txt) are JUnit 5 tests that run on your
development machine. They back up and restore your app on connected devices or
emulators, so you can repeat them after every change and in CI.

> [!WARNING]
> **Experimental:** Automated backup and restore testing is in the alpha phase, and its APIs might change between releases.

To add a test suite to your app module, see [Set up your project](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#setup). The
example in this section requires version 1.0.0-alpha06 or later of the
`androidx.test.backup` libraries (version 1.0.0-alpha07 or later is recommended
for faster runs and improved test isolation). Set the version with the
`backupTestLibraryVersion` property.

In the suite's `androidTest` source set (for example,
`app/src/backupTest/androidTest/java/com/example/myapp/RestoreKeyActions.kt`),
write a device action that creates the restore key and returns its credential
ID. In this example, `createRequestJson` and `getRequestJson` are the request
JSON strings that your app passes to Credential Manager:


```kotlin
class CreateRestoreKeyAction : BackupDeviceAction {
    override fun execute(
        context: Context,
        args: BackupDeviceActionArgs,
    ): BackupDeviceActionResult {
        val cloudBackup = args["cloud_backup"]?.toBooleanStrict() ?: true
        val request = CreateRestoreCredentialRequest(
            createRequestJson,
            isCloudBackupEnabled = cloudBackup,
        )
        val response = runBlocking {
            CredentialManager.create(context).createCredential(context, request)
        } as CreateRestoreCredentialResponse
        val id = JSONObject(response.responseJson).getString("id")
        return BackupDeviceActionResult.success(mapOf("credential_id" to id))
    }
}
```

<br />

Add a second device action that retrieves the restore key and verifies that its
credential ID matches the one returned before backup:


```kotlin
class VerifyRestoreKeyAction : BackupDeviceAction {
    override fun execute(
        context: Context,
        args: BackupDeviceActionArgs,
    ): BackupDeviceActionResult {
        val request = GetCredentialRequest(
            listOf(GetRestoreCredentialOption(getRequestJson))
        )
        val response = runBlocking {
            CredentialManager.create(context).getCredential(context, request)
        }
        val credential = response.credential as RestoreCredential
        val id = JSONObject(credential.authenticationResponseJson)
            .getString("id")
        val expected = args["credential_id"]
        return if (id == expected) {
            BackupDeviceActionResult.success()
        } else {
            BackupDeviceActionResult.failure("Expected $expected, found $id")
        }
    }
}
```

<br />

In the suite's `test` source set (for example,
`app/src/backupTest/test/java/com/example/myapp/RestoreKeyTest.kt`), add a host
test that creates the key on the source device, restores it on the target
device, and verifies that the credential ID matches. Define `CREATE_RESTORE_KEY`
and `VERIFY_RESTORE_KEY` as the fully qualified class names of your
`BackupDeviceAction` implementations (for example,
`"com.example.myapp.CreateRestoreKeyAction"` and
`"com.example.myapp.VerifyRestoreKeyAction"`):


```kotlin
@ExtendWith(BackupRestoreExtension::class)
class RestoreKeyTest {

    @Test
    fun restoreKeyTransfersToNewDevice(
        @Device(role = "source") source: BackupRestoreController,
        @Device(role = "target") target: BackupRestoreController,
        @TempDir outputDir: Path,
    ): Unit = runBlocking {
        source.runBackupRestoreFlow(
            storage = StorageDomain.CustomData(
                populateAction = CREATE_RESTORE_KEY,
                verifyAction = VERIFY_RESTORE_KEY,
                populateArgs = mapOf("cloud_backup" to "false"),
                verifyArgs = emptyMap(),
            ),
            outputDir = outputDir,
            mode = BackupTransportMode.DEVICE_TO_DEVICE,
            restoreOn = target,
            resetMode = AppResetMode.REINSTALL,
        )
    }
}
```

<br />

The explicit `Unit` return type is required because the `runBackupRestoreFlow`
method returns a `BackupRestoreController` object, and JUnit 5 skips or fails
the run on test methods that return a value.

To run the test, connect one or two devices and run the suite's Gradle task. If
only one device is connected, the test simulates the transfer on that device:

```bash
./gradlew :app:testDebugBackupTestDefaultTestSuite
```

On API level 34 and lower, clearing app data can retain a recently restored key,
so pass the `AppResetMode.REINSTALL` value (or call the `reinstallApp` method)
to clear it before restoring. The example passes `"cloud_backup" to "false"` so
the device-to-device test runs on a headless CI emulator without a Google
Account or screen lock.

To test other modes or configurations:

- **Cloud restore** : Change the `mode` argument to the `BackupTransportMode.CLOUD_ENCRYPTED` value and omit both the `populateArgs` and `verifyArgs` parameters. To pass `mapOf("cloud_backup" to "true")` for `populateArgs` instead, keep `verifyArgs = emptyMap()`, because `StorageDomain.CustomData` only provides 2-argument and 4-argument constructors. Cloud restore testing requires `android:allowBackup="true"` and the cloud E2EE prerequisites on the source device.
- **Modes without restore keys** : The `CLOUD_UNENCRYPTED` and `LOCAL` modes don't include restore keys.
- **`android:allowBackup="false"` apps** : Use the `DEVICE_TO_DEVICE` mode with only `StorageDomain.CustomData` (and optional `StorageDomain.ExcludedData`) domains; mixing in app-data domains such as `StorageDomain.Preference` causes the flow to fail. Alternatively, instead of calling the `runBackupRestoreFlow` method, call the `performBackup` method with `DEVICE_TO_DEVICE` and the `performRestore` method directly.

> [!CAUTION]
> **Caution:** Backup files from the `CLOUD_ENCRYPTED` and `DEVICE_TO_DEVICE` modes contain the restore key (and any `largeBlob` payload) without encryption. Treat them as secrets, keep custom `outputDir` paths out of version control and shared CI artifacts, and don't pass `-Dandroidx.test.backup.report.includeRawArchives=true` on shared test reports.

## Use Android Studio's Backup and Restore feature

If your project can't run automated tests yet, or you want a manual check, use
the [Backup and Restore feature](https://developer.android.com/studio/releases/past-releases/as-narwhal-3-feature-drop-release-notes.md.txt#test-backup-restore) in Android Studio
Narwhal 3 Feature Drop \| 2025.1.3 or later. It runs the same simulated backup
and restore as automated tests.

To test Restore Credentials in Android Studio, back up your app's data from a
device, and then restore it on the same device or another device. After
restoring the app, the authentication state is automatically restored.

> [!CAUTION]
> **Caution:** **Device to Device** and **Cloud** backup files contain the unencrypted restore key (and any `largeBlob` payload) and are saved to your project root directory by default. Treat them as secrets, keep them out of version control, and delete them after testing.

### Back up authentication data in Android Studio

To test the backup flow in Android Studio, complete the following steps:

1. Run your app on the emulator.
2. Sign in to the app using any authentication mechanism (for example, username and password, passkeys, or Sign in with Google) so your app calls the `createCredential` method with a `CreateRestoreCredentialRequest` object.
3. Click **Backup App Data** on the device options at the top of the running
   device window.

   ![Backup App Data in Android Studio](https://developer.android.com/static/identity/sign-in/images/test-restore-step1.png) **Figure 1.** Backup App Data in Android Studio.
4. For **Backup type** , select **Device to Device** or **Cloud**.

   > [!NOTE]
   > **Note:** Google Play services transfers the `RestoreCredential` key pair regardless of the `android:allowBackup` attribute. However, we recommend setting `android:allowBackup="true"` in the `AndroidManifest.xml` file, which is required for both background restoration in the `BackupAgent.onRestoreFinished` method and Android Studio's **Cloud** backup test action. If your app keeps `android:allowBackup="false"`, test using the **Device to Device** backup type in Android Studio and verify foreground restoration on your launcher activity's first launch.

5. Click **OK**.

### Test restored authentication

After the backup is completed, either use the same device to test the restore
step or use a different device.

To test the restore flow in Android Studio, complete the following steps:

1. To test with the same device, uninstall and reinstall the app with the
   `adb uninstall` and `adb install` commands. This clears all local app data
   and the previous restore key on the device. To use a new device, install the
   app on the new device.

   > [!NOTE]
   > **Note:** In a production environment, users typically navigate the setup wizard while onboarding. However, Android Studio's restore flow simulates the setup wizard flow, letting you test the restoration process without manually performing the initial device setup.

2. To test **Tier 1 background restoration** (the
   `BackupAgent.onRestoreFinished` method) without launching your app first,
   skip launching after `adb install`. If you install through Android Studio
   instead, open **Run \> Edit Configurations** and set **Launch Options \>
   Launch** to **Nothing** before installing. If you launch the app before
   running **Restore App Data**, you are redirected to the authentication
   screen because the restore key hasn't been restored to the device yet.

3. Click **Restore App Data** on the device options of the running device
   window and select the recently created backup.

   ![Restore App Data in Android Studio](https://developer.android.com/static/identity/sign-in/images/test-restore-step2.png) **Figure 2.** Restore App Data in Android Studio.
4. Inspect Logcat to confirm the `BackupAgent.onRestoreFinished` method
   retrieved the `RestoreCredential` object in the background, or open the app
   to verify that the user is signed in automatically:

   - **App data and backup exclusions (when `android:allowBackup="true"`)** : If you enabled `android:allowBackup="true"`, confirm that your expected user preferences and local app state restored cleanly, that raw authentication tokens weren't backed up in default storage, and that your local sync marker (such as `has_synced_restore_credential` in [`Context.getNoBackupFilesDir()`](https://developer.android.com/reference/android/content/Context.md.txt#getNoBackupFilesDir())) wasn't copied to the restored install.
   - **`largeBlob` payload (optional)** : If your app uses the WebAuthn `largeBlob` extension on Google Play services 26.43.10 (`264310000`) or higher, confirm that `clientExtensionResults.largeBlob.blob` returned your expected login session token or account metadata.

## Verify on real devices before release

Automated tests and Android Studio simulate a restore and work only with
debuggable builds of your app. Before you release your app, run a restore on
real devices to verify the following:

- **Your release build**: Restore keys are bound to your app's package name and signing certificate. Test the build that your users install, which isn't debuggable and is signed with your release key, such as a build from a Google Play testing track.
- **A cloud restore** : A key created with `isCloudBackupEnabled = true` restores from a cloud backup only when the user signs in to the same Google Account and enters the previous device's PIN, pattern, or password. A key created with `isCloudBackupEnabled = false` transfers only from device to device.
- **Device manufacturer transfer tools**: If your users transfer data with a manufacturer's transfer tool instead of the standard Android setup flow, test a transfer with that tool.

During setup of the target device, choose to copy data from the source device or
to restore from a cloud backup. For the steps of each restore flow, see
[Testing restore flows](https://developer.android.com/identity/block-store/testing-restore-flows.md.txt) in the Block Store guide. After setup finishes, open
your app and confirm that the user is signed in.

## Verification checklist

Before releasing your integration to production, verify these core scenarios:

- **Cloud backup restore** : Confirm sign-in restores cleanly on a device with a signed-in Google Account, Android backup turned on, and a PIN, pattern, or password screen lock. Because simulated cloud tests don't check the Google Account or screen lock, verify this scenario on [real devices](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt#real-devices) before release.
- **`E2eeUnavailableException` and device-to-device fallback** : Remove the test device's screen lock or turn off backup so creating a key with `isCloudBackupEnabled = true` throws `E2eeUnavailableException`. Confirm your app catches the exception and retries with `isCloudBackupEnabled = false`, and verify a device-to-device restore (`BackupTransportMode.DEVICE_TO_DEVICE` or **Device to Device** in Android Studio) succeeds. For cloud-restricted apps that intentionally skip cloud backup, call the `createCredential` method with `isCloudBackupEnabled = false` directly and verify a device-to-device restore succeeds.
- **Tier 1 background restore and push notifications** : Run a restore without launching your app first---the `performRestore` and `runBackupRestoreFlow` methods do this by default, or in Android Studio set **Launch Options \>
  Launch** to **Nothing** before installing and running **Restore App Data** . Testing Tier 1 requires `android:allowBackup="true"` and at least some backed-up app data (for example, pairing `StorageDomain.CustomData` with a built-in domain such as `StorageDomain.Preference`); otherwise, Android skips restoring app data and doesn't invoke `BackupAgent.onRestoreFinished`. Confirm in Logcat or a verify device action that the `BackupAgent.onRestoreFinished` method retrieves the restore key synchronously and uploads a fresh FCM token before the app opens.
- **Tier 2 foreground fallback** : Enable airplane mode during the restore so Tier 1 fails. For automated tests, use USB or an emulator because airplane mode disconnects wireless ADB. Next, disable airplane mode, open the app, and confirm that your launcher activity's `onCreate` method retrieves the restore key and signs the user in. In automated tests, launch the activity inside a `BackupDeviceAction` implementation using the `ActivityScenario` class instead of calling the `launchApp` method followed by the `runOnDevice` method, because the `runOnDevice` method restarts the app process and can stop foreground restore before it completes. Using the `ActivityScenario` class in a device action requires `androidx.test.backup` 1.0.0-alpha07 or later and the `androidx.test:core` library in the suite's `testApk` dependencies block; see [Write device actions](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#custom-actions).
- **Sign-out and remote revocation** : Sign out or trigger a server HTTP `401
  Unauthorized` response, and confirm your app [deletes the restore key](https://developer.android.com/identity/sign-in/restore-credentials-implementation#delete-restore) with the `ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL` constant, clears active credential state, and deletes its local sync marker in [`Context.getNoBackupFilesDir()`](https://developer.android.com/reference/android/content/Context#getNoBackupFilesDir()). If your app sets `android:allowBackup="true"`, include backed-up app data so the backup isn't empty, then back up, reinstall, and restore the app to confirm it launches signed out. If your app sets `android:allowBackup="false"`, backing up after clearing the restore key fails because no data is generated ("No data was generated in backup since allowBackup property is false"), so verify that credential retrieval throws `NoCredentialException` directly instead.
- **`android:allowBackup="false"` apps** : If your app disables Auto Backup, test with the `BackupTransportMode.DEVICE_TO_DEVICE` mode (or the **Device
  to Device** backup type in Android Studio) and verify foreground restoration on first launch.