---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/record-audio
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/record-audio
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

After you [request hardware permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt) and obtain a [projected context](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt),
your app can record audio from the glasses using Bluetooth Hands-Free Profile
(HFP). In this mode, the glasses connect to the phone using standard Headset and
Advanced Audio Distribution Profile (A2DP) profiles, functioning like a typical
Bluetooth peripheral. If your app is already designed for standard Bluetooth
recording, you can use this method to record audio from the glasses without any
additional development.

### Record audio using Bluetooth HFP

To record audio using Bluetooth HFP, first request the required runtime
permissions, and then record the audio using the [`AudioManager`](https://developer.android.com/reference/kotlin/android/media/AudioManager.md.txt) API, as
described in the following sections.

#### Request permission

As with any standard Bluetooth audio device, the [`RECORD_AUDIO`](https://developer.android.com/reference/kotlin/android/Manifest.permission.md.txt#RECORD_AUDIO:kotlin.String) permission
is controlled by the phone and not the connected device (such as audio glasses
or display glasses).

Follow these steps to request the permission:

1. [Declare the following permission](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt#declare-permissions) in your app's manifest file:

   - [`RECORD_AUDIO`](https://developer.android.com/reference/kotlin/android/Manifest.permission.md.txt#RECORD_AUDIO:kotlin.String)
2. Request the `RECORD_AUDIO` permission at
   runtime using the [standard Android permission flow](https://developer.android.com/training/permissions/requesting.md.txt).

#### Use AudioManager to route audio

After the user has granted your app the necessary runtime permission, use the
[`AudioManager`](https://developer.android.com/reference/kotlin/android/media/AudioManager.md.txt) API to set the communication device to
[`TYPE_BLUETOOTH_SCO`](https://developer.android.com/reference/kotlin/android/media/AudioDeviceInfo.md.txt#TYPE_BLUETOOTH_SCO:kotlin.Int) to route the audio through Bluetooth HFP. This
directs the system to retrieve audio from the Bluetooth peripheral.


```kotlin
val audioManager = context.getSystemService(AudioManager::class.java) ?: return
val hfpDevice = audioManager.availableCommunicationDevices
    .firstOrNull { it.type == AudioDeviceInfo.TYPE_BLUETOOTH_SCO } ?: return

// HFP input is limited to 16 kHz, with mono or stereo channel configurations.
val sampleRate = 16_000
val channelMask = AudioFormat.CHANNEL_IN_MONO
val encoding = AudioFormat.ENCODING_PCM_16BIT

// Use a small multiple of the minimum buffer size to keep chunks short for low latency.
val minBufferSize = AudioRecord.getMinBufferSize(sampleRate, channelMask, encoding)
if (minBufferSize <= 0) return

val audioRecord = AudioRecord.Builder()
    .setAudioSource(MediaRecorder.AudioSource.VOICE_COMMUNICATION)
    .setAudioFormat(
        AudioFormat.Builder()
            .setSampleRate(sampleRate)
            .setChannelMask(channelMask)
            .setEncoding(encoding)
            .build()
    )
    .setBufferSizeInBytes(minBufferSize * 2)
    .build()

try {
    // Route voice communication audio through the Bluetooth device.
    if (!audioManager.setCommunicationDevice(hfpDevice)) return
    audioRecord.startRecording()
    // Read audio with audioRecord.read() on a background thread.
} finally {
    // Stop and release when done.
    if (audioRecord.recordingState == AudioRecord.RECORDSTATE_RECORDING) audioRecord.stop()
    audioRecord.release()
    audioManager.clearCommunicationDevice()
}
```

<br />

> [!NOTE]
> **Note:** To learn more about Bluetooth connectivity, refer to our [documentation](https://developer.android.com/develop/connectivity/bluetooth.md.txt).