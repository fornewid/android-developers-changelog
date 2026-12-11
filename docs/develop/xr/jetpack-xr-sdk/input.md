---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/input
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/input
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Intelligent  
Eyewear [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

Users interact with intelligent eyewear in different ways, such as the
following:

- Asking a question using their voice.
- Gesturing on the touchpad (for example, tapping or swiping back, forward, up, and down)
- Pressing a button on the side of their device.

Android XR has built-in support for some of these use cases, while others
require you to customize or extend the system's default behavior or implement
certain APIs.

Regardless of whether a user's device has a display or not, their voice is their
primary way to interact with their device.

This guide covers the following topics:

- How to [handle audio input on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/asr.md.txt).
- How the system [routes physical input on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/input-routing-audio.md.txt).
- How to [handle physical input on intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/physical-input.md.txt).

This guide assumes you're familiar with the following concepts:

- [Requesting hardware permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt)
- [Android activities](https://developer.android.com/guide/components/activities/intro-activities.md.txt)
- [The activity lifecycle](https://developer.android.com/guide/components/activities/activity-lifecycle.md.txt)
- [Activity state changes](https://developer.android.com/guide/components/activities/state-changes.md.txt)