---
title: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/display
url: https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/display
source: md.txt
---

> Documentation index: https://developer.android.com/develop/xr/jetpack-xr-sdk/llms.txt

<br />


Applicable XR devices This guidance helps you build experiences for these types of XR devices. [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt) ![](https://developer.android.com/static/images/develop/xr/ai-glasses-icon.svg) Display Glasses [](https://developer.android.com/develop/xr/devices.md.txt#audio-display) [Learn about XR device types →](https://developer.android.com/develop/xr/devices.md.txt)

<br />

To get your app ready for intelligent eyewear devices that have a display
(also called *display glasses*), you can try building glanceable UI and test out
the unique visual experiences that display glasses provide.


## Android skills

[View on GitHub](https://github.com/android/skills/tree/main/xr/display-glasses-with-jetpack-compose-glimmer)

### Jetpack Compose Glimmer for display glasses

Use an Android skill to build UI for display glasses using the Jetpack Compose Glimmer UI toolkit. To install the skill from the [Android CLI](https://developer.android.com/tools/agents/android-cli.md.txt), run:

    android skills add display-glasses-with-jetpack-compose-glimmer

<br />

## Version compatibility

Check the [Android SDK compatibility requirements](https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk.md.txt#compatibility) for the Jetpack XR SDK.

### Dependencies

Display glasses require the following dependencies in addition to the [core
library dependencies for intelligent eyewear](https://developer.android.com/develop/xr/jetpack-xr-sdk/set-up-sdk#augmented):

### Groovy

```groovy
dependencies {
    implementation "androidx.xr.glimmer:glimmer:1.0.0-alpha22"
    implementation "androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha22"
}
```

### Kotlin

```kotlin
dependencies {
    implementation("androidx.xr.glimmer:glimmer:1.0.0-alpha22")
    implementation("androidx.xr.glimmer:glimmer-google-fonts:1.0.0-alpha22")
}
```

> [!IMPORTANT]
> **Important:** If you're already publishing your app to users on intelligent eyewear devices, declare these dependencies for a separate build variant or create a small, separate project to use for testing display glasses. This way, you won't add unnecessary dependencies to your published app.

## Declare your activity in your app's manifest

Just like other types of activities, you need to declare your activity in your
app's manifest file for the system to see and run it.

```xml
<application>
  <activity
      android:name="com.example.xr.projected.ProjectedMainActivity"
      android:exported="true"
      android:requiredDisplayCategory="android.hardware.display.category.XR_PROJECTED"
      android:label="Example activity for intelligent eyewear">
      <intent-filter>
          <action android:name="android.intent.action.MAIN" />
          <category android:name="android.intent.category.XR_PROJECTED_LAUNCHER"/>
      </intent-filter>
  </activity>
</application>
```

### Key points about the code

- Specifies `android.hardware.display.category.XR_PROJECTED` for the `android:requiredDisplayCategory` attribute to tell the system that this is a projected activity that runs on the host device to drive an intelligent eyewear experience. This declaration is also required to access the glasses' camera.
- `android.intent.action.MAIN` sets this activity as the default launch activity.
- `android.intent.category.XR_PROJECTED_LAUNCHER` is a specialized category
  that makes your projected activity discoverable by Gemini voice commands.

  When a user issues a voice command to the Gemini app using the app's name,
  Gemini uses this label to locate and start the designated activity on the
  glasses. For example, the user might say "Open the AI catalog sample",
  "Launch the AI catalog sample", or "Start the AI catalog sample". The app's
  name is defined in the `android:label` attribute under the `<application>`
  element.

> [!NOTE]
> **Note:** If multiple projected activities are defined with this category, Gemini selects the first one found in the manifest file.

## Create your activity

Next, you'll create a small activity that can display something on the display
glasses whenever the display is turned on.


```kotlin
@OptIn(ExperimentalProjectedApi::class)
class ProjectedMainActivity : ComponentActivity() {

    private var displayController: ProjectedDisplayController? = null
    private var isVisualUiSupported by mutableStateOf(false)
    private var areVisualsOn by mutableStateOf(true)

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        lifecycle.addObserver(object : DefaultLifecycleObserver {
            override fun onDestroy(owner: LifecycleOwner) {
                displayController?.close()
                displayController = null
            }
        })

        initializeGlassesFeatures()

        setContent {
            GlimmerTheme {
                HomeScreen(
                    areVisualsOn = areVisualsOn,
                    isVisualUiSupported = isVisualUiSupported,
                    onClose = { finish() }
                )
            }
        }
    }

    private fun initializeGlassesFeatures() {
        lifecycleScope.launch {
            // Check device capabilities
            val projectedDeviceController = ProjectedDeviceController.create(this@ProjectedMainActivity)
            isVisualUiSupported = projectedDeviceController.capabilities.contains(CAPABILITY_VISUAL_UI)

            val controller = ProjectedDisplayController.create(this@ProjectedMainActivity)
            displayController = controller

            keepScreenOn(controller)

            val observer = GlassesLifecycleObserver(
                context = this@ProjectedMainActivity,
                controller = controller,
                onVisualsChanged = { visualsOn -> areVisualsOn = visualsOn }
            )
            lifecycle.addObserver(observer)

            observePresentationMode(controller)
        }
    }

    private val presentationModeListener =
        Consumer<ProjectedDisplayController.PresentationModeFlags> { presentationModeFlags ->
            areVisualsOn = presentationModeFlags.hasPresentationMode(PresentationMode.VISUALS_ON)
            // Tune visual UI and audio verbosity based on areVisualsOn.
        }

    private suspend fun observePresentationMode(controller: ProjectedDisplayController) {
        repeatOnLifecycle(Lifecycle.State.STARTED) {
            controller.addPresentationModeChangedListener(listener = presentationModeListener)
            try {
                awaitCancellation()
            } finally {
                controller.removePresentationModeChangedListener(presentationModeListener)
            }
        }
    }

    private fun keepScreenOn(controller: ProjectedDisplayController) {
        controller.addLayoutParamsFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
    }

    private fun onActiveInteractionFinished() {
        // Clear FLAG_KEEP_SCREEN_ON as soon as it is no longer needed to save battery.
        displayController?.removeLayoutParamsFlags(
            WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON
        )
    }
}
```

<br />

### Key points about the code

- Opts in to using [opt-in APIs](https://developer.android.com/reference/kotlin/androidx/annotation/RequiresOptIn.md.txt) from the [Jetpack Projected](https://developer.android.com/jetpack/androidx/releases/xr-projected.md.txt) library.
- `ProjectedMainActivity` extends [`ComponentActivity`](https://developer.android.com/reference/kotlin/androidx/activity/ComponentActivity.md.txt), just as you would expect in mobile development.
- Because not all glasses have a display, checks whether the device has a display using [`ProjectedDeviceController`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedDeviceController.md.txt).
- The `setContent` block within the `onCreate` function defines the root of the Composable UI tree for the activity. You'll implement the `HomeScreen` composable using [Jetpack Compose Glimmer](https://developer.android.com/develop/xr/jetpack-xr-sdk/glimmer/whats-included.md.txt).
- Initializes the UI during the activity's [`onCreate`](https://developer.android.com/reference/kotlin/android/app/Activity.md.txt#onCreate(android.os.Bundle)) method (see [projected activity lifecycle](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/support-different-types.md.txt#activity-lifecycle)).
- To prepare for camera-related features that [access the glasses hardware](https://developer.android.com/develop/xr/jetpack-xr-sdk/access-hardware-projected-context.md.txt), [requests hardware permissions](https://developer.android.com/develop/xr/jetpack-xr-sdk/request-hardware-permissions.md.txt) by registering a permissions launcher, defining the `hasCameraPermission` and `requestHardwarePermissions` functions, and checking whether permissions have been granted before calling `initializeGlassesFeatures`.

## Implement the composable

The activity that you created references a `HomeScreen` composable function that
you need to implement. The following code uses [Jetpack Compose Glimmer](https://developer.android.com/develop/xr/jetpack-xr-sdk/glimmer/whats-included.md.txt) to
define a composable that can display some text on the glasses' display:


```kotlin
@Composable
fun HomeScreen(
    areVisualsOn: Boolean,
    isVisualUiSupported: Boolean,
    onClose: () -> Unit,
    modifier: Modifier = Modifier
) {
    Box(
        modifier = modifier
            .surface()
            .focusable(false)
            .fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        if (isVisualUiSupported) {
            ActionCard(
                title = { Text("Android XR") },
                action = {
                    Button(onClick = onClose) {
                        Text("Close")
                    }
                }
            ) {
                if (areVisualsOn) {
                    Text("Hello, Display Glasses!")
                } else {
                    Text("Display is off. Audio guidance active.")
                }
            }
        } else {
            Text("Audio Guidance Mode Active")
        }
    }
}
```

<br />

### Key points about the code

- As you defined in your activity earlier, the `HomeScreen` function includes the composable content that the user sees when the glasses' display is on.
- The Jetpack Compose Glimmer [`Text`](https://developer.android.com/reference/kotlin/androidx/xr/glimmer/Text.composable.md.txt) component displays the text "Hello, AI Glasses!" to the glasses' display.
- The Jetpack Compose Glimmer `Button` closes the activity by calling `finish` through `onClose` in the projected activity.

> [!WARNING]
> **Preview:** Jetpack Compose Glimmer APIs for display glasses are still in early development. [Send us your feedback](https://developer.android.com/develop/xr/support.md.txt#jetpack-xr-sdk-libraries) as you try things out with your app!

## Check whether the glasses are connected

To determine whether a user's glasses are connected to their phone before
launching your activity, use the
[`ProjectedContext.isProjectedDeviceConnected`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedContext.md.txt#isProjectedDeviceConnected(android.content.Context,kotlin.coroutines.CoroutineContext)) method. This method returns
a `Flow<Boolean>` that your app can observe to get real-time updates on the
connection status.

## Start your activity

Now that you've created a basic activity, you can launch it onto your glasses.
Your app must start your activity with specific options that tell the system to
use a [projected context](https://developer.android.com/develop/xr/jetpack-xr-sdk/glasses/support-different-types.md.txt#projected-context), as shown in the following code:


```kotlin
val options = ProjectedContext.createProjectedActivityOptions(context)
val intent = Intent(context, ProjectedMainActivity::class.java)
context.startActivity(intent, options.toBundle())
```

<br />

The [`createProjectedActivityOptions`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedContext.md.txt#createProjectedActivityOptions(android.content.Context)) method in [`ProjectedContext`](https://developer.android.com/reference/kotlin/androidx/xr/projected/ProjectedContext.md.txt)
generates the necessary options to start your activity in a projected context.
The `context` parameter can be a context from the phone or the glasses device.

## Next steps

Check out all the [features in Jetpack Compose Glimmer](https://developer.android.com/develop/xr/jetpack-xr-sdk/glimmer/whats-included.md.txt), and [send us your
feedback](https://developer.android.com/develop/xr/support#jetpack-xr-sdk-libraries) as you try out glanceable UI with your app.