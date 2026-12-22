---
title: https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming
url: https://developer.android.com/blog/posts/vulkan-high-performance-android-gaming
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

# Vulkan: The Essential Standard for High-Performance Android Gaming

5 min read ![](https://developer.android.com/static/blog/assets/ABL_167_Strapi_264096a359_1cAtKp.webp) 02 Dec 2026 [![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)](https://developer.android.com/blog/authors/dohyun-kim.md.txt) [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt) Game Developer Relations Engineer, Google Play It's the final circle of a ranked match, and the game hitches for half a second. Your player loses the fight. Or a commuter is halfway through a puzzle streak when the phone gets too hot to hold and the low-battery warning pops up. Stutters, heat and battery drain are the problems your players feel the most. Vulkan, the foundation of modern graphics on Android, directly addresses these bottlenecks. By reducing CPU overhead per frame, Vulkan delivers cooler hardware temperatures, longer play sessions, and consistent frame rates across both casual 2D titles and intensive 3D games on devices players already own.

## **Why Vulkan Matters for Android Games**

Vulkan is not just a replacement for older APIs; it is a fundamental shift in how software communicates with graphics hardware. By shifting direct control from the driver to the application, Vulkan empowers developers to unlock key advantages:

- **Minimized Driver Overhead:** Traditional APIs often perform expensive state validation and error checking at runtime. Vulkan shifts these checks to the development phase and removes them from the production runtime, significantly reducing CPU usage during draw calls.
- **Improved Frame Rate Stability:** With explicit control over memory and synchronization, developers can virtually eliminate "stutter" caused by unexpected driver behavior or background resource management.
- **Battery and Thermal Efficiency:** By reducing CPU overhead and allowing for more efficient GPU scheduling, Vulkan helps devices stay cooler for longer. Cooler devices mean longer battery life and longer play sessions.
- **Access to Modern Tech:** Vulkan is the gateway to cutting-edge features including:
  - **Ray Tracing:** Hardware-accelerated light transport for realistic reflections and shadows.
  - **Multithreading:** Efficient command buffer generation across multiple CPU cores.
  - **Bindless Descriptors:** Removing the bottleneck of constant descriptor set switching, allowing for more complex scenes.
  - **On-device ML:**Vulkan compute shaders interoperate with the graphics pipeline, optimally sharing memory and GPU cores.

## **Implementation Paths: Getting Started with Vulkan**

Vulkan gives you unmatched control over mobile hardware, but you don't need to be a graphics wizard to start using it. Depending on how your game is built, getting Vulkan up and running can range from a single click to a few custom tweaks.

## **Using Unity or Unreal? It's as Simple as Checking a Box!**

If you are building with [**Unity (2023+)**](https://developer.android.com/games/engines/unity/start-in-unity.md.txt#vulkan) or [**Unreal Engine (4.25+)**](https://developer.android.com/games/engines/unreal/unreal-on-android.md.txt#vulkan), the engine does the heavy lifting for you. You don't have to manually manage pipeline states or memory---**it's literally as simple as checking a box** in your build settings. The engine automatically translates your graphics instructions into highly optimized Vulkan code.

You can start migrating to Vulkan and optimizing frame pacing immediately with these three practical quick wins:

- **Enable Vulkan in your engine settings**: Switch your primary graphics API from OpenGL ES to Vulkan and run your automated tests.
- **Turn Vulkan on safely with vkQuality (Unity)** : Worried about buggy drivers on older phones? Keep both renderers enabled (Vulkan first, OpenGL ES 3 as fallback) and add [Google's vkQuality plugin](https://developer.android.com/games/engines/unity/unity-vkquality.md.txt). At launch, before Unity starts, vkQuality checks the device, GPU, and driver version against a recommendation list and picks Vulkan only where it runs well. Older devices (Android 9 or lower, or without Vulkan 1.1) automatically stay on OpenGL ES. You can also ship your own custom list, and as Square Enix shows below, you can update it without shipping a new app build.
- **Pre-compile shaders**: Use the engine's built-in tools to warm up your shaders at load time. This completely eliminates those annoying stutters and hitches when players first encounter a new effect.

For custom pipelines, modernizing your renderer requires more hands-on architectural work, particularly around these key tasks:

- **Manual resource management**: If you are using a custom in-house engine, your development team will need to manually group graphics data (descriptors) by how often they change (e.g., per-frame vs. per-material) to avoid bottlenecking the CPU.
- **Pipeline state caching**: You will want to write custom code to pre-calculate and cache your pipeline states at startup rather than during active gameplay.

## **Fallback Option: Legacy Engines \& ANGLE**

If a full Vulkan rewrite isn't feasible for your custom or legacy engine, ANGLE can serve as an interim safety net by running your existing OpenGL ES calls on top of Vulkan.

While native Vulkan remains the target for peak performance and CPU efficiency, ANGLE provides a low-effort compatibility bridge while you plan a full migration. You can enable it with [a single metadata tag in your AndroidManifest.xml](https://developer.android.com/games/develop/vulkan/overview.md.txt#opt-in-to-use-angle-via-application-manifest):

```xml
<application android:appCategory="game">
    <meta-data android:name="com.android.graphics.driver.prefer_angle" android:value="true"/>
</application>
```

## **Developer Spotlights: Where Studios Are Finding Big Wins**

Game creators everywhere are already seeing huge wins by making Vulkan their default on Android.

## **Square Enix Dragon Quest Walk**

![](https://developer.android.com/static/blog/assets/Dragon_Quest_logo_10487f1201_1w3w5a.webp)

Square Enix successfully upgraded Dragon Quest Walk from OpenGL ES 3 to Vulkan after eight years of live operation. The transition leveraged Unity's modern [Vulkan support](https://developer.android.com/games/develop/vulkan/game-engine-support.md.txt) alongside [Google's vkQuality plugin](https://developer.android.com/games/engines/unity/unity-vkquality.md.txt). This strategic API migration delivered immediate, high-impact results for players of the location-based RPG. Battery consumption decreased by 12%---saving heavy users nearly 9% daily---and frame drop rates plummeted from 59% down to just 4%. By eliminating severe GPU bottlenecks and long-standing visual artifacts, the transition dramatically improved player engagement while unlocking significant headroom for future visual enhancements.
![](https://developer.android.com/static/blog/assets/Dragon_Quest_fig2_f5c39d97d1_Z1jwSN.webp) ![](https://developer.android.com/static/blog/assets/Dragon_Quest_fig1_e5d865e2a9_Z2aBT1Q.webp) Resolving facial Z-fighting (flickering) visual artifacts with Vulkan.

**Key Impacts of the Vulkan Migration:**

- **12% Reduction in Battery Consumption:** Automated gameplay testing showed a drop in hourly battery usage from 24% to 21%. For the average user playing nearly 3 hours a day, this translates to a daily battery saving of approximately 9% -- that's +20-30 more minutes of outdoor gameplay.
- **Near-Elimination of Frame Drops:** GPU bottlenecks were drastically reduced. The percentage of frames failing to hit the 60fps target plummeted from 59% (OpenGL ES 3) down to just 4% (Vulkan), measured with the frame-rate cap temporarily unlocked.
- **Long-Standing Visual Artifacts Eliminated:** The enhanced depth precision of Vulkan completely resolved Z-fighting (flickering) on character faces during elaborate weapon skill animations, delivering the high-quality visuals the creators intended.
- **Dynamic, Update-Free Fallback System:** By integrating [Google's vkQuality](https://developer.android.com/games/engines/unity/unity-vkquality.md.txt) with their Asset Bundle delivery, the team engineered a robust safety net. If a specific device experiences Vulkan rendering issues, Square Enix can instantly route that device back to OpenGL ES 3 via a dynamic deny-list---without waiting for app store update approvals.

![](https://developer.android.com/static/blog/assets/Dragon_Quest_slide_a22d212906_ppfO8.webp)

This successful API transition not only drastically improved the daily experience for millions of players but also freed up significant GPU overhead, paving the way for even richer visual effects in the game's future.

## **VERTIGO GAMES Critical Strike CS: Online FPS**

![](https://developer.android.com/static/blog/assets/Crictical_Strike_gameplay_7b6ccc0316_1yH6J4.webp)

Vertigo Games successfully adopted Vulkan as the default graphics API for their hit multiplayer mobile shooter, Critical Strike CS. By leveraging Vulkan's explicit control over pipeline states and memory alongside [Unity's Universal Render Pipeline (URP)](https://docs.unity3d.com/Manual/urp/urp-introduction.html), the team addressed severe CPU bottlenecks on mid-range devices. Most notably, they engineered a Custom Weapon Pass that renders the crucial first-person weapon without needing a costly second camera, drastically reducing memory bandwidth and eliminating frustrating mid-fight hitches.
![](https://developer.android.com/static/blog/assets/Crictical_Strike_sh_6aa0e3a066_Zo3yC8.webp) Frame breakdown from the Editor: the world pass, the Custom Weapon Pass on its own, the pixels it writes, and the final frame from a single camera.

**Key Impacts of the Vulkan Migration:**

- **18% Faster Frame Times**: On mid-range devices (like those with Adreno 618 GPUs), median frame times dropped from 21.8 ms to 17.9 ms, and render-thread CPU time decreased by 33%.
- **82% Drop in Match-Start Stutters**: By explicitly building Vulkan pipeline state objects before a match begins, frames over 50 ms in a player's first match plummeted by 82%. This contributed to an overall 31% reduction in slow sessions.
- **Custom Weapon Pass Efficiency**: Rendering the weapon on Vulkan without an extra camera cut the weapon pass cost to just 0.6 ms (down from 1.9 ms on OpenGL ES 3) and reduced overall GPU memory traffic by 18%.
- **Improved Player Retention and Engagement:** The smoother gameplay directly impacted player behavior. Android players on Vulkan now play **6% longer per session** , day-1 retention rose by 1.2 percentage points, and **Play Store reviews mentioning lag or stutter fell by about 40%**.

![](https://developer.android.com/static/blog/assets/Crictical_Strike_slide_76274943b3_je5hW.webp)

## **Leveling Up Every Game with Vulkan**

Vulkan isn't just for high-end, graphically demanding 3D titles---it's a major win for casual, puzzle, and 2D games, too.

Even if your game doesn't push the GPU to its limits, Vulkan cuts CPU overhead, keeping devices cool and dramatically extending battery life. For casual games, that means players can enjoy longer, uninterrupted sessions on the go without thermal throttling or sudden battery drain. Plus, with Android standardizing on Vulkan, building on it today future-proofs your game against legacy driver deprecation and ensures smooth performance across the widest spectrum of devices.

Whether you're building a massive open world or an engaging card game, modern game engines make switching to Vulkan straightforward.

Ready to jump in? Explore our technical [Vulkan overview documentation](https://developer.android.com/games/develop/vulkan/overview.md.txt) and [Level Up Vulkan guideline](https://developer.android.com/games/guidelines.md.txt#vulkan), or check out our curated [developer case studies and code samples](https://developer.android.com/games/develop/vulkan/sample-codelab-story.md.txt) to see how studios are making the switch.
Written by:

-

  ## [Dohyun Kim](https://developer.android.com/blog/authors/dohyun-kim.md.txt)

  ###### Game Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/dohyun-kim) ![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp) ![View Dohyun Kim 's profile](https://developer.android.com/static/blog/assets/unnamed_9_32194bcd5a_1BsIwy.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/blog_hero_2000x1000_f8bfada59e_ZCw5m0.webp) [![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Catching Jetpack Compose performance gotchas with your AI coding agent](https://developer.android.com/blog/posts/jetpack-compose-performance-skill-ai-agent.md.txt)

  [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)


  On a modern 120 Hz Android phone, your app gets roughly 8.3 milliseconds to produce each frame. Meet that metric every time and everything feels smooth. Miss it, and your users feel the stutter right away.
  December 15, 2026 10 min read
- ![](https://developer.android.com/static/blog/assets/1109_ABL_160_Ship_smarter_keep_rules_How_library_providers_can_unblock_app_level_DEX_code_optimization_1_44aba4f3cd_1kr2I.webp) [![View Breana Tate's profile](https://developer.android.com/static/blog/assets/Breana_Tate_24c1d03bf2_1PpSPG.webp)](https://developer.android.com/blog/authors/breana-tate.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Ship smarter keep rules: How library providers can unblock app-level DEX code optimization](https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization.md.txt)

  [Breana Tate](https://developer.android.com/blog/authors/breana-tate.md.txt)


  As Android app and library developers, we all strive for the same goal: performant apps that provide a smooth user experience. A major part of that involves R8, Android's app optimizer. R8 improves app performance by removing unused code, and optimizing and obfuscating the rest.

  November 17, 2026 6 min read
  - [#Adaptive \& Differentiated](https://developer.android.com/blog/topics/adaptive-and-differentiated.md.txt)
- ![](https://developer.android.com/static/blog/assets/0817_Booking_assistant_agentic_cloud_Strapi_36710f6e0c_hrRjy.webp) [![View Jolanda Verhoef's profile](https://developer.android.com/static/blog/assets/jolanda_b0e2beee3e_1gwMmp.webp)](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Build intelligent Android apps: In-app agentic workflows](https://developer.android.com/blog/posts/build-intelligent-android-apps-in-app-agentic-workflows.md.txt)

  [Jolanda Verhoef](https://developer.android.com/blog/authors/jolanda-verhoef.md.txt)


  Welcome back to the blog post series "Build intelligent Android apps" where you take a basic Android app and transform it into a personalized, intelligent, and agentic experience. In our previous post you learned how to connect to the intelligence system using AppFunctions.
  September 28, 2026 9 min read
  - [#Intelligent Apps](https://developer.android.com/blog/topics/intelligent-apps.md.txt)
- ![](https://developer.android.com/static/blog/assets/AFD_ABL_101_Media3_1_11_is_out_Strapi_bebd1c9efc_Zpob7z.webp) [![View Toni Heidenreich's profile](https://developer.android.com/static/blog/assets/profile_picture_6cdbf09ec9_Z1i2yxW.webp)](https://developer.android.com/blog/authors/toni-heidenreich.md.txt) [How-tos](https://developer.android.com/blog/categories/how-tos.md.txt)

  ## [Media3 1.11 - What's new?](https://developer.android.com/blog/posts/media3-1-11-whats-new.md.txt)

  [Toni Heidenreich](https://developer.android.com/blog/authors/toni-heidenreich.md.txt)


  Media3 1.11 is out. Powering the vast majority of top Android media apps, this release brings new features, bug fixes, and improvements across playback, editing, and UI components.
  August 11, 2026 3 min read
  - [#Media3](https://developer.android.com/blog/topics/media3.md.txt)
  - [#Jetpack](https://developer.android.com/blog/topics/jetpack.md.txt)
  - [#ExoPlayer](https://developer.android.com/blog/topics/exo-player.md.txt)
  - +1 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)