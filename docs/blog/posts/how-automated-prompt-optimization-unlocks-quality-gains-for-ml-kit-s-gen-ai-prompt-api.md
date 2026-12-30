---
title: https://developer.android.com/blog/posts/how-automated-prompt-optimization-unlocks-quality-gains-for-ml-kit-s-gen-ai-prompt-api
url: https://developer.android.com/blog/posts/how-automated-prompt-optimization-unlocks-quality-gains-for-ml-kit-s-gen-ai-prompt-api
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# How Automated Prompt Optimization Unlocks Quality Gains for ML Kit's GenAI Prompt API

3 min read ![](https://developer.android.com/static/blog/assets/Prompt_API_Banner_1_ff0c780828_Zxdllo.webp) 28 Jan 2026 4 Authors [Chetan Tekur,](https://developer.android.com/blog/authors/chetan-tekur.md.txt) [Chao Zhao,](https://developer.android.com/blog/authors/chao-zhao.md.txt) [Paul Zhou,](https://developer.android.com/blog/authors/paul-zhou.md.txt) [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt)

## **Automated Prompt Optimization (APO)**

To further help bring your ML Kit Prompt API use cases to production, we are excited to announce [Automated Prompt Optimization (APO) targeting On-Device models on Vertex AI](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/zero-shot-optimizer#optimizing_for_smaller_models). Automated Prompt Optimization is a tool that helps you automatically find the optimal prompt for your use cases.

The era of On-Device AI is no longer a promise---it is a production reality. With the release of **Gemini Nano v3** , we are placing unprecedented language understanding and multimodal capabilities directly into the palms of users. Through the Gemini Nano family of models, we have wide coverage of supported devices across the Android Ecosystem. But for developers building the next generation of intelligent apps, access to a powerful model is only step one. The real challenge lies in **customization**: How do you tailor a foundation model to expert-level performance for your specific use case without breaking the constraints of mobile hardware?

In the server-side world, the larger LLMs tend to be highly capable and require less domain adaptation. Even when needed, more advanced options such as LoRA (Low-Rank Adaptation) fine-tuning can be feasible options. However, the unique architecture of Android AICore prioritizes a **shared, memory-efficient system model**. This means that deploying custom LoRA adapters for every individual app comes with challenges on these shared system services.

But there is an alternate path that can be equally impactful. By leveraging **Automated Prompt Optimization (APO)** on Vertex AI, developers can achieve quality approaching fine-tuning, all while working seamlessly within the native Android execution environment. By focusing on superior system instruction, APO enables developers to tailor model behavior with greater robustness and scalability than traditional fine-tuning solutions.

**Note:** Gemini Nano V3 is a quality optimized version of the highly acclaimed [Gemma 3N](https://developers.googleblog.com/en/introducing-gemma-3n/) model. Any prompt optimizations that are made on the open source Gemma 3N model will apply to Gemini Nano V3 as well. On [supported devices](https://developers.google.com/ml-kit/genai#prompt-device), ML Kit GenAI APIs leverage the nano-v3 model to maximize the quality for Android Developers
![](https://developer.android.com/static/blog/assets/APO_block_diagram_a8538372af_Z2jAY1i.webp)

APO treats the prompt not as a static text, but as a programmable surface that can be optimized. It leverages server-side models (like Gemini Pro and Flash) to propose prompts, evaluate variations and find the optimal one for your specific task. This process employs three specific technical mechanisms to maximize performance:

1. **Automated Error Analysis:** APO analyzes error patterns from training data to Automatically identify specific weaknesses in the initial prompt.
2. **Semantic Instruction Distillation:** It analyzes massive training examples to distill the "true intent" of a task, creating instructions that more accurately reflect the real data distribution.
3. **Parallel Candidate Testing:** Instead of testing one idea at a time, APO generates and tests numerous prompt candidates in parallel to identify the global maximum for quality.

## Why APO Can Approach Fine Tuning Quality

It is a common misconception that fine-tuning always yields better quality than prompting. For modern foundation models like Gemini Nano v3, prompt engineering can be impactful by itself:

- **Preserving General capabilities:** Fine-tuning ( PEFT/LoRA) forces a model's weights to over-index on a specific distribution of data. This often leads to "catastrophic forgetting," where the model gets better at your specific syntax but worse at general logic and safety. APO leaves the weights untouched, preserving the capabilities of the base model.
- **Instruction Following \& Strategy Discovery:** Gemini Nano v3 has been rigorously trained to follow complex system instructions. APO exploits this by finding the *exact* instruction structure that unlocks the model's latent capabilities, often discovering strategies that might be hard for human engineers to find.

To validate this approach, we evaluated APO across diverse production workloads. Our validation has shown consistent **5-8% accuracy gains** across various use cases.Across multiple deployed on-device features, APO provided significant quality lifts.

|---|---|---|---|---|
| **Use Case** | **Task Type** | **Task Description** | **Metric** | **APO Improvement** |
| **Topic classification** | Text classification | Classify a news article into topics such as finance, sports, etc | Accuracy | **+5%** |
| **Intent classification** | Text classification | Classify a customer service query into intents | Accuracy | **+8.0%** |
| **Webpage translation** | Text translation | Translate a webpage from English to a local language | BLEU | **+8.57%** |

## A Seamless, End-to-End Developer Workflow

It is a common misconception that fine-tuning always yields better quality than prompting. For modern foundation models like Gemini Nano v3, prompt engineering can be impactful by itself:

- **Preserving General capabilities:** Fine-tuning ( PEFT/LoRA) forces a model's weights to over-index on a specific distribution of data. This often leads to "catastrophic forgetting," where the model gets better at your specific syntax but worse at general logic and safety. APO leaves the weights untouched, preserving the capabilities of the base model.
- **Instruction Following \& Strategy Discovery:** Gemini Nano v3 has been rigorously trained to follow complex system instructions. APO exploits this by finding the *exact* instruction structure that unlocks the model's latent capabilities, often discovering strategies that might be hard for human engineers to find.

To validate this approach, we evaluated APO across diverse production workloads. Our validation has shown consistent **5-8% accuracy gains** across various use cases.Across multiple deployed on-device features, APO provided significant quality lifts.

## Conclusion

The release of **Automated Prompt Optimization (APO)** marks a turning point for on-device generative AI. By bridging the gap between foundation models and expert-level performance, we are giving developers the tools to build more robust mobile applications. Whether you are just starting with **Zero-Shot Optimization** or scaling to production with **Data-Driven** refinement, the path to high-quality on-device intelligence is now clearer. Launch your on-device use cases to production today with ML Kit's Prompt API and Vertex AI's Automated Prompt Optimization.

Relevant links:

- [ML Kit Prompt API](https://developers.google.com/ml-kit/genai/prompt/android/get-started),
- [Vertex AI Prompt Optimizer documentation](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/prompt-optimizer)
- [Gemma 3N Announcement Blog](https://developers.googleblog.com/en/introducing-gemma-3n/)
Written by:

-

  ## [Chetan Tekur](https://developer.android.com/blog/authors/chetan-tekur.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/chetan-tekur) ![View Chetan Tekur's profile](https://developer.android.com/static/blog/assets/Chetan_Tekur_ef2e731d60_2rKjbD.webp) ![View Chetan Tekur's profile](https://developer.android.com/static/blog/assets/Chetan_Tekur_ef2e731d60_2rKjbD.webp)
-

  ## [Chao Zhao](https://developer.android.com/blog/authors/chao-zhao.md.txt)

  ###### Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/chao-zhao) ![View Chao Zhao's profile](https://developer.android.com/static/blog/assets/chao_zhao_f14947a7e2_dXNQz.webp) ![View Chao Zhao's profile](https://developer.android.com/static/blog/assets/chao_zhao_f14947a7e2_dXNQz.webp)
-

  ## [Paul Zhou](https://developer.android.com/blog/authors/paul-zhou.md.txt)

  ###### Senior Staff Software Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/paul-zhou) ![View Paul Zhou's profile](https://developer.android.com/static/blog/assets/Paul_Zhou_821eb8ffb9_ZXwhWC.webp) ![View Paul Zhou's profile](https://developer.android.com/static/blog/assets/Paul_Zhou_821eb8ffb9_ZXwhWC.webp)
-

  ## [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/caren-chang) ![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp) ![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/announcing_gemma4_aicore_ce479292b9_Z2rWEol.webp) [![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)](https://developer.android.com/blog/authors/caren-chang.md.txt)[![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Announcing Gemma 4 in the AICore Developer Preview](https://developer.android.com/blog/posts/announcing-gemma-4-in-the-ai-core-developer-preview.md.txt)

  [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt), [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt)


  At Google, we're committed to bringing the most capable AI models directly to the Android devices in your pocket. Today, we're thrilled to announce the release of our latest state-of-the-art open model: Gemma 4.
  April 2, 2026 3 min read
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
- ![](https://developer.android.com/static/blog/assets/Timed_Garbage_strapi_83efb00db9_19jIPH.webp) [![View Richard Uhler's profile](https://developer.android.com/static/blog/assets/Code_Generated_Image_ca4815efd8_1BGS8B.webp)](https://developer.android.com/blog/authors/richard-uhler.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [How it works: time-based garbage collection triggering](https://developer.android.com/blog/posts/time-based-garbage-collection-triggering.md.txt)

  [Richard Uhler](https://developer.android.com/blog/authors/richard-uhler.md.txt)


  Android is fundamentally changing the way garbage collection is triggered in apps managed by the Android Runtime (ART).
  December 17, 2026 19 min read
  - [#Performance](https://developer.android.com/blog/topics/performance.md.txt)
  - [#Memory](https://developer.android.com/blog/topics/memory.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)