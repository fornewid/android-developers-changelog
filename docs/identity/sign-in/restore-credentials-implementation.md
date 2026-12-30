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
> **Caution:** Storing login session tokens directly in `largeBlob` isn't advisable when your backend can verify WebAuthn assertions (for example, if your roadmap includes passkeys), because a restored token acts as a bearer token rather than a cryptographic challenge. If you store login session tokens in `largeBlob` to avoid building a WebAuthn backend, store only tokens your server can invalidate on sign-out or password reset (never raw passwords or permanent API keys). Validate the restored token on your backend---and exchange or rotate it when supported---before signing in on the new device, because sharing one token across devices prevents per-device revocation. Overwrite `largeBlob` when the token refreshes, and clear the restore key on sign-out.

## Prerequisites

Set up a WebAuthn [relying party server](https://developer.android.com/identity/credential-manager.md.txt#authentication-terminology) similar to a [passkeys](https://developer.android.com/identity/passkeys.md.txt) relying
party server. If you already operate a WebAuthn [server](https://developers.google.com/identity/passkeys/developer-guides/server-introduction) for
passkeys, you can reuse the same cryptographic verification library and backend
infrastructure for restore keys while applying the [server-side architecture
and key lifecycle guidelines](https://developer.android.com/identity/sign-in/restore-credentials-implementation#server-side-guidelines). If you chose the
[`largeBlob` path](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#choose-architectural-path) to store and restore login session tokens directly
without building a WebAuthn server, you can reuse your existing session or
token-refresh backend---see [Store session tokens or account metadata with
largeBlob](https://developer.android.com/identity/sign-in/restore-credentials-implementation#store-metadata-largeblob).

> [!NOTE]
> **Note:** While server-side verification uses WebAuthn, your client app can support restore keys without supporting user-facing passkeys. Store restore keys with a distinct credential flag in your backend database so they don't appear in user-facing passkey management screens. Restore keys work independently of your primary authentication method (such as passwords, OTP, or Sign in with Google), so you don't need to change your app's existing sign-in UI.

The Restore Credentials API binds keys to your app's package name and
signing-certificate SHA-256 digest and---unlike user-created passkeys---doesn't
require hosting a Digital Asset Links (`assetlinks.json`) file. However, when
using standard WebAuthn server verification, Google Play services still sets
`clientDataJSON.origin` to
[`android:apk-key-hash:<unpadded-base64url-sha256>`](https://developer.android.com/identity/passkeys/create-passkeys.md.txt#verify) on both registration
and authentication. Configure your production relying party server to accept
only your Play App Signing release certificate origin (for third-party clients,
see the [server-side guidelines](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#server-side-guidelines)), and restrict debug or staging keystore
origins to local or non-production environments.

## Dependencies

Add the following dependencies to your app module's `build.gradle.kts` file:

```kotlin
dependencies {
    implementation("androidx.credentials:credentials:1.6.0")
    implementation("androidx.credentials:credentials-play-services-auth:1.6.0")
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
- **Simulated backup and restore testing** : Testing `CLOUD_ENCRYPTED` in automated tests or the **Cloud** backup type in Android Studio requires `android:allowBackup="true"`, whereas `DEVICE_TO_DEVICE` and **Device to
  Device** work regardless of `android:allowBackup`.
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
4. [**Store session tokens or account metadata with largeBlob (optional)**](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#store-metadata-largeblob): Use the WebAuthn `largeBlob` extension (`support`, `write`, `read`) to store and restore login session tokens directly without a WebAuthn server, or to attach up to 16 KiB of account metadata to the restore key.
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
> **Note:** Restore keys are scoped per app package name, so create a separate key for each app with a distinct package name. In multi-account apps, create the key for the primary or most recently active eligible account. If your app supports both personal and managed enterprise accounts requiring IT re-authentication, create restore keys only for personal accounts. For more information, see [Apps with multiple signed-in accounts](https://developer.android.com/identity/sign-in/restore-credentials.md.txt#apps-multiple).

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

The creation options JSON follows the same structure as passkey registration,
except `excludeCredentials` is omitted and `userVerification` is set to
`"discouraged"`:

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
  "authenticatorSelection": {
    "requireResidentKey": true,
    "residentKey": "required",
    "userVerification": "discouraged"
  }
}
```

Make sure your creation options JSON meets these requirements:

- `challenge` and `user.id`: Encode both values as unpadded Base64URL strings (replacing `+` with `-`, `/` with `_`, and stripping trailing `=`), where `user.id` decodes to `1` to `64` bytes. Standard Base64 characters, raw integer IDs, or a `user.id` outside the 1-64 byte range cause [`CreateRestoreCredentialDomException`](https://developer.android.com/reference/androidx/credentials/exceptions/restorecredential/CreateRestoreCredentialDomException.md.txt) or `IllegalArgumentException`.
- `rp.id`: Set to a valid domain name you control without a scheme, port, or IP address (for example, `example.com`). Because Restore Credentials doesn't fetch `assetlinks.json`, this domain doesn't need to host a live website. If your self-hosted or token-only `largeBlob` app doesn't have a server domain, use a domain you control or your package name (for example, `com.example.myapp`, replacing any underscores with hyphens). Pass the exact same `rp.id` value during creation and retrieval, and confirm your WebAuthn server accepts it.
- `pubKeyCredParams`: Include `{"type": "public-key", "alg": -7}` (`ES256`), because Google Play services generates ECDSA P-256 (`ES256`) restore keys (you can also include `{"type": "public-key", "alg": -257}` for `RS256` server compatibility).
- `authenticatorSelection.userVerification`: Set to `"discouraged"` (or `"preferred"`). Because Restore Credentials runs silently without biometric or screen-lock prompts, Google Play services ignores `userVerification` and returns authenticator data with User Present (`up`) set to `true`, User Verified (`uv`) set to `false`, and `signCount` set to `0`. Restrict `uv = false` registration (`createCredential()`) to a dedicated, authenticated restore-key endpoint that uses a server-issued challenge bound to the restore-key ceremony and unconditionally stores the key as a restore key. Keep `uv = true` required for passkey registration, and accept `uv = false` during restore authentication (`getCredential()`).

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
[`AuthenticatorAttestationResponse` JSON format](https://w3c.github.io/webauthn/#authenticatorattestationresponse), with
authenticator data encoded inside `response.attestationObject` rather than as a
top-level `response.authenticatorData` field. Send `response.responseJson` to
your relying party server to verify and store the public key and credential ID
(`credId`) associated with the user's account. Write your local
`has_synced_restore_credential` marker in `context.noBackupFilesDir` only after
your server confirms persistence. If server registration fails, leave the
marker unset so a later retry calls `createCredential()` again and overwrites
the orphaned local key. For more information about server-side verification,
see [the guidance for passkeys](https://developer.android.com/identity/passkeys/create-passkeys.md.txt#verify).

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

- `rpId`: Set to the exact same `rp.id` value used during creation so your WebAuthn server's RP ID verification succeeds (omitting `rpId` causes Google Play services to hash an empty string).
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
- **Offload heavy work to WorkManager** : If slow post-restore work (such as multi-server push registration) won't fit in the 30-second budget, use [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent.md.txt) to enqueue an [expedited job](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work.md.txt#expedited) with these safeguards:
  - **Await persistence before returning** : Call `.await()` (inside `runBlocking`) or `.result.get()` on the returned `Operation`; otherwise Android can kill the process (`android:killAfterRestore` defaults to `"true"`) before the job is saved.
  - **Verify WorkManager is available** : In restricted backup mode (all Android 15 (API level 35) and lower Auto Backups, or Android 16 (API level 36) and higher without opting out), `WorkManager.getInstance(this)` throws `IllegalStateException`. Check `WorkManager.isInitialized()` (requires WorkManager `2.8.0` or later) or `applicationContext is Configuration.Provider` before enqueuing.
  - **Fall back to Tier 2 when unavailable** : Don't call `WorkManager.initialize()` with a default `Configuration` to work around restricted mode if your workers use a custom `WorkerFactory` (such as Hilt)---defer the work to Tier 2 instead.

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
- Add a `<property>` element (not `<meta-data>`, which the system ignores) for [`PackageManager.PROPERTY_USE_RESTRICTED_BACKUP_MODE`](https://developer.android.com/reference/android/content/pm/PackageManager.md.txt#PROPERTY_USE_RESTRICTED_BACKUP_MODE) set to `"false"` so Android 16 and higher opts your app out of restricted backup mode, instantiating your declared `Application` subclass and initializing content providers. Verify that your `Application.onCreate()` logic and background tasks don't modify files being backed up or fail on partially restored state.
- If you switched `android:allowBackup` from `"false"` to `"true"`, also test your app data backup and restore behavior alongside Restore Credentials.

> [!CAUTION]
> **Caution:** On Android 15 and lower, Auto Backup always runs in restricted backup mode even when `PROPERTY_USE_RESTRICTED_BACKUP_MODE` is `"false"`. On those API levels, the system instantiates the base `Application` class and skips `ContentProvider` initialization (including Firebase and Jetpack App Startup). Inside `BackupAgent.onRestoreFinished()`, check the instance type before casting `applicationContext` to your custom `Application` subclass (for example, `applicationContext as? MyApplication`) and avoid relying on same-app content providers.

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
active local session (from Tier 1 or a prior sign-in). If not, show a loading
state while calling `getRestoreKey()` asynchronously so your sign-in screen
doesn't flash before silent sign-in completes. Use `viewModelScope`
(recommended so restoration survives configuration changes) or
`lifecycleScope`.

Calling `getCredential()` doesn't delete or consume the restore key. If Tier 1
background restoration doesn't complete (for example, because the device is
offline during setup or a server request times out), the key stays on the
device so Tier 2 can retry on first launch:

- **Transient errors or missing key** : Catch [`NoCredentialException`](https://developer.android.com/reference/androidx/credentials/exceptions/NoCredentialException.md.txt) and transient errors (such as network timeouts, HTTP `5xx`, or an expired challenge) quietly while leaving the restore key intact. For cloud-hosted apps, fall back to your standard sign-in screen instead of running retry loops that block sign-in. You can still try once more with a fresh challenge on the next app launch if the user isn't signed in. For self-hosted or local-network servers that are unreachable when the device isn't on the local network, keep the restore key and retry with a fresh challenge once the server is reachable.
- **Permanent server rejection** : If your server permanently rejects the restored key (for example, HTTP `401 Unauthorized` for a revoked or unknown `credId`), [delete the local restore key](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#delete-restore) (`TYPE_CLEAR_RESTORE_CREDENTIAL`) before falling back so future launches don't keep retrying it.

### Handle the sign-in response

Send `restoreCredential.authenticationResponseJson` to your relying party
server to verify the `SHA256withECDSA` signature against the stored public key
and issue fresh app session tokens. For more information about server-side
WebAuthn verification, see [Sign in with a passkey](https://developer.android.com/identity/passkeys/sign-in-with-passkeys.md.txt).

Using a restored key to sign in doesn't create a restore key for the new
device. After restoration succeeds (in `onRestoreFinished()` or Tier 2), leave
`has_synced_restore_credential` unset so your app calls `createCredential()`
once the restored session is established in `Activity.onCreate()`. Creating a
fresh key for the new device decouples it from the previous device's `credId`
and re-enables cloud backup for future device upgrades.
Because `createCredential()` replaces the restored key without copying its
`largeBlob`, write the new device's blob after `createCredential()` completes.

> [!NOTE]
> **Note:** Because `getCredential()` runs silently (`uv = false`) to support background restoration, a restore key can still succeed if the user has no screen lock on the new device. If your security policy requires a lock screen, check `KeyguardManager.isDeviceSecure()` before displaying sensitive data and when returning to the foreground. When `isDeviceSecure()` is `false`, `BiometricPrompt` (including `DEVICE_CREDENTIAL`) isn't available---prompt for in-app authentication (such as your app's password, PIN, or multi-factor authentication (MFA)) or direct the user to system security settings instead.

#### Restore WebView and Custom Tabs sessions

Restore Credentials generates an app-scoped WebAuthn key pair and doesn't
transfer system browser or Custom Tabs cookies. Don't rely on copying raw
authentication cookies from the previous device to restore web sessions---copied
cookies can expire before device setup or fail to transfer depending on user
backup settings.

- **Custom Tabs and OpenID Connect (OIDC)**: Restore your native app OAuth tokens silently first with Restore Credentials, and avoid relying on browser cookies for routine API calls. If you control the identity provider, use a back-channel request from your native session to mint a short-lived, single-use Custom Tabs session-transfer ticket. Never pass raw access or refresh tokens in URLs. Most third-party OIDC providers don't support session-transfer tickets; in those setups, restore your native tokens and let users sign in separately in Custom Tabs.
- **[`WebView`](https://developer.android.com/reference/android/webkit/WebView.md.txt) sessions** : Call `getCredential()` from your Android app code and verify `restoreCredential.authenticationResponseJson` on your backend to mint fresh session cookies (or exchange for a fresh session with your identity provider). Inject those fresh cookies through [`CookieManager`](https://developer.android.com/reference/android/webkit/CookieManager.md.txt) (call `CookieManager.getInstance().setCookie()`, followed by `flush()`) before calling `webView.loadUrl()`. If the identity provider rejects restoration due to a genuine session expiry or remote revocation, fall back to interactive sign-in while preserving the user's recognized identity context where possible.

## Delete the restore key

Credential Manager is stateless and doesn't automatically delete restore keys
when a user signs out of your app. Restore keys are deleted on the device when
the user uninstalls your app, clears your app's storage in system settings, or
triggers your app's programmatic sign-out flow.

Delete the restore key and your local sync marker whenever:

- The user signs out of your app.
- In a multi-account app, the user signs out of the account tied to the restore key or switches exclusively to an account excluded from automatic restore (such as a managed enterprise account; see [Apps with multiple
  signed-in accounts](https://developer.android.com/identity/sign-in/restore-credentials#apps-multiple)).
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

To prevent restored keys from re-authenticating a signed-out user:

- **Clear unconditionally in an app-scoped coroutine** : Call `clearCredentialState()` with `TYPE_CLEAR_RESTORE_CREDENTIAL` on every sign-out---even if `has_synced_restore_credential` isn't set---so an unread restored key can't sign the user back in later. Run the clear in an application-scoped coroutine and cancel any in-flight Tier 2 restore so sign-out navigation doesn't cancel the clear or race with a delayed read.
- **Use a write-ahead pending-clear marker** : Write a marker in `context.noBackupFilesDir` before calling `clearCredentialState()`, and remove it only after clearing succeeds. On [`ClearCredentialException`](https://developer.android.com/reference/androidx/credentials/exceptions/ClearCredentialException.md.txt) or process death, suppress Tier 2 and retry clearing on launch and during explicit sign-in before `createCredential()`.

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

## Store session tokens or account metadata with largeBlob (optional)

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
  needed)** : If your app authenticates through federated SSO (such as OAuth or OpenID Connect) or uses a token-based backend without WebAuthn infrastructure, you can store the user's login session token (for example, a refresh token) in `largeBlob` on the previous device and retrieve it on the new device. This lets you restore the user's sign-in state using your existing token-refresh endpoint without building a WebAuthn server. Overwrite `largeBlob` with a new `write` call whenever the token rotates, validate the restored token on your backend (exchanging or rotating it when supported) before signing the user in, and clear the restore key on sign-out.
- **Pre-authentication routing and tenant context**: Store multi-region, enterprise workspace, or environment endpoints that your app needs on cold start before knowing which backend shard should verify the restore key assertion or session token.
- **End-to-end encryption (E2EE) and originating-device metadata** : Carry key-derivation salts, cryptographic seeds, or compact client-encrypted metadata for E2EE apps, along with originating-device continuity hints (`sourceDeviceModel`, `sourceInstallId`) bound to the restore key lifecycle.
- **Essential bootstrap context when `android:allowBackup="false"`**: Security-sensitive or regulated apps that disable general Android Auto Backup can still transfer compact login or account bootstrap data through Restore Credentials' encrypted key transfer pipeline.
- **Multi-server self-hosted clients** : Restore Credentials stores one restore key per app package. Clients connecting to multiple user-run servers can pack those server URLs and tokens into the 16 KiB `largeBlob` payload. Overwrite `largeBlob` when removing or rotating a server's token, and clear the restore key after signing out of the last server.

> [!IMPORTANT]
> **Important:** Use `largeBlob` only for compact, credential-bound login tokens or bootstrap metadata (16 KiB or smaller), not as a general file store. Continue pairing Restore Credentials with Android Auto Backup (`dataExtractionRules` or `BackupAgent`) for general preferences, cached databases, or offline drafts. While storing login session tokens directly in `largeBlob` isn't advisable when your backend can verify WebAuthn assertions, if you use this pattern, never store raw passwords or non-expiring credentials. Validate the restored session token on your backend (and rotate or exchange it for a separate device session when supported) before granting access so signed-out or revoked sessions can't be reused.

### Version compatibility and graceful fallback

The `largeBlob` extension for Restore Credentials requires Android 9 (API level
28) or higher, `androidx.credentials:credentials:1.5.0` or later, and Google
Play services `26.43` or later. When testing on an emulator, use a **Google
Play** system image instead of **Google APIs** . Update Google Play services
through the Play Store, or open **Extended controls** , select **Google Play** ,
and click **Update** . For details, see [Test Restore Credentials](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt).

Devices running Google Play services versions earlier than `26.43` degrade
gracefully without failing credential creation or sign-in:

1. During `createCredential()`, earlier Google Play services versions ignore the unknown `extensions.largeBlob` object, still generate and store the restore key, and omit `largeBlob` from `clientExtensionResults` (so `supported` evaluates to `false`).
2. Checking `if (supported)` before calling the `write` step lets devices on Google Play services earlier than `26.43` skip writing cleanly without extra `try` and `catch` branching.
3. During `getCredential()` on a new device, if no blob was written or Google Play services is earlier than `26.43`, `clientExtensionResults.largeBlob.blob` is omitted. Standard WebAuthn apps still verify the returned assertion; token-only apps without a WebAuthn server fall back to interactive sign-in. A brand-new device can run a preinstalled Google Play services version earlier than `26.43` during initial setup. The transferred blob stays saved until Google Play services updates, so don't delete the restore key when `blob` is missing.

### 1. Request largeBlob support during restore key creation

Per the WebAuthn Level 3 specification, `createCredential()` negotiates
`largeBlob` support and doesn't write blob bytes directly. Include
`"extensions": { "largeBlob": { "support": "preferred" } }` in the
`PublicKeyCredentialCreationOptions` JSON passed to
[`CreateRestoreCredentialRequest`](https://developer.android.com/reference/androidx/credentials/CreateRestoreCredentialRequest.md.txt), retain the `E2eeUnavailableException`
fallback, and inspect `clientExtensionResults.largeBlob.supported`. On Google
Play services versions earlier than `26.43`, passing `"required"` behaves the
same as `"preferred"` and doesn't throw an error. Earlier versions still create
a restore key without `largeBlob`, so always check `supported == true`.
If you're using `largeBlob` to store login session tokens without a WebAuthn
server, build the creation JSON locally with
`buildLocalLargeBlobCreationOptions()` (which populates the required
`challenge`, `rp`, `user`, and `pubKeyCredParams` fields) without sending
`CreateRestoreCredentialResponse` to a WebAuthn verifier:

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

Because this `write` call only updates the local credential entry on the device
and its assertion isn't sent to a WebAuthn server, you don't need a server
challenge round-trip; generate a fresh 32-byte `SecureRandom` challenge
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

- **Base64URL encoding** : Encode bytes using URL-safe Base64 without line wraps or padding (`Base64.URL_SAFE or Base64.NO_WRAP or
  Base64.NO_PADDING` per RFC 4648). Standard Base64 `+` and `/` characters, `null`, or non-string `write` values fail with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException) on `getCredential()`.
- **Maximum payload size** : The decoded byte array must be 16 KiB (16,384 raw bytes, or 21,846 unpadded Base64URL characters) or smaller. Larger payloads fail with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Single credential descriptor** : Omit `allowCredentials` or include at most one credential descriptor (`<= 1` entry); passing multiple entries fails with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Mutual exclusion** : Don't pass both `"read": true` and `"write"` in the same `getCredential()` call; combining both fails with [`GetCredentialUnknownException`](https://developer.android.com/reference/androidx/credentials/exceptions/GetCredentialUnknownException.md.txt).
- **Cloud backup preservation** :
  - If the restore key was created with `clientExtensionResults.largeBlob.supported == true`, writing `largeBlob` on the same device keeps `isCloudBackupEnabled` without re-creating the key.
  - Credential Manager doesn't report how an existing key was created. If a user's key might predate `largeBlob` support on their device, re-run [step 1](https://developer.android.com/identity/sign-in/restore-credentials-implementation.md.txt#request-largeblob-support) (`createCredential()`, registering the new key if you use a WebAuthn server) once and confirm `clientExtensionResults.largeBlob.supported == true` before writing `largeBlob`.
- **Automatic cleanup on sign-out** : Calling `clearCredentialState()` with `ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL)` deletes both the stored `RestoreCredential` and any attached `largeBlob` session token or metadata, with no extra sign-out code required.

### 3. Read the session token or metadata on the new device

When retrieving the restore key on the new device (in
`BackupAgent.onRestoreFinished()` or on first launch in `Activity.onCreate()`),
add `"extensions": { "largeBlob": { "read": true } }` to the
`PublicKeyCredentialRequestOptions` JSON:

- **Restoring a login session token without a WebAuthn server** : Build the request JSON locally with `buildLocalLargeBlobReadOptions()`, decode the stored login session token from `clientExtensionResults.largeBlob.blob`, and exchange it with your backend's token-refresh or session validation endpoint to sign the user in. On the new device, create a fresh restore key with `largeBlob` support (Step 1) before calling `write` with the active session token (or newly rotated token). Calling `createCredential()` replaces the restored key and clears its blob, so if you call it afterward, call `write` again so future backups keep the active session token.
- **Using standard WebAuthn verification with metadata** : Add `"extensions": { "largeBlob": { "read": true } }` to the challenge JSON from your WebAuthn server. A single `getCredential()` call returns both the signed WebAuthn assertion for server verification and the Base64URL-encoded metadata in `clientExtensionResults.largeBlob.blob`.
- **Pre-authentication routing across isolated shards** : If you need routing metadata (such as a regional server or tenant ID) before fetching a WebAuthn challenge, call `getCredential()` twice. First, call `getCredential()` with `buildLocalLargeBlobReadOptions()` to read the routing hint using a local challenge, `rpId`, and `"extensions": { "largeBlob": { "read": true } }`. Then call `getCredential()` again using the challenge from that shard. Because `largeBlob.read` without `write` is read-only, calling it twice doesn't consume or modify the restore key.

> [!CAUTION]
> **Caution:** If you store a single-use rotating OAuth refresh token in `largeBlob`, rotating it on the new device invalidates the old device's token. If the old device then refreshes, servers with reuse detection can revoke the entire token family and sign out the new device too. To keep both devices signed in, mint an independent device session on restore or use standard WebAuthn verification instead.

The following example shows how to build local read options and decode the
restored `largeBlob` payload:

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
> **Note:** If no session token or metadata was written to the restore key, or if Google Play services is earlier than `26.43`, `clientExtensionResults.largeBlob.blob` is omitted. Standard WebAuthn apps still verify the returned assertion; token-only apps fall back to interactive sign-in without deleting the restore key so the blob stays available after Google Play services updates.

If your app protects sensitive data, check `KeyguardManager.isDeviceSecure()`
and follow the lock-screen step-up guidance in [Handle the sign-in
response](https://developer.android.com/identity/sign-in/restore-credentials-implementation#handle-sign-in), because `largeBlob.read` doesn't perform local user verification
(`uv = false`) and token-only apps skip WebAuthn assertion verification. If
your backend can't rotate refresh tokens or issue an independent session per
restore key, the new device shares the previous device's session---revoking that
token on one device signs out both devices.

## Server-side architecture and key lifecycle guidelines

When configuring your relying party backend to support Restore Credentials,
follow these five architectural guidelines:

1. **Differentiate restore keys from user-created passkeys** : Tag restore keys in your database with a dedicated credential type or metadata attribute so they aren't exposed in user-facing passkey management UIs or APIs. Restore keys emit User Present (`up = true`), User Verified (`uv = false`), signature counter (`signCount = 0`), and fixed Backup Eligibility and Backup State flags (`BE = true`, `BS = false`) regardless of `isCloudBackupEnabled` or cloud sync state, so servers shouldn't use `BS` to infer cloud backup status. Restrict `uv = false` registration to a dedicated, authenticated restore-key endpoint that uses a server-issued challenge bound to the restore-key ceremony and unconditionally stores the credential as a restore key, keeping `uv = true` required for passkeys. On production servers, accept only your Play App Signing release certificate's `android:apk-key-hash:<unpadded-base64url-sha256>` origin, and restrict debug or staging certificate hashes to non-production environments. For third-party Android clients, allowlist each client's release certificate hash under its OAuth client registration, or bind the `android:apk-key-hash` origin to that specific restore credential at registration. Never add client-supplied hashes to a global allowlist or your passkey origins. For assertions, use a dedicated restore-key endpoint that issues challenges bound to the restore ceremony. Enforce your `uv` requirement from the credential type stored in your database---never a client-supplied flag---and reject both user-created passkeys on `uv = false` restore endpoints and restore keys on interactive passkey or step-up (`uv = true`) endpoints.
2. **Support `1:N` multidevice mapping and preserved `credId` across
   migrations** : Each device holds `0` or `1` active restore key per app package, while a user signed in across multiple devices (such as a phone and a tablet) registers multiple active restore keys under one user account (`1:N`). Restoring to a new device transfers and rewraps the original ECDSA P-256 key pair and credential ID (`credId`) under the destination device's `AndroidKeyStore` rather than minting a new key pair, and the source device's copy remains usable until sign-out, uninstall, or app storage clear. Android doesn't send an automatic sign-out callback to the previous device; if your app enforces a single active device session, invalidate prior device sessions on your server upon destination sign-in so the previous device can no longer sign in.
3. **Preserve key validity (TTL) during device transitions and enforce session
   lifetimes** : Device transfer copies the same `credId` to the new device. After a standard single-device sign-out or factory reset on the previous device, keep the server-side public key valid through a transition TTL. Choose a TTL that lets the restored app on the new device complete sign-in. If your app's sign-in model signs the user out everywhere---or prioritizes immediate single-device revocation over post-transfer continuity---deactivate `credId` on sign-out immediately. In all cases, clear the local restore key on the signed-out device. When your server verifies a restored assertion, apply your own session-lifetime or inactivity policy to mint fresh short-lived tokens or prompt for step-up verification when required.
4. **Clean up orphaned keys on the server**: Because app uninstalls and system storage clears delete the local restore key without notifying your server, enforce a sliding-window TTL or key-limit rotation policy on your backend.
5. **Enforce authoritative server-side revocation alongside client cleanup** : Local revocation alone isn't sufficient for immediate revocation. Cloud backup deletion triggered by `clearCredentialState()` syncs asynchronously and can't run on an offline, lost, or wiped device. For security revocations, immediately deactivate the affected `credId` on your server on a lost or stolen device report or when revoking a session (returning HTTP `401 Unauthorized`), and deactivate all `credId` values for the account on a password reset or global sign-out. Don't wait for a transition TTL, so stale cloud snapshots can't authenticate later. Also instruct active client apps to clear their local restore key.

> [!CAUTION]
> **Caution:** Don't register the same restore key on separate servers that don't trust each other. A compromised server could trick your app into signing a challenge and use it to sign in to another server.

## Integrate with third-party auth services and cross-platform frameworks

If your app uses a third-party authentication provider or a cross-platform UI
framework, consider the following guidance:

- **Third-party authentication providers**: Check your authentication provider's documentation for built-in Restore Credentials support. If your app uses Firebase Authentication, built-in support is targeting a Q1 2027 launch as an Android SDK version upgrade, with no custom Credential Manager integration required.
- **Cross-platform frameworks** : If your app uses Flutter, React Native, or Kotlin Multiplatform, call the `androidx.credentials` APIs from your Android module through a platform bridge (such as a Flutter `MethodChannel`, a React Native native module, or a Kotlin Multiplatform `actual` implementation), and declare your `BackupAgent` in `AndroidManifest.xml`.

## Next steps

- [**Test Restore Credentials**](https://developer.android.com/identity/sign-in/test-restore-credentials.md.txt): Test cloud and device-to-device (D2D) restore flows with automated tests, Android Studio, and real devices.
- [**Automated backup and restore testing**](https://developer.android.com/studio/preview/backup-restore-testing.md.txt): Write JUnit 5 host tests with `BackupRestoreController` to verify `CLOUD_ENCRYPTED` and `DEVICE_TO_DEVICE` restores in CI.
- [**Troubleshoot common Credential Manager errors**](https://developer.android.com/identity/sign-in/credential-manager-troubleshooting-guide.md.txt): Diagnose `E2eeUnavailableException`, `CreateRestoreCredentialDomException`, and other common Credential Manager exceptions.