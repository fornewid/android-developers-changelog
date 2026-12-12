---
title: https://developer.android.com/training/cars/apps/library
url: https://developer.android.com/training/cars/apps/library
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Use the Android for Cars App Library, [androidx.car.app](https://developer.android.com/jetpack/androidx/releases/car-app.md.txt), to bring your
[navigation](https://developer.android.com/training/cars/apps/navigation.md.txt), [point of interest (POI)](https://developer.android.com/training/cars/apps/poi.md.txt), [Internet of Things (IoT)](https://developer.android.com/training/cars/apps/iot.md.txt),
and [weather](https://developer.android.com/training/cars/apps/weather.md.txt) apps to the car. The library provides a set of templates
designed to meet driver distraction standards and to address details such as the
variety of car screen factors and input modalities.

This guide provides an overview of the library's key features and concepts and
walks you through the process of setting up a basic app.
[![](https://developer.android.com/static/images/picto-icons/code.svg) Codelab Learn Car App Library fundamentals](https://developer.android.com/codelabs/car-app-library-fundamentals)

> [!IMPORTANT]
> **Important:** Google takes driver distraction very seriously. Your app must belong to one of the supported categories and meet specific design requirements before it can be listed on Google Play for Android Auto and Android Automotive OS. By adhering to these requirements, you can make it easier to build and test your app. For more information, see [Android app quality for cars](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt).

## Before you begin

1. Review the [Design for Driving](https://developer.android.com/design/ui/cars/guides/foundations/design-principles.md.txt) pages specific to the Car App Library:

   - [Navigation apps](https://developer.android.com/design/ui/cars/guides/app-types/navigation-apps.md.txt) and [other driving-related apps](https://developer.android.com/design/ui/cars/guides/app-types/other-apps.md.txt) category overviews
   - [Build apps with templates](https://developer.android.com/design/ui/cars/guides/foundations/overview.md.txt) overview
   - [Building blocks](https://developer.android.com/design/ui/cars/guides/templates/overview.md.txt) specific to Templates and [Template components](https://developer.android.com/design/ui/cars/guides/components/overview.md.txt)
   - [Sample flows](https://developer.android.com/design/ui/cars/guides/flows/overview.md.txt) that demonstrate common user experience (UX) patterns
   - [Templated app requirements](https://developer.android.com/design/ui/cars/guides/ux-requirements/overview.md.txt#ux-requirements)
2. Review the [Terms and concepts](https://developer.android.com/training/cars/apps/library/glossary-concepts.md.txt) and learn how to
   [Customize your app](https://developer.android.com/training/cars/apps/library/customization.md.txt).

3. Become familiar with the [Android Auto System UI](https://docs.partner.android.com/drivingux/android-auto/product-experience/system-ui/overview) and
   [Android Automotive OS design](https://docs.partner.android.com/drivingux/automotive-os/design-frameworks/overview).

4. See the [Release Notes](https://developer.android.com/jetpack/androidx/releases/car-app.md.txt).

5. See the [Code samples](https://github.com/android/car-samples/tree/main/car_app_library).