---
title: https://developer.android.com/develop/ui/compose/touch-input/focus/focused-state
url: https://developer.android.com/develop/ui/compose/touch-input/focus/focused-state
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/touch-input/focus/llms.txt

A focused state provides a clear visual cue to help users understand which UI
element currently holds input focus. All interactive Material 3 components
provide built-in focus indications by default.

> [!NOTE]
> **Note:** This guide covers how to draw visual focus indications. To programmatically listen to focus transitions, query focus flags (`isFocused`, `hasFocus`, `isCaptured`), or trigger state-driven UI changes, see [React to focus](https://developer.android.com/develop/ui/compose/touch-input/focus/react-to-focus.md.txt).

## Material theme focus indication

Material components use the [`ripple`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#ripple) function and [`LocalIndication`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/package-summary.md.txt#LocalIndication())
to draw visual state changes.
To attach standard Material focus feedback to a custom component:

1. Create a [`MutableInteractionSource`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/interaction/MutableInteractionSource.md.txt) using `remember { MutableInteractionSource() }`.
2. Pass the interaction source to the [`indication`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.md.txt#(androidx.compose.ui.Modifier).indication(androidx.compose.foundation.interaction.InteractionSource,androidx.compose.foundation.Indication)) modifier, alongside `ripple()`.


```kotlin
val interactionSource = remember { MutableInteractionSource() }

Box(
    modifier = Modifier
        .clickable(
            interactionSource = interactionSource,
            indication = null
        ) { /* onClick */ }
        .indication(
            interactionSource = interactionSource,
            indication = ripple()
        )
) {
    Text("Custom component with Material ripple")
}
```

<br />

## Implement custom focus indications

For custom visual cues (such as scaling, borders, or glowing effects):

1. Create a `DrawModifierNode` that observes focus interactions emitted by the
   element's `InteractionSource`:


   ```kotlin
   private class MyHighlightIndicationNode(private val interactionSource: InteractionSource) :
       Modifier.Node(), DrawModifierNode {
       private var isFocused = false

       override fun onAttach() {
           coroutineScope.launch {
               var focusCount = 0
               interactionSource.interactions.collect { interaction ->
                   when (interaction) {
                       is FocusInteraction.Focus -> focusCount++
                       is FocusInteraction.Unfocus -> focusCount--
                   }
                   val focused = focusCount > 0
                   if (isFocused != focused) {
                       isFocused = focused
                       invalidateDraw()
                   }
               }
           }
       }

       override fun ContentDrawScope.draw() {
           drawContent()
           if (isFocused) {
               drawRect(size = size, color = Color.White, alpha = 0.2f)
           }
       }
   }
   ```

   <br />

2. Create an [`IndicationNodeFactory`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/IndicationNodeFactory.md.txt) that returns the node:


   ```kotlin
   object MyHighlightIndication : IndicationNodeFactory {
       override fun create(interactionSource: InteractionSource): DelegatableNode {
           return MyHighlightIndicationNode(interactionSource)
       }

       override fun hashCode(): Int = -1

       override fun equals(other: Any?) = other === this
   }
   ```

   <br />

3. Apply the custom indication by passing it to a modifier such as `clickable`
   or `indication`:


   ```kotlin
   var interactionSource = remember { MutableInteractionSource() }

   Card(
       modifier = Modifier
           .clickable(
               interactionSource = interactionSource,
               indication = MyHighlightIndication,
               enabled = true,
               onClick = { }
           )
   ) {
       Text("hello")
   }
   ```

   <br />

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Focus targets](https://developer.android.com/develop/ui/compose/touch-input/focus/focus-target.md.txt)
- [Focus traversal order](https://developer.android.com/develop/ui/compose/touch-input/focus/focus-traversal.md.txt)
- [React to focus](https://developer.android.com/develop/ui/compose/touch-input/focus/react-to-focus.md.txt)