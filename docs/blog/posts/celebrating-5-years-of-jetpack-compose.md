---
title: https://developer.android.com/blog/posts/celebrating-5-years-of-jetpack-compose
url: https://developer.android.com/blog/posts/celebrating-5-years-of-jetpack-compose
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Celebrating 5 years of Jetpack Compose

4 min read ![](https://developer.android.com/static/blog/assets/Jetpack_compose_Strapi_123481f79e_Z6XDT1.webp) 28 Jul 2026 3 Authors [Rebecca Franks,](https://developer.android.com/blog/authors/rebecca-franks.md.txt) [Nick Butcher,](https://developer.android.com/blog/authors/nick-butcher.md.txt) [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt) Today, we officially celebrate five years since the release of Jetpack Compose 1.0. From version [1.0, announced on July 28th, 2021](https://android-developers.googleblog.com/2021/07/jetpack-compose-announcement.html), to our latest [1.11 release](https://android-developers.googleblog.com/2026/04/jetpack-compose-april-2026-updates.html), we've seen the APIs evolve significantly over the years, and we're taking a moment to celebrate.

When we officially announced the 1.0 release, we promised a simpler, faster, and more intuitive way to build native interfaces on Android. Looking back, it's safe to say that Compose didn't just deliver on that promise, but also completely changed the Android ecosystem, with more than 68% of the top 1,000 apps using it in production today.
[Video](https://www.youtube.com/watch?v=6qyCXugCU6w)

## History

Over the last five years, Compose has grown steadily. In the [early days](https://www.youtube.com/watch?v=VsStyq4Lzxo), we explored showing you how to build layouts with the basic Box, Row, and Column. Today, we've expanded Compose to work not just on mobile devices, but to other form factors such as [Compose for TV](https://developer.android.com/training/tv/playback/compose.md.txt), [WearOS](https://developer.android.com/training/wearables/compose.md.txt?version=3), [Glance for Widgets](https://developer.android.com/develop/ui/compose/glance.md.txt), and even display glasses with [Jetpack Compose Glimmer](https://developer.android.com/develop/xr/jetpack-xr-sdk/jetpack-compose-glimmer).
![](https://developer.android.com/static/blog/assets/jetpack_compose_everywhere_644011c17b_ZJ50HN.webp)

We recorded an Android Developers Backstage episode with [Clara Bayarri](https://uk.linkedin.com/in/clara-bayarri-815b7333), Engineering Lead for Jetpack, and two former leads of the team, [Romain Guy](https://www.romainguy.dev/) and [Chet Haase](https://www.chethaase.com/), along with [Tor Norbye](https://www.linkedin.com/in/tor-norbye), Senior Engineering Director. In this episode, they discuss the history of Compose and the early days of development.
[Video](https://www.youtube.com/watch?v=HEqXwUm6vd0) ![](https://developer.android.com/static/blog/assets/timeline_abf1093a92_Z1fhHJr.webp) Compose highlights over the years

## Looking back

The beginnings of Compose were very different from what you know today. Two projects were happening in parallel inside the Android team.

At the time, the Views toolkit team was thinking of unbundling the UI Toolkit into a library to help with development speed, and make it easier for developers to adopt and control updates. Meanwhile, a team was working on a novel idea to build declarative layouts by embedding XML inside Kotlin, which looked something like this:
![](https://developer.android.com/static/blog/assets/jetpack_compose_early_code_cf4e4e9b15_19TN5F.webp)

Those two efforts merged to produce what you know today - a fully declarative UI Toolkit that utilizes the power of a compiler plugin, runtime, and Kotlin:

```kotlin
@Composable
fun Newsfeed(stories: List<Story>) {
    LazyColumn {
        items(stories) { story ->
            Card {
                val author = story.author
                Image(painterResource(author.profilePhoto),
                    contentDescription = author.name)
                Text(author.name)
                Text(story.content)
                if (story.hasCommentsEnabled()) {
                    for(comment in story.comments) {
                        Text(comment.mainContent)
                    }
                }
            }
        }
    }
}
```

And you, the community, helped us very early on! Before 2021, Compose had a pre-alpha phase, which helped ensure Compose was fit to solve the problems of our developers.

One of our favorite memories is the Android Dev Challenge. We challenged the community to build four different tasks with Compose, filling our feeds with Puppy apps, clocks, and weather apps, and giving us a ton of direct feedback that helped shape the 1.0 release.
[Video](https://www.youtube.com/watch?v=9AAmOcgdA2s)

Compose has continued to evolve, from launching with a set of Material 2 components to now supporting [Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive).
![](https://developer.android.com/static/blog/assets/material2_dea8334b65_13EEm4.webp) Material 2 in Compose

## Looking ahead

As of today, Compose 1.11 is the latest version with 1.12 coming soon, offering so much more than 1.0, 5 years ago. This year, we introduced more adaptive APIs, such as [FlexBox](https://developer.android.com/develop/adaptive-apps/guides/flexbox.md.txt), [Grid](https://developer.android.com/develop/adaptive-apps/guides/grid.md.txt), [MediaQuery](https://developer.android.com/develop/adaptive-apps/guides/mediaquery.md.txt), and [Styles](https://developer.android.com/develop/ui/compose/styles). These APIs let you advance to the next level of premium, adaptive UI development with Compose.

At Google I/O 2026, we announced that we are now [Compose-first](https://developer.android.com/develop/ui/compose/first.md.txt), meaning that all future UI development will happen only in Compose, while the Views toolkit enters maintenance mode. Material Design is also [shifting focus](https://m3.material.io/blog/material-is-compose-first) entirely to Compose, signaling an end to the `findViewById era`.

## Community is at the heart of Compose

Over the years, you've inspired us with creative examples of how you've used Compose, and we'd love to highlight a few more examples of where we've seen exciting work. JetBrains has been a great partner for Google with Compose, expanding Compose to work across platforms with [Compose Multiplatform](https://kotlinlang.org/compose-multiplatform/) and enabling desktop, iOS, and web developers to also enjoy the benefits of Compose.

We've really enjoyed following our most beloved newsletters from [JetpackCompose.app's Dispatch](https://www.jetpackcompose.app/newsletter), [AndroidWeekly](https://androidweekly.net/), to [jetc](https://jetc.dev/) - helping Android Developers stay up-to-date with the latest in the world of Compose and Android.

Another standout contributor is [sinasamaki](https://www.sinasamaki.com/). They've created many delightful experiences using Compose, such as this fun ribbon modifier and the glitchy effect:
![](https://developer.android.com/static/blog/assets/ribbon_modifier_sinasamaki_78f5da0296_1Ef1AY.webp)

[Saket Narayan](https://github.com/saket) has also always been an inspiration when it comes to creating useful tools for Compose, such as [telephoto](https://github.com/saket/telephoto), a library featuring support for pan and zoom gestures and automatic sub-sampling of large images, or the latest library, [Touch Robot](https://github.com/saket/touch-robot), which allows you to easily test interaction animations:

|---|---|
| ```kotlin paparazzi.gif(end = 3_000) { DebitCard( Modifier.testTag("card") ) val touchRobot = rememberTouchRobot() LaunchedEffect(Unit) { touchRobot.onNode(hasTestTag("card")).performGesture { draw( path = createAndroidHeadPath(), duration = 3.seconds, ) } } } /** A path drawing the Android head. */ fun createAndroidHeadPath(bounds: Rect): Path = TODO() ``` | ![](https://developer.android.com/static/blog/assets/saket_touch_robot_2618c77371_1L9CMp.webp) |

[Jake Wharton](https://jakewharton.com/), who has used Compose in innovative ways (like [molecule](https://github.com/cashapp/molecule), and even building UI with Compose for the terminal with [mosaic](https://github.com/JakeWharton/mosaic)). Chris Banes, who has built many Compose libraries over the years, with our most recent favourite - [Haze](https://github.com/chrisbanes/haze) for background blurring, and many of the [Android Google Developer Experts](https://developers.google.com/community/experts) like [Akshay Chordiya](https://github.com/AkshayChordiya), [Huyen Tue Dao](https://www.randomlytyping.com/), and [Katie Barnett](https://katiebarnett.dev/), who've contributed to the success of Compose. But this is not about selecting individuals - there have been so many great contributors to the Compose codebase, and many of you continue to inspire us with your fun examples, libraries, and in-depth talks. Without the community, Jetpack Compose wouldn't be as successful as it is today.

## Cheers to the next 5 years, and more!

Jetpack Compose has grown from an experimental idea into the standard for Android UI Development. Thank you to the entire Toolkit team at Google, and to the incredible global developer community that wrote libraries, filed bugs, and pushed the boundaries of what declarative UI can do.

This week, we'll be celebrating with some in-person birthday parties across the globe, and a live "Birthday party" on the [Android Developers YouTube channel](https://www.youtube.com/user/androiddevelopers) on July 30th at 13:00 UTC. During this time, we'll hang out and discuss Compose and answer your questions!

Cheers to the next 5 years, and happy composing!
Written by:

-

  ## [Rebecca Franks](https://developer.android.com/blog/authors/rebecca-franks.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/rebecca-franks) ![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp) ![View Rebecca Franks's profile](https://developer.android.com/static/blog/assets/unnamed_12_b05cc1bf55_Z1XnKqa.webp)
-

  ## [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt)

  ###### Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/nick-butcher) ![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp) ![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)
-

  ## [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt)

  ###### Product Marketing Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/loryn-hairston) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp) ![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, Gentle Monster and Warby Parker Intelligent Eyewear collections are available for purchase.
  December 10, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/Googlebook_Blog_Strapi_4a4a7d3291_Z1ReCnu.webp) [![View Fahd Imtiaz's profile](https://developer.android.com/static/blog/assets/Fahd_Imtiaz_259fcb7c47_Z2vO4ST.webp)](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt)[![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Land your apps on Googlebook with adaptive development](https://developer.android.com/blog/posts/land-your-apps-on-googlebook-with-adaptive-development.md.txt)

  [Fahd Imtiaz](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt), [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt)


  Googlebook introduces a new category of laptops built on a shared Android foundation. High-performance hardware from partners such as HP, Dell, Lenovo, Acer, and Asus, combines mobile convenience with desktop power.
  September 22, 2026 4 min read
  - [#Googlebook](https://developer.android.com/blog/topics/googlebook.md.txt)
  - [#Adaptive development](https://developer.android.com/blog/topics/adaptive-development.md.txt)
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/Social_Android_Jetpack_Compose_January_24_ba31d9063b_ZrjgNw.webp) [![View Nick Butcher's profile](https://developer.android.com/static/blog/assets/Nick_Butcher_5393f4552a_2d47S.webp)](https://developer.android.com/blog/authors/nick-butcher.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's new in the Jetpack Compose August '26 release](https://developer.android.com/blog/posts/what-s-new-in-the-jetpack-compose-august-26-release.md.txt)

  [Nick Butcher](https://developer.android.com/blog/authors/nick-butcher.md.txt)


  Today, the Jetpack Compose August '26 release is stable!
  August 11, 2026 5 min read
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
- ![](https://developer.android.com/static/blog/assets/Strapi_2ca09e764b_1JLHid.webp) [![View Fahd Imtiaz's profile](https://developer.android.com/static/blog/assets/Fahd_Imtiaz_259fcb7c47_Z2vO4ST.webp)](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt)[![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Tracy Agyemang's profile](https://developer.android.com/static/blog/assets/Tracy_Agyemang_Headshot_9a0c523435_Z2epjbl.webp)](https://developer.android.com/blog/authors/tracy-agyemang.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Enhance your app for the new Pixel lineup: Unveiled at Made by Google](https://developer.android.com/blog/posts/enhance-your-app-for-the-new-pixel-lineup-unveiled-at-made-by-google.md.txt)

  [Fahd Imtiaz](https://developer.android.com/blog/authors/fahd-imtiaz.md.txt), [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Tracy Agyemang](https://developer.android.com/blog/authors/tracy-agyemang.md.txt)


  With the introduction of the Pixel 11 Pro Fold, Pixel Watch 5, and the entire Pixel family, users are moving seamlessly across diverse screen sizes, unique postures, and intelligent experiences.
  August 11, 2026 4 min read
  - [#Wear OS 7](https://developer.android.com/blog/topics/wear-os-7.md.txt)
  - [#made by google](https://developer.android.com/blog/topics/made-by-google.md.txt)
  - [#Adaptive development](https://developer.android.com/blog/topics/adaptive-development.md.txt)
  - [#Gemini Nano 4](https://developer.android.com/blog/topics/gemini-nano-4.md.txt)
  - [#ML Kit Prompt API](https://developer.android.com/blog/topics/ml-kit-prompt-api.md.txt)
  - [#Foldables](https://developer.android.com/blog/topics/foldables.md.txt)
  - [#Jetpack Compose](https://developer.android.com/blog/topics/jetpack-compose.md.txt)
  - +5 ↩
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)