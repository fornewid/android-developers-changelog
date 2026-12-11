---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/tts
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/tts
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

One way to communicate with users is by using Text to Speech (TTS). Built-in
Android TTS requires no additional libraries and works offline. These
characteristics make TTS well suited for handling error conditions on
intelligent eyewear on devices with no display or when the display is off. You
can use TTS features through the [`TextToSpeech`](https://developer.android.com/reference/kotlin/android/speech/tts/TextToSpeech.md.txt) class.
[![](https://developer.android.com/static/images/picto-icons/machine-learning.svg) Enhance with AI Try out the ML Kit GenAI Text-to-Speech API, which uses a generative AI model to produce speech audio that is more natural sounding than standard TTS.](https://developers.google.com/ml-kit/genai/text-to-speech/android)

## Instantiate TextToSpeech

[`TextToSpeech`](https://developer.android.com/reference/kotlin/android/speech/tts/TextToSpeech.md.txt) initializes asynchronously. Instantiate it in your
[projected activity's](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/support-different-types.md.txt#activity-lifecycle) [`onCreate`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onCreate(android.os.Bundle)) method, wait for
`TextToSpeech.SUCCESS` in `OnInitListener`, and configure speech
[`AudioAttributes`](https://developer.android.com/reference/kotlin/android/media/AudioAttributes.md.txt) before speaking. If `onStart` runs before initialization
finishes, queue the greeting and speak it inside the listener instead of
dropping the utterance:

```kotlin
private var tts: TextToSpeech? = null
private var isTtsReady = false
private var pendingUtterance: Pair<String, String>? = null

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    tts = TextToSpeech(this) { status ->
        if (status == TextToSpeech.SUCCESS) {
            tts?.setAudioAttributes(
                AudioAttributes.Builder()
                    .setUsage(AudioAttributes.USAGE_MEDIA)
                    .setContentType(AudioAttributes.CONTENT_TYPE_SPEECH)
                    .build()
            )
            isTtsReady = true
            pendingUtterance?.let { (text, utteranceId) ->
                pendingUtterance = null
                speakWhenReady(text, utteranceId)
            }
        }
    }
}
```

## Notify the user when TTS starts

On devices with no display (and display glasses when the display is off),
confirm launch immediately in [`onStart`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onStart()) by playing the generic
[`app_open.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) earcon with [`SoundPool`](https://developer.android.com/reference/kotlin/android/media/SoundPool.md.txt) while waiting for the TTS
engine to initialize, and then speak your opening message:

```kotlin
override fun onStart() {
    super.onStart()

    // Preloaded with SoundPool; see the Gemini Live guide for a helper example.
    earconPlayer.playAppOpen()
    speakWhenReady("Welcome to your glasses.", "welcome_utterance")
}

private fun speakWhenReady(text: String, utteranceId: String) {
    if (!isTtsReady) {
        pendingUtterance = text to utteranceId
        return
    }
    tts?.speak(text, TextToSpeech.QUEUE_FLUSH, null, utteranceId)
}
```

> [!NOTE]
> **Note:** Use built-in Android `TextToSpeech` for immediate launch announcements and offline error recovery rather than blocking startup on cloud speech or on-demand model downloads. Request [audio focus](https://developer.android.com/media/optimize/audio-focus.md.txt) before speaking so concurrent host media pauses cleanly and physical input routes to your activity, as described in [Audio focus and concurrency](https://developer.android.com/design/ui/ai-glasses/guides/sound/audio-input.md.txt) and [Understand physical input routing for
> intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio).

### Key points about the code

- Tracking `isTtsReady` and `pendingUtterance` avoids dropping an utterance if `onStart` runs before the `TextToSpeech` engine finishes initializing.
- [`TextToSpeech.QUEUE_FLUSH`](https://developer.android.com/reference/kotlin/android/speech/tts/TextToSpeech.md.txt#queue_flush) specifies that the text should be spoken immediately and any earlier utterance in the queue should be interrupted.
- The `utteranceId` (in this case `"welcome_utterance"`) identifies when TTS finishes speaking that utterance. For details, see [`UtteranceProgressListener`](https://developer.android.com/reference/kotlin/android/speech/tts/UtteranceProgressListener.md.txt).

## Interrupt TTS

If your app needs to interrupt TTS---for example, before [Gemini Live](https://developer.android.com/develop/xr/jetpack-xr-sdk/gemini-live.md.txt) starts
playing model audio so two voices don't overlap---call the [`stop`](https://developer.android.com/reference/kotlin/android/speech/tts/TextToSpeech.md.txt#stop) method:

```kotlin
// Interrupts the current utterance and discards queued utterances.
tts?.stop()
```

## Clean up TTS resources

Clean up resources when your activity is destroyed by calling [`shutdown`](https://developer.android.com/reference/kotlin/android/speech/tts/TextToSpeech.md.txt#shutdown)
inside your activity's [`onDestroy`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onDestroy()) method:

```kotlin
override fun onDestroy() {
    super.onDestroy()

    tts?.shutdown()
}
```