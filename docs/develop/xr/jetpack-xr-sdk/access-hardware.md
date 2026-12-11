---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

After you've learned the basics for [creating an activity for intelligent
eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/first-activity), you can take advantage of the unique hardware available on the
glasses, such as the camera. Accessing the hardware on the glasses lets you
build more helpful and connected experiences.

There are many scenarios where your app might want to use the hardware on a
user's glasses. For example, a navigation app could use the glasses' camera to
provide enhanced turn-by-turn guidance based on the user's surroundings.


## Android skills

[View on GitHub](https://github.com/android/skills/tree/main/xr/projected-hardware)

### Access hardware on intelligent eyewear

Use an Android skill to access and manage the glasses' hardware using a projected context. To install the skill from the [Android CLI](https://developer.android.com/tools/agents/android-cli.md.txt), run:

    android skills add projected-hardware

<br />

This guide explains the following areas:

- [Requesting hardware permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt)
- [Using a projected context to access hardware on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt)
- [Accessing the camera on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt)
- [Cropping the camera sensor on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera-crop.md.txt)

This guide assumes you're familiar with the following concepts:

- [Permissions](https://developer.android.com/guide/topics/permissions/overview.md.txt)
- [CameraX](https://developer.android.com/media/camera/camerax.md.txt)