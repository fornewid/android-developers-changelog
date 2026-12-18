---
title: https://developer.android.com/develop/ui/compose/documentation
url: https://developer.android.com/develop/ui/compose/documentation
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/llms.txt

Jetpack Compose is the modern toolkit for building Android UI, simplifying the
development of apps that adapt to any display size.

- [Overview](https://developer.android.com/compose): See the resources available to Compose developers.
- [Tutorial](https://developer.android.com/develop/ui/compose/tutorial): Get started with Compose by building a basic UI.
- [Quick Guides](https://developer.android.com/develop/ui/compose/quick-guides): Try out our fast and focused guides, designed to get you to your goal as quickly as possible.

## Foundation

- [Thinking in Compose](https://developer.android.com/develop/ui/compose/mental-model.md.txt): How the declarative approach of Compose is different from the view-based approach you may have used in the past. Build a mental model of working with Compose.
- [Managing state](https://developer.android.com/develop/ui/compose/state.md.txt): Setting and using state in your Compose app.
- [Lifecycle of composables](https://developer.android.com/develop/ui/compose/lifecycle.md.txt): Lifecycle of a composable, and how Compose determines whether it needs to be redrawn.
- [Modifiers](https://developer.android.com/develop/ui/compose/modifiers.md.txt): Use modifiers to augment or decorate your composables.
- [Side-effects in Compose](https://developer.android.com/develop/ui/compose/side-effects.md.txt): Ways to manage side-effects.
- [Jetpack Compose Phases](https://developer.android.com/develop/ui/compose/phases.md.txt): The steps Compose goes through to render your app's UI, and how to use that information to write efficient code.
- [Architectural layering](https://developer.android.com/develop/ui/compose/layering.md.txt): The architectural layers that make up Jetpack Compose and the core principles that informed the design of Compose.
- [Performance](https://developer.android.com/develop/ui/compose/performance.md.txt): Avoid the common programming pitfalls that can degrade app performance.
- [Semantics in Compose](https://developer.android.com/develop/ui/compose/accessibility/semantics.md.txt): The semantics tree, which organizes your UI in a way that can be used by accessibility services and testing frameworks.
- [Locally scoped data with CompositionLocal](https://developer.android.com/develop/ui/compose/compositionlocal.md.txt): Use `CompositionLocal` to pass data through the composition.

## Adaptive UI

- [Build adaptive apps](https://developer.android.com/develop/adaptive-apps): Learn the core principles of creating layouts optimized for any display size, including phones, tablets, foldables, and more.
- [Apply proven layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts.md.txt): Use canonical layouts like list-detail and supporting pane for optimized apps on large screens.
- [Adaptive navigation](https://developer.android.com/develop/adaptive-apps/guides/build-adaptive-navigation.md.txt): Implement navigation patterns that automatically adjust to the available display space.

## Development environment

- [Android Studio with Compose](https://developer.android.com/develop/ui/compose/setup.md.txt): How to set up your development environment to use Compose.
- [Tooling for Compose](https://developer.android.com/develop/ui/compose/tooling.md.txt): Android Studio's new features to support Compose.
- [Kotlin for Compose](https://developer.android.com/develop/ui/compose/kotlin.md.txt): Kotlin-specific idioms work with Compose.
- [Compare Compose and view metrics](https://developer.android.com/develop/ui/compose/migrate/compare-metrics.md.txt): How migrating to Compose can affect your app's APK size and runtime performance.
- [Bill of Materials](https://developer.android.com/develop/ui/compose/bom.md.txt): Manage all your Compose dependencies by specifying only the BOM's version.

## Design

- [Layouts](https://developer.android.com/develop/ui/compose/layouts.md.txt): Compose layout components and how to design your own.
  - [Layout basics](https://developer.android.com/develop/ui/compose/layouts/basics.md.txt): The building blocks for a straightforward app UI.
  - [Material Components and layouts](https://developer.android.com/develop/ui/compose/components): Material components and layouts in Compose.
  - [Custom layouts](https://developer.android.com/develop/ui/compose/layouts/custom.md.txt): Take control of your app's layout and design a custom layout of your own.
  - [Alignment lines](https://developer.android.com/develop/ui/compose/layouts/alignment-lines.md.txt): Create custom alignment guides to precisely align and position your UI elements.
  - [Intrinsic measurements](https://developer.android.com/develop/ui/compose/layouts/intrinsic-measurements.md.txt): How to query for information about child elements before measuring them because Compose measures UI elements only once per pass.
  - [ConstraintLayout](https://developer.android.com/develop/ui/compose/layouts/constraintlayout.md.txt): Use `ConstraintLayout` in your Compose UI.
- [Design Systems](https://developer.android.com/develop/ui/compose/designsystems.md.txt): Implement a design system and give your app a consistent look and feel.
  - [Material Design 3](https://developer.android.com/develop/ui/compose/designsystems/material3.md.txt): Implement Material You with the Compose implementation of [Material Design 3](https://m3.material.io/).
  - [Migrating from Material 2 to Material 3](https://developer.android.com/develop/ui/compose/designsystems/material2-material3.md.txt): Migrate your app from Material Design 2 to Material Design 3 in Compose.
  - [Material Design 2](https://developer.android.com/develop/ui/compose/designsystems/material.md.txt): Customize the Compose implementation of [Material Design 2](https://material.io/) to fit your product's brand.
  - [Custom design systems](https://developer.android.com/develop/ui/compose/designsystems/custom.md.txt): Implement a custom design system in Compose and adapt existing Material Design composables for the new design system.
  - [Anatomy of a theme](https://developer.android.com/develop/ui/compose/designsystems/anatomy.md.txt): Lower-level constructs and APIs used by `MaterialTheme` and custom design systems.
- [Lists and grids](https://developer.android.com/develop/ui/compose/lists.md.txt): Compose options for managing and displaying lists and grids of data.
- [Text](https://developer.android.com/develop/ui/compose/text.md.txt): Main options in Compose for displaying and editing text.
- [Graphics](https://developer.android.com/develop/ui/compose/graphics.md.txt): Compose features for building and working with custom graphics.
- [Animation](https://developer.android.com/develop/ui/compose/animation/introduction): Compose options for animating your UI elements.
- [Gestures](https://developer.android.com/develop/ui/compose/touch-input/pointer-input.md.txt): Build a Compose UI that detects and interacts with user gestures.
- [Handling user interactions](https://developer.android.com/develop/ui/compose/touch-input/user-interactions/handling-interactions.md.txt): How Compose abstracts low-level input into higher-level interactions so you can customize how your components respond to user actions.

## Adopting Compose

- [Migrate view-based apps](https://developer.android.com/develop/ui/compose/migrate/migrate-xml-views-to-jetpack-compose.md.txt): Migrate your view-based app to Compose.
  - [Migration strategy](https://developer.android.com/develop/ui/compose/migrate/strategy.md.txt): How to safely and incrementally introduce Compose into your codebase.
  - [Interoperability APIs](https://developer.android.com/develop/ui/compose/migrate/interoperability-apis.md.txt): Compose APIs to help you combine Compose with a view-based UI.
  - [Other considerations](https://developer.android.com/develop/ui/compose/migrate/other-considerations.md.txt): Theming, architecture, testing, and other considerations while migrating your view-based app to Compose.
- [Compose and other libraries](https://developer.android.com/develop/ui/compose/libraries.md.txt): How to use view-based libraries in your Compose content.
- [Compose architecture](https://developer.android.com/develop/ui/compose/architecture.md.txt): Implement the unidirectional flow pattern in Compose, implement events and state holders, and work with `ViewModel` in Compose.
- [Navigation](https://developer.android.com/guide/navigation.md.txt#framework-options): Use `NavController` to integrate the Navigation component with your Compose UI.
- [Resources](https://developer.android.com/develop/ui/compose/resources.md.txt): Work with your app's resources in your Compose code.
- [Accessibility](https://developer.android.com/develop/ui/compose/accessibility.md.txt): Accommodate users with accessibility requirements.
- [Testing](https://developer.android.com/develop/ui/compose/testing.md.txt): Test your Compose code.
  - [Testing cheat sheet](https://developer.android.com/develop/ui/compose/testing/testing-cheatsheet.md.txt): A quick reference of useful Compose testing APIs.

## Additional resources

- [Get setup](https://developer.android.com/develop/ui/compose/setup.md.txt)
- [Curated learning pathway](https://developer.android.com/courses/jetpack-compose/course)
- [Compose API guidelines](https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md)
- [API reference](https://developer.android.com/reference/kotlin/androidx/compose)
- [Codelabs](https://goo.gle/compose-codelabs)
- [Sample apps](https://github.com/android/compose-samples)
- [Videos](https://www.youtube.com/user/androiddevelopers/search?query=%23jetpackcompose)

## Recommended for you

- Note: link text is displayed when JavaScript is off
- [Locally scoped data with CompositionLocal](https://developer.android.com/develop/ui/compose/compositionlocal.md.txt)
- [Other considerations](https://developer.android.com/develop/ui/compose/migrate/other-considerations.md.txt)
- [Anatomy of a theme in Compose](https://developer.android.com/develop/ui/compose/designsystems/anatomy.md.txt)