---
title: https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today
url: https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Start building audio experiences for intelligent eyewear today

3 min read ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) 10 Dec 2026 3 Authors [Loryn Hairston,](https://developer.android.com/blog/authors/loryn-hairston.md.txt) [Amy Zeppenfeld,](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt) [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt) Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, [Gentle Monster and Warby Parker Intelligent Eyewear collections](https://blog.google/innovation-and-ai/technology/xr-ar/google-intelligent-eyewear-on-shelf/) are available for purchase. Built in collaboration with Samsung, these frames provide hands-free help from Google Gemini. At launch, intelligent eyewear works with Pixel and Samsung phones, as well as iPhones, with an iOS SDK in development to expand support in 2027.

Intelligent eyewear is engineered to be comfortably worn all day, and always ready to provide help when a user is on-the go or has their hands full. Audio experiences for intelligent eyewear let users tap into key app features hands-free, using voice prompts, subtle audio cues, and natural conversations so they stay present in the moment.

## **Extend your mobile app with Jetpack Projected and notifications**

Getting started with audio experiences for intelligent eyewear builds on patterns you already use. Through the [Jetpack Projected library](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt), your mobile app can drive experiences from a phone onto connected glasses, keeping your core app logic in one place while handling the connection and hardware setup. With an [updated permissions flow](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt), the library makes requesting and handling runtime permissions across a host phone and a projected device more straightforward. To accelerate your development, our XR [agent skills](https://github.com/android/skills/tree/v1.0.25/xr) give agentic coding assistants context on accessing and configuring device hardware like microphones and cameras when building projected experiences.

Existing phone notifications can also carry over when they fit the moment. Using familiar Android notification patterns, your notifications are bridged when they meet system criteria such as high or max importance channel assignments, a title, and respect for user preferences and Do Not Disturb settings.

## **Shape voice, cues, and on-device speech interactions**

Strong audio experiences for intelligent eyewear balance clear speech with lightweight cues so your app feels responsive rather than noisy. The [ML Kit Gen AI Text-to-Speech](https://developers.google.com/ml-kit/genai/text-to-speech/android) API delivers natural sounding speech and even works offline, helping spoken responses feel easy to follow while users stay hands-free. For an online conversational experience, such as chatbots or agentic interactions, the[Gemini Live API](https://developer.android.com/ai/gemini/live.md.txt) provides an optimized way to stream both input and output for a Gemini model using Firebase AI Logic.
![](https://developer.android.com/static/blog/assets/image2_08007b0548_14Qi9N.webp)

See our updated [sound design guidance](https://developer.android.com/design/ui/ai-glasses/guides/sound/overview.md.txt) and [earcon guidelines](https://developer.android.com/design/ui/ai-glasses/guides/sound/earcons.md.txt) to give fast, non-verbal cues for state changes, confirmations, or alerts. To allow users to speak back to your app, make sure to [request audio permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt), then use [speech recognition](https://developers.google.com/ml-kit/genai/speech-recognition/android) to capture spoken commands even offline. You can also [integrate physical input](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/physical-input.md.txt) on the glasses hardware using physical buttons and touchpad gestures. For richer experiences, on-device models like Gemini Nano 4, ML Kit, and MediaPipe allow for conversational experiences, natural language, and can process images from the glasses camera.

To see how these building blocks come together in practice, check out the Android Developer Summit session on building audio first experiences for intelligent eyewear with [Gemini Nano 4](https://developer.android.com/ai/gemini-nano.md.txt), which walks through combining [Jetpack Projected](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt), speech and agentic tooling, and audio interactions for intelligent eyewear.
[Video](https://www.youtube.com/watch?v=tW3mg0iyi_w)

## **Test audio workflows with the Android XR Emulator**

You can [test and debug](https://developer.android.com/develop/xr/jetpack-xr-sdk/run/augmented.md.txt) how your app behaves even without physical hardware by using the [Android XR Emulator](https://developer.android.com/develop/xr/jetpack-xr-sdk/run/emulator/glasses.md.txt). In [Android Studio](https://developer.android.com/develop/xr/jetpack-xr-sdk/get-studio.md.txt), set up virtual devices for the glasses and host phone, pair them, and run the app to validate voice and audio flows directly.
![](https://developer.android.com/static/blog/assets/Audio_Glasses_create_f5c61ed5e0_19PpQl.webp)

Once your app is running, use the emulator controls to test real world interactions like speaking hotwords and voice commands through your computer microphone or triggering touchpad gestures to see how your app responds. You can also test Gemini Live directly on the glasses virtual device after updating the Google app on the phone side and granting the needed permissions.

## **Explore the XR Museum Audio Tour Sample**

Check out the new [XR Museum Audio Tour](https://github.com/android/xr-samples/tree/main/augmented-experiences/xr-museum-audio-tour) sample on [GitHub](https://github.com/) to see an audio experience for intelligent eyewear shaped by [Android XR best practices](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/build.md.txt), turning your space into an interactive audio tour. Print the artwork, display it, tap the touchpad to identify a piece, then swipe to ask questions.
![](https://developer.android.com/static/blog/assets/image_9_19559c3e6a_z8r5g.webp)

The sample demonstrates building audio experiences end to end:

- Using the [Jetpack Projected](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt) library to add a [projected activity for glasses](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/first-activity.md.txt)
- [Streaming the glasses' camera](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/camera.md.txt#capture-stream) with CameraX in a projected context
- Processing [touchpad taps and swipes](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/physical-input.md.txt)
- [Requesting hardware permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt)

It also showcases plenty of on-device intelligence integrations so that after the initial download, the app runs completely offline. [Gemini Nano](https://developer.android.com/ai/gemini-nano.md.txt) via the [ML Kit GenAI Prompt API](https://developers.google.com/ml-kit/genai/prompt/android) answers questions about the artwork, while [ML Kit GenAI Speech Recognition](https://developers.google.com/ml-kit/genai/speech-recognition/android) transcribes spoken questions hands-free. For spoken replies, the [ML Kit GenAI Text-to-Speech API](https://developers.google.com/ml-kit/genai/text-to-speech/android) gives your museum guide its voice, with platform text to speech ready when needed. Artwork identification uses [ML Kit Barcode Scanning](https://developers.google.com/ml-kit/vision/barcode-scanning/android) for fast QR code reads on posters, [ML Kit Object Detection](https://developers.google.com/ml-kit/vision/object-detection/android) to spot and crop artwork from the camera frame, and the [MediaPipe Image Embedder](https://ai.google.dev/edge/mediapipe/solutions/vision/image_embedder) to match photos against collection images when there is no QR code.

**Take your next step with intelligent eyewear**

Intelligent eyewear is opening up a whole new way for people to experience helpful technology without looking at a screen, and your existing Android apps are already set up to be part of it. Dive into the [getting started guides](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/build.md.txt), [sound design resources](https://developer.android.com/design/ui/ai-glasses/guides/sound/overview.md.txt) and check out the new [XR Museum Audio Tour](https://github.com/android/xr-samples) sample to start experimenting with audio experiences for intelligent eyewear. Learn more about [intelligent eyewear](https://store.google.com/us/category/glasses) and check out the full collections from [Warby Parker](https://www.warbyparker.com/intelligent-eyewear?utm_source=GooglePartner&utm_medium=referral&utm_campaign=IE_LP_GoogleDeveloperBlog) and [Gentle Monster](https://www.gentlemonster.com/us/en/category/intelligent-eyewear/shop-all?utm_source=google&utm_medium=referral&utm_campaign=2026-ie&utm_content=blogdeveloper) today. There is so much room to build thoughtful, hands-free experiences that feel natural in everyday life, so jump in and see what you create.
- [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
Written by:

-

  ## [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt)

  ###### Product Marketing Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/loryn-hairston) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)
-

  ## [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/amy-zeppenfeld) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)
-

  ## [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)

  ###### Group Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/stevan-silva) ![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp) ![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Text_Strapi_2000x1000_2d4221d884_2cdxMf.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Updates to the Android XR SDK: Introducing Developer Preview 4](https://developer.android.com/blog/posts/updates-to-the-android-xr-sdk-introducing-developer-preview-4.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  We're excited to launch Developer Preview 4 of the Android XR SDK, continuing our focus on unifying cross-device development for headsets, wired XR glasses, and intelligent eyewear.
  May 19, 2026 5 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
  - [#Developer Preview](https://developer.android.com/blog/topics/developer-preview.md.txt)
  - [#Unity](https://developer.android.com/blog/topics/unity.md.txt)
  - [#Google I/O](https://developer.android.com/blog/topics/google-i-o.md.txt)
  - +3 ↩
- ![](https://developer.android.com/static/blog/assets/ABL_149_Strapi_A2_B_8fa837edce_1zewyL.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Build for an expanding lineup of Android XR devices with production-ready tools from Android Developer Summit](https://developer.android.com/blog/posts/build-android-xr-devices-tools.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From full immersion at home to glanceable experiences on the go, building on Android XR lets you meet users at any moment across the entire spectrum of spatial applications. At Android Developer Summit, we marked an exciting milestone with the launch of XREAL AURA.
  November 6, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/Android_XR_beta_release_Strapi_a23ed1d892_2wR9tl.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Greg Underwood's profile](https://developer.android.com/static/blog/assets/PXL_20260813_200301431_PORTRAIT_7a5276fd7a_Au7Pf.webp)](https://developer.android.com/blog/authors/greg-underwood.md.txt)[![View Yasmine Evjen's profile](https://developer.android.com/static/blog/assets/unnamed_3_41b10aa98e_ZXr0BV.webp)](https://developer.android.com/blog/authors/yasmine-evjen.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Jetpack XR SDK core libraries reach beta: The next milestone for Android XR](https://developer.android.com/blog/posts/jetpack-xr-sdk-core-libraries-reach-beta-the-next-milestone-for-android-xr.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Greg Underwood](https://developer.android.com/blog/authors/greg-underwood.md.txt), [Yasmine Evjen](https://developer.android.com/blog/authors/yasmine-evjen.md.txt)


  Since introducing the Android XR SDK, developers have transformed their ideas into innovative immersive experiences across headsets and wired XR glasses.
  August 18, 2026 2 min read
  - [#Jetpack XR SDK](https://developer.android.com/blog/topics/jetpack-xr-sdk.md.txt)
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/MM_Android_XR_Meta_a489e757ed_Z1JMs6H.webp) [![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's New in Android XR: Tooling, Engine Support, and Ecosystem Updates](https://developer.android.com/blog/posts/what-s-new-in-android-xr-tooling-engine-support-and-ecosystem-updates.md.txt)

  [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From augmented overlays to fully immersive environments, the Android XR ecosystem is expanding rapidly, with the Samsung Galaxy XR already available today.
  June 15, 2026 2 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Developer Preview 4](https://developer.android.com/blog/topics/developer-preview-4.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)