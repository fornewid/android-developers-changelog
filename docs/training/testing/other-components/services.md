---
title: https://developer.android.com/training/testing/other-components/services
url: https://developer.android.com/training/testing/other-components/services
source: md.txt
---

> Documentation index: https://developer.android.com/training/testing/llms.txt

If you are implementing a local [`Service`](https://developer.android.com/reference/android/app/Service.md.txt) as a component of your app, you
can create [instrumented tests](https://developer.android.com/training/testing/unit-testing/instrumented-unit-tests) to verify that its behavior is correct.

[AndroidX Test](https://developer.android.com/training/testing.md.txt) provides an API for testing your `Service` objects in
isolation. The [`ServiceTestRule`](https://developer.android.com/reference/androidx/test/rule/ServiceTestRule.md.txt) class is a JUnit 4 rule that starts your
service before your unit test methods run, and shuts down the service after
tests complete. To learn more about JUnit 4 rules, see the [JUnit
documentation](https://github.com/junit-team/junit/wiki/Rules).

> [!NOTE]
> **Note:** The `ServiceTestRule` class does not support testing of [`IntentService`](https://developer.android.com/reference/android/app/IntentService.md.txt) objects. If you need to test an `IntentService` object, you should encapsulate the logic in a separate class and create a corresponding unit test instead.

## Set up your testing environment

Before building your integration test for the service, make sure to configure
your project for instrumented tests, as described in [Set up project for
AndroidX Test](https://developer.android.com/training/testing/set-up-project).

## Create an integration test for services

Your integration test should be written as a JUnit 4 test class. To learn more
about creating JUnit 4 test classes and using JUnit 4 assertion methods, see
[Create an instrumented test class](https://developer.android.com/training/testing/unit-testing/instrumented-unit-tests#create-instrumented).

Create a `ServiceTestRule` instance in your test by using the `@Rule`
annotation.


```kotlin
@get:Rule
val serviceRule = ServiceTestRule()
```

<br />

The following example shows how you might implement an integration test for a
service. The test method `testWithBoundService()` verifies that the app binds
successfully to a local service and that the service interface behaves
correctly.


```kotlin
@Test
@Throws(TimeoutException::class)
fun testWithBoundService() {
    // Create the service Intent.
    val serviceIntent = Intent(
        ApplicationProvider.getApplicationContext<Context>(),
        LocalService::class.java
    ).apply {
        // Data can be passed to the service via the Intent.
        putExtra(SEED_KEY, 42L)
    }

    // Bind the service and grab a reference to the binder.
    val binder: IBinder = serviceRule.bindService(serviceIntent)

    // Get the reference to the service, or you can call
    // public methods on the binder directly.
    val service: LocalService = (binder as LocalService.LocalBinder).getService()

    // Verify that the service is working correctly.
    assertThat(service.getRandomInt(), `is`(any(Int::class.java)))
}
```

<br />

## Additional resources

To learn more about this topic, consult the following additional resources.

### Samples

- [Service Test Code Samples](https://github.com/android/testing-samples/tree/main/integration/ServiceTestRuleSample)