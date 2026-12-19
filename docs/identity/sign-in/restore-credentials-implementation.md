---
title: https://developer.android.com/identity/sign-in/restore-credentials-implementation
url: https://developer.android.com/identity/sign-in/restore-credentials-implementation
source: md.txt
---

> Documentation index: https://developer.android.com/identity/sign-in/llms.txt

This guide shows how to create, sign in with, and delete a restore key using
the Credential Manager API, including how to choose between standard WebAuthn
verification and storing login session tokens or account metadata with the
`largeBlob` extension, restore sign-in state silently in the background with a
foreground fallback, handle WebView and Custom Tabs sessions, configure your
relying party server, and integrate with third-party authentication providers or
cross-platform frameworks.


## Android skills

[View on GitHub](https://github.com/android/skills/tree/main/identity/restore-credentials)

### Restore Credentials

Use the [Restore Credentials Android skill](https://developer.android.com/agents/skills/identity/restore-credentials/skill.md.txt) to implement Restore Credentials backup and restore flows using Credential Manager. To install the skill from the [Android CLI](https://developer.android.com/tools/agents/android-cli.md.txt), run:

    android skills add restore-credentials

<br />

## Version compatibility

Credential Manager's Restore Credentials works on devices running Android 9
(API level 28) and higher, Google Play services (GMS) core version `242200000`
(v24.22) or higher, and version `1.5.0` or higher of the `androidx.credentials`
library. On devices without Google Play services or with a lower GMS version,
catch
[`CreateCredentialProviderConfigurationException`](https://developer.android.com/reference/androidx/credentials/exceptions/CreateCredentialProviderConfigurationException.md.txt) and
[`GetCredentialProviderConfigurationException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialProviderConfigurationException.md.txt) so your app falls back
gracefully to standard sign-in.

## Choose an architectural path

Before implementing Restore Credentials, choose which integration path fits
your app's authentication backend and implementation budget:

| Architectural path | Best for | Backend work required | Minimum Google Play services version |
|---|---|---|---|
| **Standard WebAuthn verification (recommended)** | Apps that already support [passkeys](https://developer.android.com/identity/passkeys.md.txt), plan to add passkeys, or want hardware-backed challenge-response security | WebAuthn relying party endpoints for challenge generation and signature verification | `242200000` (v24.22) and higher |
| **WebAuthn `largeBlob` extension ([implementation steps](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#store-metadata-largeblob))** | Apps using federated single sign-on (SSO), OAuth, or custom session backends that want to reduce backend implementation cost | None beyond your existing session validation or token-refresh endpoints (no WebAuthn server required) | `26.43` and higher |

- **Standard WebAuthn verification (recommended)** : Verify signed restore key assertions on a WebAuthn relying party server before issuing fresh session tokens. Because the private key never leaves Google Play services and signs a one-time server challenge on the new device, this path prevents bearer token replay, supports per-device revocation, and reuses the same server infrastructure as [passkeys](https://developer.android.com/identity/passkeys.md.txt).
- **WebAuthn `largeBlob` extension (lower backend cost for SSO and token-based
  apps)** : If your app authenticates through federated single sign-on (SSO) or doesn't operate a WebAuthn server, you can use [`largeBlob`](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#store-metadata-largeblob) (up to 16 KiB) **to store the login session token (such as an OAuth refresh token,
  not recommended) directly on the old device and retrieve it on the new
  device**---letting you sign users back in using your existing token-refresh backend without building WebAuthn server endpoints---or to attach account metadata alongside a standard restore key.

> [!CAUTION]
> **Caution:** Storing login session tokens directly in `largeBlob` isn't advisable, especially when your backend can verify WebAuthn assertions (for example, if your roadmap includes passkeys), because a restored session token is returned to your app as a bearer token rather than verified through a cryptographic challenge. If you store login session tokens in `largeBlob` to avoid building a WebAuthn backend, only store tokens that your server can invalidate on sign-out or password reset (never raw passwords or permanent API keys). Exchange and rotate the restored token on your backend before signing the user in on the new device---using the same long-lived token across multiple devices is strongly discouraged to support capabilities such as per-device revocation. Overwrite `largeBlob` whenever the token refreshes, and clear the restore key on sign-out.

## Prerequisites

Set up a WebAuthn [relying party server](https://developer.android.com/identity/credential-manager.md.txt#authentication-terminology) similar to a [passkeys](https://developer.android.com/identity/passkeys.md.txt) relying
party server. If you already operate a WebAuthn [server](https://developers.google.com/identity/passkeys/developer-guides/server-introduction) for
passkeys, you can reuse the same cryptographic verification library and
endpoints for restore keys while applying the [server-side architecture and key
lifecycle guidelines](https://developer.android.com/identity/sign-in/restore-credentials-implementation#server-side-guidelines). If you chose the
[`largeBlob` path](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#choose-architectural-path) to store and restore login session tokens directly
without building a WebAuthn server, you can reuse your existing session or
token-refresh backend---see [Store session tokens or account metadata](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#store-metadata-largeblob).

> [!NOTE]
> **Note:** While server-side verification uses WebAuthn, your client app can support restore keys without supporting user-facing passkeys. Store restore keys with a distinct credential flag in your backend database so they don't appear in user-facing passkey management screens. Unlike user-created passkeys, Restore Credentials binds keys to your app's package name and signing-certificate SHA-256 digest and doesn't require hosting a Digital Asset Links (`assetlinks.json`) file. Because restore keys work independently of your primary authentication method (such as passwords, OTP, or Sign in with Google), you don't need to change your app's existing sign-in UI.

## Dependencies

Add the following dependencies to your app module's `build.gradle` file:

### Kotlin

```kotlin
dependencies {
    implementation("androidx.credentials:credentials:1.7.0-alpha03")
    implementation("androidx.credentials:credentials-play-services-auth:1.7.0-alpha03")
}
```

### Groovy

```groovy
dependencies {
    implementation "androidx.credentials:credentials:1.7.0-alpha03"
    implementation "androidx.credentials:credentials-play-services-auth:1.7.0-alpha03"
}
```

Restore Credentials is available in version `1.5.0` and higher of the
`androidx.credentials` library. We recommend using the latest stable version of
the dependencies where possible.

## Background restoration and foreground fallback

To deliver a zero-tap sign-in experience across both cloud backups and cable or
Wi-Fi Direct device-to-device (D2D) transfers, we recommend restoring
credentials silently in the background with a foreground fallback:

- **Tier 1: Background restoration (`BackupAgent.onRestoreFinished()`,
  recommended)**: Executes automatically in the background during device setup immediately after app data is restored. Restoring the user's session here signs the user in before they open your app for the first time, enabling immediate background sync and push notification delivery.
- **Tier 2: Foreground fallback (Launcher `Activity.onCreate()`)** : Executes when the user launches your app for the first time on the new device if no active session exists yet. Include this as a fallback in case background restoration fails to complete (for example, if the device was offline during setup or transferred without an app data backup), or if your app keeps `android:allowBackup="false"`.

Check your `AndroidManifest.xml` for [`android:allowBackup`](https://developer.android.com/guide/topics/manifest/application-element.md.txt#allowbackup). If your manifest sets `android:allowBackup="false"`, we recommend changing it to `android:allowBackup="true"` unless security or compliance policies prohibit app data backup. Enabling `android:allowBackup="true"` lets your app restore sign-in state in the background (so you can deliver push notifications before the user opens your app on the new device) and restore local app state through [Auto Backup](https://developer.android.com/identity/data/autobackup.md.txt) (configured separately with `android:dataExtractionRules`).

<br />

| `android:allowBackup` in `AndroidManifest.xml` | Recommended restoration path | Manifest configuration and testing rules |
|---|---|---|
| `android:allowBackup="true"` (default, recommended) | Implement **Tier 1 (`BackupAgent.onRestoreFinished()`, recommended)** , and add **Tier 2 (`Activity.onCreate()`)** as a fallback | If you add a new `BackupAgent` subclass, configure `<application>` manifest properties for Auto Backup as described in [Tier 1 manifest configuration](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#tier-1-background-restoration). |
| `android:allowBackup="false"` | Switch to `android:allowBackup="true"` (**recommended** ) to enable Tier 1 background restoration; otherwise implement **Tier 2 (`Activity.onCreate()`)** only | If you switch `android:allowBackup` to `"true"`, configure [Auto Backup exclusions](https://developer.android.com/identity/data/autobackup.md.txt) as needed and test your app data restore behavior alongside credential restoration. Don't register a `BackupAgent` if you keep `android:allowBackup="false"`. |

> [!IMPORTANT]
> **Important:** Don't add `android:fullBackupOnly="true"` if your app already defines an existing custom key-value `BackupAgent`, because doing so disables your existing `onBackup()` and `onRestore()` callbacks.

### How android:allowBackup affects key transfer and testing

The [`android:allowBackup`](https://developer.android.com/guide/topics/manifest/application-element.md.txt#allowbackup) manifest attribute controls app data backup,
which interacts with Restore Credentials in the following ways:

- **Restore key transfer (`allowBackup` independent)** : Google Play services transfers the `RestoreCredential` key pair using end-to-end encrypted cloud backup or local D2D transfer regardless of whether `android:allowBackup` is `true` or `false`. For D2D transfers, the restore key always transfers; for cloud backups, the only condition under which it doesn't transfer is when the user has opted out of cloud backup in Android Settings or lacks encrypted backup enrollment.
- **Android Studio Backup and Restore testing** : Testing the **Cloud** backup type in Android Studio's Backup and Restore tool requires `android:allowBackup="true"`, whereas **Device to Device** testing works regardless of `allowBackup`.
- **Excluding raw auth tokens from backup and transfer** : Exclude files containing raw session tokens or hardware-bound `AndroidKeyStore` ciphertext so stale or undecryptable tokens aren't copied to the new device. Store them in [`Context.getNoBackupFilesDir()`](https://developer.android.com/reference/android/content/Context.md.txt#getNoBackupFilesDir()), or configure `<exclude>` rules. On Android 12 (API level 31) and higher, add them under both `<cloud-backup>` and `<device-transfer>` in the XML file referenced by `android:dataExtractionRules`. On Android 11 (API level 30) and lower, add them in the XML file referenced by `android:fullBackupContent`. For apps targeting Android 12 and higher, `android:allowBackup="false"` disables cloud backup without disabling D2D transfers on devices from some manufacturers. See [Auto Backup exclusions](https://developer.android.com/identity/data/autobackup.md.txt).

## Overview

The following steps summarize the high-level workflow for implementing Restore
Credentials across your client app and backend server:

1. [**Create a restore key**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#create-restore-key):
   1. [**Instantiate Credential Manager**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#instantiate-credential): Create a `CredentialManager` object.
   2. [**Get credential creation options from your app server**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#get-credential): Fetch WebAuthn `PublicKeyCredentialCreationOptions` JSON from your server.
   3. [**Create the restore key**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#create-restore): Call `createCredential()` (encapsulated in a dedicated helper across sign-in and `Activity.onCreate()`) with `isCloudBackupEnabled = true` and fall back to `isCloudBackupEnabled = false` if `E2eeUnavailableException` is thrown.
   4. [**Handle the credential creation response**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#handle-credential): Send `CreateRestoreCredentialResponse.responseJson` to your app server, and record your local sync marker in [`Context.getNoBackupFilesDir()`](https://developer.android.com/reference/android/content/Context.md.txt#getNoBackupFilesDir()) after your server confirms persistence.
2. [**Sign in with a restore key**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#sign-restore):
   1. [**Get credential retrieval options from your app server**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#get-credential-retrieval): Fetch unauthenticated WebAuthn `PublicKeyCredentialRequestOptions` JSON from your server.
   2. [**Get the restore key**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#get-restore): Call `getCredential()` through a shared retrieval helper synchronously in `BackupAgent.onRestoreFinished()` (Tier 1, recommended) and as a fallback on first launch in `Activity.onCreate()` (Tier 2).
   3. [**Handle the sign-in response**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#handle-sign-in): Cast the returned credential to `RestoreCredential`, verify `authenticationResponseJson` on your server, and refresh push notification tokens.
3. [**Delete a restore key**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#delete-restore): Perform a dual clear with `clearCredentialState()` (`ClearCredentialStateRequest()` and `ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL`) and delete your local sync marker from `Context.getNoBackupFilesDir()` whenever the user signs out or when a session is invalidated remotely. For security revocations or global sign-out, deactivate the credential ID (`credId`) on your server immediately. For standard single-device sign-out, keep `credId` valid through a transition time to live (TTL) unless your app prioritizes immediate single-device revocation, as described in the [server-side
   guidelines](https://developer.android.com/identity/sign-in/restore-credentials-implementation#server-side-guidelines).
4. [**Store session tokens or account metadata (optional)**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#store-metadata-largeblob): Use the WebAuthn `largeBlob` extension (`support`, `write`, `read`) to store and restore login session tokens directly without a WebAuthn server, or to attach up to 16 KiB of account metadata to the restore key.
5. [**Server-side architecture and key lifecycle guidelines**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#server-side-guidelines): Configure your relying party server to differentiate restore keys from passkeys, support `1:N` multidevice mapping with preserved `credId` rewrapping, and enforce authoritative server-side `credId` revocation.

## Create a restore key

Cover all signed-in user journeys so that both newly authenticating users and
existing signed-in users upgrading to your updated app version have a restore
key created:

- **During sign-in or sign-up**: Create the restore key immediately after the user completes authentication or registration.
- **On app launch for already signed-in users** : In your main `Activity.onCreate()`, if the user is already signed in and a restore key hasn't been created yet on this device, create one silently in the background.

Because restore key creation runs both after sign-in and in
`Activity.onCreate()`, encapsulate key creation in a dedicated helper function
so you don't duplicate request and fallback logic.

To avoid calling `createCredential()` on every app launch, store a local sync
flag such as `has_synced_restore_credential` inside
[`Context.getNoBackupFilesDir()`](https://developer.android.com/reference/android/content/Context.md.txt#getNoBackupFilesDir())---for example, using a marker `File` or a
Jetpack `DataStore` file in `context.noBackupFilesDir`. Android automatically
excludes `getNoBackupFilesDir()` from Auto Backup without requiring custom
`data_extraction_rules.xml` rules. Don't store this flag in default
`SharedPreferences` or a backed-up `DataStore` directory; otherwise, Auto
Backup copies `has_synced_restore_credential = true` onto the new device and
prevents the new device from generating or rotating its own restore key.

> [!NOTE]
> **Note:** A restore key is tied to an application's unique package name. If your organization's main app and sub-apps have different package names, create a separate restore key for each app.

### Instantiate Credential Manager

Instantiate a `CredentialManager` object using your app's `Context` (for
example, `applicationContext`). Because Restore Credentials runs silently
without displaying a UI sheet, it doesn't require an `Activity` context, so the
same instantiation works in both `BackupAgent.onRestoreFinished()` and
`Activity.onCreate()`.

```kotlin
// Use your app or activity context to instantiate a client instance of
// CredentialManager.
private val credentialManager = CredentialManager.create(context)
```

### Get credential creation options from your app server

Use a FIDO2 or WebAuthn-compliant library on your app server to generate
`PublicKeyCredentialCreationOptions` JSON required to create the restore
credential. For more information about the server-side implementation, see
[Server-side guidance](https://developers.google.com/identity/passkeys/developer-guides/server-registration).

The creation options JSON follows the same structure as passkey registration:

```json
{
  "challenge": "<base64url-encoded challenge>",
  "rp": {
    "name": "<relying party name>",
    "id": "<relying party host name>"
  },
  "user": {
    "id": "<base64url-encoded user ID>",
    "name": "<user name>",
    "displayName": "<user display name>"
  },
  "pubKeyCredParams": [
    {
      "type": "public-key",
      "alg": -7
    }
  ],
  "attestation": "none",
  "excludeCredentials": [
    {
        "id": "<base64url-encoded credential ID to exclude>", 
        "type": "public-key"
    }
  ],
  "authenticatorSelection": {
    "requireResidentKey": true,
    "residentKey": "required",
    "userVerification": "required"
  }
}
```

Make sure your creation options JSON meets these requirements:

- `challenge` and `user.id`: Encode both values as unpadded Base64URL strings (replacing `+` with `-`, `/` with `_`, and stripping trailing `=`), where `user.id` decodes to `1` to `64` bytes. Standard Base64 characters, raw integer IDs, or a `user.id` outside the 1-64 byte range cause [`CreateRestoreCredentialDomException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/CreateRestoreCredentialDomException.md.txt) or `IllegalArgumentException`.
- `rp.id`: Set to your relying party's domain (for example, `example.com`).
- `pubKeyCredParams`: Include `{"type": "public-key", "alg": -7}` (`ES256`), because Google Play services generates ECDSA P-256 (`ES256`) restore keys (you can also include `{"type": "public-key", "alg": -257}` for `RS256` server compatibility).

### Create the restore key

Wrap the server's `requestJson` in a [`CreateRestoreCredentialRequest`](https://developer.android.com/reference/androidx/credentials/CreateRestoreCredentialRequest.md.txt)
object and call [`credentialManager.createCredential()`](https://developer.android.com/reference/androidx/credentials/CredentialManager.md.txt#createCredential(android.content.Context,androidx.credentials.CreateCredentialRequest)). Attempt creation
with `isCloudBackupEnabled = true` first, and catch
[`E2eeUnavailableException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/E2eeUnavailableException.md.txt) to retry with `isCloudBackupEnabled = false`
so local D2D transfers remain supported even on devices without cloud backup or
a knowledge-factor screen lock:

```kotlin
// requestJson contains the credential creation options sent by the server
val createRestoreRequest = CreateRestoreCredentialRequest(requestJson)
val response = try {
    credentialManager.createCredential(
        context,
        createRestoreRequest,
    ) as CreateRestoreCredentialResponse
} catch (e: E2eeUnavailableException) {
    // Fall back to local device-to-device (D2D) restore if cloud E2EE is unavailable
    credentialManager.createCredential(
        context,
        CreateRestoreCredentialRequest(requestJson, isCloudBackupEnabled = false),
    ) as CreateRestoreCredentialResponse
}
```

#### Key points about the code

- The `CreateRestoreCredentialRequest` object contains the following fields:

  - `requestJson`: The credential creation options sent by the app server in the [Web Authentication API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Authentication_API) format for [`PublicKeyCredentialCreationOptionsJSON`](https://w3c.github.io/webauthn/#dictdef-publickeycredentialcreationoptionsjson).
  - `isCloudBackupEnabled`: `Boolean` field to determine if the restore key
    should be backed up to the cloud. By default, this flag is `true`. This
    field has these values:

    - `true`: (**Recommended**) Enables backing up the restore key to the cloud with end-to-end encryption when the user has Android data backup and a knowledge-factor screen lock (PIN, pattern, or password) enabled.
    - `false`: Saves the restore key locally on the device without backing it up to the cloud. The key can transfer over a direct device-to-device (D2D) setup connection, but isn't available if the user restores from a cloud backup only.

  > [!CAUTION]
  > **Caution:** Unless legal or regulatory policies prohibit cloud backup of sign-in keys, try `isCloudBackupEnabled = true` first and fall back to `false` only when `E2eeUnavailableException` is thrown. If cloud backup is disabled unconditionally and the user restores from a cloud backup, the call to retrieve the restore key fails and the user isn't automatically signed in. Apps subject to cloud-backup restrictions can intentionally set `isCloudBackupEnabled = false` so keys transfer strictly over local D2D setup.

- **Single-key overwrite behavior** : Google Play services stores only one
  restore key per app package on a device at a time. Calling
  `createCredential()` again with a `CreateRestoreCredentialRequest`
  overwrites the device's existing local restore key, including an orphaned
  key that was never registered on your server. If `createCredential()` fails
  and throws an exception, the prior stored entry remains intact. When
  `isCloudBackupEnabled` is `true`, cloud backup updates asynchronously on
  the next periodic sync.

### Handle the credential creation response

`createCredential()` returns a [`CreateRestoreCredentialResponse`](https://developer.android.com/reference/androidx/credentials/CreateRestoreCredentialResponse.md.txt)
containing `responseJson` in the standard WebAuthn
[`AuthenticatorAttestationResponse` JSON format](https://w3c.github.io/webauthn/#authenticatorattestationresponse). Send
`response.responseJson` to your relying party server to verify and store the
public key and credential ID (`credId`) associated with the user's account.
Write your local `has_synced_restore_credential` marker in
`context.noBackupFilesDir` only after your server confirms persistence. If
server registration fails, leave the marker unset so a later retry calls
`createCredential()` again and overwrites the orphaned local key. For more
information about server-side verification, see [the guidance for passkeys](https://developer.android.com/identity/passkeys/create-passkeys.md.txt).

During the restore key creation process, handle these exceptions:

- [`CreateRestoreCredentialDomException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/CreateRestoreCredentialDomException.md.txt): Thrown if `requestJson` is invalid and doesn't follow the WebAuthn format for [`PublicKeyCredentialCreationOptionsJSON`](https://w3c.github.io/webauthn/#dictdef-publickeycredentialcreationoptionsjson).
- [`E2eeUnavailableException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/E2eeUnavailableException.md.txt): Thrown if `isCloudBackupEnabled` is `true`, but the user's device doesn't have Android cloud backup or a knowledge-factor screen lock (PIN, pattern, or password) enabled. Catch this exception and call `createCredential()` again with `isCloudBackupEnabled` set to `false`.
- `IllegalArgumentException`: Thrown if `requestJson` is empty, isn't valid JSON, or doesn't have a valid Base64URL-encoded `user.id` that conforms to the WebAuthn [specifications](https://w3c.github.io/webauthn/#dictdef-publickeycredentialcreationoptionsjson).

## Sign in with a restore key

When the user sets up a new device, retrieve the restore key to silently
authenticate the user without showing a sign-in prompt.

### Get credential retrieval options from your app server

Before calling `getCredential()` on the new device, request a WebAuthn
`PublicKeyCredentialRequestOptions` JSON challenge (`authenticationJson`) from
your app server. Because the app on the new device doesn't yet know which user
is signing in, this endpoint must be **unauthenticated** (userless discovery).
For related passkey guidance, see [Sign in with a passkey](https://developer.android.com/identity/passkeys/sign-in-with-passkeys.md.txt#get-options) and the
[server-side authentication guide](https://developers.google.com/identity/passkeys/developer-guides/server-authentication#create_credential_request_options).

The retrieval options JSON has the following structure:

```json
{
  "challenge": "<your app challenge>",
  "allowCredentials": [],
  "rpId": "<your app server domain>"
}
```

Configure the retrieval options JSON on your server as follows:

- `allowCredentials`: Omit this field or pass an empty array (`[]`) because the user's account isn't known before restoration. After `getCredential()` returns, your server identifies the user from the `response.userHandle` field (which matches the `user.id` registered during creation) and looks up the public key by `id` (`credId`).
- `userVerification`: Set to `"discouraged"` (or `"preferred"`). Because Restore Credentials runs silently without biometric or screen-lock UI, Android overrides `"required"` to `"discouraged"`, and the authenticator data returned to your server has the User Verified (`uv`) flag set to `false`. Configure your WebAuthn server verifier to accept `uv = false` for restore key assertions.

### Get the restore key

Wrap the server's `authenticationJson` in a `GetRestoreCredentialOption` inside
a `GetCredentialRequest` and call `getCredential()` on the `CredentialManager`
object.

> [!CAUTION]
> **Caution:** Don't combine `GetRestoreCredentialOption` with any other `CredentialOption` (such as `GetPublicKeyCredentialOption` or `GetPasswordOption`) in the same `GetCredentialRequest`. Passing multiple options with `GetRestoreCredentialOption` throws an `IllegalArgumentException`.

Encapsulate credential retrieval in a shared `suspend` function (such as
`getRestoreKey()`) so you can invoke it from both
[`BackupAgent.onRestoreFinished()`](https://developer.android.com/reference/android/app/backup/BackupAgent.md.txt#onRestoreFinished()) (Tier 1) and your launcher
`Activity.onCreate()` (Tier 2):

```kotlin
suspend fun getRestoreKey(
    context: Context,
    credentialManager: CredentialManager,
    fetchAuthenticationJson: suspend () -> String,
): String? {
    // Fetch the options required to get the restore key
    val authenticationJson = fetchAuthenticationJson()

    // Create the GetRestoreCredentialOption object
    val options = GetRestoreCredentialOption(authenticationJson)
    val getRequest = GetCredentialRequest(listOf(options))

    return try {
        val response = credentialManager.getCredential(context, getRequest)

        // Type-check and extract the restore credential
        val credential = response.credential
        if (credential is RestoreCredential) {
            credential.authenticationResponseJson
        } else {
            null
        }
    } catch (e: NoCredentialException) {
        // No restore key is present on this device
        null
    }
}

class MyBackupAgent : BackupAgent() {
    // Required abstract methods; unused when android:fullBackupOnly="true"
    override fun onBackup(
        oldState: ParcelFileDescriptor?,
        data: BackupDataOutput?,
        newState: ParcelFileDescriptor?,
    ) = Unit

    override fun onRestore(
        data: BackupDataInput?,
        appVersionCode: Int,
        newState: ParcelFileDescriptor?,
    ) = Unit

    override fun onRestoreFinished() {
        super.onRestoreFinished()
        val credentialManager = CredentialManager.create(this)

        runBlocking(Dispatchers.IO) {
            try {
                // Stay well under Android's 30-second restoreFinished timeout;
                // use cancellable suspend calls or <= 15-second HTTP client timeouts
                withTimeoutOrNull(15_000L) {
                    val responseJson = getRestoreKey(
                        context = this@MyBackupAgent,
                        credentialManager = credentialManager,
                        fetchAuthenticationJson = { fetchAuthenticationJsonFromServer() },
                    )
                    if (responseJson != null) {
                        verifyRestoreResponseOnServer(responseJson)
                    }
                }
            } catch (e: Exception) {
                // Log and let Tier 2 foreground fallback retry on first app launch
            }
        }
    }

    private suspend fun fetchAuthenticationJsonFromServer(): String {
        // Replace with a call to your backend for WebAuthn request options JSON
        return ""
    }

    private suspend fun verifyRestoreResponseOnServer(responseJson: String) {
        // Replace with a call to verify the assertion and persist the session
    }
}
```

`getCredential()` returns a [`GetCredentialResponse`](https://developer.android.com/reference/androidx/credentials/GetCredentialResponse.md.txt) whose `credential`
property is a [`RestoreCredential`](https://developer.android.com/reference/androidx/credentials/RestoreCredential.md.txt) containing `authenticationResponseJson`.
Because `RestoreCredential` subclasses `Credential` directly rather than
`PublicKeyCredential`, checking `credential is PublicKeyCredential` evaluates to
`false` for a restore key. If your authentication repository handles both
passkeys and restore keys in a shared helper, branch with `when (credential)`
and check `is RestoreCredential` separately from `is PublicKeyCredential`:

```kotlin
// RestoreCredential and PublicKeyCredential are distinct subclasses of Credential.
val responseJson: String? = when (val credential = response.credential) {
    is RestoreCredential -> credential.authenticationResponseJson
    is PublicKeyCredential -> credential.authenticationResponseJson
    else -> null
}
```

#### Tier 1: Background restoration in BackupAgent.onRestoreFinished

If `android:allowBackup="true"` (recommended), implement [`BackupAgent`](https://developer.android.com/reference/android/app/backup/BackupAgent.md.txt)
(such as `MyBackupAgent` in the preceding snippet) and call `getRestoreKey()`
inside [`onRestoreFinished()`](https://developer.android.com/reference/android/app/backup/BackupAgent.md.txt#onRestoreFinished()). Don't put Restore Credentials retrieval
inside `onRestore()`, which runs only for legacy key-value backups.

Account for the following `onRestoreFinished()` requirements:

- **Block synchronously within the 30-second timeout** : `onRestoreFinished()` is a synchronous callback with a default 30-second system timeout; exceeding it can cancel restore and clear restored app data. Because `credentialManager.getCredential()` is a `suspend` function, block synchronously with a shorter timeout (for example, `runBlocking(Dispatchers.IO)` with `withTimeoutOrNull(15_000L)`) until credential retrieval, backend verification, session persistence, and push token registration complete. Don't launch fire-and-forget coroutines, because Android can destroy the `BackupAgent` process as soon as `onRestoreFinished()` returns.
- **Empty app backups can skip `onRestoreFinished()`** : Android invokes `onRestoreFinished()` only when a non-empty app backup is restored. If `data_extraction_rules.xml` excludes all files or a custom key-value `BackupAgent` has no backed-up entities, Android can skip restoring app data and calling `onRestoreFinished()`. Your restore key still transfers through Google Play services, so implement Tier 2 (`Activity.onCreate()`) as a fallback.
- **Don't initialize `WebView` or `CookieManager` here** : Restore and persist your native app session inside `onRestoreFinished()`, and inject fresh web cookies through `CookieManager` right before calling `webView.loadUrl()` in your foreground UI.

If you add a new `BackupAgent` for Auto Backup (including
when switching `android:allowBackup` from `"false"` to `"true"`),
configure `<application>` in `AndroidManifest.xml` as follows:

```xml
<application
    android:allowBackup="true"
    android:backupAgent=".MyBackupAgent"
    android:fullBackupOnly="true">
    <property
        android:name="android.app.backup.PROPERTY_USE_RESTRICTED_BACKUP_MODE"
        android:value="false" />
</application>
```

- Set `android:fullBackupOnly="true"` so Android continues performing file Auto Backup rather than switching to legacy key-value backup (don't set this attribute if your app already had an existing custom key-value `BackupAgent`).
- Add a `<property>` element (not `<meta-data>`, which the system ignores) for [`PackageManager.PROPERTY_USE_RESTRICTED_BACKUP_MODE`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#PROPERTY_USE_RESTRICTED_BACKUP_MODE) set to `"false"` so Android 16 (API level 36) and higher opts your app out of restricted backup mode, instantiating your declared `Application` subclass and initializing content providers. Verify that your `Application.onCreate()` logic and background tasks don't modify files being backed up or fail on partially restored state.
- If you switched `android:allowBackup` from `"false"` to `"true"`, also test your app data backup and restore behavior alongside Restore Credentials.

> [!CAUTION]
> **Caution:** On Android 15 (API level 35) and lower, Auto Backup always runs in restricted backup mode even when `PROPERTY_USE_RESTRICTED_BACKUP_MODE` is `"false"`. On those API levels, the system instantiates the base `Application` class and skips `ContentProvider` initialization (including Firebase and Jetpack App Startup). Inside `BackupAgent.onRestoreFinished()`, check the instance type before casting `applicationContext` to your custom `Application` subclass (for example, `applicationContext as? MyApplication`) and avoid relying on same-app content providers.

Push notifications aren't automatically restored when a restore key is
retrieved. Inside `BackupAgent.onRestoreFinished()` (or immediately after Tier 2
sign-in), fetch a fresh Firebase Cloud Messaging (FCM) registration token and
register it with your backend so background notifications resume before the user
opens the app. When Auto Backup runs on Android 15 and lower---or on Android 16
and higher without opting out of restricted mode---`FirebaseInitProvider` doesn't
run automatically. Call `FirebaseApp.initializeApp(this)` before
`FirebaseMessaging.getInstance().token.await()`. The `.await()` extension
requires `kotlinx-coroutines-play-services`.

#### Tier 2: Foreground fallback in launcher Activity.onCreate

In your launcher `Activity.onCreate()`, check whether the user already has an
active local session (from Tier 1 or a prior sign-in). If not, call
`getRestoreKey()` from `lifecycleScope` before rendering your sign-in screen.

Calling `getCredential()` doesn't delete or consume the restore key. If Tier 1
background restoration doesn't complete (for example, because the device is
offline during setup or a server request times out), the key stays on the
device so Tier 2 can retry on first launch. Catch
[`NoCredentialException`](https://developer.android.com/reference/androidx/credentials/exceptions/NoCredentialException.md.txt) and transient network or server errors
quietly, and fall back to your standard sign-in screen instead of running
immediate in-session retry loops that block sign-in. After a transient error,
your app can still attempt a single retry with a fresh server challenge on a
subsequent cold start if no active local session exists.

### Handle the sign-in response

Send `restoreCredential.authenticationResponseJson` to your relying party
server to verify the `SHA256withECDSA` signature against the stored public key
and issue fresh app session tokens. For more information about server-side
WebAuthn verification, see [Sign in with a passkey](https://developer.android.com/identity/passkeys/sign-in-with-passkeys.md.txt).

> [!NOTE]
> **Note:** Because `getCredential()` runs silently without an interactive biometric or PIN prompt (`userVerification = false`, `userPresence = true`) to enable background restoration in `BackupAgent.onRestoreFinished()`, a restored key can still be retrieved on a new device if the user skipped setting a destination screen lock during setup or later removed it. If your app's security policy requires an active device lock screen before granting access to sensitive data, check `KeyguardManager.isDeviceSecure()` after restoring the session and prompt for step-up authentication when needed.

#### Restore WebView and Custom Tabs sessions

Restore Credentials generates an app-scoped WebAuthn key pair and doesn't
transfer system browser or Custom Tabs cookies. Don't rely on copying raw
authentication cookies from the previous device to restore web sessions---copied
cookies can expire before device setup or fail to transfer depending on user
backup settings.

- **Custom Tabs and OpenID Connect (OIDC)**: Restore your native app OAuth or session tokens silently first using Restore Credentials, and decouple routine API calls from browser cookies. When the user opens an authenticated Custom Tabs flow, make a back-channel request from your restored native session to your identity provider to mint a short-lived, single-use session-transfer ticket, and launch Custom Tabs with that ticket. Never pass raw access or refresh tokens in front-channel URLs.
- **[`WebView`](https://developer.android.com/reference/android/webkit/WebView.md.txt) sessions** : Call `getCredential()` from your Android app code and verify `restoreCredential.authenticationResponseJson` on your backend to mint fresh session cookies (or exchange for a fresh session with your identity provider). Inject those fresh cookies through [`CookieManager`](https://developer.android.com/reference/android/webkit/CookieManager.md.txt) (call `CookieManager.getInstance().setCookie()`, followed by `flush()`) before calling `webView.loadUrl()`. If the identity provider rejects restoration due to a genuine session expiry or remote revocation, fall back to interactive sign-in while preserving the user's recognized identity context where possible.

## Delete the restore key

Credential Manager is stateless and doesn't automatically delete restore keys
when a user signs out of your app. Restore keys are deleted on the device when
the user uninstalls your app, clears your app's storage in system settings, or
triggers your app's programmatic sign-out flow.

Delete the restore key and your local sync marker whenever:

- The user signs out of your app.
- Your app detects a **server-side session invalidation** (for example, when the user resets their password on the web or your server returns an HTTP `401 Unauthorized` error).

Because a default `ClearCredentialStateRequest()` clears only non-restore
credential session state and leaves the restore key intact, perform a **dual
clear** on sign-out:

1. Call `credentialManager.clearCredentialState(ClearCredentialStateRequest())` to clear active credential provider session state.
2. Call [`credentialManager.clearCredentialState()`](https://developer.android.com/reference/androidx/credentials/CredentialManager.md.txt#clearCredentialState(androidx.credentials.ClearCredentialStateRequest)) with `ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL)` to delete the stored `RestoreCredential`.
3. Delete your local `has_synced_restore_credential` marker from `context.noBackupFilesDir`.

```kotlin
// Clear active credential provider session state
try {
    credentialManager.clearCredentialState(ClearCredentialStateRequest())
} catch (e: ClearCredentialException) {
    // Log or handle if no credential provider is active; still clear the restore key below
}

// When the user logs out, delete the restore key
try {
    val clearRequest = ClearCredentialStateRequest(
        ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL,
    )
    credentialManager.clearCredentialState(clearRequest)
} catch (e: ClearCredentialException) {
    // Log or handle failure to clear the restore key
}
```

Removing a Google Account from Android system settings doesn't clear your app's
local restore key on that device and doesn't immediately erase existing cloud
backups; it only stops future cloud backup syncs from that device. Cloud backup
copies are deleted only when an online device syncs a
`clearCredentialState(ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL))`
call, when the user turns off or deletes backup data in Android settings or
Google One, or automatically after 57 days of device backup inactivity.

Calling `clearCredentialState()` with `TYPE_CLEAR_RESTORE_CREDENTIAL` deletes
the local restore key immediately, even offline. Cloud backup cleanup still
syncs asynchronously and can't run from an offline, lost, or wiped device, so
local revocation alone isn't sufficient for immediate revocation. Perform the
local dual clear and delete `has_synced_restore_credential` on every sign-out,
and apply the following server-side `credId` policy (see [server-side
architecture and key lifecycle guidelines](https://developer.android.com/identity/sign-in/restore-credentials-implementation#server-side-guidelines)):

- **Security revocations and global sign-out** : On your server, immediately deactivate the affected `credId` on a lost or stolen device report or when revoking a session (returning HTTP `401 Unauthorized`), and deactivate all `credId` values for the account on a password reset or global sign-out.
- **Standard single-device sign-out** : Decide based on your app's sign-in model. Because device transfer copies the same `credId` to a new device, signing out on the previous device before restoration completes is ambiguous. If signing out on one device signs the user out everywhere---or if your app prioritizes immediate single-device revocation over post-transfer continuity---deactivate `credId` on your server immediately. Otherwise, keep `credId` valid on your server through a transition TTL that you choose so the restored app on the new device can complete sign-in.

## Store session tokens or account metadata (optional)

Restore Credentials supports the W3C WebAuthn Level 3 `largeBlob` extension,
which lets your app attach up to 16 KiB (16,384 raw bytes) of Base64URL-encoded
data---such as a login session token or account bootstrap metadata---directly to
the user's restore key (see [Choose an architectural path](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#choose-architectural-path)). Attached data
is encrypted at rest alongside the restore key, inherits
`isCloudBackupEnabled`, is bound to your app's package name and signing
certificate, and transfers through end-to-end encrypted cloud backup and D2D
setup even when `android:allowBackup="false"`.

Adopting `largeBlob` requires no new Jetpack dependencies or Kotlin classes in
`androidx.credentials` (`1.5.0` or higher) and no changes to WebAuthn
verification logic. Google Play services processes `extensions.largeBlob` and
`clientExtensionResults.largeBlob` on the client, leaving `attestationObject`,
`clientDataJSON`, `authenticatorData`, and the ECDSA `signature` unchanged.

### Key use cases and developer benefits

You can use `largeBlob` either to simplify backend integration or to carry
cold-start account context alongside a restore key:

- **Store and restore login session tokens directly (no WebAuthn server
  needed)** : If your app authenticates through federated SSO (such as OAuth or OpenID Connect) or uses a token-based backend without WebAuthn infrastructure, you can store the user's login session token (for example, a refresh token) in `largeBlob` on the previous device and retrieve it on the new device. This lets you restore the user's sign-in state using your existing token-refresh endpoint without building a WebAuthn server. Overwrite `largeBlob` with a new `write` call whenever the token rotates, exchange and rotate the restored token on your backend before signing the user in, and clear the restore key on sign-out.
- **Pre-authentication routing and tenant context**: Store multi-region, enterprise workspace, or environment endpoints that your app needs on cold start before knowing which backend shard should verify the restore key assertion or session token.
- **End-to-end encryption (E2EE) and originating-device metadata** : Carry key-derivation salts, cryptographic seeds, or compact client-encrypted metadata for E2EE apps, along with originating-device continuity hints (`sourceDeviceModel`, `sourceInstallId`) bound to the restore key lifecycle.
- **Essential bootstrap context when `android:allowBackup="false"`**: Security-sensitive or regulated apps that disable general Android Auto Backup can still transfer compact login or account bootstrap data through Restore Credentials' encrypted key transfer pipeline.

> [!IMPORTANT]
> **Important:** Use `largeBlob` only for compact, credential-bound login tokens or bootstrap metadata (16 KiB or smaller), not as a general file store. Continue pairing Restore Credentials with Android Auto Backup (`dataExtractionRules` or `BackupAgent`) for general preferences, cached databases, or offline drafts. While storing login session tokens directly in `largeBlob` isn't advisable when your backend can verify WebAuthn assertions, if you use this pattern, never store raw passwords or non-expiring credentials---always validate and rotate the restored session token on your backend before granting access so signed-out or revoked sessions can't be reused.

### Version compatibility and graceful fallback

The `largeBlob` extension for Restore Credentials requires Android 9 (API level
28) or higher, `androidx.credentials:credentials:1.5.0` or higher, and Google
Play services `26.43` or higher.

Devices running Google Play services versions lower than `26.43` degrade
gracefully without failing credential creation or sign-in:

1. During `createCredential()`, lower Google Play services versions ignore the unknown `extensions.largeBlob` object, still generate and store the restore key, and omit `largeBlob` from `clientExtensionResults` (so `supported` evaluates to `false`).
2. Checking `if (supported)` before calling the `write` step lets devices on Google Play services lower than `26.43` fall back to standard Restore Credentials behavior without extra `try` and `catch` branching.
3. During `getCredential()` on a new device, if no blob was written or Google Play services is lower than `26.43`, the WebAuthn assertion is still returned and `clientExtensionResults.largeBlob.blob` is omitted.

### 1. Request largeBlob support during restore key creation

Per the WebAuthn Level 3 specification, `createCredential()` negotiates
`largeBlob` support and doesn't write blob bytes directly. Include
`"extensions": { "largeBlob": { "support": "preferred" } }` (or `"required"`)
in the `PublicKeyCredentialCreationOptions` JSON passed to
[`CreateRestoreCredentialRequest`](https://developer.android.com/reference/androidx/credentials/CreateRestoreCredentialRequest.md.txt), retain the `E2eeUnavailableException`
fallback, and inspect `clientExtensionResults.largeBlob.supported`. If you're
using `largeBlob` to store login session tokens without a WebAuthn server, your
app can construct this creation JSON locally using a 32-byte `SecureRandom`
challenge without sending `CreateRestoreCredentialResponse` to a backend
WebAuthn verifier:

```kotlin
// Use this helper if your app doesn't have a WebAuthn server and builds creation JSON locally.
fun buildLocalLargeBlobCreationOptions(
    rpId: String,
    rpName: String,
    userId: ByteArray,
    userName: String,
    userDisplayName: String = userName,
): JSONObject {
    require(userId.size in 1..64) { "user.id must be 1 to 64 bytes." }
    val base64UrlFlags = Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING
    val challengeBytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
    return JSONObject()
        .put("challenge", Base64.encodeToString(challengeBytes, base64UrlFlags))
        .put("rp", JSONObject().put("id", rpId).put("name", rpName))
        .put(
            "user",
            JSONObject()
                .put("id", Base64.encodeToString(userId, base64UrlFlags))
                .put("name", userName)
                .put("displayName", userDisplayName),
        )
        .put(
            "pubKeyCredParams",
            JSONArray().put(JSONObject().put("type", "public-key").put("alg", -7)),
        )
}

suspend fun createRestoreKeyWithLargeBlobSupport(
    creationOptionsJson: JSONObject,
): CreateRestoreCredentialResponse {
    // Negotiate WebAuthn largeBlob support during key creation (do not include read or write).
    val extensions = creationOptionsJson.optJSONObject("extensions") ?: JSONObject()
    extensions.put("largeBlob", JSONObject().put("support", "preferred"))
    creationOptionsJson.put("extensions", extensions)

    val requestJson = creationOptionsJson.toString()
    return try {
        credentialManager.createCredential(
            context = context,
            request = CreateRestoreCredentialRequest(
                requestJson = requestJson,
                isCloudBackupEnabled = true,
            ),
        ) as CreateRestoreCredentialResponse
    } catch (e: E2eeUnavailableException) {
        credentialManager.createCredential(
            context = context,
            request = CreateRestoreCredentialRequest(
                requestJson = requestJson,
                isCloudBackupEnabled = false,
            ),
        ) as CreateRestoreCredentialResponse
    }
}

// Requires Google Play services 26.43+; older versions ignore the extension and return false.
fun isLargeBlobSupported(response: CreateRestoreCredentialResponse): Boolean =
    JSONObject(response.responseJson)
        .optJSONObject("clientExtensionResults")
        ?.optJSONObject("largeBlob")
        ?.optBoolean("supported", false) == true
```

> [!NOTE]
> **Note:** Don't include `read` or `write` in `extensions.largeBlob` during `createCredential()`. Doing so causes the request to fail with [`CreateRestoreCredentialDomException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/CreateRestoreCredentialDomException.md.txt).

### 2. Write the session token or metadata to the restore key

Immediately after `createCredential()` succeeds when `isLargeBlobSupported()`
returns `true` (and whenever your login session token refreshes or your
metadata changes), encode your payload (`16,384` bytes or smaller) as unpadded
Base64URL and call `getCredential()` with `GetRestoreCredentialOption`.

Because this `write` call only updates the local credential entry on the source
device and its assertion isn't sent to a WebAuthn server, you don't need a
server challenge round-trip; generate a fresh 32-byte `SecureRandom` challenge
on-device:

```kotlin
suspend fun writeRestoreCredentialLargeBlob(
    rpId: String,
    metadataBytes: ByteArray,
): Boolean {
    val maxLargeBlobBytes = 16 * 1024 // 16 KiB raw byte limit
    require(metadataBytes.size <= maxLargeBlobBytes) {
        "largeBlob payload (${metadataBytes.size} bytes) exceeds 16 KiB ($maxLargeBlobBytes bytes)."
    }

    // Generate a local challenge (no server round-trip needed to update local metadata)
    // and encode both challenge and blob as unpadded URL-safe Base64 (RFC 4648).
    val base64UrlFlags = Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING
    val challengeBytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
    val encodedChallenge = Base64.encodeToString(challengeBytes, base64UrlFlags)
    val encodedBlob = Base64.encodeToString(metadataBytes, base64UrlFlags)

    val writeRequestJson = JSONObject()
        .put("challenge", encodedChallenge)
        .put("rpId", rpId)
        .put(
            "extensions",
            JSONObject().put("largeBlob", JSONObject().put("write", encodedBlob)),
        )
        .toString()

    val result = credentialManager.getCredential(
        context = context,
        request = GetCredentialRequest(
            listOf(GetRestoreCredentialOption(requestJson = writeRequestJson)),
        ),
    )
    val restoreCredential = result.credential as RestoreCredential
    return JSONObject(restoreCredential.authenticationResponseJson)
        .optJSONObject("clientExtensionResults")
        ?.optJSONObject("largeBlob")
        ?.optBoolean("written", false) == true
}
```

Follow these validation constraints when writing to `largeBlob`:

- **Strict Base64URL encoding** : Encode bytes using URL-safe Base64 without line wraps or padding (`Base64.URL_SAFE or Base64.NO_WRAP or
  Base64.NO_PADDING` per RFC 4648). Standard Base64 `+` and `/` characters, `null`, or non-string `write` values fail with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException) on `getCredential()`.
- **Maximum payload size** : The decoded byte array must be 16 KiB (16,384 raw bytes, or 21,846 unpadded Base64URL characters) or smaller. Larger payloads fail with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Single credential descriptor** : Omit `allowCredentials` or include at most one credential descriptor (`<= 1` entry); passing multiple entries fails with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Mutual exclusion** : Don't pass both `"read": true` and `"write"` in the same `getCredential()` call; combining both fails with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Cloud backup preservation and updates** : Updating `largeBlob` preserves the `isCloudBackupEnabled` setting configured when the restore key was created. Call `write` again whenever your login session token rotates or your metadata changes without re-creating the restore key.
- **Automatic cleanup on sign-out** : Calling `clearCredentialState()` with `ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL)` deletes both the stored `RestoreCredential` and any attached `largeBlob` session token or metadata, with no extra sign-out code required.

### 3. Read the session token or metadata on the new device

When retrieving the restore key on the new device (in
`BackupAgent.onRestoreFinished()` or on first launch in `Activity.onCreate()`),
add `"extensions": { "largeBlob": { "read": true } }` to the
`PublicKeyCredentialRequestOptions` JSON:

- **Restoring a login session token without a WebAuthn server** : Build the request JSON with a locally generated 32-byte `SecureRandom` challenge and `"extensions": { "largeBlob": { "read": true } }`, decode the stored login session token from `clientExtensionResults.largeBlob.blob`, and exchange it with your backend's token-refresh or session validation endpoint to sign the user in.
- **Using standard WebAuthn verification with metadata** : Add `"extensions": { "largeBlob": { "read": true } }` to the challenge JSON from your WebAuthn server. A single `getCredential()` call returns both the signed WebAuthn assertion for server verification and the Base64URL-encoded metadata in `clientExtensionResults.largeBlob.blob`:

```kotlin
class RestoredCredentialPayload(
    val authenticationResponseJson: String,
    val largeBlobBytes: ByteArray?,
)

// Use this helper if your app doesn't have a WebAuthn server and builds read JSON locally.
fun buildLocalLargeBlobReadOptions(rpId: String): JSONObject {
    val base64UrlFlags = Base64.URL_SAFE or Base64.NO_WRAP or Base64.NO_PADDING
    val challengeBytes = ByteArray(32).also { SecureRandom().nextBytes(it) }
    return JSONObject()
        .put("challenge", Base64.encodeToString(challengeBytes, base64UrlFlags))
        .put("rpId", rpId)
}

suspend fun getRestoreKeyAndLargeBlob(
    authenticationOptionsJson: JSONObject,
): RestoredCredentialPayload {
    // Request the attached largeBlob alongside the WebAuthn assertion in a single call.
    val extensions =
        authenticationOptionsJson.optJSONObject("extensions") ?: JSONObject()
    extensions.put("largeBlob", JSONObject().put("read", true))
    authenticationOptionsJson.put("extensions", extensions)

    val result = credentialManager.getCredential(
        context = context,
        request = GetCredentialRequest(
            listOf(GetRestoreCredentialOption(authenticationOptionsJson.toString())),
        ),
    )
    val restoreCredential = result.credential as RestoreCredential
    val responseJson = restoreCredential.authenticationResponseJson
    val blobBase64Url = JSONObject(responseJson)
        .optJSONObject("clientExtensionResults")
        ?.optJSONObject("largeBlob")
        ?.takeUnless { it.isNull("blob") }
        ?.optString("blob", "")
        .orEmpty()

    val decodedBytes = if (blobBase64Url.isNotEmpty()) {
        Base64.decode(blobBase64Url, Base64.URL_SAFE)
    } else {
        null // No blob was written, or Google Play services < 26.43
    }
    return RestoredCredentialPayload(
        authenticationResponseJson = responseJson,
        largeBlobBytes = decodedBytes,
    )
}
```

> [!NOTE]
> **Note:** If no metadata was written to the restore key, or if Google Play services is lower than `26.43`, `clientExtensionResults.largeBlob.blob` is omitted and the WebAuthn assertion still succeeds normally.

## Server-side architecture and key lifecycle guidelines

When configuring your relying party backend to support Restore Credentials,
follow these five architectural guidelines:

1. **Differentiate restore keys from user-created passkeys** : Tag restore keys in your database with a dedicated credential type or metadata attribute so they aren't shown in user-facing passkey management UIs, and configure your verification policy to accept assertions with `uv = false` (`up = true`) so silent background restoration succeeds.
2. **Support `1:N` multidevice mapping and preserved `credId` across
   migrations** : Each device holds `0` or `1` active restore key per app package, while a user signed in across multiple devices (such as a phone and a tablet) registers multiple active restore keys under one user account (`1:N`). Restoring to a new device transfers and rewraps the original ECDSA P-256 key pair and credential ID (`credId`) under the destination device's `AndroidKeyStore` rather than minting a new key pair, and the source device's copy remains usable until sign-out, uninstall, or app storage clear. Android doesn't send an automatic sign-out callback to the previous device; if your app enforces a single active device session, invalidate prior device sessions on your server upon destination sign-in so the previous device can no longer sign in.
3. **Preserve key validity (TTL) during device transitions and enforce session
   lifetimes** : Device transfer copies the same `credId` to the new device. After a standard single-device sign-out or factory reset on the previous device, keep the server-side public key valid through a transition TTL. Choose a TTL that lets the restored app on the new device complete sign-in. If your app's sign-in model signs the user out everywhere---or prioritizes immediate single-device revocation over post-transfer continuity---deactivate `credId` on sign-out immediately. In all cases, clear the local restore key on the signed-out device. When your server verifies a restored assertion, apply your own session-lifetime or inactivity policy to mint fresh short-lived tokens or prompt for step-up verification when required.
4. **Clean up orphaned keys on the server**: Because app uninstalls and system storage clears delete the local restore key without notifying your server, enforce a sliding-window TTL or key-limit rotation policy on your backend.
5. **Enforce authoritative server-side revocation alongside client cleanup** : Local revocation alone isn't sufficient for immediate revocation. Cloud backup deletion triggered by `clearCredentialState()` syncs asynchronously and can't run on an offline, lost, or wiped device. For security revocations, immediately deactivate the affected `credId` on your server on a lost or stolen device report or when revoking a session (returning HTTP `401 Unauthorized`), and deactivate all `credId` values for the account on a password reset or global sign-out. Don't wait for a transition TTL, so stale cloud snapshots can't authenticate later. Also instruct active client apps to clear their local restore key.

## Integrate with third-party auth services and cross-platform frameworks

If your app uses a third-party authentication provider or a cross-platform UI
framework, consider the following guidance:

- **Third-party authentication providers**: Check your authentication provider's documentation for built-in Restore Credentials support. If your app uses Firebase Authentication, built-in support is targeting a Q1 2027 launch as an Android SDK version upgrade, with no custom Credential Manager integration required.
- **Cross-platform frameworks** : If your app uses Flutter, React Native, or Kotlin Multiplatform, call the `androidx.credentials` APIs from your Android module through a platform bridge (such as a Flutter `MethodChannel`, a React Native native module, or a Kotlin Multiplatform `actual` implementation), and declare your `BackupAgent` in `AndroidManifest.xml`.

## Next steps

- [**Test Restore Credentials**](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt): Test cloud and device-to-device (D2D) restore flows using Android Studio or `adb shell bmgr`.
- [**Automated backup and restore testing**](https://developer.android.com/studio/preview/backup-restore-testing.md.txt): Write JUnit 5 host tests with `BackupRestoreController` to verify `CLOUD_ENCRYPTED` and `DEVICE_TO_DEVICE` restores in CI.
- [**Troubleshoot common Credential Manager errors**](https://developer.android.com/identity/sign-in/credential-manager-troubleshooting-guide.md.txt): Diagnose `E2eeUnavailableException`, `CreateRestoreCredentialDomException`, and other common Credential Manager exceptions.