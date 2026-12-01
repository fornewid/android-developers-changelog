---
title: https://developer.android.com/games/optimize/adpf/sample-codelab-story
url: https://developer.android.com/games/optimize/adpf/sample-codelab-story
source: md.txt
---

> Documentation index: https://developer.android.com/games/optimize/adpf/llms.txt

## Sample App

The [ADPF sample app](https://github.com/android/games-samples/tree/main/agdk/adpf)
demonstrates the basic use of the ADPF API.
![ADPF Demo Game Application](https://developer.android.com/static/games/optimize/adpf/images/adpf_demo_app.png) **Figure 1.** ADPF Demo Game Application

The sample displays the device's thermal status using the ADPF
[`getThermalHeadroom`](https://developer.android.com/reference/android/os/PowerManager.md.txt#getThermalHeadroom(int))
API and the [thermal status](https://developer.android.com/reference/android/os/PowerManager.OnThermalStatusChangedListener.md.txt)
API. The app also dynamically changes the workload based on the Thermal headroom
and the [Performance Hint Manager API](https://developer.android.com/reference/android/os/PerformanceHintManager.md.txt)
to control render thread performance.

## Developer Stories

Check out how game developers increased their FPS stability and optimize their
power consumption using Adaptability APIs in these developer success stories!

- [Kakao Games increased FPS stability to 96% through Android Adaptability](https://developer.android.com/stories/games/kakaogames-adaptability.md.txt)
- [Gameloft reduces device power consumption by 70%, resulting in 35% longer play time with the Game Mode API](https://developer.android.com/stories/games/gameloft-gamemode.md.txt)
- [Android Game Development Kit (AGDK) update: Adaptability and performance features](https://www.youtube.com/watch?v=_-FwUrQAsVg)
- [GDC Vault - Google Developer Summit: Improving Game Performance with Android Dynamic Performance Framework](https://www.gdcvault.com/play/1029174/Google-Developer-Summit-Improving-Game)
- [MediaTek enhances dynamic performance of Android SoCs](https://developer.android.com/stories/games/mediatek-adpf.md.txt)
- [NCSoft Lineage W improves sustained performance and prevents thermal throttling by using ADPF](https://developer.android.com/stories/games/lineagew-adpf.md.txt)
- [ARM getting started with Android Dynamic Performance Framework (ADPF) in Unreal Engine](https://developer.android.com/stories/games/arm-adpf.md.txt)
- [Netmarble Games: Optimizing Performance with ADPF](https://developer.android.com/stories/games/netmarble-got-adpf.md.txt)