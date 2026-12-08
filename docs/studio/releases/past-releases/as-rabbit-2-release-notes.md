---
title: Android Studio Rabbit 2 (October 2026)  |  Android Developers
url: https://developer.android.com/studio/releases/past-releases/as-rabbit-2-release-notes
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Develop](https://developer.android.com/develop)
* [IDE guides](https://developer.android.com/studio/releases/past-releases)

# Android Studio Rabbit 2 (October 2026) Stay organized with collections Save and categorize content based on your preferences.



The following are the release notes for Android Studio Rabbit 2.

## Patch releases

The following is a list of the patch releases in Android Studio Rabbit 2.

### Android Studio Rabbit 2 | 2026.2.2 Patch 3 and AGP 9.5.3 (November 2026)

This minor update includes a security fix for the bundled JetBrains Runtime
(JBR), as well as [these bug fixes](/studio/releases/fixed-bugs/studio/2026.2.2#android-studio-rabbit-2-%7C-2026.2.2-patch-3%22) and improvements to Android Studio
and the Android Gradle plugin.

### Android Studio Rabbit 2 | 2026.2.2 Patch 2 and AGP 9.5.2 (November 2026)

This minor update includes [these bug fixes](/studio/releases/fixed-bugs/studio/2026.2.2#android-studio-rabbit-2-%7C-2026.2.2-patch-2).

### Android Studio Rabbit 2 | 2026.2.2 Patch 1 and AGP 9.5.1 (November 2026)

This minor update includes [these bug fixes](/studio/releases/fixed-bugs/studio/2026.2.2#android-studio-rabbit-2-%7C-2026.2.2-patch-1).

## New features

The following are new features in Android Studio Rabbit 2.

### Bring Your Own Agent (BYOA): Integrate your preferred coding agents

Building on Android Studio's support for [custom AI
models](/studio/gemini/use-a-remote-model), Android Studio Rabbit 2
introduces Bring Your Own Agent (BYOA). Using BYOA, you can connect your
preferred AI coding agents—including Claude Agent, OpenAI Codex, and Google
Antigravity—directly into Android Studio using the open Agent Client Protocol
(ACP).

BYOA pairs your chosen agent with IDE-native intelligence, passing the full
project graph, build diagnostics, and emulator controls directly into your agent
for faster execution and lower token consumption. You can authenticate with your
personal or enterprise subscriptions, while Android Studio's built-in agent
remains available at no extra charge.

![Select an AI agent from the Agents menu in the Agent tool window.](/static/studio/gemini/images/byoa.png)

BYOA offers the following benefits:

* Support for any ACP-compliant agent.
* Direct IDE access to build diagnostics, Android SDK tools, terminal and shell
  execution, and emulator management.
* Flexible sign-in options supporting personal API keys and consumer
  subscriptions.

#### Get started

To get started with BYOA, follow these steps:

1. Update Android Studio to the latest stable release.
2. Connect your agents: In the agent window, select one of the default agents
   (Claude Agent, Codex, or Antigravity) and sign in or provide an API key.
   Additional agents can be found in the registry at **File** (**Android
   Studio** on macOS) **> Settings > Tools > AI > Agents**.

### Agentic fixes with LeakCanary

Starting in Rabbit 2, Android Studio directly integrates LeakCanary with the AI
agent to help you diagnose and resolve memory leaks without leaving the IDE.
This integration lets LeakCanary provide more meaningful narrative explanations
of the underlying causes of memory leaks and suggest specific code changes to
correct them. Try this feature out in the **LeakCanary** task in **Profiler**.

### Discover, install, and manage Android skills in Android Studio

In Android Studio Rabbit 2, it's easier to discover, install, and manage Android
[skills](/studio/gemini/skills) directly in the
IDE, giving you granular control over the specialized workflows and procedural
guidance available to the agent.

### Android XR emulators for XR, audio, and display glasses

The Android XR emulators for XR glasses, audio glasses, and display glasses are
now stable in Android Studio with new and updated features, so you can build,
iterate, and test Android XR experiences right from your workstation. All three
glasses device types now launch by default as embedded emulators inside the
**Running Devices** tool window.

The XR glasses emulator lets you test electrochromatic dimming and spatial input
features for optical see-through glasses, while the
updated display glasses emulator lets you customize the environment with your
own 360-degree panoramic photos, 2D still images, or a live video feed from a
connected camera so you can test real physical environments from anywhere. We've
also introduced hardware LED indicators for microphone and camera states, added
a project template in the New Project Wizard, and made improvements to the
Pairing Assistant to pair a virtual phone with virtual audio and display glasses
faster and more reliably.

[
](/static/studio/videos/releases/rabbit-2-xr-glasses-emulator.mp4)


Embedded XR glasses emulator running inside Android
Studio.


[
](/static/studio/videos/releases/rabbit-2-display-glasses-env.mp4)


Customizing the environment with a 360-degree photo and pairing
virtual glasses in Android Studio Rabbit 2.

#### Key capabilities

* **Embedded emulators for XR, audio, and display glasses**: Create and launch
  **XR Glasses**, **Display Glasses**, and **Audio Glasses** virtual devices
  from **Device Manager** directly inside the **Running Devices** tool window
  alongside your code and layout tools.
* **Environment dimming and hand and eye input simulation (XR glasses)**: Test
  optical see-through experiences for devices like the XREAL Aura using the
  **Environment Visibility** slider, which adjusts simulated electrochromatic
  lens dimming across five opacity levels (from `0%` transparent to `100%`
  maximum dimming) alongside passthrough mode. Switch between **Hand** tracking
  (simulating pinch and raycast pointer events), **Eye** tracking (simulating
  gaze focus and selection), and **Hardware** (connected mouse and keyboard)
  input modes in the emulator toolbar, with distinct cursors for hand and eye
  interactions.
* **Custom 360-degree photo and live camera environments (display glasses)**:
  Select **Environments > Custom Environment** in the display glasses emulator
  toolbar to upload standard equirectangular 360-degree panoramic photos (JPEG
  or PNG) or 2D still images—or select **Environments > Camera** to stream a
  live video feed from a connected webcam—to evaluate how Jetpack Compose
  Glimmer UI elements render across real-world lighting conditions. Hold
  **Shift** and drag with your mouse (or press the **Arrow keys**) to rotate
  your view inside 360-degree scenes.
* **Hardware LED indicators (audio and display glasses)**: Preview user-facing
  privacy and status LED behavior directly on the emulator frame when your app
  accesses the microphone or camera.
* **Streamlined Pairing Assistant and nested Device Manager view (audio and
  display glasses)**: Pair a virtual host phone with virtual audio or display
  glasses without signing in to a Google Account. **Device Manager** now
  displays paired phone and glasses virtual devices in a nested hierarchy,
  persists and reconciles pairing state across Android Studio restarts, and
  automatically prompts you to launch the Pairing Assistant if you start an
  unpaired glasses virtual device.
* **Display and audio glasses project template**: Jumpstart new intelligent
  eyewear apps from **File > New > New Project > XR** using the **Basic Display
  Glasses Activity** template, pre-configured with Jetpack Compose Glimmer and
  Jetpack Projected dependencies.

#### Get started

1. To create a new project for XR glasses, audio glasses, or display glasses,
   select **File > New > New Project**, choose **XR** under **Templates**, and
   select either **Basic Headset Activity** (for XR glasses and headsets) or
   **Basic Display Glasses Activity** (for display and audio glasses).
2. Open **Tools > Device Manager**, click **+** (**Create Virtual Device**), and
   select **XR** in the **Form Factor** section to create an **XR Glasses**,
   **Display Glasses**, or **Audio Glasses** virtual device using the latest
   system image.
3. For **Audio Glasses** or **Display Glasses**, also create a host **Phone**
   virtual device running the latest **API CANARY Preview** system image, then
   click **Pair Glasses** in **Device Manager** (or launch the glasses virtual
   device to open the Pairing Assistant automatically).
4. Launch your virtual device from **Device Manager** to open it in the
   **Running Devices** tool window, and use the emulator toolbar to customize
   environments, adjust **Environment Visibility** dimming, or switch between
   **Hand**, **Eye**, and **Hardware** input modes.

**Note:** While these emulators and templates are available in the stable channel
starting with Android Studio Rabbit 2 for a reliable day-to-day workflow, we
recommend also installing the [latest Canary build of Android
Studio](/studio/preview) and the latest preview system images to access the
newest experimental Android XR tools and APIs as they land.

For detailed setup and interaction instructions, see the following pages:

* [Create virtual devices for XR headsets and wired XR glasses](/develop/xr/jetpack-xr-sdk/run/create-avds/xr-headsets-glasses)
* [Use the Android XR Emulator for XR headsets and wired XR
  glasses](/develop/xr/jetpack-xr-sdk/run/emulator/xr-headsets-glasses)
* [Create virtual devices for audio and display glasses](/develop/xr/jetpack-xr-sdk/run/create-avds/glasses)
* [Use the emulators for audio and display glasses](/develop/xr/jetpack-xr-sdk/run/emulator/glasses)

### Resize Running Devices tool window by double-clicking empty space

You can eliminate unused space around your virtual or mirrored physical devices
in the **Running Devices** tool window. Double-click anywhere in the empty
background area outside the device screen (and frame, if visible) to
automatically resize the tool window or adjust split pane proportions to snugly
fit the device display.

* **Docked tool windows:** Adjusts the tool window's width (when docked to the
  left or right) or height (when docked to the top or bottom) to remove excess
  margin around the device.
* **Floating and windowed modes:** Resizes both width and height of the window
  to wrap tightly around the device display.
* **Split views:** Automatically adjusts internal splitters when viewing
  multiple displays or devices side by side.