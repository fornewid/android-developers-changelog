---
title: https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api
url: https://developer.android.com/blog/posts/fast-calibrated-on-device-decisions-ml-kit-decisions-api
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Fast, trusted calibrated on-device decisions with the new ML Kit Decisions API

7 min read ![](https://developer.android.com/static/blog/assets/ABL_172_ML_Kit_Decision_API_b0f8041067_2hNSIt.webp) 08 Dec 2026 [![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt) Product Manager, Android Intelligence (AICore \& ML Kit) Your app shouldn't wait for a language model to write a sentence when it only needs a boolean, a category, or a 1-to-5 score.

Today, we're launching the [**ML Kit Decisions API**](https://developers.google.com/ml-kit/genai/decision/android) (Alpha). Built on **Gemini Nano 4** (built on **Gemma 4** ) and [**Android AICore**](https://developer.android.com/ai/gemini-nano.md.txt), it:

1. scores text and images in one pass without decode
2. runs under several hundred ms on most devices with Gemini Nano 4
3. doesn't bundle model weights to your app

Here are three patterns you can try today:

- **Gate cloud spend:** Check whether a message needs a cloud LLM or heavy generation call before paying the latency and token bill.
- **Validate live cameras:** Grade receipt legibility, ID framing, or checking photos on-device.
- **Route local intents:** Pick the right in-app screen, tool, or category offline, and escalate to the cloud only when confidence is low.

### Three typed primitives with calibrated probabilities

Decisions API brings the same three decision primitives from the [cloud Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/) into an idiomatic Kotlin DSL. Every result returns **calibrated probabilities (** `0.0`**to** `1.0`**)** for each candidate alongside a **decisiveness** `confidence`**score (** `0.0`**for an even tie to** `1.0`**when one answer holds all probability)**:

- Yes/no: Does this message need a reply today?
- Pick one: Which expense category is this?
- Rate it: How readable is this photo?

You can adjust precision and recall by adjusting the threshold used with the prompt e. g. (setting threshold = 0.85 requires 85% probability before returning true). Sort queues with ScoreResult.score, and check confidence to escalate ambiguous inputs to the user or the cloud Gemini API all in one go.

### How it works in Kotlin

Start with a quick single-question call when you only need one check:

```kotlin
// build.gradle.kts (minSdk 26+)
// implementation("com.google.mlkit:genai-decision:1.0.0-alpha1")

val decisionMaker = DecisionMaking.getClient()
val urgent = decisionMaker.decide(
    state = messageText,
    question = BooleanQuestion(
        id = "is_urgent",
        question = "Does this message need a reply today?",
        threshold = 0.85f,
    ),
)
if (urgent.value) showPriorityBadge()
```

For multimodal input or multiple questions, bundle them into `decisionRequest`. Decisions API only has to look at the photo and can answer all three questions at once.

```kotlin
// See DecisionActivity.kt in the quickstart sample for full imports.

// Reuse this client across calls and release it in onDestroy() / onCleared() with decisionMaker.close().
val decisionMaker: DecisionMaker = DecisionMaking.getClient()

suspend fun verifyCapturedReceipt(receiptBitmap: Bitmap, userNote: String) {
    try {
        when (decisionMaker.checkStatus()) {
            FeatureStatus.UNAVAILABLE -> return fallbackToCloud(receiptBitmap, userNote)
            FeatureStatus.DOWNLOADABLE, FeatureStatus.DOWNLOADING ->
                decisionMaker.download().collect()
            FeatureStatus.AVAILABLE -> Unit
        }
        // Optional: call once during camera or screen setup to preload the model before the first decide().
        decisionMaker.warmup()

        val parts = buildList {
            add(ImagePart(receiptBitmap))
            if (userNote.isNotEmpty()) add(TextPart(userNote))
        }
        val request = decisionRequest(Content(parts)) {
            booleanQuestion(
                id = "is_valid_receipt",
                question = "Does this image show a readable purchase receipt?",
                trueDescription = "Merchant, date, or line items from a receipt are visible",
                falseDescription = "Blurry photo, blank frame, or not a receipt",
                threshold = 0.8f,
            )
            scoreQuestion(
                id = "capture_clarity",
                question = "How legible is the text on this receipt?",
            ) {
                level("Unreadable: blurred, cut off, or too dark to parse")
                level("Partial: some amounts visible, key fields unclear")
                level("Crisp: merchant, date, and total are sharp")
            }
            choiceQuestion(
                id = "expense_category",
                question = "Which expense category best matches this receipt?",
            ) {
                option("meals", "Restaurants, coffee shops, or groceries")
                option("travel", "Flights, transit, hotels, or mileage")
                option("supplies", "Office gear, hardware, or software")
                option("other", "None of the above or unclear")
            }
        }

        val response = decisionMaker.decide(request)
        val isReceipt = response.booleanResult("is_valid_receipt")?.value == true
        val clarity = response.scoreResult("capture_clarity")
        val category = response.choiceResult("expense_category")

        if (!isReceipt || (clarity != null && clarity.confidence >= 0.4f && clarity.score < 1.2f)) {
            promptRetakePhoto()
        } else if (category != null && category.confidence >= 0.5f && category.selectedLabel != "other") {
            prefillExpense(category.selectedLabel)
        } else {
            escalateToCloudGemini(receiptBitmap, userNote)
        }
    } catch (e: GenAiException) {
        fallbackToCloud(receiptBitmap, userNote)
    }
}
```

### See it in action in Google AI Edge Gallery

To see how single-pass scoring behaves on a real device, try the new **Decision Lab** experience in [Google AI Edge Gallery](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery) on Android. Both demos below run locally using the ML Kit Decisions API powered by Gemini Nano via Android AICore.

#### **Live camera compliance and auto-capture with Photo Check**

Checking whether a user's photo meets strict visual requirements, such as a passport portrait, badge headshot, or expense receipt, typically requires training bespoke classifiers or uploading personal photos to a server. **Photo Check** applies the same multi-question camera pattern shown above to evaluate a full checklist locally in a single forward pass.

**Evaluating multi-rule portrait compliance and auto-capturing live frames in Photo Check.**
Checking multi-rule portrait compliance and auto-snapping live frames.

- **Single-pass checklist with Auto-capture:** Scores six portrait rules (head framing, eyes open, frontal pose, no glasses, uncovered face, and distance) on live camera frames and triggers Auto-capture once every requirement passes, keeping personal photos on the device.
- **Custom natural-language rules and live stability guards:** Add your own Yes/No, Choice, or 1-to-5 Score checks in natural language, paired with lightweight blur and motion guards so camera shake never triggers a premature capture.

#### **Real-time interactive control with AI Dino Run**

Interactive games and live UI control loops operate on tight millisecond budgets where token-by-token generation reacts too slowly. In **AI Dino Run** , the Decisions API evaluates text game state or live visual frames asynchronously to score four actions (**Jump** , **Duck** , **Sprint** , and **Wait**) in a single forward pass without blocking the UI thread.

**Scoring live Jump, Duck, Sprint, and Wait decisions in AI Dino Run.**
Evaluating real-time jump, duck, sprint, and wait decisions in AI Dino Run.

- **Interactive sandbox and head-to-head racing:** Drop cacti, clusters, or low-flying drones onto the track to test the model's reactions, or switch to **You vs AI** mode to race it live.
- **Text, Vision, and live schema inspection:** Toggle between text state and 768 x 192 vision frames to watch calibrated action probabilities update in real time, and tap **JSON** to inspect the structured request and probability breakdown.

### Built for interactive latency and battery budgets

Decoding is the slow, battery-hungry part of running a model on a phone. The Decisions API skips it. On reference devices running Gemini Nano 4 (built on Gemma 4), warm single-question text decisions complete in **under several hundred ms on most devices** , leading to a **3.8x to 5.5x speedup** and **50% energy usage reduction**compared to decoding equivalent text responses.

In practice, this makes the Decisions API a fast local router and filter. Use it for bounded yes/no gates, routing, and calibrated scoring; save [Prompt API](https://developers.google.com/ml-kit/genai/prompt/android/get-started) for open-ended generation or extraction, and [Agentic Workflows](https://developers.google.com/ml-kit/genai/agent/android/get-started) for multi-turn tool loops. When confidence is low, or when a task needs video or PDFs, your app can escalate to the cloud[Gemini Decisions API](https://aistudio.google.com/docs/decisions-api).

### Runtime constraints and fallback

- **Foreground only (for now)**: Decisions API runs while your app is in the foreground.
- **Handle availability:** This first alpha release initially covers text and image inputs on all devices that support Gemini Nano 4. Check[device support](https://developers.google.com/ml-kit/genai#device-support) and fall back to rules or the cloud Gemini Decisions API on unsupported devices.
- **Catch exceptions** : Handle and gracefully recover from errors `NOT_AVAILABLE`, `BUSY`, `REQUEST_TOO_LARGE`, and `NOT_SUPPORTED`.
- **Pre-scale camera frames**: The SDK automatically downsizes images so the shorter edge is at most 768 px.

### Try now and build your first gate

1. **Try Decision Lab on Android:** Install [Google AI Edge Gallery](https://play.google.com/store/apps/details?id=com.google.ai.edge.gallery) on a supported Gemini Nano 4 device, open **Decision Lab** , and select **Gemma 4 E2B (Gemini Nano via AICore)** to test *Photo Check* and *AI Dino Run* with zero code. For a deeper look at how Decision Lab was built, read the [AI Edge blog post](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/).
2. **Ship a check:** Follow the[ML Kit Decisions API guide](https://developers.google.com/ml-kit/genai/decision/android) and run DecisionActivity.kt in the[ML Kit GenAI quickstart repository](https://github.com/googlesamples/mlkit/tree/master/android/genai).
3. **Removing quotas for testing:** for test environments, you can turn off quotas for rapid local iteration using the[AICore Developer Preview guide](https://developers.google.com/ml-kit/genai/aicore-dev-preview).
4. **Share your build:** Created a custom camera rule or a local micro-game? Post a short clip with **#AndroidDev** and tag **@AndroidDev** so we can highlight our favorites.
- [#ML Kit](https://developer.android.com/blog/topics/ml-kit.md.txt)
Written by:

-

  ## [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/david-chou) ![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp) ![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)
Continue reading
- ![Dark promotional banner with the phrase 'intelligent apps' displayed in bold white font in the center. In the bottom-right corner, a glossy, metallic 3D Android robot head peaks upward. The dark background is filled with repeating technical terms and API names related to Android artificial intelligence, including 'A2UI', 'Android MCP', 'Gemini Nano', 'ML Kit', 'AICore', and 'Connected Apps Platform'.](https://developer.android.com/static/blog/assets/ADS_Intelligent_Aps_df6b69d7ef_HGStR.webp) [![View Jingyu Shi's profile](https://developer.android.com/static/blog/assets/Jingyu_Shi_ab6f01bd32_Z1OTydP.webp)](https://developer.android.com/blog/authors/jingyu-shi.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's new in intelligent apps at the Android Developer Summit](https://developer.android.com/blog/posts/android-intelligence-system-in-app-agents-ads.md.txt)

  [Jingyu Shi](https://developer.android.com/blog/authors/jingyu-shi.md.txt)


  In the intelligence era, users are no longer just tapping through apps, they express high-level goals and expect AI agents like Gemini to complete multi-step workflows, sometimes across multiple apps on their devices.
  November 5, 2026 4 min read
  - [#Android MCP](https://developer.android.com/blog/topics/android-mcp.md.txt)
  - [#Gemini Nano](https://developer.android.com/blog/topics/gemini-nano.md.txt)
  - [#ML Kit](https://developer.android.com/blog/topics/ml-kit.md.txt)
  - [#Connected Apps](https://developer.android.com/blog/topics/connected-apps.md.txt)
  - +2 ↩
- ![](https://developer.android.com/static/blog/assets/announcing_gemma4_aicore_ce479292b9_Z2rWEol.webp) [![View Caren Chang's profile](https://developer.android.com/static/blog/assets/Caren_Chang_e58d793559_Z7OUJq.webp)](https://developer.android.com/blog/authors/caren-chang.md.txt)[![View David Chou's profile](https://developer.android.com/static/blog/assets/David_Chou_226df78370_ZVseX2.webp)](https://developer.android.com/blog/authors/david-chou.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Announcing Gemma 4 in the AICore Developer Preview](https://developer.android.com/blog/posts/announcing-gemma-4-in-the-ai-core-developer-preview.md.txt)

  [Caren Chang](https://developer.android.com/blog/authors/caren-chang.md.txt), [David Chou](https://developer.android.com/blog/authors/david-chou.md.txt)


  At Google, we're committed to bringing the most capable AI models directly to the Android devices in your pocket. Today, we're thrilled to announce the release of our latest state-of-the-art open model: Gemma 4.
  April 2, 2026 3 min read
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