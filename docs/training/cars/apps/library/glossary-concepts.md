---
title: https://developer.android.com/training/cars/apps/library/glossary-concepts
url: https://developer.android.com/training/cars/apps/library/glossary-concepts
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Apps built with the Android for Cars App Library follow a client-host
architecture. Your app acts as the client, providing structured data models and
templates to a host app, such as Android Auto on mobile devices, or the Google
Automotive App Host system app on Android Automotive OS. The host renders the UI
on the car display to meet driver distraction guidelines and adapt across screen
sizes and input modalities.

A single `CarAppService` can create multiple `Session` instances (for example,
one for the main display and another for an instrument cluster display), and
each `Session` manages its own stack of `Screen` instances.
![Client-host architecture diagram showing the car display communicating with the host, which connects to CarAppService, which manages multiple Session instances, each with its own stack of Screen instances.](https://developer.android.com/static/training/cars/images/cal-client-host-architecture.png) **Figure 1.** Client-host architecture of a Car App Library app.

The following terminology and concepts are used throughout these guides.

`CarAppService`
:   [`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt) is an abstract [`Service`](https://developer.android.com/reference/android/app/Service.md.txt) class that your app
    must implement and export to be discovered and managed by the host.
    Your app's `CarAppService` uses [`createHostValidator`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#createHostValidator()) to validate that
    a host connection can be trusted and, subsequently, uses
    [`onCreateSession`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#onCreateSession(androidx.car.app.SessionInfo)) to provide [`Session`](https://developer.android.com/reference/androidx/car/app/Session.md.txt) instances for each
    connection.

Host

:   The host is the backend component that implements the functionality offered
    by the library's APIs so your app can run in the car. The host provides a
    range of services, from discovering your app and managing its lifecycle to
    converting your models into views and notifying your app of user
    interactions.

    On mobile devices, this host is implemented by Android Auto. On Android
    Automotive OS, this host is installed as a system app (the Google Automotive
    App Host).

Models and templates

:   The user interface is represented by a graph of model objects you can
    arrange together in different ways, per the template to which they belong.
    Templates are a subset of the models that act as a root in the
    graphs.

    Models include the information to be displayed to the user in the
    form of text and images as well as attributes to configure aspects of the
    visual appearance of such information. For example, text colors,
    component shapes, or image sizes. To learn more about styling templates and
    components, see [Customize your app](https://developer.android.com/training/cars/apps/library/customization.md.txt).

    The host converts the models to views that meet driver distraction standards
    and address details such as the variety of car screen factors and input
    modalities.

`Screen`

:   [`Screen`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt) is a class provided by the library that apps implement to
    manage the user interface visible to the user.

    A `Screen` has a [lifecycle](https://developer.android.com/training/cars/apps/library/lifecycles.md.txt#screen-lifecycle) and is used by the app to send the template
    to display when the screen is visible. `Screen` instances can also be pushed
    and popped to and from a [`Screen` stack](https://developer.android.com/training/cars/apps/library/screen-navigation.md.txt) while adhering to
    [template flow restrictions](https://developer.android.com/training/cars/apps/library/template-restrictions.md.txt).

`Session`

:   [`Session`](https://developer.android.com/reference/androidx/car/app/Session.md.txt) is an abstract class that your app must implement and return
    using `CarAppService.onCreateSession`. A `Session` serves as the entry point
    to display information on the car screen. `Session` has a [lifecycle](https://developer.android.com/training/cars/apps/library/lifecycles.md.txt)
    that informs the current state of your app on the car screen, such as when
    your app is visible or hidden.

    When a `Session` is started, such as when the app is first launched, the
    host uses the [`onCreateScreen`](https://developer.android.com/reference/androidx/car/app/Session.md.txt#onCreateScreen(android.content.Intent)) method to ask which initial `Screen`
    to display.

Template restrictions

:   Different templates enforce restrictions in the content of their models. For
    example, list and grid templates impose limits on the number of items that
    can be presented to the user (see [Constraints API](https://developer.android.com/training/cars/apps/library/constraints-api.md.txt)).

    Templates also have restrictions in the way they can be connected to form
    the flow of a task. For example, an app can push up to five templates
    to the screen stack. To learn more, see [Template restrictions](https://developer.android.com/training/cars/apps/library/template-restrictions.md.txt).