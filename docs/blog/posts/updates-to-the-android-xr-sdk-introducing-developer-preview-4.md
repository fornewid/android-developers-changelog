---
title: https://developer.android.com/blog/posts/updates-to-the-android-xr-sdk-introducing-developer-preview-4
url: https://developer.android.com/blog/posts/updates-to-the-android-xr-sdk-introducing-developer-preview-4
source: md.txt
---

> Documentation index: https://developer.android.com/blog/llms.txt

[Product News](https://developer.android.com/blog/categories/product-news.md.txt)

# Updates to the Android XR SDK: Introducing Developer Preview 4

5 min read ![](https://developer.android.com/static/blog/assets/Google_For_Developers_Android_Text_Strapi_2000x1000_2d4221d884_2cdxMf.webp) 19 May 2026 [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt) \& [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt) Today we're excited to launch Developer Preview 4 of the Android XR SDK, continuing our focus on unifying cross-device development for headsets, wired XR glasses, and [intelligent eyewear](https://blog.google/products-and-platforms/platforms/android/android-xr-io-2026). To keep our platform intuitive, we are adopting more descriptive naming for our form factors, where AI glasses are now audio glasses and display AI glasses are now display glasses, with these changes appearing in our documentation starting today.

This release is packed with updates that help you build incredible experiences for XR devices, enable deeper immersive experiences on XR headsets, and streamline the path for creating augmented experiences on audio and display glasses. Also, our core libraries---including XR Runtime, Jetpack SceneCore, and ARCore for Jetpack XR--- will be officially moving to Beta soon!

To give you early access to hardware and resources for building immersive and augmented experiences on upcoming devices---like display and audio glasses and XREAL's Project Aura --- we're announcing the [Android XR Developer Catalyst Program](https://goo.gle/Catalyst_IO26). Learn more and [start your application](http://g.co/dev/catalyst) today.

## Building Augmented Experiences for Audio and Display Glasses

Starting out with our libraries for augmented experiences, Developer Preview 4 introduces new APIs that help you create and test your apps.

### Jetpack Projected: Device Availability and ProjectedTestRule APIs

The Jetpack Projected library helps bridge app experiences from the phone to the user's field of view. We've added the [Device Availability API,](https://developer.android.com/develop/xr/jetpack-xr-sdk/ai-glasses/check-availability) which consolidates wear state and connectivity signals into standard Android [`Lifecycle.State`](https://developer.android.com/reference/kotlin/androidx/lifecycle/Lifecycle.State.md.txt) values. This lets you adjust your applications behavior based on whether the device is worn.

```kotlin
val xrDevice = XrDevice.getCurrentDevice(projectedContext)

// Observe the device lifecycle flow
xrDevice.getLifecycle().currentStateFlow
    .collect { state ->
        when (state) {
            Lifecycle.State.STARTED -> { /* Device is available (worn) */ }
            Lifecycle.State.CREATED -> { /* Device is unavailable (not worn) */ }
            Lifecycle.State.DESTROYED -> { /* Device is DISCONNECTED */ }
        }
    }
```

To simplify testing, the new [`ProjectedTestRule`](https://developer.android.com/reference/kotlin/androidx/xr/projected/testing/ProjectedTestRule.md.txt) API in the projected-testing artifact automates the setup of projected test environments. This helps you write clean, reliable unit tests without the boilerplate code.

```kotlin
// from the 'androidx.xr.projected:projected-testing:1.0.0-alpha07' artifact
@get:Rule
val projectedTestRule = ProjectedTestRule()

@Test
fun testProjectedContextInitialization() {
    // by default, ProjectedTestRule automatically creates and connects
    // a projected device before each test
    val projectedContext = ProjectedContext.createProjectedDeviceContext(context)

    // assert the projected context is successfully initialized
    assertThat(projectedContext).isNotNull()
}
```

### Jetpack Compose Glimmer: Google Sans Flex and new components

Our UI library for display glasses, Jetpack Compose Glimmer, now includes [Google Sans Flex](https://fonts.google.com/specimen/Google+Sans+Flex) for improved legibility on optical see-through displays. We've also added several interactive components:

- [Stacks](https://developer.android.com/develop/xr/jetpack-xr-sdk/jetpack-compose-glimmer/vertical-stacks): Designed for touchpad-optimized groups, showing one item at a time.
- [Title Chips](https://developer.android.com/develop/xr/jetpack-xr-sdk/jetpack-compose-glimmer/title-chips): Provides categorization and context for content cards.

![](https://developer.android.com/static/blog/assets/glimmer_1_8146fe1828_Z1dfgEd.webp)

## Building Immersive Experiences for XR Headsets and Wired XR Glasses

If you're looking to build fully immersive experiences for XR Headsets and wired XR Glasses, we have several big updates.

### Beta Transition \& Modern Architecture

XR Runtime, Jetpack SceneCore, and the ARCore for Jetpack XR perception features ([Depth Maps](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/depth.md.txt), [Eye/Hand Tracking](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/face.md.txt), Hit Testing, and [Spatial Anchors](https://developer.android.com/develop/xr/jetpack-xr-sdk/arcore/anchors.md.txt)) will soon move to Beta, so we've streamlined the Jetpack XR APIs. We've removed legacy Guava and RxJava3 packages in favor of a modern, Kotlin-first architecture.

### Jetpack SceneCore: glTF and Custom Meshes

We're expanding 3D model capabilities by adding the ability to fine tune 3D models and access specific nodes with a 3D model. Using [GltfModelNode](https://developer.android.com/reference/androidx/xr/scenecore/GltfModelNode.md.txt), you can modify properties like pose, materials, and textures, and even run [animations](https://developer.android.com/reference/kotlin/androidx/xr/scenecore/GltfAnimation.md.txt) for specific nodes.

```kotlin
// Create a new PBR material
pbrMaterial = KhronosPbrMaterial.create(
    session = xrSession,
    alphaMode = AlphaMode.OPAQUE
)

// Load a texture.
val texture = Texture.create(
    session = xrSession,
    path = Path("textures/texture_name.png")
)

// Apply the texture and configure occlusion to define how the material handles ambient lighting.
pbrMaterial.setOcclusionTexture(
    texture = texture,
    strength = 0.5f
)

// Access the hierarchy of nodes within the model entity.
val entityNodes = entity.nodes

// Find the specific node to apply the material override.
val myEntityNode = entityNodes.find { it.name == "node_name" }

// Apply the PBR material to the node.
myEntityNode?.setMaterialOverride(
   material = newMaterial
)
```

We're also bringing Custom Meshes to SceneCore. Custom meshes let you build geometry on the fly programmatically, which is ideal for creating custom 3D models. This feature will launch as experimental, so try it out and let us know what you think!

```kotlin
// Create the mesh
val roadMesh =
    CustomMesh.BuilderFromMeshData(session, roadVertexLayout)
        .addVertexData(ByteBufferRegion(roadDataBuffer, 0, vertexDataSize))
        .setIndexData(ByteBufferRegion(roadDataBuffer, vertexDataSize, indexDataSize))
        .setTopology(MeshSubsetTopology.TRIANGLES)
        .build()

// Define the material
val roadMaterial = KhronosPbrMaterial.create(session, AlphaMode.OPAQUE)

// Instantiate the entity using the custom mesh and material
val roadEntity =
    MeshEntity.create(
        session,
        roadMesh,
        listOf(roadMaterial),
        pose = roadPose,
    )
```

### Compose for XR: Native glTF Support

We now have native glTF support directly in Compose for XR with [SpatialGltfModel](https://developer.android.com/reference/kotlin/androidx/xr/compose/subspace/SpatialGltfModel.composable.md.txt). Use this along with [SpatiallGltfModelState](https://developer.android.com/reference/kotlin/androidx/xr/compose/subspace/SpatialGltfModelState.md.txt#SpatialGltfModelState(androidx.xr.compose.subspace.SpatialGltfModelSource)) to access [nodes](https://developer.android.com/reference/kotlin/androidx/xr/compose/subspace/SpatialGltfModelState.md.txt#nodes()) and [animations](https://developer.android.com/reference/kotlin/androidx/xr/compose/subspace/SpatialGltfModelState.md.txt#animations()) in the glTF model, or use them to add textures and materials to your 3D models.

```kotlin
val myGltfModelState = rememberSpatialGltfModelState(
        source = SpatialGltfModelSource.fromPath(
            Paths.get("models/my_animated_model.glb")
        )
    )

    val myGltfAnimation =
        myGltfModelState.animations.find { it.name == "animation_name" }

    DisposableEffect(myGltfAnimation) {
        myGltfAnimation?.loop()

        onDispose {
            myGltfAnimation?.stop()
        }
    }

    SpatialGltfModel(state = myGltfModelState, modifier = modifier)
```

### ARCore for Jetpack XR: Geospatial API Preview for Wired XR Glasses

We're also providing an early preview of the Geospatial API for wired XR Glasses in ARCore for Jetpack XR. This update enables high-precision anchoring of digital content tied to real-world locations in over 87 countries.

By combining ARCore's Visual Positioning System (VPS) with the reasoning and audio capabilities of the Gemini Live API, you can create contextually aware experiences that understand both the location and position of your user. Imagine building an immersive, AI-guided walking tour that provides real-time audio descriptions of nearby places, seamlessly blending digital information with the physical environment.

## Start Building the Future Today

It's an amazing time to develop for Android XR. With the Jetpack XR SDK moving to Beta soon and a robust set of new tools at your fingertips, explore each of the following areas to get your app's experiences ready for XR!

### Read the documentation, explore the samples, and check out the XR experiments

Head to the [official Android Developer site](http://developer.android.com/xr) for full technical guides, API reference, and instructions on setting up the new emulator. Get inspired with our samples and experiments. See how we've used these APIs to build immersive spatial layouts, load 3D models, explore spatial audio, and more!

- [Visit the Android XR webpage](http://developer.android.com/xr)
- [Explore XR samples](https://developer.android.com/develop/xr/samples)
- [Explore XR experiments](https://developer.android.com/develop/xr/experiments)

### Check out what's new for game engines

We've added official support for [Unreal Engine](https://www.unrealengine.com/) and [Godot](https://godotengine.org/), and we've launched two new tools to accelerate development for Android XR with Unity and the [Android XR Interaction Framework](https://developer.android.com/xr/axrif). And, based on your feedback, we are introducing the [Android XR Engine Hub](https://developer.android.com/xr/engine-hub) to allow you to run your experiences directly from your preferred engine,

- [Read the blog post about what's new for Android XR and game engines](https://android-developers.googleblog.com/2026/05/android-xr-updates-unity-unreal-godot.html)

### Apply for the [Android XR Developer Catalyst Program](http://g.co/dev/catalyst)

Don't miss your chance to build for the latest Android XR hardware. Apply today for the opportunity to gain access to pre-release hardware, including our audio and display glasses prototype and XREAL's Project Aura.

[Learn more and apply today](http://g.co/dev/catalyst)

We look forward to seeing the amazing XR experiences you build as we move toward the launch of more Android XR devices later this year!

Explore this announcement and all Google I/O 2026 updates on [io.google](https://io.google/2026/?utm_source=blogpost&utm_medium=pr&utm_campaign=devblogs&utm_content).
- [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
- [#Developer Preview](https://developer.android.com/blog/topics/developer-preview.md.txt)
- [#Unity](https://developer.android.com/blog/topics/unity.md.txt)
- [#Google I/O](https://developer.android.com/blog/topics/google-i-o.md.txt)
Written by:

-

  ## [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)

  ###### Developer Relations Engineer

  [read_more
  View profile](https://developer.android.com/blog/authors/amy-zeppenfeld) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp) ![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)
-

  ## [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)

  ###### Group Product Manager

  [read_more
  View profile](https://developer.android.com/blog/authors/stevan-silva) ![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp) ![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)
Continue reading
- ![](https://developer.android.com/static/blog/assets/image_7_41c39ddd7d_Z1jLBOK.webp) [![View Loryn Hairston's profile](https://developer.android.com/static/blog/assets/unnamed_13_777347786d_24gdiI.webp)](https://developer.android.com/blog/authors/loryn-hairston.md.txt)[![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Start building audio experiences for intelligent eyewear today](https://developer.android.com/blog/posts/start-building-audio-experiences-for-intelligent-eyewear-today.md.txt)

  [Loryn Hairston](https://developer.android.com/blog/authors/loryn-hairston.md.txt), [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt)


  Android XR unlocks an exciting way to build helpful audio experiences using the Android tools and code patterns you already know. And today, Gentle Monster and Warby Parker Intelligent Eyewear collections are available for purchase.
  December 10, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/Android_XR_beta_release_Strapi_a23ed1d892_2wR9tl.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Greg Underwood's profile](https://developer.android.com/static/blog/assets/PXL_20260813_200301431_PORTRAIT_7a5276fd7a_Au7Pf.webp)](https://developer.android.com/blog/authors/greg-underwood.md.txt)[![View Yasmine Evjen's profile](https://developer.android.com/static/blog/assets/unnamed_3_41b10aa98e_ZXr0BV.webp)](https://developer.android.com/blog/authors/yasmine-evjen.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Jetpack XR SDK core libraries reach beta: The next milestone for Android XR](https://developer.android.com/blog/posts/jetpack-xr-sdk-core-libraries-reach-beta-the-next-milestone-for-android-xr.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Greg Underwood](https://developer.android.com/blog/authors/greg-underwood.md.txt), [Yasmine Evjen](https://developer.android.com/blog/authors/yasmine-evjen.md.txt)


  Since introducing the Android XR SDK, developers have transformed their ideas into innovative immersive experiences across headsets and wired XR glasses.
  August 18, 2026 2 min read
  - [#Jetpack XR SDK](https://developer.android.com/blog/topics/jetpack-xr-sdk.md.txt)
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Android XR SDK](https://developer.android.com/blog/topics/android-xr-sdk.md.txt)
  - +1 ↩
- ![](https://developer.android.com/static/blog/assets/ABL_149_Strapi_A2_B_8fa837edce_1zewyL.webp) [![View Amy Zeppenfeld's profile](https://developer.android.com/static/blog/assets/IO_69af575bf3_ZUTGe6.webp)](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [Build for an expanding lineup of Android XR devices with production-ready tools from Android Developer Summit](https://developer.android.com/blog/posts/build-android-xr-devices-tools.md.txt)

  [Amy Zeppenfeld](https://developer.android.com/blog/authors/amy-zeppenfeld.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From full immersion at home to glanceable experiences on the go, building on Android XR lets you meet users at any moment across the entire spectrum of spatial applications. At Android Developer Summit, we marked an exciting milestone with the launch of XREAL AURA.
  November 6, 2026 3 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
- ![](https://developer.android.com/static/blog/assets/MM_Android_XR_Meta_a489e757ed_Z1JMs6H.webp) [![View Stevan Silva's profile](https://developer.android.com/static/blog/assets/Stevan_Silva_7661118077_ZaY4rR.webp)](https://developer.android.com/blog/authors/stevan-silva.md.txt)[![View Vinny DaSilva's profile](https://developer.android.com/static/blog/assets/unnamed_5_cdab7ecfba_Z1iwWr5.webp)](https://developer.android.com/blog/authors/vinny-da-silva.md.txt) [Product News](https://developer.android.com/blog/categories/product-news.md.txt)

  ## [What's New in Android XR: Tooling, Engine Support, and Ecosystem Updates](https://developer.android.com/blog/posts/what-s-new-in-android-xr-tooling-engine-support-and-ecosystem-updates.md.txt)

  [Stevan Silva](https://developer.android.com/blog/authors/stevan-silva.md.txt), [Vinny DaSilva](https://developer.android.com/blog/authors/vinny-da-silva.md.txt)


  From augmented overlays to fully immersive environments, the Android XR ecosystem is expanding rapidly, with the Samsung Galaxy XR already available today.
  June 15, 2026 2 min read
  - [#Android XR](https://developer.android.com/blog/topics/android-xr.md.txt)
  - [#Developer Preview 4](https://developer.android.com/blog/topics/developer-preview-4.md.txt)
Stay in the loop


Get the latest Android development insights delivered to your inbox
weekly.
[mail
Subscribe](https://developer.android.com/subscribe) ![A 3D illustration of the Android mascot, wearing a jetpack that's emitting a large cloud of bubbles](https://developer.android.com/static/blog/assets/rocket-android.CVJQZOf1_1zVtXW.webp)