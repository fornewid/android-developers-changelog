---
title: https://developer.android.com/training/cars/apps/library/refresh-template
url: https://developer.android.com/training/cars/apps/library/refresh-template
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Templates in the Car App Library are immutable snapshots sent to the host.
When a property or local state variable changes in your `Screen` class, the
car display doesn't update until you call [`Screen.invalidate`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt#invalidate()). When you
call `invalidate`, the host calls back into your app's
[`Screen.onGetTemplate`](https://developer.android.com/reference/androidx/car/app/Screen.md.txt#onGetTemplate()) method to retrieve a new template reflecting the
updated state.

When refreshing a `Screen`, it's important to understand the specific content
in the template that can be updated so the host doesn't count the new template
against the template quota. To learn more, see [Template restrictions](https://developer.android.com/training/cars/apps/library/template-restrictions.md.txt).

We recommend that you structure your screens to have a one-to-one mapping
between a `Screen` and the type of template it returns through its
`onGetTemplate` implementation.