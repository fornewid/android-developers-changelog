---
title: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
url: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
source: md.txt
---

> Documentation index: https://developer.android.com/kotlin/flow/llms.txt

`StateFlow` and `SharedFlow` are [Flow APIs](https://developer.android.com/kotlin/flow.md.txt) that enable flows to optimally
emit state updates and emit values to multiple consumers. Unlike cold flows,
they are *hot* flows: they stay active independently of their collectors. To
learn how they work, how they differ from cold flows, and how to convert a cold
flow with `stateIn` and `shareIn`, see [Hot flows](https://kotlinlang.org/docs/coroutines-flow.html#hot-flows) in the Kotlin
documentation. This page covers how to use `StateFlow` in an Android app:
exposing UI state from a `ViewModel`, collecting it safely from the UI, and
comparing `StateFlow` with `LiveData`.

## `StateFlow`

In Android, `StateFlow` is a great fit for classes that need to maintain
an observable mutable state.

Following the examples from [Kotlin flows](https://developer.android.com/kotlin/flow.md.txt), a `StateFlow`
can be exposed from the `LatestNewsViewModel` so that the `View` can
listen for UI state updates and inherently make the screen state survive
configuration changes.


```kotlin
class LatestNewsViewModel(
    private val newsRepository: NewsRepository
) : ViewModel() {

    // Backing property to avoid state updates from other classes
    private val _uiState = MutableStateFlow(LatestNewsUiState.Success(emptyList()))
    // The UI collects from this StateFlow to get its state updates
    val uiState: StateFlow<LatestNewsUiState> = _uiState

    init {
        viewModelScope.launch {
            newsRepository.favoriteLatestNews
                // Update UI with the latest favorite news
                // Writes to the value property of MutableStateFlow,
                // adding a new element to the flow and updating all
                // of its collectors
                .collect { favoriteNews ->
                    _uiState.value = LatestNewsUiState.Success(favoriteNews)
                }
        }
    }
}

// Represents different states for the LatestNews screen
sealed class LatestNewsUiState {
    data class Success(val news: List<ArticleHeadline>) : LatestNewsUiState()
    data class Error(val exception: Throwable) : LatestNewsUiState()
}
```

<br />

The class responsible for updating a `MutableStateFlow` is the producer,
and all classes collecting from the `StateFlow` are the consumers.

When a new consumer starts collecting from the flow, it receives the last
state in the stream and any subsequent states. You can find this behavior
in other observable classes like
[`LiveData`](https://developer.android.com/topic/libraries/architecture/livedata.md.txt).

In Jetpack Compose, collect `StateFlow` with the
[`collectAsStateWithLifecycle`](https://developer.android.com/reference/kotlin/androidx/lifecycle/compose/collectAsStateWithLifecycle.composable.md.txt) composable function from the
`androidx.lifecycle:lifecycle-runtime-compose` artifact. This function converts
the flow into Compose `State` and stops collecting automatically when the
lifecycle falls below `Lifecycle.State.STARTED`. For an example, see
[Lifecycle-aware flow collection](https://developer.android.com/topic/libraries/architecture/coroutines.md.txt#lifecycle-aware-flow-collection).

In Views, collect `StateFlow` inside `repeatOnLifecycle` as with any other flow:


```kotlin
class LatestNewsActivity : ComponentActivity() {
    private val latestNewsViewModel: LatestNewsViewModel = TODO() // getViewModel()

    override fun onCreate(savedInstanceState: Bundle?) {
        // ...
        // Start a coroutine in the lifecycle scope
        lifecycleScope.launch {
            // repeatOnLifecycle launches the block in a new coroutine every time the
            // lifecycle is in the STARTED state (or above) and cancels it when it's STOPPED.
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                // Trigger the flow and start listening for values.
                // Note that this happens when lifecycle is STARTED and stops
                // collecting when the lifecycle is STOPPED
                latestNewsViewModel.uiState.collect { uiState ->
                    // New value received
                    when (uiState) {
                        is LatestNewsUiState.Success -> showFavoriteNews(uiState.news)
                        is LatestNewsUiState.Error -> showError(uiState.exception)
                    }
                }
            }
        }
    }
}
```

<br />

> [!WARNING]
> **Warning:** Never collect a flow from the UI directly from
> `launch` or the `launchIn` extension
> function if the UI needs to be updated. These functions process events even
> when the view is not visible. This behavior can lead to app crashes.
> To avoid that, use `collectAsStateWithLifecycle` in Compose or
> the `repeatOnLifecycle` API in Views as shown in the preceding
> example.

> [!NOTE]
> **Note:** Testing `StateFlows`, especially when they're created with `stateIn`, can require some extra attention. For details, see [Testing Kotlin flows on Android](https://developer.android.com/kotlin/flow/test.md.txt#stateflows).

### StateFlow, Flow, and LiveData

`StateFlow` and [`LiveData`](https://developer.android.com/topic/libraries/architecture/livedata.md.txt) have
similarities. Both are observable data holder classes, and both follow
a similar pattern when used in your app architecture.

Note, however, that `StateFlow` and
[`LiveData`](https://developer.android.com/topic/libraries/architecture/livedata.md.txt) do behave differently:

- `StateFlow` requires an initial state to be passed in to the constructor, while `LiveData` does not.
- `LiveData.observe()` automatically unregisters the consumer when the view goes to the `STOPPED` state, whereas collecting from a `StateFlow` or any other flow does not stop collecting automatically. To achieve the same behavior, collect the flow with `collectAsStateWithLifecycle` in Compose or from a `Lifecycle.repeatOnLifecycle` block in Views.

## Additional flow resources

- [Kotlin flows on Android](https://developer.android.com/kotlin/flow.md.txt)
- [Testing Kotlin flows on Android](https://developer.android.com/kotlin/flow/test.md.txt)
- [Things to know about Flow's shareIn and stateIn operators](https://medium.com/androiddevelopers/things-to-know-about-flows-sharein-and-statein-operators-20e6ccb2bc74)
- [Migrating from LiveData to Kotlin Flow](https://medium.com/androiddevelopers/migrating-from-livedata-to-kotlins-flow-379292f419fb)
- [Flows](https://kotlinlang.org/docs/coroutines-flow.html)