---
title: https://developer.android.com/training/cars/apps/library/screen-navigation
url: https://developer.android.com/training/cars/apps/library/screen-navigation
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Apps often present a number of different screens, each possibly using
different templates the user can navigate through as they interact with
the interface.

The `ScreenManager` class provides a screen stack you can use to push screens
(for example, pushing a detail screen when the user selects a row in a list)
that can be popped automatically when the user selects a **Back** button on the
car screen or uses the hardware **Back** button available in some cars.
![Screen stack diagram showing MainScreen pushing DetailScreen onto the stack and popping back to MainScreen.](https://developer.android.com/static/training/cars/images/cal-screen-stack.png) **Figure 1.** Pushing a detail screen onto the `ScreenManager` stack and popping back to the previous screen.

This code shows how to add a back action to a message template as well as an
action to push a new screen when selected by the user:


```kotlin
val header = Header.Builder()
    .setStartHeaderAction(Action.BACK)
    .build()

val template = MessageTemplate.Builder("Hello world!")
    .setHeader(header)
    .addAction(
        Action.Builder()
            .setTitle("Next screen")
            .setOnClickListener { screenManager.push(NextScreen(carContext)) }
            .build()
    )
    .build()
```

<br />

The [`Action.BACK`](https://developer.android.com/reference/androidx/car/app/model/Action.md.txt#BACK()) object is a standard [`Action`](https://developer.android.com/reference/androidx/car/app/model/Action.md.txt) that automatically
invokes [`ScreenManager.pop`](https://developer.android.com/reference/androidx/car/app/ScreenManager.md.txt#pop()). This behavior can be overridden by using the
[`OnBackPressedDispatcher`](https://developer.android.com/reference/androidx/activity/OnBackPressedDispatcher.md.txt) instance available from the `CarContext`.

To promote safe driving, the screen stack can consist of no more than five
screens. To learn more, see [Template restrictions](https://developer.android.com/training/cars/apps/library/template-restrictions.md.txt).