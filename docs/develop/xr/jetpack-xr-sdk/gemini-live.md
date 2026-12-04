---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/gemini-live
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/gemini-live
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Audio \&  
Display Glasses [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

The [Gemini Live API](https://firebase.google.com/docs/ai-logic/live-api/) provides a conversational audio interface
for your app. On Android XR, you integrate with the Gemini Live API through
[Firebase AI Logic](https://firebase.google.com/products/firebase-ai-logic). Unlike combining [Text to Speech (TTS)](https://developer.android.com/develop/xr/jetpack-xr-sdk/tts.md.txt)
with [Automatic Speech Recognition (ASR)](https://developer.android.com/develop/xr/jetpack-xr-sdk/asr.md.txt), the Gemini Live API handles both
audio input and output over a single bidirectional connection. The API requires
a persistent internet connection, incurs usage cost, and supports a
[limited number of concurrent connections per project](https://firebase.google.com/docs/ai-logic/live-api/limits-and-specs). Because
audio glasses have no display, provide immediate audio feedback on launch and
use local TTS when a connection stalls or fails.

In addition to supporting audio interfaces, you can also use the Gemini Live API
to build agentic experiences.

To get started with the Gemini Live API, follow the steps in the
[Gemini Live API guide](https://developer.android.com/ai/gemini/live.md.txt). It walks you through instantiating and configuring a
[`LiveGenerativeModel`](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/ai/LiveGenerativeModel), establishing a
[`LiveSession`](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/ai/type/LiveSession), and creating custom
[`FunctionDeclaration`](https://firebase.google.com/docs/ai-logic/live-api?api=dev#function-calling) instances that let your app process
requests from Gemini.

## Confirm app launch immediately

When a user launches your app by voice through Gemini, Gemini stops its own
audio feedback during handoff. Several seconds of silence after handoff make
users assume the app failed to start. Newly launched projected activities also
receive only a brief OS grace period to start an active audio, microphone, or
camera stream and establish [user awareness](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio.md.txt#system-timing-safeguards) before the system stops and
backgrounds them.

To confirm launch right away on audio glasses and display glasses:

- **Play an earcon or greeting immediately** : Play the generic [`app_open.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) earcon with [`SoundPool`](https://developer.android.com/reference/kotlin/android/media/SoundPool.md.txt) (or speak a short greeting for conversational apps) as soon as your projected activity resumes. Trigger this cue before starting asynchronous initialization, such as reading API keys, initializing TTS, binding the camera, or calling `connect`.
- **Adapt to displayless hardware** : Inspect [`ProjectedDeviceController.capabilities`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedDeviceController.md.txt) for [`CAPABILITY_VISUAL_UI`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedDeviceController.Capability.md.txt#CAPABILITY_VISUAL_UI()). When that capability is missing on audio glasses, skip visual UI work and never rely on on-screen status cues. On display glasses, monitor [display state changes](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/check-capabilities.md.txt#display-changes) because the display can turn off mid-conversation.
- **Follow sound design conventions** : Use earcons for app open and loading states. Don't play exit earcons. Instead, end with an optional spoken wrap-up if needed, as described in [Earcons](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons).

Preload short earcons in `onCreate` with [`SoundPool`](https://developer.android.com/reference/kotlin/android/media/SoundPool.md.txt) and play the launch
sound when it finishes decoding if the activity resumes first:

```kotlin
import android.content.Context
import android.media.AudioAttributes
import android.media.SoundPool

class LaunchEarconPlayer(context: Context) {
    private val soundPool = SoundPool.Builder()
        .setMaxStreams(2)
        .setAudioAttributes(
            AudioAttributes.Builder()
                .setUsage(AudioAttributes.USAGE_ASSISTANCE_SONIFICATION)
                .setContentType(AudioAttributes.CONTENT_TYPE_SONIFICATION)
                .build()
        )
        .build()

    private val appOpenId: Int
    private val appLoadingId: Int
    private val loadedIds = mutableSetOf<Int>()
    private var pendingOpenPlay = false

    init {
        soundPool.setOnLoadCompleteListener { _, sampleId, status ->
            if (status == 0) {
                loadedIds.add(sampleId)
                if (sampleId == appOpenId && pendingOpenPlay) {
                    pendingOpenPlay = false
                    soundPool.play(sampleId, 1f, 1f, 1, 0, 1f)
                }
            }
        }
        appOpenId = soundPool.load(context, R.raw.app_open, 1)
        appLoadingId = soundPool.load(context, R.raw.app_loading, 1)
    }

    fun playAppOpen() {
        if (appOpenId in loadedIds) {
            soundPool.play(appOpenId, 1f, 1f, 1, 0, 1f)
        } else {
            pendingOpenPlay = true
        }
    }

    fun playLoading() {
        if (appLoadingId in loadedIds) {
            soundPool.play(appLoadingId, 1f, 1f, 1, 0, 1f)
        }
    }

    fun release() {
        soundPool.release()
    }
}
```

Play `playAppOpen` once on launch in `onResume` before starting asynchronous
setup, and call `release` in `onDestroy`.

## Mask latency longer than 1.7 seconds

After about 1.7 seconds of silence on audio glasses, users start to wonder
whether the app stalled. Mask noticeable delays during `connect`, session
resumption, and slow [function calls](https://firebase.google.com/docs/ai-logic/live-api?api=dev#function-calling):

1. **Arm a coroutine timer** : Start the timer when launching `connect`, reconnecting, or running a slow tool call.
2. **Delay the first loading cue** : Wait `1,700 ms` before playing the generic [`app_loading.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) earcon so fast responses stay quiet.
3. **Pulse and escalate** : Repeat the loading cue at spaced intervals (for example, every 2.2 seconds up to 3 pulses). If the wait continues past the limit, speak a brief [voice alert](https://developer.android.com/design/ui/ai-glasses/guides/sound/voice-alerts.md.txt) (such as `"Still connecting."`) or report an error cleanly.
4. **Disarm on first response** : Cancel the timer as soon as model audio starts playing, after `connect` completes if your app waits passively with no opening prompt (or when `LiveServerSetupComplete` arrives from [`LiveSession.receive`](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/ai/type/LiveSession)), when a turn completes, or when the activity pauses or disconnects. Call `stop` on local `TextToSpeech` before model audio starts so voices don't overlap.

The following example implements a bounded coroutine timer for latency masking:

```kotlin
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch

class LatencyMasker(
    private val scope: CoroutineScope,
    private val playLoadingEarcon: () -> Unit,
    private val initialDelayMs: Long = 1_700L,
    private val repeatIntervalMs: Long = 2_200L,
    private val maxPulses: Int = 3,
) {
    private var job: Job? = null

    fun arm(onEscalation: (() -> Unit)? = null) {
        job?.cancel()
        job = scope.launch {
            delay(initialDelayMs)
            repeat(maxPulses) { index ->
                playLoadingEarcon()
                if (index < maxPulses - 1) {
                    delay(repeatIntervalMs)
                }
            }
            delay(repeatIntervalMs)
            onEscalation?.invoke()
        }
    }

    fun disarm() {
        job?.cancel()
        job = null
    }
}
```

## Reduce cold-start and response latency

Trim work off the launch path and configure the audio pipeline so the model
responds sooner:

- **Defer camera setup until needed** : Don't initialize [CameraX](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt#capture-image) on the critical startup path. Capture frames on demand or stream video at a low frame rate (such as 1 FPS with `sendVideoRealtime`) only when the user asks a visual question. Deferring camera activation also avoids triggering the three-second [camera stream countdown](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#camera-earcons) during launch.
- **Request audio focus and route Bluetooth audio** : Request [audio focus](https://developer.android.com/media/optimize/audio-focus.md.txt) with [`AudioManager`](https://developer.android.com/reference/kotlin/android/media/AudioManager.md.txt) and [`AudioFocusRequest`](https://developer.android.com/reference/kotlin/android/media/AudioFocusRequest.md.txt) using `USAGE_MEDIA` or `USAGE_ASSISTANT` with `CONTENT_TYPE_SPEECH`. This pauses concurrent phone media cleanly and routes physical input to your activity, as described in [Audio focus and concurrency](https://developer.android.com/design/ui/ai-glasses/guides/sound/audio-input.md.txt). When coordinating focus with host media sessions from a projected activity, resolve the host context with [`ProjectedContext.createHostDeviceContext`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedContext.md.txt#createHostDeviceContext(android.content.Context)). Route microphone input over [Bluetooth HFP](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt#record-audio). When calling [`LiveSession.startAudioConversation`](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/ai/type/LiveSession), pass a [`LiveAudioConversationConfig`](https://firebase.google.com/docs/reference/kotlin/com/google/firebase/ai/type/LiveAudioConversationConfig) to configure `AudioRecord.Builder` and `AudioTrack.Builder` in `initializationHandler`, enable `enableInterruptions`, and handle disconnect notices in `goAwayHandler`.
- **Keep spoken responses concise and clean up on stop** : Guide the model through its system instruction to give short, direct spoken answers suited for audio playback. Call `stopAudioConversation` or `close` on the `LiveSession` when the projected activity stops or the glasses disconnect.
- **Mask slow function calls** : Wrap network or hardware tool calls inside your `functionCallHandler` with the 1.7-second latency masker so the user hears progress feedback if tool execution takes longer than 1.7 seconds.

## Handle errors and offline states with local TTS

Because the Gemini Live API requires an active internet connection and enforces
concurrent session limits, audio glasses apps must never fail silently. Play the
generic [`announcement_alert.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) earcon followed by a short local
[`TextToSpeech`](https://developer.android.com/develop/xr/jetpack-xr-sdk/tts.md.txt) message (following [voice alert guidelines](https://developer.android.com/design/ui/ai-glasses/guides/sound/voice-alerts.md.txt#voice-alert-best-practices)) when the
device is offline, when `connect` fails, or when the server sends a
`LiveServerGoAway` disconnect notice.

## Related guides

- [Build audio interactions for audio glasses and display glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/audio-interactions.md.txt)
- [Handle audio output for audio glasses and display glasses using Text to
  Speech](https://developer.android.com/develop/xr/jetpack-xr-sdk/tts)
- [Understand physical input routing for audio glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio.md.txt)
- [Earcons](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons)
- [Voice alerts](https://developer.android.com/design/ui/ai-glasses/guides/sound/voice-alerts.md.txt)