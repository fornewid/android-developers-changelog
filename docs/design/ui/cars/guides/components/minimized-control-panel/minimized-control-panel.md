---
title: https://developer.android.com/design/ui/cars/guides/components/minimized-control-panel/minimized-control-panel
url: https://developer.android.com/design/ui/cars/guides/components/minimized-control-panel/minimized-control-panel
source: md.txt
---

> Documentation index: https://developer.android.com/design/ui/cars/llms.txt

> [!NOTE]
> **Note:** Supporting the miniplayer is required to meet [car app quality guidelines](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt) for all media apps using Car App Library version 1.9 or higher.

![hero](https://developer.android.com/static/design/ui/cars/guides/components/minimized-control-panel/minimized-control-panel-assets/image-161-21370.png)

## Overview

The miniplayer is a persistent, responsive, condensed version of
the Now Playing View (NPV) interface that remains visible throughout the user's
browsing journey.

For media apps built with the Car App Library (CAL), the miniplayer
appears during active playback sessions to provide uninterrupted access to core
controls.

*** ** * ** ***

## Composition

Designed for high glanceability, the panel dynamically adapts its component
layout based on available screen width.

Miniplayers for media consist of three parts:

- **Image and texts:** Title and subtexts should be restricted to 1 line
- **Primary actions**
- **Progress bar**

![hero](https://developer.android.com/static/design/ui/cars/guides/components/minimized-control-panel/minimized-control-panel-assets/image-161-21378.png) *1.* *Image and texts*

*2.* *Primary actions*

*3.* *Progress bar (available only on media apps)*