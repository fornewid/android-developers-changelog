---
title: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-factories
url: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-factories
source: md.txt
---

> Documentation index: https://developer.android.com/topic/libraries/architecture/viewmodel/llms.txt

# Create ViewModels with dependencies
Part of [Android Jetpack](https://developer.android.com/jetpack.md.txt).

Following [dependency injection's](https://developer.android.com/dependency-injection) best practices, ViewModels can
take dependencies as parameters in their constructor. These are mostly of types
from the [domain](https://developer.android.com/topic/architecture/domain-layer.md.txt) or [data](https://developer.android.com/topic/architecture/data-layer.md.txt) layers. Because the framework provides the
ViewModels, a special mechanism is required to create instances of them. That
mechanism is the `ViewModelProvider.Factory` interface. Only **implementations
of this interface can instantiate ViewModels in the right scope**.

> [!NOTE]
> **Note:** If the `ViewModel` takes no dependencies or just the [SavedStateHandle
> type as a dependency](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate), you don't need to provide a factory for the framework to instantiate instances of that `ViewModel` type.

> [!NOTE]
> **Note:** When [injecting ViewModels using Hilt](https://developer.android.com/training/dependency-injection/hilt-jetpack.md.txt#viewmodels) as a dependency injection solution, you don't have to define a `ViewModel` factory manually. Hilt generates a factory that knows how to create all ViewModels annotated with `@HiltViewModel` for you at compile time. Classes annotated with `@AndroidEntryPoint` can directly access the Hilt generated factory when calling the regular `ViewModel` APIs.

## ViewModels with CreationExtras

If a `ViewModel` class receives dependencies in its constructor, provide a
factory that implements the [`ViewModelProvider.Factory`](https://developer.android.com/reference/androidx/lifecycle/ViewModelProvider.Factory.md.txt) interface.
Override the [`create(Class<T>, CreationExtras)`](https://developer.android.com/reference/androidx/lifecycle/ViewModelProvider.Factory.md.txt#create(java.lang.Class,androidx.lifecycle.viewmodel.CreationExtras)) function to provide a
new instance of the ViewModel.

[`CreationExtras`](https://developer.android.com/reference/androidx/lifecycle/viewmodel/CreationExtras.md.txt) allows you to access relevant information that helps
instantiate a ViewModel. Here's a list of keys that can be accessed from extras:

| Key | Functionality |
|---|---|
| [`ViewModelProvider.NewInstanceFactory.VIEW_MODEL_KEY`](https://developer.android.com/reference/kotlin/androidx/lifecycle/ViewModelProvider.md.txt#VIEW_MODEL_KEY()) | Provides access to the custom key you passed to `ViewModelProvider.get()`. |
| [`ViewModelProvider.AndroidViewModelFactory.APPLICATION_KEY`](https://developer.android.com/reference/kotlin/androidx/lifecycle/ViewModelProvider.AndroidViewModelFactory.md.txt#APPLICATION_KEY()) | Provides access to the instance of the `Application` class. |
| [`SavedStateHandleSupport.DEFAULT_ARGS_KEY`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#DEFAULT_ARGS_KEY()) | Provides access to the Bundle of arguments you should use to construct `SavedStateHandle`. |
| [`SavedStateHandleSupport.SAVED_STATE_REGISTRY_OWNER_KEY`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#SAVED_STATE_REGISTRY_OWNER_KEY()) | Provides access to the `SavedStateRegistryOwner` that is being used to construct the `ViewModel`. |
| [`SavedStateHandleSupport.VIEW_MODEL_STORE_OWNER_KEY`](https://developer.android.com/reference/kotlin/androidx/lifecycle/package-summary.md.txt#VIEW_MODEL_STORE_OWNER_KEY()) | Provides access to the `ViewModelStoreOwner` that is being used to construct the `ViewModel`. |

To create a new instance of [`SavedStateHandle`](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate.md.txt), use the
[`CreationExtras.createSavedStateHandle()`](https://developer.android.com/reference/androidx/lifecycle/SavedStateHandleSupport.md.txt#(androidx.lifecycle.viewmodel.CreationExtras).createSavedStateHandle())
function and pass it to the ViewModel.

### CreationExtras with APPLICATION_KEY

The following is an example of how to provide an instance of a `ViewModel` that
takes a [repository](https://developer.android.com/topic/architecture/data-layer.md.txt#architecture) scoped to the `Application` class and
`SavedStateHandle` as dependencies:


```kotlin
// import androidx.lifecycle.SavedStateHandle
// import androidx.lifecycle.ViewModel
// import androidx.lifecycle.ViewModelProvider
// import androidx.lifecycle.ViewModelProvider.AndroidViewModelFactory.Companion.APPLICATION_KEY
// import androidx.lifecycle.createSavedStateHandle
// import androidx.lifecycle.viewmodel.initializer
// import androidx.lifecycle.viewmodel.viewModelFactory

class MyViewModel(
    private val myRepository: MyRepository,
    private val savedStateHandle: SavedStateHandle
) : ViewModel() {

    // ViewModel logic.
    // ...

    // Define ViewModel factory in a companion object.
    companion object {

        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                val savedStateHandle = createSavedStateHandle()
                val myRepository = (this[APPLICATION_KEY] as MyApplication).myRepository
                MyViewModel(
                    myRepository = myRepository,
                    savedStateHandle = savedStateHandle
                )
            }
        }
    }
}
```

<br />

> [!NOTE]
> **Note:** It's a good practice to place `ViewModel` factories in their ViewModel file for better context, readability, and easier discovery. The same ViewModel factory can be used for multiple ViewModels when they share dependencies, as it's the case for the [Architecture Blueprints](https://github.com/android/architecture-samples/blob/32cd12f7838c5a2df93546ec3e699376b2b6b37a/app/src/main/java/com/example/android/architecture/blueprints/todoapp/ViewModelFactory.kt#L34) sample.

Then, you can use this factory when retrieving an instance of the ViewModel:


```kotlin
// import androidx.lifecycle.viewmodel.compose.viewModel

@Composable
fun MyScreen(
    modifier: Modifier = Modifier,
    viewModel: MyViewModel = viewModel(factory = MyViewModel.Factory)
) {
    // ...
}
```

<br />

### Pass custom parameters as CreationExtras

You can pass dependencies to your `ViewModel` through `CreationExtras` by
creating a custom key.
This can be useful if your `ViewModel` depends on objects which are not
accessible through the `Application` class and `APPLICATION_KEY`. An example of
this is when your `ViewModel` is created inside a Kotlin
Multiplatform module and therefore does not have access to Android dependencies.

In this example, the `ViewModel` defines a custom key and uses it in the
`ViewModelProvider.Factory`.


```kotlin
// import androidx.lifecycle.ViewModel
// import androidx.lifecycle.ViewModelProvider
// import androidx.lifecycle.viewModelScope
// import androidx.lifecycle.viewmodel.CreationExtras
// import androidx.lifecycle.viewmodel.initializer
// import androidx.lifecycle.viewmodel.viewModelFactory

class MyViewModel(
    private val myRepository: MyRepository,
) : ViewModel() {
    // ViewModel logic.

    // Define ViewModel factory in a companion object.
    companion object {

        // Define a custom key using the factory function.
        val MY_REPOSITORY_KEY = CreationExtras.Key<MyRepository>()

        val Factory: ViewModelProvider.Factory = viewModelFactory {
            initializer {
                // Get the dependency in your factory.
                val myRepository = this[MY_REPOSITORY_KEY] as MyRepository
                MyViewModel(
                    myRepository = myRepository,
                )
            }
        }
    }
}
```

<br />

You can instantiate a `ViewModel` with a `CreationExtras.Key` directly in your
composables.


```kotlin
// import androidx.lifecycle.viewmodel.MutableCreationExtras
// import androidx.lifecycle.viewmodel.compose.viewModel
// ...
@Composable
fun MyApp(myRepository: MyRepository) {
    val extras = MutableCreationExtras().apply {
        set(MyViewModel.MY_REPOSITORY_KEY, myRepository)
    }
    val viewModel: MyViewModel = viewModel(
        factory = MyViewModel.Factory,
        extras = extras,
    )
}
```

<br />

## Additional resources

To learn more about ViewModels and dependencies, see the following additional
resources:

### Documentation

- [Dependency injection in Android](https://developer.android.com/training/dependency-injection.md.txt)

### Views content

- [Create ViewModels with dependencies (Views)](https://developer.android.com/topic/libraries/architecture/views/viewmodel/viewmodel-factories-views.md.txt)

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Saved State module for ViewModel](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate.md.txt)
- [Save UI states](https://developer.android.com/topic/libraries/architecture/saving-states.md.txt)