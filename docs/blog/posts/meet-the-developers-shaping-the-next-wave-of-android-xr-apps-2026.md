---
title: https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026
url: https://developer.android.com/blog/posts/meet-the-developers-shaping-the-next-wave-of-android-xr-apps-2026
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Community](https://developer.android.com/blog/categories/community.md.txt)

# Meet the developers shaping the next wave of Android XR apps

3 min read ![](https://developer.android.com/static/blog/assets/1216_ABL_187_Aura_feature_drop_moment_x_Catalyst_Program_03_b07bcbc389_Z2vv8DY.webp) 17 Dec 2026 [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Bryan Dellorusso's profile](https://developer.android.com/static/blog/assets/bryan_9de7407503_d30Ca.webp)](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt) [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt) \& [Bryan Dellorusso](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt) Earlier this year, we launched the[Android XR Developer Catalyst Program](https://developer.android.com/blog/posts/build-for-the-future-with-the-android-xr-developer-catalyst-program-apply-now.md.txt) to help developers build new experiences across [wired XR glasses](https://developer.android.com/blog/posts/build-android-xr-devices-tools.md.txt) and [intelligent eyewear](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt). Since then, developers across the ecosystem have been turning early concepts into exciting experiences. Google Play now features more than 200 differentiated Made for XR apps and games for immersive experiences, and several Catalyst Program teams are building off this momentum as they bring new ideas to the platform.
![](https://developer.android.com/static/blog/assets/image5_000471f9d8_ZNxGNt.webp)

Google Play helps your work stand out across form factors as you build for Android XR. Apps built with dedicated XR capabilities for XR headsets and wired XR glasses will receive the Made for XR badge, helping users find your app across the Google Play homepage, curated collections, and search. Inside the multi-panel spatial Play Store, users can view spatial previews and screenshots alongside ratings and reviews, or use the floating navigation orbiters to switch back to Home Space while they browse. Make sure your AndroidManifest.xml properly declares your XR target features so Google Play automatically detects and applies the badge as you build.

Here is a closer look at how a few teams from the latest Catalyst Program cohort are approaching different form factors in practice, from immersive experiences for wired XR glasses to augmented experiences for intelligent eyewear.

### Ling Lang by Acrylic Code Inc.

![](https://developer.android.com/static/blog/assets/Screenshot_2026_12_16_3_13_52_PM_5f313ff3d3_ZDJuI6.webp)

Acrylic Code Inc. built [Ling Lang](https://play.google.com/store/apps/details?id=com.acryliccode.linglang&pcampaignid=web_share) as an Android XR language-learning app for wired XR glasses where a Gemini-powered teacher creates a custom learning plan from an assessment across more than 80 languages and surfaces vocabulary from objects in the user's view. What stood out for the team on Android XR was how stable the inside-out tracking proved to be alongside true 3D depth, keeping object-based prompts steady as learners look around.

### Fields by Ryan Nolan Audio

[Fields](https://play.google.com/store/apps/details?id=com.ryannolanaudio.fields) is a spatial listening experience from Ryan Nolan Audio, that turns ambient audio and living soundscapes into a natural part of everyday surroundings on intelligent eyewear.

"*Building Fields for Android XR has shifted my thinking from designing an app people actively interact with to creating a living sound experience that exists alongside them. What's surprised me most is how powerful the experience can feel when the interface becomes almost invisible and sound takes center stage.*" Ryan Nolan

### Prompt Driven Studio by Prompt Driven Inc.

Prompt Driven Inc. built [Prompt Driven Studio](https://play.google.com/store/apps/details?id=com.gvs.wirecast&pcampaignid=web_share) so creators can shape 3D scenes with voice and hand gestures and move around the space on wired XR glasses to record camera paths for agentic video workflows.

"*The exciting opportunity is making camera direction feel physical: a creator can explore a generated scene and capture a shot by moving around it. Combining voice, hand gestures, and a reviewable draft connects the experience from the initial idea to the selected take.*" Prompt Driven Inc.

### DeepSight by DeepSight Réalité Augmentée

![](https://developer.android.com/static/blog/assets/1_images_optimized_9da1f27f27_23NDXS.webp)

DeepSight Realite Augmentee built DeepSight to bring visual and voice-guided work instructions, troubleshooting, and knowledge capture to frontline manufacturing workers on wired XR glasses through voice and visual cues. The team pointed to the combination of display quality and performance on Android XR, along with OpenXR support that made bringing existing XR workflows onto the platform much smoother.

### Breathe by Reflexion \| Flo2Plus

![](https://developer.android.com/static/blog/assets/02_breathe_two_screens_Matt_Campagna_88d59e6bfe_Z11biNC.webp)

Reflexion \| Flo2Plus created Breathe as a 20-day breathwork program for display glasses, combining Lumi pacing arcs and onboard sensors so the experience adapts to breathing in real time. Using the [Jetpack Projected library](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt) from the [Jetpack XR SDK](https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk.md.txt), the team got the entire 20-day program running in about five weeks by keeping heavy rendering on the phone and designing around light on the glasses, where the phone and glasses take turns guiding attention.

### Meet the Android XR Developer Catalyst Program cohort

Alongside the teams featured above, developers around the world are shipping new experiences through the Catalyst Program, with more of the cohort represented below.

**Gaming and Entertainment** *Landing Party* (Monsarrat), *Crystal Frenzy Worlds Awakened* (Onyx Leaf Media), , *Hangar Valley* (Woodst B.V.), *Bloomshine Garden* (FLARB LLC), *Jutsu* (UniGameStudio), *Spatial Slash!* (TechFirst Leaders), *SpotyQuest* (KareyDevLabs), *From The Main Square* (Pedro Harres), *Blue Frog Immersive* (Blue Frog Studios), *Soapbox* (Soapbox), and *SlipStage* (Phantom Animation).

**Productivity, Developer Tools, and Everyday Utility** *VoxHerd* (White Elk LLC), *LensCode* (Compiler Crafts), *Filearium* (Filearium LLC), *Shamble* (Shamblewise Ltd), *Spatial Tasks* and *Plant Care XR* (Overlay), *HuntLink XR* (Nivatus Holding AB), *Framed* (Fast Robo LLC), *CyberMaskCam* (Tomokazu Masudo), *Memory Archive XR* (HAYE \& CO), *Pricey* (Virtual Monkey), *GPS Shops* (GPSShops.com), *Placy* (around), *Spatial4 Product Discovery* (Spatial4), and *Dacia AR* (Scale-1 Portal).

**Education, Culture, and Exploration** *RouteWalkAR* (Tsune Studio), S*tar Map* (Family Business), *Space Weather Explorer* (Dauntless Studios), *Virtual Asukakyo XR* (Asukalab inc.), *Local Lens AR × Den-noh Coil* (STYLY Inc.), *CityGuideXR* (Glupson Labs), *NIN SPOT* (NIN.Earth), *Glossa* and *Pool Assist* (Ohi Studio), and *GuitarAr* (nbyte Studio).

**Health, Wellness, and Enterprise** *Luna Daily* (Big Team INC), *Grow* (No Ghost), *PhysioXR* (PhysioTech), *Corona Lucis* (Flutter VR Design), *HaloField* (33Labs), *HoloMedicine® Robotics* (apoQlar GmbH), *Sphere XR* (Sphere), and *Nirmita* (Nirmita Ltd).

### Ready to bring your app to Android XR

Whether you are building immersive experiences for headsets and wired XR glasses or crafting augmented experiences for intelligent eyewear, you can start building for Android XR today with the Jetpack XR SDK, Unity, Unreal Engine, or Godot.

Explore the [developer documentation](https://developer.android.com/develop/xr) and [app quality guidelines](https://developer.android.com/docs/quality-guidelines/android-xr.md.txt) as you shape your build, and join this growing wave of developers pushing what is possible on Android XR.
- [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
Written by:

-

  ## [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt)

  ###### Product Marketing Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/loryn-hairston) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)
-

  ## [Bryan Dellorusso](https://developer.android.com/blog/authors/bryan-dellorusso.md.txt)

  ###### Strategic Partner Development Principal Lead

  [read_more
  View profile](https://developer.android.com/blog/authors/bryan-dellorusso) ![View Bryan Dellorusso's profile](https://developer.android.com/static/blog/assets/bryan_9de7407503_d30Ca.webp) ![View Bryan Dellorusso's profile](https://developer.android.com/static/blog/assets/bryan_9de7407503_d30Ca.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_155_Strapi_1_f48145e2db_Z2jyq4w.webp) [![View Florina Muntenescu's profile](https://developer.android.com/static/blog/assets/unnamed_27_1d76df3c3b_2gwEzo.webp)](https://developer.android.com/blog/authors/florina-muntenescu.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Developing for Today: 50+ New Developer Sessions on Building Apps Today](https://developer.android.com/blog/posts/building-apps-developer-sessions.md.txt)

  [Florina Muntenescu](https://developer.android.com/blog/authors/florina-muntenescu.md.txt)


  Over 900 attendees joined our event spaces for a keynote about our outlook on the future, demo sessions, dozens of workshops, a hackathon, and for community discussions focused on ideas and feedback on Android platform.
  November 2, 2026 1 min read
  - [#Android](https://developer.android.com/blog/topics/android.md.txt)
- ![](https://developer.android.com/static/blog/assets/Inside_Android_Skills_Built_for_deprecation_Strapi_V01_8f34b79673_Z25NBy7.webp) [![View Jose Alcérreca's profile](https://developer.android.com/static/blog/assets/jose_21a476d0ec_Z19ypoX.webp)](https://developer.android.com/blog/authors/jose-alcerreca.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Inside Android Skills - Built for deprecation](https://developer.android.com/blog/posts/inside-android-skills-built-for-deprecation.md.txt)

  [Jose Alcérreca](https://developer.android.com/blog/authors/jose-alcerreca.md.txt)


  We released the official Android Skills in April. This blog post covers the feedback we received and explains the philosophy and methodology behind the project.
  August 6, 2026 4 min read
  - [#AI-assisted coding](https://developer.android.com/blog/topics/ai-assisted-coding.md.txt)
  - [#Android Skills](https://developer.android.com/blog/topics/android-skills.md.txt)
- ![](https://developer.android.com/static/blog/assets/IG_Fund26_Strapi_Header_716b75cbab_RbcqR.webp) [![View Steph Pio's profile](https://developer.android.com/static/blog/assets/security_pass_photo_b9ab37d5bf_Z18YGsT.webp)](https://developer.android.com/blog/authors/steph-pio.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Google Play launches the first Indie Games Fund in Africa](https://developer.android.com/blog/posts/google-play-launches-the-first-indie-games-fund-in-africa.md.txt)

  [Steph Pio](https://developer.android.com/blog/authors/steph-pio.md.txt)


  Google Play is launching the first Indie Games Fund in Africa, investing $1 million to empower 10 indie game studios across Sub-Saharan Africa.
  July 6, 2026 1 min read
  - [#Google Play](https://developer.android.com/blog/topics/google-play.md.txt)
- ![](https://developer.android.com/static/blog/assets/Meet_The_Class_2_bb4f1ec5bd_1p33OW.webp) [![View Robbie McLachlan's profile](https://developer.android.com/static/blog/assets/Robbie_280bd4586c_Z1oApYQ.webp)](https://developer.android.com/blog/authors/robbie-mclachlan.md.txt) [Community](https://developer.android.com/blog/categories/community.md.txt)

  ## [Meet the class of 2026 for the Google Play Apps Accelerator](https://developer.android.com/blog/posts/meet-the-class-of-2026-for-the-google-play-apps-accelerator.md.txt)

  [Robbie McLachlan](https://developer.android.com/blog/authors/robbie-mclachlan.md.txt)


  The wait is over! We are incredibly excited to share the Google Play Apps Accelerator class of 2026.
  March 25, 2026 1 min read
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)