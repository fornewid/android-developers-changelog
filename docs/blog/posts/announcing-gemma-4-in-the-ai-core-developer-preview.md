---
title: https://developer.android.com/blog/posts/announcing-gemma-4-in-the-ai-core-developer-preview
url: https://developer.android.com/blog/posts/announcing-gemma-4-in-the-ai-core-developer-preview
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Announcing Gemma 4 in the AICore Developer Preview

3 min read ![](https://developer.android.com/static/blog/assets/announcing_gemma4_aicore_ce479292b9_Z2rWEol.webp) 02 Apr 2026 [![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)](https://developer.android.com/blog/authors/caren-chang.md.txt)[![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt) \& [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt) At Google, we're committed to bringing the most capable AI models directly to the Android devices in your pocket. Today, we're thrilled to announce the release of our latest state-of-the-art open model: [**Gemma 4**](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/).

These models are the foundation for the next generation of Gemini Nano, so code you write today for Gemma 4 will automatically work on Gemini Nano 4-enabled devices that will be available later this year. With Gemini Nano 4, you'll benefit from our additional performance optimizations so you can ship to production across the Android ecosystem with the most efficient on-device inference.

You can get early access to this model today through the [AICore Developer Preview](https://developers.google.com/ml-kit/genai/aicore-dev-preview).
![](https://developer.android.com/static/blog/assets/large_Inline_imagery_207c4ae833_Z15D3I5.webp)

*Select the Gemini Nano 4 Fast model in the Developer Preview UI to see its blazing fast inference speed in action before you write any code*

Because Gemma 4 natively supports over 140 languages, you can expect improved localized, multilingual experiences for your global audience. Furthermore, Gemma 4 offers industry-leading performance with multimodal understanding, allowing your apps to understand and process text, images, and audio. To give you the best balance of performance and efficiency, Gemma 4 on Android comes in two sizes:

- **E4B:** Designed for higher reasoning power and complex tasks.
- **E2B:** Optimized for maximum speed (3x faster than the E4B model!) and lower latency.

The new model is up to 4x faster than previous versions and uses up to 60% less battery. Starting today, you can experiment with improved capabilities including:

- **Reasoning:** Chain-of-thought commands and conditional statements can now be expected to return higher quality results. For example: *"Determine if the following comment for a discussion thread passes the community guidelines. The comment does not pass the community guideline if it contains one or more of these reason_for_flag: profanity, derogatory language, hate speech". If the review passes the community guidelines, return {true}. Otherwise, return {false, reason_for_flag}."*
- **Math:** With better math skills, the model can now more accurately answer questions. For example: *"If I get 26 paychecks per year, how much should I contribute each paycheck to reach my savings goal of $10,000 over the course of a year?"*
- **Time understanding:** The model is now more capable when reasoning about time, making it more accurate for use cases that involve calendars, reminders, and alarms. For example: *"The event is at 6PM on August 18th, and a reminder should be sent out 10 hours before the event. Return the time and date the reminder should be sent."*
- **Image understanding:** Use cases that involve OCR (Optical Character Recognition) - such as chart understanding, visual data extraction, and handwriting recognition - will now return more accurate results.

Join the [Developer Preview](https://developers.google.com/ml-kit/genai/aicore-dev-preview) today to download these models in preview models and start building next-generation features right away.
[Video](https://www.youtube.com/watch?v=iB5POKmXfWY)

#### Start testing the model

You can try out the model without code by following the [Developer Preview guide](https://developers.google.com/ml-kit/genai/aicore-dev-preview). If you want to jump straight into integrating these models with your existing workflow, we've made that seamless. Head over to [Android Studio](https://developer.android.com/studio/gemini/use-a-local-model.md.txt) to refine your prompt and build with the familiar ML Kit Prompt API. We've introduced a new ability to specify a model, allowing you to target the E2B (fast) or E4B (full) variants for testing.

```kotlin
// Define the configuration with a specific track and preference
val previewFullConfig = generationConfig {
    modelConfig = ModelConfig {
        releaseTrack = ModelReleaseTrack.PREVIEW
        preference = ModelPreference.FULL
    }
}

// Initialize the GenerativeModel with the configuration
val previewModel = GenerativeModel.getClient(previewFullConfig)

// Verify that the specific preview model is available
val previewModelStatus = previewModel.checkStatus()
if (previewModelStatus == FeatureStatus.AVAILABLE) {
    // Proceed with inference
    val response = previewModel.generateContent("If I get 26 paychecks per year, how much I should contribute each paycheck to reach my savings goal of $10k over the course of a year? Return only the amount.")

} else {
    // Handle the case where the preview model is not available
    // (e.g., print out log statements)
}
```

#### **What to expect during the Developer Preview**

The goal of this Developer Preview is to give you a head start on **refining prompt accuracy** and **exploring new use cases** for your specific apps.

We will be making several updates throughout the preview period including support for tool calling, structured output, system prompts, and thinking mode in Prompt API, making it easier to take full advantage of the new capabilities in Gemma 4 as well as significant performance optimisations.

The preview models are available for testing on AICore-enabled devices. These models will run on the latest generation of specialist AI accelerators from Google, MediaTek, and Qualcomm Technologies. On other devices, the models will initially run on a CPU implementation that is not representative of final production performance. If your device is not AICore-enabled, you can also test these models via the [AI Edge Gallery](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery) app. We'll provide support for more devices in the future.

#### **How to get started**

Ready to see what Gemma 4 can do for your users?

1. **Opt-in:** Sign up for the[AICore Developer Preview](https://developers.google.com/ml-kit/genai/aicore-dev-preview).
2. **Download:** Once opted in, you can trigger the download of the latest Gemma 4 models directly to your supported test device.
3. **Build:** Update your ML Kit implementation to target the new models and start building in Android Studio.
Written by:

-

  ## [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/caren-chang) ![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp) ![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)
-

  ## [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/david-chou) ![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp) ![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/ABL_172_ML_Kit_Decision_API_b0f8041067_2hNSIt.webp) [![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API](https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api.md.txt)

  [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt)


  Today, we're launching the ML Kit Decisions API (Alpha). Built on Gemini Nano 4 (built on Gemma 4) and Android AICore.
  December 8, 2026 7 min read
  - [#ML Kit](https://developer.android.com/blog/topics/ml-kit.md.txt)
- ![](https://developer.android.com/static/blog/assets/Prompt_API_Banner_1_ff0c780828_Zxdllo.webp) 4 Authors [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How Automated Prompt Optimization Unlocks Quality Gains for ML Kit's GenAI Prompt API](https://developer.android.com/blog/posts/how-automated-prompt-optimization-unlocks-quality-gains-for-ml-kit-s-gen-ai-prompt-api.md.txt)

  [Chetan Tekur](https://developer.android.com/blog/authors/chetan-tekur.md.txt), [Chao Zhao](https://developer.android.com/blog/authors/chao-zhao.md.txt), [Paul Zhou](https://developer.android.com/blog/authors/paul-zhou.md.txt), [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt)


  To further help bring your ML Kit Prompt API use cases to production, we are excited to announce Automated Prompt Optimization (APO) targeting On-Device models on Vertex AI. Automated Prompt Optimization is a tool that helps you automatically find the optimal prompt for your use cases.
  January 28, 2026 3 min read
- ![](https://developer.android.com/static/blog/assets/kakao_8769e675f9_Pq2bf.webp) [![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)](https://developer.android.com/blog/authors/caren-chang.md.txt)[![View Chengji Yan's profile](https://developer.android.com/static/blog/assets/Chengji_Yan_575ccacca8_1LkRjE.webp)](https://developer.android.com/blog/authors/chengji-yan.md.txt)[![View Prateek Batra's profile](https://developer.android.com/static/blog/assets/default-avatar.DvQ_6oi6_Z1SMg9h.svg)](https://developer.android.com/blog/authors/penny-li.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [ML Kit's Prompt API: Unlock Custom On-Device Gemini Nano Experiences](https://developer.android.com/blog/posts/ml-kit-s-prompt-api-unlock-custom-on-device-gemini-nano-experiences.md.txt)

  [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt), [Chengji Yan](https://developer.android.com/blog/authors/chengji-yan.md.txt), [Penny Li](https://developer.android.com/blog/authors/penny-li.md.txt)


  AI is making it easier to create personalized app experiences that transform content into the right format for users. We previously enabled developers to integrate with Gemini Nano through ML Kit GenAI APIs tailored for specific use cases like summarization and image description.
  October 30, 2025 2 min read
- ![](https://developer.android.com/static/blog/assets/Strapi_12_28_26_1_c4a6059682_QHttS.webp) [![View Bram Bonné's profile](https://developer.android.com/static/blog/assets/unnamed_36_9de586e13b_Z2f8V4J.webp)](https://developer.android.com/blog/authors/bram-bonne.md.txt)[![View Sebastian Poreba's profile](https://developer.android.com/static/blog/assets/IMG_20260405_130722_dccd84bda6_Z2drvae.webp)](https://developer.android.com/blog/authors/sebastian-poreba.md.txt)[![View Shuaibo Huang's profile](https://developer.android.com/static/blog/assets/unnamed_38_f089ad0c15_2gy4WN.webp)](https://developer.android.com/blog/authors/shuaibo-huang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Securing Android's network connections for the quantum era](https://developer.android.com/blog/posts/securing-androids-network-connections-for-the-quantum-era.md.txt)

  [Bram Bonné](https://developer.android.com/blog/authors/bram-bonne.md.txt), [Sebastian Poreba](https://developer.android.com/blog/authors/sebastian-poreba.md.txt), [Shuaibo Huang](https://developer.android.com/blog/authors/shuaibo-huang.md.txt)


  We are upgrading Android's network stack to be quantum-resistant to help protect users against future quantum computing threats.
  December 29, 2026 3 min read
  - [#Android Security](https://developer.android.com/blog/topics/android-security.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)