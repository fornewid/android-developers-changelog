---
title: https://developer.android.com/develop/background-work/services/aidl
url: https://developer.android.com/develop/background-work/services/aidl
source: md.txt
---

> Documentation index: https://developer.android.com/develop/background-work/services/llms.txt

The Android Interface Definition Language (AIDL) is similar to other
[IDLs](https://en.wikipedia.org/wiki/Interface_description_language):
it lets you define the programming interface that both
the client and service agree upon in order to communicate with each other using
interprocess communication (IPC).

On Android, one process can't normally access the
memory of another process. To talk, they need to decompose their objects into primitives that the
operating system can understand and marshall the objects across that boundary for you. The code to
do that marshalling is tedious to write, so Android handles it for you with AIDL.

**Note:** AIDL is necessary only if you let clients from
different applications access your service for IPC and you want to handle multithreading in your
service. If you don't need to perform concurrent IPC across
different applications, create your interface by [implementing a
`Binder`](https://developer.android.com/guide/components/bound-services#Binder).
If you want to perform IPC but *don't* need to handle multithreading,
implement your interface [using a `Messenger`](https://developer.android.com/guide/components/bound-services#Messenger).
Regardless, be sure that you understand [bound services](https://developer.android.com/guide/components/bound-services) before
implementing an AIDL.

Before you begin designing your AIDL interface, be aware that calls to an AIDL interface are
direct function calls. Don't make assumptions about the thread in which the call
occurs. What happens is different depending on whether the call is from a thread in the
local process or a remote process:

- Calls made from the local process execute in the same thread that is making the call. If this is your main UI thread, that thread continues to execute in the AIDL interface. If it is another thread, that is the one that executes your code in the service. Thus, if only local threads are accessing the service, you can completely control which threads are executing in it. But if that is the case, don't use AIDL at all; instead, create the interface by [implementing a
  `Binder`](https://developer.android.com/guide/components/bound-services#Binder).
- Calls from a remote process are dispatched from a thread pool the platform maintains inside your own process. Be prepared for incoming calls from unknown threads, with multiple calls happening at the same time. In other words, an implementation of an AIDL interface must be completely thread-safe. Calls made from one thread on the same remote object arrive *in order* on the receiver end.
- The `oneway` keyword modifies the behavior of remote calls. When it is used, a remote call does not block. It sends the transaction data and immediately returns. The implementation of the interface eventually receives this as a regular call from the `Binder` thread pool as a normal remote call. If `oneway` is used with a local call, there is no impact, and the call is still synchronous.

## Defining an AIDL interface

Define your AIDL interface in an `.aidl` file using the Java
programming language syntax, and then save it under the module's
`src/main/aidl/` directory in both the application hosting the
service and any other application that binds to the service.

When you build each application that contains the `.aidl` file
and has AIDL compilation enabled, the Android SDK tools generate a Java
interface under the module's `build/generated/` directory. The
service implements the generated `Stub` class, which is a
`Binder`, and
returns an instance of that implementation from
`onBind()`.
Client applications can then bind to the service and call methods on the
interface to perform IPC.

To create a bounded service using AIDL, follow these steps, which are described
in the sections that follow:

1. [Create the `.aidl` file](https://developer.android.com/develop/background-work/services/aidl.md.txt#Create)

   This file defines the programming interface with method signatures.
2. [Implement the interface](https://developer.android.com/develop/background-work/services/aidl.md.txt#Implement)

   The Android SDK tools generate an interface in the Java programming language based on your
   `.aidl` file. This interface has an inner abstract class named `Stub` that extends
   `Binder` and implements methods from your AIDL interface. You must extend the
   `Stub` class and implement the methods.
3. [Expose the interface to clients](https://developer.android.com/develop/background-work/services/aidl.md.txt#Expose)

   Implement a `Service` and override `onBind()` to return your implementation of the `Stub`
   class.

**Caution:** Any changes that you make to your AIDL interface after
your first release must remain backward compatible to avoid breaking other applications
that use your service. That is, because your `.aidl` file must be copied to other applications
so they can access your service's interface, you must maintain support for the original
interface.

### Create the .aidl file

AIDL uses a simple syntax that lets you declare an interface with one or more methods that can
take parameters and return values. The parameters and return values can be of any type, even other
AIDL-generated interfaces.

You must construct the `.aidl` file using the Java programming language. Each `.aidl`
file must define a single interface and requires only the interface declaration and method
signatures.

By default, AIDL supports the following data types:

- All primitive types, with the exception of `short`, in the Java programming language (such as `int`, `long`,`char`, `boolean`, and so on)
- Arrays of any types, such as `int[]` or `MyParcelable[]`
- `String`
- `CharSequence`
- `List`

  All elements in the `List` must be one of the supported data types in this
  list or one of the other AIDL-generated interfaces or parcelables you declare. A
  `List` can optionally be used as a parameterized type class, such as
  `List<String>`.
  The actual concrete class that the other side receives is always an `ArrayList`, although the
  method is generated to use the `List` interface.
- `Map`

  All elements in the `Map` must be one of the supported data types in this
  list or one of the other AIDL-generated interfaces or parcelables you declare. Parameterized type maps,
  such as those of the form
  `Map<String,Integer>`, aren't supported. The actual concrete class that the other side
  receives is always a `HashMap`,
  although the method is generated to use the `Map` interface. Consider using
  a `Bundle` as an alternative to `Map`.

You must include an `import` statement for each additional type not listed previously,
even if they are defined in the same package as your interface.

When defining your service interface, be aware that:

- Methods can take zero or more parameters and can return a value or void.
- All non-primitive parameters require a directional tag indicating which way the data goes: `in`, `out`, or `inout` (see the example below).

  Primitives, `String`, `IBinder`, and AIDL-generated
  interfaces are `in` by default and can't be otherwise.

  **Caution:** Limit the direction to what is truly
  needed, because marshalling parameters is expensive.
- All code comments included in the `.aidl` file are included in the generated Java interface except comments before the import and package statements.
- String and int constants can be defined in the AIDL interface, such as `const int VERSION = 1;`.
- Method calls are dispatched by a [`transact()`
  code](https://developer.android.com/reference/android/os/IBinder#transact(int,%20android.os.Parcel,%20android.os.Parcel,%20int)), which normally is based on a method index in the interface. Because this makes versioning difficult, you can manually assign the transaction code to a method: `void method() = 10;`.
- Nullable arguments and return types must be annotated using `@nullable`.

Here is an example `.aidl` file:

```
// IRemoteService.aidl
package com.example.android;

// Declare any non-default types here with import statements.

/** Example service interface. */
interface IRemoteService {
    /** Request the process ID of this service. */
    int getPid();

    /** Demonstrates some basic types that you can use as parameters
     * and return values in AIDL.
     */
    void basicTypes(int anInt, long aLong, boolean aBoolean, float aFloat,
            double aDouble, String aString);
}
```

Save your `.aidl` file under your module's
`src/main/aidl/` directory in a subdirectory matching its package name,
such as `src/main/aidl/com/example/android/`. In Android Gradle
plugin 8.0 and higher, set `aidl = true` in the module's
`buildFeatures`
block to enable AIDL compilation. When you build your application, the SDK tools
generate the interface file under your module's `build/generated/`
directory. The generated file's name matches the `.aidl` file's name,
but with a `.java` extension. For example,
`IRemoteService.aidl` results in `IRemoteService.java`.

If you use Android Studio, the incremental build generates the binder class almost immediately.
If you do not use Android Studio, the Gradle tool generates the binder class next time you
build your application. Build your project with `./gradlew assembleDebug`
or `./gradlew assembleRelease` as soon as you finish writing the `.aidl` file,
so that your code can link against the generated class.

### Implement the interface

When you build your application, the Android SDK tools generate a `.java` interface file
named after your `.aidl` file. The generated interface includes a subclass named `Stub`
that is an abstract implementation of its parent interface, such as `YourInterfaceName.Stub`, and declares all the methods from the `.aidl` file.

**Note:** `Stub` also
defines a few helper methods, most notably `asInterface()`, which takes an `IBinder`, usually the one passed to a client's `onServiceConnected()` callback method, and
returns an instance of the generated interface. For more details about how to make this cast, see the section [Calling an IPC
method](https://developer.android.com/develop/background-work/services/aidl#Calling).

To implement the interface generated from the `.aidl` file, extend
the generated `YourInterfaceName.Stub` class and implement the
methods inherited from the `.aidl` file. The `Stub` class
extends `Binder`.

Here is an example implementation of an interface called `IRemoteService`, defined by the preceding
`IRemoteService.aidl` example, using an anonymous instance:

```kotlin
private val binder = object : IRemoteService.Stub() {

    override fun getPid(): Int =
        Process.myPid()

    override fun basicTypes(
        anInt: Int,
        aLong: Long,
        aBoolean: Boolean,
        aFloat: Float,
        aDouble: Double,
        aString: String
    ) {
        // Does nothing.
    }
}
```

Now the `binder` is an instance of the `Stub` class (a `Binder`),
which defines the IPC interface for the service. In the next step, this instance is exposed to
clients so they can interact with the service.

Be aware of a few rules when implementing your AIDL interface:

- Incoming calls are not guaranteed to execute on the main thread, so you need to think about multithreading from the start and properly build your service to be thread-safe.
- By default, IPC calls are synchronous. If you know that the service takes more than a few milliseconds to complete a request, don't call it from the activity's main thread. It might hang the application, resulting in Android displaying an "Application is Not Responding" dialog. Call it from a separate thread in the client.
- Only the exception types listed under the reference documentation for [`Parcel.writeException()`](https://developer.android.com/reference/android/os/Parcel.md.txt#writeException(java.lang.Exception)) are sent back to the caller.

### Expose the interface to clients

Once you've implemented the interface for your service, you need to expose it to
clients so they can bind to it. To expose the interface
for your service, extend `Service` and implement `onBind()` to return an instance of your class that implements
the generated `Stub`, as discussed in the preceding section. Here's an example
service that exposes the `IRemoteService` example interface to clients.

```kotlin
class RemoteService : Service() {

    override fun onCreate() {
        super.onCreate()
    }

    override fun onBind(intent: Intent): IBinder {
        // Return the interface.
        return binder
    }

    private val binder = object : IRemoteService.Stub() {
        override fun getPid(): Int {
            return Process.myPid()
        }

        override fun basicTypes(
            anInt: Int,
            aLong: Long,
            aBoolean: Boolean,
            aFloat: Float,
            aDouble: Double,
            aString: String
        ) {
            // Does nothing.
        }
    }
}
```

Now, when a client, such as an activity, calls `bindService()` to connect to this service, the client's `onServiceConnected()` callback receives the
`binder` instance returned by the service's `onBind()`
method.

The client must also have access to the interface class. So if the client and service are in
separate applications, then the client's application must have a copy of the `.aidl` file
under its `src/main/aidl/` directory. Building the client generates the
corresponding interface class, providing the client access to the AIDL methods.

When the client receives the `IBinder`
in the `onServiceConnected()` callback, it must call
`YourInterfaceName.Stub.asInterface(service)` to cast the returned
parameter to `YourInterfaceName` type:

```kotlin
var iRemoteService: IRemoteService? = null

val mConnection = object : ServiceConnection {

    // Called when the connection with the service is established.
    override fun onServiceConnected(className: ComponentName, service: IBinder) {
        // Following the preceding example for an AIDL interface,
        // this gets an instance of the IRemoteInterface, which we can use to call on the service.
        iRemoteService = IRemoteService.Stub.asInterface(service)
    }

    // Called when the connection with the service disconnects unexpectedly.
    override fun onServiceDisconnected(className: ComponentName) {
        Log.e(TAG, "Service has unexpectedly disconnected")
        iRemoteService = null
    }
}
```

For more sample code, see the
[`RemoteService.java`](https://android.googlesource.com/platform/development/+/master/samples/ApiDemos/src/com/example/android/apis/app/RemoteService.java) class in
[ApiDemos](https://android.googlesource.com/platform/development/+/master/samples/ApiDemos), which defines different AIDL interfaces from the
`IRemoteService.aidl` example on this page.

## Passing objects over IPC

In Android 10 (API level 29 or higher), you can define
`Parcelable` objects directly in
AIDL. Types that are supported as AIDL interface arguments and other parcelables are also
supported here. This avoids the additional work to manually write marshalling code and a custom
class. However, this also creates a bare struct. If custom accessors or other functionality is
desired, implement `Parcelable` instead.

```
package android.graphics;

// Declare Rect so AIDL can find it and knows that it implements
// the parcelable protocol.
parcelable Rect {
    int left;
    int top;
    int right;
    int bottom;
}
```

The preceding code sample automatically generates a Java class with integer fields `left`,
`top`, `right`, and `bottom`. All relevant marshalling code is
implemented automatically, and the object can be used directly without having to add any
implementation.

You can also send a custom class from one process to another through an IPC interface. However,
make sure the code for your class is available to the other side of the IPC channel and
your class must support the `Parcelable` interface. Supporting
`Parcelable` is important
because it lets the Android system decompose objects into primitives that can be marshalled
across processes.

To create a custom class that supports `Parcelable`, do the
following:

1. Make your class implement the `Parcelable` interface.
2. Implement `writeToParcel`, which takes the current state of the object and writes it to a `Parcel`.
3. Add a static field called `CREATOR` to your class that is an object implementing the `Parcelable.Creator` interface.
4. Finally, create an `.aidl` file that declares your parcelable class, as shown for the following `Rect.aidl` file.

   If you are using a custom build process, do *not* add the `.aidl` file to your
   build. Similar to a header file in the C language, this `.aidl` file isn't compiled.

AIDL uses these methods and fields in the code it generates to marshall and unmarshall
your objects.

For example, here is a `Rect.aidl` file to create a `Rect` class that's
parcelable:

```
package android.graphics;

// Declare Rect so AIDL can find it and knows that it implements
// the parcelable protocol.
parcelable Rect;
```

And here is an example of how the `Rect` class implements the
`Parcelable` protocol.

```kotlin
// import android.os.Parcel
// import android.os.Parcelable

class Rect() : Parcelable {
    var left: Int = 0
    var top: Int = 0
    var right: Int = 0
    var bottom: Int = 0

    companion object CREATOR : Parcelable.Creator<Rect> {
        override fun createFromParcel(parcel: Parcel): Rect {
            return Rect(parcel)
        }

        override fun newArray(size: Int): Array<Rect?> {
            return Array(size) { null }
        }
    }

    private constructor(inParcel: Parcel) : this() {
        readFromParcel(inParcel)
    }

    override fun writeToParcel(outParcel: Parcel, flags: Int) {
        outParcel.writeInt(left)
        outParcel.writeInt(top)
        outParcel.writeInt(right)
        outParcel.writeInt(bottom)
    }

    private fun readFromParcel(inParcel: Parcel) {
        left = inParcel.readInt()
        top = inParcel.readInt()
        right = inParcel.readInt()
        bottom = inParcel.readInt()
    }

    override fun describeContents(): Int {
        return 0
    }
}
```

The marshalling in the `Rect` class is straightforward. Take a look at the other
methods on `Parcel` to see the other kinds of values you can write
to a `Parcel`.

**Warning:** Remember the security implications of receiving
data from other processes. In this case, the `Rect` reads four numbers from the `Parcel`, but it is up to you to ensure that these are within the acceptable range of
values for whatever the caller is trying to do. For more information about how to keep your application secure from malware, see [Security tips](https://developer.android.com/guide/topics/security/security).

## Methods with Bundle arguments containing Parcelables

If a method accepts a `Bundle` object that is expected to contain parcelables, make sure that you set the classloader of the `Bundle` by calling `Bundle.setClassLoader(ClassLoader)` before attempting to read from the `Bundle`. Otherwise, you run into `ClassNotFoundException` even though the parcelable is correctly defined in your application.

For example, consider the following sample `.aidl` file:

```java
// IRectInsideBundle.aidl
package com.example.android;

/** Example service interface. */
interface IRectInsideBundle {
    /** Rect parcelable is stored in the bundle with key "rect". */
    void saveRect(in Bundle bundle);
}
```
As shown in the following implementation, the `ClassLoader` is explicitly set in the `Bundle` before reading `Rect`:

```kotlin
private val binder = object : IRectInsideBundle.Stub() {
    override fun saveRect(bundle: Bundle) {
        bundle.classLoader = classLoader
        val rect = BundleCompat.getParcelable(bundle, "rect", Rect::class.java)
        process(rect) // Do more with the parcelable.
    }
}
```

## Calling an IPC method

To call a remote interface defined with AIDL, take the following steps in
your calling class:

1. Include the `.aidl` file under the module's `src/main/aidl/` directory.
2. Declare an instance of your generated AIDL interface, such as `IRemoteService`.
3. Implement `ServiceConnection`.
4. Call `Context.bindService()`, passing in your `ServiceConnection` implementation.
5. In your implementation of `onServiceConnected()`, you receive an `IBinder` instance, called `service`. Call `YourInterfaceName.Stub.asInterface(service)` to cast the returned parameter to the `YourInterfaceName` type.
6. Call the methods that you defined on your interface. Always trap `DeadObjectException` exceptions, which are thrown when the connection breaks. Also, trap `SecurityException` exceptions, which are thrown when the two processes involved in the IPC method call have conflicting AIDL definitions.
7. To disconnect, call `Context.unbindService()` with your `ServiceConnection` implementation.

Bear these points in mind when calling an IPC service:

- Objects are reference counted across processes.
- You can send anonymous objects as method arguments.

For more information about binding to a service, read the [Bound services overview](https://developer.android.com/guide/components/bound-services#Binding).

Here is some sample code that demonstrates calling an AIDL-created service:

```kotlin
class BindingActivity : ComponentActivity() {

    private var remoteService: IRemoteService? = null
    private var shouldUnbind = false
    private var serviceCallJob: Job? = null

    private val connection = object : ServiceConnection {
        override fun onServiceConnected(className: ComponentName, service: IBinder) {
            // Cast the IBinder to the generated AIDL interface.
            remoteService = IRemoteService.Stub.asInterface(service)
            callRemoteService()
        }

        override fun onServiceDisconnected(className: ComponentName) {
            // Called when the connection with the service disconnects unexpectedly.
            serviceCallJob?.cancel()
            remoteService = null
        }
    }

    override fun onStart() {
        super.onStart()
        val intent = Intent(this, RemoteService::class.java)
        // Always call unbindService() after bindService(), even if bindService() returns false
        // or throws SecurityException.
        shouldUnbind = true
        try {
            if (!bindService(intent, connection, Context.BIND_AUTO_CREATE)) {
                Log.w(TAG, "Failed to bind to RemoteService")
            }
        } catch (e: SecurityException) {
            Log.e(TAG, "Permission denied while binding to service", e)
        }
    }

    override fun onStop() {
        super.onStop()
        serviceCallJob?.cancel()
        if (shouldUnbind) {
            try {
                unbindService(connection)
            } catch (e: IllegalArgumentException) {
                Log.w(TAG, "Service connection was not registered", e)
            }
            shouldUnbind = false
            remoteService = null
        }
    }

    private fun callRemoteService() {
        val service = remoteService ?: return
        serviceCallJob?.cancel()
        serviceCallJob = lifecycleScope.launch(Dispatchers.IO) {
            try {
                val pid = service.pid
                Log.d(TAG, "Remote service PID: $pid")
            } catch (e: DeadObjectException) {
                // Thrown when the remote process terminated or the connection broke.
                Log.e(TAG, "Service connection broke", e)
            } catch (e: RemoteException) {
                Log.e(TAG, "Remote call failed", e)
            } catch (e: SecurityException) {
                // Thrown when the client and service have conflicting AIDL definitions.
                Log.e(TAG, "Conflicting AIDL definitions or missing permission", e)
            }
        }
    }

    private companion object {
        const val TAG = "BindingActivity"
    }
}
```