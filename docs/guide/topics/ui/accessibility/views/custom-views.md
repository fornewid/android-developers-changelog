---
title: https://developer.android.com/guide/topics/ui/accessibility/views/custom-views
url: https://developer.android.com/guide/topics/ui/accessibility/views/custom-views
source: md.txt
---

> Documentation index: https://developer.android.com/guide/topics/ui/accessibility/llms.txt

[Concepts and Jetpack Compose implementation](https://developer.android.com/guide/topics/ui/accessibility/composables)

If your application requires a
[custom view component](https://developer.android.com/guide/topics/ui/custom-components),
you must make the view more accessible. The following steps can improve your custom view's
accessibility, as described on this page:

- Handle directional controller clicks.
- Implement accessibility API methods.
- Send `AccessibilityEvent` objects specific to your custom view.
- Populate `AccessibilityEvent` and `AccessibilityNodeInfo` for your view.

## Handle directional controller clicks

On most devices, clicking a view using a directional controller sends a
`KeyEvent` with
`KEYCODE_DPAD_CENTER`
to the view currently in focus. All standard Android views handle
`KEYCODE_DPAD_CENTER` appropriately. When building a custom
`View`
control, make sure this event has the same effect as tapping the view on the touchscreen.

Your custom control must treat the
`KEYCODE_ENTER`
event the same as `KEYCODE_DPAD_CENTER`. This makes interactions with a full keyboard
easier for users.

> [!NOTE]
> **Note:** If your view uses `ImeAction`, it must handle `KEYCODE_DPAD_CENTER` and `KEYCODE_ENTER` the same way it handles the `ImeAction`.

## Implement accessibility API methods

Accessibility events are messages about users' interactions with your app's visual interface
components. These messages are handled by [accessibility services](https://developer.android.com/guide/topics/ui/accessibility/services), which
use the information in these events to produce supplemental feedback and prompts. The accessibility
methods are part of the `View` and
`View.AccessibilityDelegate`
classes. The methods are as follows:
`dispatchPopulateAccessibilityEvent()` The system calls this method when your custom view generates an accessibility event. The default implementation of this method calls `onPopulateAccessibilityEvent()` for this view and then the `dispatchPopulateAccessibilityEvent()` method for each child of this view. `onInitializeAccessibilityEvent()` The system calls this method to obtain additional information about the state of the view beyond text content. If your custom view provides interactive control beyond a simple `TextView` or `Button`, override this method and set the additional information about your view---such as password field type, checkbox type, or states that provide user interaction or feedback into the event---using this method. If you override this method, call its super implementation and only modify properties that are not set by the super class. `onInitializeAccessibilityNodeInfo()` This method provides accessibility services with information about the state of the view. The default `View` implementation has a standard set of view properties, but if your custom view provides interactive control beyond a simple `TextView` or `Button`, override this method and set the additional information about your view into the `AccessibilityNodeInfo` object handled by this method. `onPopulateAccessibilityEvent()` This method sets the spoken text prompt of the `AccessibilityEvent` for your view. It is also called if the view is a child of a view that generates an accessibility event.

> [!NOTE]
> **Note:** Modifying additional attributes beyond the text within this method potentially overwrites properties set by other methods. While you can modify attributes of the accessibility event with this method, limit these changes to text content, and use the `onInitializeAccessibilityEvent()` method to modify other properties of the event. Also, if your implementation of this event completely overrides the output text without letting other parts of your layout to modify its content, then don't call the super implementation of this method in your code.

`onRequestSendAccessibilityEvent()` The system calls this method when a child of your view generates an `AccessibilityEvent`. This step lets the parent view amend the accessibility event with additional information. Implement this method only if your custom view can have child views and if the parent view can provide context information to the accessibility event that is useful to accessibility services.

`sendAccessibilityEvent()`
:   The system calls this method when a user takes action on a view. The event is classified with
    a user action type, such as `TYPE_VIEW_CLICKED`. In general, you must send an
    `AccessibilityEvent` whenever the content of your custom view changes.

`sendAccessibilityEventUnchecked()`
:   This method is used when the calling code needs to directly control the check for
    accessibility being enabled on the device
    (`AccessibilityManager.isEnabled()`).
    If you implement this method, perform the call as if accessibility is enabled, regardless of the
    system setting. You typically don't need to implement this method for a custom view.