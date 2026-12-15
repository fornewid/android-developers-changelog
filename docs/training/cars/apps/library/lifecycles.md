---
title: https://developer.android.com/training/cars/apps/library/lifecycles
url: https://developer.android.com/training/cars/apps/library/lifecycles
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

The [`Session`](https://developer.android.com/reference/androidx/car/app/Session.md.txt) and [`Screen`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt) classes implement the [`LifecycleOwner`](https://developer.android.com/reference/androidx/lifecycle/LifecycleOwner.md.txt)
interface. As the user interacts with the app, lifecycle callbacks of your
`Session` and `Screen` objects are invoked, as illustrated in Figures 1 and 2.

## CarAppService and Session lifecycles

To learn more, see the [`Session.getLifecycle`](https://developer.android.com/reference/androidx/car/app/Session.md.txt#getLifecycle()) method.
![Session lifecycle diagram showing transitions between CREATED, STARTED, RESUMED, and DESTROYED states.](https://developer.android.com/static/images/training/cars/carappservice-session-lifecycle.png) **Figure 1**. Session lifecycle.

## Screen lifecycle

To learn more, see [`Screen.getLifecycle`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt#getLifecycle()) method.
![Screen lifecycle diagram showing transitions as screens are pushed onto and popped from the screen stack.](https://developer.android.com/static/images/training/cars/screen-lifecycle.png) **Figure 2**. Screen lifecycle.

## Observe Session and Screen lifecycles

Attach a [`DefaultLifecycleObserver`](https://developer.android.com/reference/androidx/lifecycle/DefaultLifecycleObserver.md.txt) to `Session.lifecycle` or
`Screen.lifecycle` to manage resources predictably across state transitions:

- Use the `Session` lifecycle to manage long-lived resources shared across screens, such as registering a [`SurfaceCallback`](https://developer.android.com/reference/androidx/car/app/SurfaceCallback.md.txt) in `onCreate`, forwarding `onStart`, `onResume`, `onPause`, and `onStop` to an embedded map view, and tearing down the surface and removing the lifecycle observer in `onDestroy`.
- Use `Screen` lifecycle to synchronize screen-specific state when a screen becomes visible, for example, updating map markers or camera focus in `onResume` so popping back from a detail screen automatically restores the previous screen's map state.