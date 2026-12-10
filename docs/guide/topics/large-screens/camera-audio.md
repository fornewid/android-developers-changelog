---
title: https://developer.android.com/guide/topics/large-screens/camera-audio
url: https://developer.android.com/guide/topics/large-screens/camera-audio
source: md.txt
---

> Documentation index: https://developer.android.com/guide/topics/large-screens/llms.txt

![Tier 1 adaptive differentiated icon](https://developer.android.com/static/images/docs/quality-guidelines/tier-1/tier_1_icon.png)

TIER 1 --- Adaptive differentiated

> [!NOTE]
> **Objective:** Make your app [adaptive differentiated](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/tier-1.md.txt) by meeting the following camera and audio requirements of the [Adaptive app quality guidelines](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality.md.txt):
>
> - [Camera_Switcher](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt#Camera_Switcher)
> - [Audio_Switcher](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt#Audio_Switcher)
> - [Audio_Background_Playback](https://developer.android.com/docs/quality-guidelines/adaptive-app-quality/experiences/camera-audio.md.txt#Audio_Background_Playback)

Large screen devices are often used for media creation and communication.
Support for external hardware ensures high-fidelity input and output.

## Camera

Apps that use the camera should include a camera switcher to toggle between the
device's built-in cameras and external cameras.

## Audio

Apps that use the microphone or speaker should include an audio switcher to
toggle between the device's built-in audio devices and headphones, USB
microphones, and other peripherals.

Apps must also support background playback when the app is not the top, focused
app.

## Next steps

To learn how to support external cameras and audio devices and how to manage
audio background playback, see:

- [CameraX overview](https://developer.android.com/media/camera/camerax.md.txt)
- [Audio and video overview](https://developer.android.com/media/audio-and-video.md.txt)
- [Play media in the background](https://developer.android.com/media/platform/mediaplayer/background.md.txt)