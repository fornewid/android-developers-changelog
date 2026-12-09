---
title: https://developer.android.com/develop/connectivity/bluetooth/ble-audio/overview
url: https://developer.android.com/develop/connectivity/bluetooth/ble-audio/overview
source: md.txt
---

> Documentation index: https://developer.android.com/develop/connectivity/bluetooth/llms.txt

[Video](https://www.youtube.com/watch?v=cXl9fUyW6FM)

Bluetooth Low Energy Audio (LEA) ensures that users can receive high fidelity
audio without sacrificing battery life, and lets them seamlessly switch between
different use cases. Android 13 (API level 33) includes built-in support for
LEA.

Most LEA headsets will be dual mode until the LEA source device market share
grows. Users should be able to pair and set up both transports on their dual
mode headsets.

## Use cases

You may want to integrate LEA for the following use cases:

- Sharing audio: Users can simultaneously share multiple audio streams to one or
  more audio sink devices. Audio is synchronized between the source device and
  connected devices.

- Broadcast Audio: Users can broadcast audio to friends and family, while also
  connecting to public broadcasts for information, entertainment, or
  accessibility.

- LC3 audio codec support: This is the default audio codec and replaces the SBC
  codec used for A2DP (media) and mSBC in HFP (voice). LC3 is more efficient,
  reconfigurable, and higher quality.

- Audio sampling improvements: Headsets can maintain high output audio quality
  when using microphones. Bluetooth classic lowers audio quality when using
  Bluetooth microphones. With BLE Audio, input and output sampling can reach 32
  kHz.

- Stereo microphone: Hearables can record audio with stereo microphones for
  spatial audio enhancements.

- Hearing Aid Profile (HAP) support: HAP offers users greater accessibility and
  usage than previous ASHA protocols. Users can use their hearing aids for phone
  calls and VoIP applications.

- Enhanced Attribute protocol (EATT) support: EATT lets you send multiple
  commands at once to paired hearables.

## Key scenarios

There are four main categories of use cases:

1. Conversational: Dialer and VoIP applications that require low-latency
   communication routing offer high-quality audio and less battery usage.

2. Gaming: Concurrent microphone and high-fidelity playback let games stream
   high-quality audio to hearables. A gaming app can access BLE audio input when
   a game arms the Bluetooth microphone as ready to use. Then, when a player
   starts a live conversation with a peer player, the game app can use the
   microphone data without delay.

3. Media: Media applications can set the audio manager's preferred device. The
   user can override this by changing their preferred device from within the
   system's settings.

4. Accessibility: Hearing aids that support BLE Audio can use the microphone,
   letting users continually use their hearing aids for a call.

## BLE Audio APIs and methods

The following APIs and methods are required to support BLE Audio hearables:

### AudioManager

- [`setCommunicationDevice()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setCommunicationDevice(android.media.AudioDeviceInfo)) selects the audio device that should be used for communication use cases, for instance voice or video calls. This method can be used by voice or video chat applications to select a different audio device other than the one selected by default by the platform. This API replaces the following deprecated APIs: [`startBluetoothSco()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#startBluetoothSco()), [`stopBluetoothSco()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#stopBluetoothSco()), [`setSpeakerphoneOn()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setSpeakerphoneOn(boolean)), and [`setBluetoothScoOn`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setBluetoothScoOn(boolean)).
- [`clearCommunicationDevice()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#clearCommunicationDevice()) is called after your app finishes a call or session to help ensure the user has a great experience when moving between different applications.
- [`addOnCommunicationDeviceChangedListener`](https://developer.android.com/reference/android/media/AudioManager.md.txt#addOnCommunicationDeviceChangedListener(java.util.concurrent.Executor,%20android.media.AudioManager.OnCommunicationDeviceChangedListener)) notifies your app when the active communication device changes. This API replaces the [`ACTION_SPEAKERPHONE_STATE_CHANGED`](https://developer.android.com/reference/android/media/AudioManager.md.txt#ACTION_SPEAKERPHONE_STATE_CHANGED) broadcast, along with the [`ACTION_SCO_AUDIO_STATE_UPDATED`](https://developer.android.com/reference/android/media/AudioManager.md.txt#ACTION_SCO_AUDIO_STATE_UPDATED) broadcast and its `EXTRA_SCO_AUDIO_*` and `SCO_AUDIO_STATE_*` constants.

### BluetoothProfile

- [`BluetoothLeAudio`](https://developer.android.com/reference/android/bluetooth/BluetoothLeAudio.md.txt) controls the Bluetooth service using a proxy object.

### Telecom InCallService

- [`InCallService.requestCallEndpointChange()`](https://developer.android.com/reference/android/telecom/InCallService.md.txt#requestCallEndpointChange(android.telecom.CallEndpoint,%20java.util.concurrent.Executor,%20android.os.OutcomeReceiver%3Cjava.lang.Void,android.telecom.CallEndpointException%3E)) replaces the deprecated [`InCallService.setAudioRoute()`](https://developer.android.com/reference/android/telecom/InCallService.md.txt#setAudioRoute(int)) and [`InCallService.requestBluetoothAudio()`](https://developer.android.com/reference/android/telecom/InCallService.md.txt#requestBluetoothAudio(android.bluetooth.BluetoothDevice)) APIs, and lets apps request audio routing to a specific [`CallEndpoint`](https://developer.android.com/reference/android/telecom/CallEndpoint.md.txt). Clients shouldn't define their own `CallEndpoint` when requesting a change. Instead, the new endpoint should be one of the valid endpoints provided by [`InCallService.onAvailableCallEndpointsChanged(java.util.List)`](https://developer.android.com/reference/android/telecom/InCallService.md.txt#onAvailableCallEndpointsChanged(java.util.List%3Candroid.telecom.CallEndpoint%3E)).
- [`CallEndpoint.TYPE_BLUETOOTH`](https://developer.android.com/reference/android/telecom/CallEndpoint.md.txt#TYPE_BLUETOOTH) directs the audio stream through Bluetooth.
- These [`InCallService`](https://developer.android.com/reference/android/telecom/InCallService.md.txt) APIs are designed to be used by the default phone app on a phone, or other calling surfaces like wearables, automobiles, or other Bluetooth devices that might want to influence audio routing.

### Telecom CallControl

- The [`CallControl`](https://developer.android.com/reference/android/telecom/CallControl.md.txt) class is introduced in Android 14 ([API level 34](https://developer.android.com/guide/topics/manifest/uses-sdk-element.md.txt#ApiLevels)) and replaces [`Connection`](https://developer.android.com/reference/android/telecom/Connection.md.txt) and [`ConnectionService`](https://developer.android.com/reference/android/telecom/ConnectionService.md.txt) for VoIP applications only.
- [`CallControl.requestCallEndpointChange()`](https://developer.android.com/reference/android/telecom/CallControl.md.txt#requestCallEndpointChange(android.telecom.CallEndpoint,%20java.util.concurrent.Executor,%20android.os.OutcomeReceiver%3Cjava.lang.Void,android.telecom.CallException%3E)) also requests a [`CallEndpoint`](https://developer.android.com/reference/android/telecom/CallEndpoint.md.txt) change. This API replaces the deprecated [`Connection.requestBluetoothAudio()`](https://developer.android.com/reference/android/telecom/Connection.md.txt#requestBluetoothAudio(android.bluetooth.BluetoothDevice)) and [`Connection.setAudioRoute()`](https://developer.android.com/reference/android/telecom/Connection.md.txt#setAudioRoute(int)) APIs.
- Besides the updated Telecom platform APIs, the [Telecom Jetpack library](https://developer.android.com/develop/connectivity/telecom/voip-app/telecom.md.txt) is highly recommended when building voice or video calling applications. This library can greatly simplify the integration process and improve VoIP calling across all Android surfaces.

### Audio Device Info

- [`AudioDeviceInfo.TYPE_BLE_HEADSET`](https://developer.android.com/reference/android/media/AudioDeviceInfo.md.txt#TYPE_BLE_HEADSET) describes the audio device type as a LEA device. Used for identifying if the hearable device is a LEA device.

### Audio Recorder

- [`setPreferredDevice()`](https://developer.android.com/reference/android/media/AudioRecord.md.txt#setPreferredDevice(android.media.AudioDeviceInfo)) sets the preferred device for audio routing to use. The user can override this in the system settings.

### Bluetooth Adapter

- [`isLeAudioSupported()`](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter.md.txt#isLeAudioSupported()): Returns a [`@BluetoothStatusCodes`](https://developer.android.com/reference/android/bluetooth/BluetoothStatusCodes.md.txt) constant (`FEATURE_SUPPORTED`, `FEATURE_NOT_SUPPORTED`, or an error code) indicating whether the device hardware supports LE Audio.
- [`isLeAudioBroadcastSourceSupported()`](https://developer.android.com/reference/android/bluetooth/BluetoothAdapter.md.txt#isLeAudioBroadcastSourceSupported()): Returns a `@BluetoothStatusCodes` constant (`FEATURE_SUPPORTED`, `FEATURE_NOT_SUPPORTED`, or an error code) indicating whether the device hardware supports LE Audio broadcast source.

## Guides based on use case

Below are guidelines for implementing LEA based on specific use cases.

### Voice communication applications

Voice communication applications have the choice of managing audio routing and
device state by self managing their state or by using the Telecom API which does
the audio routing and state logic for you.

- Self-Managed: For applications that use [`startBluetoothSco()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#startBluetoothSco()),
  [`stopBluetoothSco()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#stopBluetoothSco()), [`setSpeakerphoneOn()`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setSpeakerphoneOn(boolean)), and
  [`setBluetoothScoOn`](https://developer.android.com/reference/android/media/AudioManager.md.txt#setBluetoothScoOn(boolean)) or want to self-manage the audio routing state,
  follow the [Audio Manager self-managed call guide](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/audio-manager.md.txt).

- Managed: Use the [Telecom Jetpack library](https://developer.android.com/develop/connectivity/telecom/voip-app/telecom.md.txt) or [Telecom platform APIs](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/overview.md.txt#telecom-incallservice)
  to create an audio or video calling application.

These two solutions let you control audio routing and switch between Bluetooth
devices. For more information, see the [Telecom managed calls guide](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/telecom-api-managed-calls.md.txt).

### Audio recording applications

- Media Recorder: When recording audio using the Media Recorder, you can record in stereo if the Bluetooth hearable supports LEA. For more information, see the [Audio recording guide](https://developer.android.com/develop/connectivity/bluetooth/ble-audio/audio-recording.md.txt).

## Headset recommendations

As more LEA headsets are released, we have discovered issues in real-world
testing that degrade the user experience. The specification does not cover all
of these issues. The following table provides a list of recommendations that
LEA headset manufacturers should follow to improve end-to-end experience for
Android users.

| Description | Context |
|---|---|
| Support **Cross Transport Key Derivation (CTKD)** for dual-mode headsets: - Support key derivation for both Classic-to-LE pairing and LE-to-Classic pairing. | Most new LEA headsets will be dual-mode until the LEA source device market share grows. It's important that users are able to pair their dual-mode headsets seamlessly and to set up both transports. This is also important for Google Fast Pair. |
| Support **Targeted Announcements (TAs)** if you want your LEA headsets to reliably reconnect to the source devices. LE audio earbuds should use TAs to request an incoming connection from the central devices. Will be added to upcoming BT SIG. | Unlike in BR/EDR's paging model where a connection can be initiated by either the phone or the headset, a connection in LEA must be initiated by the central device. Many headsets don't use TAs, which means that the central device might not be able to reconnect to the peripheral without adding it to an Allowlist. However, an allowlist workaround might prevent the headset from connecting to a different central device. Therefore, it's important for LEA headsets to support TAs properly so that the central device can reliably reconnect without workarounds that might break multi-point connections. |
| **Optimized discoverability for dual mode earbuds** - **Primary earbud - BR/EDR component** should advertise using its public address and enable inquiry and page scan with its name available through EIR, and set LE audio bit 14 to 1 in the Major Service Classes of Class of Device (CoD). - **Primary earbud - LE component**: The primary earbud should perform a Connectable and Discoverable (either Limited or General) advertisement using the same Public Address as the BR/EDR Component, and the same Complete Local Name as the BR/EDR component, with its Appearance Category set as an appropriate Appearance Category that matches the remote device type with the expectation that the central device will use this information to adjust its UI and audio routing policies. - **Secondary Earbud - LE only** : The secondary earbud should perform a Connectable, Non-Discoverable advertisement with its Appearance Category set as an appropriate Appearance Category that matches the remote device type with the expectation that the central device will use this information to adjust its UI and audio routing policies The earbuds should dynamically elect a leader from the CSIP group to be the primary device. If the earbud is dual mode, the primary device must be dual mode to ensure that both LE and Classic functionalities work correctly after pairing. | This prevents dual-mode LEA earbuds from appearing as duplicate entries in Bluetooth settings, which might confuse users and compromise the LEA pairing experience. The dynamic leader election is especially important for dual-mode devices that are paired incrementally. For example, if only one earbud is available at initial pairing, then it should present itself as a dual-mode device. When a user pairs with the second earbud later on, they only need to pair with the LE component, and CSIP will make sure they are grouped together on Android. Identity address is recommended during pairing because the BR/EDR component already exposes the device's public address to nearby devices. |
| Support **Enhanced Attribute Protocol (EATT)**. | Reduces pairing and connection latency. |
| Support **Robust GATT caching.** | Reduces connection latency, especially for TWS buds. |
| Support **connection subrating**. | Allows for more flexible packet scheduling and potential battery savings. |
| Ensure that during pre- and post-processing for both playback and capture, **the signal processing pipeline can operate at 16, 24, 32, and 48 kHz as well as supporting higher frequencies**. | Takes advantage of the higher sampling rates supported for LEA call or VoIP capture paths and media playback. |
| Support **LE Power Control** | Better power management |

### Context Type support

| Description | Context |
|---|---|
| Use all of the context types specified in [Assigned Numbers 6.12.3](https://www.bluetooth.com/specifications/assigned-numbers/) unless the headset explicitly does not support a given context type. | For example, if context type "Game" is not supported, then Android will send game sounds. In particular, note that the "Unspecified" context type doesn't mean "any context type", and it doesn't cover unsupported context types. |
| When the central device interacts with the peripheral device's ASCS, the peripheral must connect to the central device's MCS and TBS. The central device might not always use LE audio as the streaming route because it might fall back to using A2DP or HFP. The peripheral device can use ASCS interaction as an indication of whether the central device will use LE audio for streaming. A few examples of ASCS interactions are read, write, and register for notification. |

> [!NOTE]
> **Note:** In keeping with the specification, headsets can remove context types from the Available Context Types at any time and to all the connected devices, even a device which is currently streaming a given context type. It is recommended that the headset does not remove the currently streaming context type from the Available Context Types on the device which is streaming that context type.

## Auracast transmitter recommendations

This section provides recommendations for configuring Auracast transmitters.

### Intermittent broadcasts

Audio announcements in public spaces, such as transit terminals, are often
intermittent and separated by long periods of silence. Continuously streaming
silence or background audio between announcements wastes receiver power and
prevents users from listening to their primary audio stream, such as local media
or another active Auracast stream.

To improve user experience, Android recommends that Auracast transmitters adhere
to the following guidelines for handling intermittent broadcasts.

#### Definitions

- **Audio-of-Interest**: The core informational content intended for the user, such as a gate or train announcement.
- **Background Audio**: Background silence, static, or ambient music transmitted between periods of Audio-of-Interest.
- **Intermittent Broadcast**: A broadcast that alternates between periods of Audio-of-Interest and periods of Background Audio or no audio at all.

#### Identifying intermittent broadcasts

To designate a broadcast as an Intermittent Broadcast, the broadcaster should
include the Audio_Active_State metadata LTV (Length-Type-Value) structure
\[1\] in two locations:

1. The BASE structure Level 2 Metadata (Periodic Advertisements) \[2\]
2. The Public Broadcast Announcement Metadata (Extended Advertisements) \[3\]

To help the receiver identify the Intermittent Broadcast and decide whether to
play the stream, the broadcaster should also accurately set the
Streaming_Audio_Context metadata LTV structure \[1\].

#### Identifying Audio-of-Interest

To dynamically signal whether an Intermittent Broadcast contains
Audio-of-Interest at any given time, the transmitter uses the
Audio_Active_State metadata LTV structures.

- **BASE structure Level 2 Metadata**: A value of 0x01 indicates that the BISes in a subgroup contain Audio-of-Interest.
- **Public Broadcast Announcement Metadata**: A value of 0x01 indicates that at least one of the BISes within a BIG contains Audio-of-Interest.

The Audio_Active_State metadata LTV values should be set to 0x01 shortly
before transmitting Audio-of-Interest, allowing a scanning device to synchronize
to a Public Broadcast Source. Conversely, it should be set to 0x00 shortly after
the transmission ends.

#### Leveraging streaming audio context

Providing explicit context helps the Android framework and receiving devices
prioritize incoming streams. For example, a public address (PA) system may set
the Streaming_Audio_Context type to Instructional to allow announcements to
cleanly interrupt a receiver's local media playback and seamlessly resume it
afterward.

#### References

\[1\] Bluetooth Assigned Numbers,
<https://www.bluetooth.com/specifications/assigned-numbers/>  

\[2\] Basic Audio Profile,
<https://www.bluetooth.com/specifications/specs/basic-audio-profile-1-0-3/>  

\[3\] Public Broadcast Profile,
<https://www.bluetooth.com/specifications/specs/public-broadcast-profile-1-0-2/>