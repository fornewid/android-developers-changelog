---
title: https://developer.android.com/develop/ui/compose/touch-input/focus/focus-restoration
url: https://developer.android.com/develop/ui/compose/touch-input/focus/focus-restoration
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/touch-input/focus/llms.txt

When users navigate complex user interfaces using a hardware keyboard or D-pad,
they frequently move between different sections of the screen---such as
jumping from a side navigation rail to a content list,
interacting with an item, and then jumping back.
*Focus restoration* lets containers remember
the previously focused child element and restore focus to it
when focus re-enters the container.

> [!NOTE]
> **Note:** This guide focuses on runtime navigation focus restoration across UI components and containers. Preserving focus across configuration changes or process recreation is handled through Compose's state restoration mechanisms.

## Restore focus in scrollable containers

In Jetpack Compose, scrollable containers such as [`LazyColumn`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyColumn.composable.md.txt), [`LazyRow`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/LazyRow.composable.md.txt),
and [`LazyVerticalGrid`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/lazy/grid/LazyVerticalGrid.composable.md.txt) automatically act as focus groups. To enable focus
restoration on a lazy list or grid, attach the [`focusRestorer`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/focusRestorer.modifier.md.txt#(androidx.compose.ui.Modifier).focusRestorer(androidx.compose.ui.focus.FocusRequester)) modifier:


```kotlin
LazyColumn(
    modifier = Modifier.focusRestorer()
) {
    items(items) { item ->
        Button(onClick = { /* Handle click */ }) {
            Text(item)
        }
    }
}
```

<br />

When focus exits the `LazyColumn`, the container records which item was active.
When the user navigates back into the list, focus is restored to that item
instead of restarting at the top.

## Restore focus in Row and Column

Unlike lazy layout containers, standard non-scrollable layout containers such
as [`Row`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary.md.txt#Row(androidx.compose.ui.Modifier,androidx.compose.foundation.layout.Arrangement.Horizontal,androidx.compose.ui.Alignment.Vertical,kotlin.Function1)) and [`Column`](https://developer.android.com/reference/kotlin/androidx/compose/foundation/layout/package-summary.md.txt#Column(androidx.compose.ui.Modifier,androidx.compose.foundation.layout.Arrangement.Vertical,androidx.compose.ui.Alignment.Horizontal,kotlin.Function1)) don't establish a focus boundary by default.
Because they don't intercept focus entry events on their own,
applying the `focusRestorer` modifier alone is not sufficient.

To enable focus restoration on `Row` or `Column`, combine [`focusGroup`](https://developer.android.com/reference/kotlin/androidx/compose/ui/Modifier.md.txt#(androidx.compose.ui.Modifier).focusGroup()) with
`focusRestorer`:


```kotlin
Row(
    modifier = Modifier
        .focusRestorer()
        .focusGroup()
) {
    Button(onClick = { /* Action 1 */ }) {
        Text("First item")
    }
    Button(onClick = { /* Action 2 */ }) {
        Text("Second item")
    }
    Button(onClick = { /* Action 3 */ }) {
        Text("Third item")
    }
}
```

<br />

## Specify a fallback focus target

When focus enters a container for the first time,
no previously focused child exists.
Compose follows the default focus order to determine which child to focus.

You can customize which child receives focus on the first entry by passing a
fallback [`FocusRequester`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/FocusRequester.md.txt) to `focusRestorer` (or a lambda returning a
`FocusRequester` on earlier Compose versions):


```kotlin
val firstItemRequester = remember { FocusRequester() }

LazyColumn(
    modifier = Modifier.focusRestorer(firstItemRequester)
) {
    itemsIndexed(items) { index, item ->
        val itemModifier = if (index == 0) {
            Modifier.focusRequester(firstItemRequester)
        } else {
            Modifier
        }
        Button(
            onClick = { /* Handle click */ },
            modifier = itemModifier
        ) {
            Text(item)
        }
    }
}
```

<br />

If no child has been previously focused (or if focus restoration fails),
Compose moves focus to the associated fallback target.

## Direct focus to the selected item in navigation components

In navigation components such as [`NavigationRail`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#NavigationRail(androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,kotlin.Function1,androidx.compose.foundation.layout.WindowInsets,kotlin.Function1)), [`NavigationBar`](https://developer.android.com/reference/kotlin/androidx/compose/material3/package-summary.md.txt#NavigationBar(androidx.compose.ui.Modifier,androidx.compose.ui.graphics.Color,androidx.compose.ui.graphics.Color,androidx.compose.ui.unit.Dp,androidx.compose.foundation.layout.WindowInsets,kotlin.Function1)),
[`ModalNavigationDrawer`](https://developer.android.com/reference/kotlin/androidx/compose/material3/ModalNavigationDrawer.composable.md.txt), [`PrimaryTabRow`](https://developer.android.com/reference/kotlin/androidx/compose/material3/PrimaryTabRow.composable.md.txt), or [`SecondaryTabRow`](https://developer.android.com/reference/kotlin/androidx/compose/material3/SecondaryTabRow.composable.md.txt), users
expect focus to land on the currently selected destination when entering the
component from the content area.

You can direct focus to the active destination by combining
`Modifier.focusGroup()` with [`focusProperties`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/focusProperties.modifier.md.txt#(androidx.compose.ui.Modifier).focusProperties(kotlin.Function1)) and setting the [`onEnter`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/FocusProperties.md.txt#onEnter())
property (or `enter` on earlier Compose versions):


```kotlin
val (homeRequester, searchRequester, settingsRequester) = remember { FocusRequester.createRefs() }

val selectedRequester = when (currentDestination) {
    "home" -> homeRequester
    "search" -> searchRequester
    "settings" -> settingsRequester
    else -> homeRequester
}

NavigationRail(
    modifier = modifier
        .focusProperties {
            // Redirect focus to the selected item when focus enters the navigation rail
            onEnter = { selectedRequester.requestFocus() }
        }
        .focusGroup()
) {
    NavigationRailItem(
        selected = currentDestination == "home",
        onClick = { onNavigate("home") },
        icon = { Icon(Icons.Default.Home, contentDescription = "Home") },
        label = { Text("Home") },
        modifier = Modifier.focusRequester(homeRequester)
    )
    NavigationRailItem(
        selected = currentDestination == "search",
        onClick = { onNavigate("search") },
        icon = { Icon(Icons.Default.Search, contentDescription = "Search") },
        label = { Text("Search") },
        modifier = Modifier.focusRequester(searchRequester)
    )
    NavigationRailItem(
        selected = currentDestination == "settings",
        onClick = { onNavigate("settings") },
        icon = { Icon(Icons.Default.Settings, contentDescription = "Settings") },
        label = { Text("Settings") },
        modifier = Modifier.focusRequester(settingsRequester)
    )
}
```

<br />

## Restore focus across screen transitions

When a user clicks an item to navigate to a detail screen and subsequently
returns using the Back button or gesture, you can restore focus to the item
they clicked.

To preserve and restore focus across screen transitions:

1. Associate the container with a `FocusRequester`.
2. Before triggering the navigation event, call [`saveFocusedChild()`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/FocusRequester.md.txt#saveFocusedChild()) on the container's `FocusRequester`.
3. When the user navigates back to the screen, request initial focus on the container or call [`restoreFocusedChild()`](https://developer.android.com/reference/kotlin/androidx/compose/ui/focus/FocusRequester.md.txt#restoreFocusedChild()).

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Focus targets](https://developer.android.com/develop/ui/compose/touch-input/focus/focus-target.md.txt)
- [Focus traversal order](https://developer.android.com/develop/ui/compose/touch-input/focus/focus-traversal.md.txt)
- [Group focus targets](https://developer.android.com/develop/ui/compose/touch-input/focus/focus-group.md.txt)
- [Programmatically request focus](https://developer.android.com/develop/ui/compose/touch-input/focus/request-focus.md.txt)
- [Move and clear focus](https://developer.android.com/develop/ui/compose/touch-input/focus/move-focus.md.txt)