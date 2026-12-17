---
title: https://developer.android.com/develop/ui/compose/components/app-bars-navigate
url: https://developer.android.com/develop/ui/compose/components/app-bars-navigate
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/compose/components/llms.txt

This guide demonstrates how you can make the navigation icon in a [top app
bar](https://m3.material.io/components/app-bars/overview) perform navigation actions.

> [!NOTE]
> **Note:** The example on this page uses `CenterAlignedTopAppBar`, but this is applicable to any app bar component with a `navigationIcon` parameter.

## Example

The following snippet is a minimal example of how you can implement a top app
bar with a functional navigation icon. In this case, the icon takes the user to
their previous destination in the app:


```kotlin
@Composable
fun TopBarNavigationExample(
    navigateBack: () -> Unit,
) {
    Scaffold(
        topBar = {
            CenterAlignedTopAppBar(
                title = {
                    Text(
                        "Navigation example",
                    )
                },
                navigationIcon = {
                    IconButton(onClick = navigateBack) {
                        Icon(
                            painter = rememberVectorPainter(AppIcons.ArrowBack),
                            contentDescription = "Localized description"
                        )
                    }
                },
            )
        },
    ) { innerPadding ->
        Text(
            "Click the back button to pop from the back stack.",
            modifier = Modifier.padding(innerPadding),
        )
    }
}
```

<br />

### Key points about the code

Note the following in this example:

- The composable `TopBarNavigationExample` defines a parameter `navigateBack` of type `() -> Unit`.
- It passes `navigateBack` to the `IconButton` inside the `navigationIcon` parameter of `CenterAlignedTopAppBar`.

Whenever the user taps the navigation icon in the top app bar, it calls
`navigateBack`.

### Pass a function

This example uses a back arrow for the icon, so the argument for `navigateBack`
should take the user to the previous destination.

To do so, pass `TopBarNavigationExample` a callback that removes the current
key from the back stack, such as `{ backStack.removeLastOrNull() }`. You do this
inside the [`entryProvider`](https://developer.android.com/reference/kotlin/androidx/navigation3/runtime/package-summary.md.txt#entryProvider(kotlin.Function1,kotlin.Function1)) of your [`NavDisplay`](https://developer.android.com/reference/kotlin/androidx/navigation3/ui/NavDisplay.composable.md.txt). For more
information about creating and modifying a back stack, see [Create a back
stack](https://developer.android.com/guide/navigation/navigation-3/basics#create-back). For example:


```kotlin
val backStack = rememberNavBackStack(Home)

NavDisplay(
    backStack = backStack,
    entryProvider = entryProvider {
        entry<Home> {
            HomeScreen(
                onNavigateToDetails = { backStack.add(Details) },
                // ...
            )
        }
        entry<Details> {
            TopBarNavigationExample(
                navigateBack = { backStack.removeLastOrNull() }
            )
        }
    }
)
```

<br />

> [!NOTE]
> **Note:** Using the same approach, you can implement a different action for the navigation icon. For example, you can use a house icon and pass a callback that navigates to `Home`, such as `{ backStack.add(Home) }`.

## Additional resources

- [Get started with Navigation 3](https://developer.android.com/guide/navigation/navigation-3/get-started.md.txt)
- [App bars](https://developer.android.com/develop/ui/compose/components/app-bars.md.txt)