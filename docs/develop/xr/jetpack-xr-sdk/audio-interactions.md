---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/audio-interactions
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/audio-interactions
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Audio \&  
Display Glasses [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

Audio is the primary way users confirm that your app launched and stay engaged
on audio glasses (and display glasses when the screen is off). Starting an
audio stream also establishes [user awareness](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio.md.txt#determine-user-awareness) so the system keeps your
projected activity active and routes physical input to it.

## Design responsive audio feedback

Apply these patterns across TTS, ASR, navigation, and Gemini Live apps:

- **Confirm launch immediately** : Play the generic [`app_open.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) earcon (or a short spoken greeting) as soon as your projected activity opens, before waiting for network, model, or TTS initialization.
- **Mask waits longer than 1.7 seconds** : If loading, connecting, or running a tool takes longer than 1.7 seconds, play [`app_loading.ogg`](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt#generic-earcons) and escalate to a brief [voice alert](https://developer.android.com/design/ui/ai-glasses/guides/sound/voice-alerts.md.txt) if the delay continues.
- **Manage audio focus and input routing** : Request [audio focus](https://developer.android.com/media/optimize/audio-focus.md.txt) before playing speech or audio cues so concurrent phone media ducks or pauses predictably and physical input routes to your activity, as described in [Audio focus and concurrency](https://developer.android.com/design/ui/ai-glasses/guides/sound/audio-input.md.txt) and [Understand physical input routing for
  audio glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio).

## Guides in this section

This guide covers the following areas:

- [Handling audio output using Text to Speech](https://developer.android.com/develop/xr/jetpack-xr-sdk/tts.md.txt)
- [Handling audio input using Automatic Speech Recognition](https://developer.android.com/develop/xr/jetpack-xr-sdk/asr.md.txt)
- [Integrating with the Gemini Live API](https://developer.android.com/develop/xr/jetpack-xr-sdk/gemini-live.md.txt)
- [Understanding physical input routing for audio glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio.md.txt)
- [Using earcons in AI glasses apps](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt)

This guide assumes you're familiar with the following concepts:

- [Android activities](https://developer.android.com/guide/components/activities/intro-activities.md.txt)
- [The activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle.md.txt)
- [Activity state changes](https://developer.android.com/guide/components/activities/state-changes.md.txt)