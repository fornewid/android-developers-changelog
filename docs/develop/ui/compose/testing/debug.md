---
title: https://developer.android.com/develop/ui/compose/testing/debug
url: https://developer.android.com/develop/ui/compose/testing/debug
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/testing/llms.txt

The main way to solve problems in your tests is to look at the semantics tree.
Print the tree by calling `composeTestRule.onRoot().printToLog("TAG")` at any
point in your test. The [`printToLog`](https://developer.android.com/reference/kotlin/androidx/compose/ui/test/package-summary.md.txt#(androidx.compose.ui.test.SemanticsNodeInteraction).printToLog(kotlin.String,kotlin.Int)) function prints output such as the
following:

    Node #1 at (...)px
     |-Node #2 at (...)px
       OnClick = '...'
       MergeDescendants = 'true'
        |-Node #3 at (...)px
        | Text = 'Hi'
        |-Node #5 at (83.0, 86.0, 191.0, 135.0)px
          Text = 'There'

These logs contain valuable information for tracking bugs down.

## Additional resources

- **[Test apps on Android](https://developer.android.com/training/testing.md.txt)**: The main Android testing landing page provides a broader view of testing fundamentals and techniques.
- **[Fundamentals of testing](https://developer.android.com/training/testing/fundamentals.md.txt)**: Learn more about the core concepts behind testing an Android app.
- **[Local tests](https://developer.android.com/training/testing/local-tests.md.txt)**: You can run some tests locally, on your own workstation.
- **[Instrumented tests](https://developer.android.com/training/testing/instrumented-tests.md.txt)**: It's good practice to also run instrumented tests, which run directly on-device.
- **[Continuous integration](https://developer.android.com/training/testing/continuous-integration.md.txt)**: Continuous integration lets you integrate your tests into your deployment pipeline.
- **[Test different screen sizes](https://developer.android.com/training/testing/different-screens.md.txt)**: With so many devices available to users, you should test for different screen sizes.
- **[Espresso](https://developer.android.com/training/testing/espresso.md.txt)**: Although intended for View-based UIs, Espresso knowledge can still be helpful for some aspects of Compose testing.