---
title: Keep rules for the Java Native Interface (JNI)  |  App quality  |  Android Developers
url: https://developer.android.com/topic/performance/app-optimization/jni-keep-rules
source: html-scrape
---

* [Android Developers](https://developer.android.com/)
* [Design & Plan](https://developer.android.com/design)
* [App quality](https://developer.android.com/quality)
* [Technical quality](https://developer.android.com/quality/technical)

# Keep rules for the Java Native Interface (JNI) Stay organized with collections Save and categorize content based on your preferences.



The Java Native Interface (JNI) lets Java and Kotlin code interoperate with code
written in native languages such as C and C++. JNI calls go in two directions:

* **Downcalls**: Java or Kotlin code calls a function in native code.
* **Upcalls**: Native code calls a method or accesses a field in Java or
  Kotlin code.

R8 optimizes only Java bytecode, so it can't see how native code
uses your Java and Kotlin code. The default keep rules protect the native
methods that downcalls use, but upcalls need explicit keep rules to prevent R8
from removing or renaming the classes, methods, and fields that native code
uses. For general guidance about using JNI, see [JNI tips](/ndk/guides/jni-tips).

## Downcalls

A downcall occurs when your Java or Kotlin code invokes a native function. You
declare the function with the `external` keyword in Kotlin or the `native`
keyword in Java. The following example declares a native method in a Kotlin
class:

```
package com.example.app

class JniBridge {
    // Declaration of a method that's implemented in native code
    external fun calculateNativeHash(data: ByteArray): String
}
```

The native library implements the method in a function whose name is based on
the names of the package, class, and method:

```
// Corresponding native method implementation in native-lib.cpp
extern "C" JNIEXPORT jstring JNICALL
Java_com_example_app_JniBridge_calculateNativeHash(
        JNIEnv* env, jobject thiz, jbyteArray data) {
    // Calculate and return the hash.
}
```

## Upcalls

An upcall occurs when native code calls into your Java or Kotlin code. Native
code looks up classes, methods, and fields by their names and signatures. For
example, the following native code looks up and calls the `onCallback` method of
a Kotlin class:

```
// Native code invoking a Kotlin method through JNI. bridgeObj is a reference
// to a JniBridge object.
jclass clazz = env->FindClass("com/example/app/JniBridge");
jmethodID method = env->GetMethodID(clazz, "onCallback", "(I)V");
env->CallVoidMethod(bridgeObj, method, 42);
```

The following Kotlin class contains the method that receives the upcall:

```
package com.example.app

// Target class and method receiving the upcall from native code
class JniBridge {
    fun onCallback(value: Int) {
        // Callback handling logic
    }
}
```

**Note:** Upcalls are costly because switching between native code and Java or
Kotlin code requires extra CPU cycles to change execution contexts.

## How R8 affects JNI calls

R8 removes classes, methods, fields, and constructors that appear unused, and
it renames the code that remains. Because R8 analyzes only the Java bytecode
that the Java and Kotlin compilers produce, it can't inspect compiled native
libraries or see the references from native code to your Java and Kotlin code.
As a result, R8 can remove, rename, or otherwise optimize code that native code
depends on, unless you keep that code.

Downcalls and upcalls interact with R8 in different ways:

* **Downcalls**: The runtime finds the native implementation of a method by
  using the names of the method's package, class, and method, and for
  overloaded methods, its parameter types. If R8 renames any of these, the
  runtime can't find the implementation, and the call fails with an
  `UnsatisfiedLinkError`. The native implementation can also access fields
  and methods of the objects that it receives, which R8 can't see. Those
  members need keep rules too, as described in [Keep code that native code
  calls](#keep-code-called-from-native).
* **Upcalls**: Native code looks up classes, methods, and fields by name. If
  no Java or Kotlin code uses them, R8 removes them. If other code uses them,
  R8 can still rename them or change their signatures. In both cases, the
  upcall fails at runtime.

To keep downcalls working, the default `proguard-android-optimize.txt` file
includes the following rule. The rule prevents R8 from renaming native methods,
their classes, and the classes in their signatures:

```
-keepclasseswithmembernames,includedescriptorclasses class * {
    native <methods>;
}
```

This rule doesn't cover code that native code calls or accesses (upcalls), so
add your own keep rules for that code, as described in the following sections.

## Keep code that native code calls

When your app uses JNI to make upcalls from native code to Java or Kotlin, R8
can't see which classes, constructors, methods, or fields your native code
calls. If there are no direct references to this code in your app, R8
incorrectly assumes that the code is unused and removes it, causing your app to
crash.

The following example shows a Kotlin class with a method intended to be called
from a native library. The native library instantiates an application type and
passes data from native code to the Kotlin code.

```
package com.example.models

// This class is used in the JNI bridge method signature
data class NativeData(val id: Int, val payload: String)
```

```
package com.example.app

import com.example.models.NativeData

class JniBridge {
    /**
     *   This method is called from native code.
     *   R8 removes it if it isn't kept.
     */
    fun onNativeEvent(data: NativeData) {
        Log.d(TAG, "Received event from native code: $data")
    }
}
```

The following native code creates a `NativeData` object and passes it to the
`onNativeEvent` method:

```
#include <jni.h>

void triggerUpcall(JNIEnv* env, jobject bridgeObj) {
    // Find data model class and constructor
    jclass dataClass = env->FindClass("com/example/models/NativeData");
    jmethodID dataInit = env->GetMethodID(
        dataClass, "<init>", "(ILjava/lang/String;)V");

    // Instantiate NativeData
    jstring payload = env->NewStringUTF("Event triggered from C++");
    jobject dataObj = env->NewObject(dataClass, dataInit, 42, payload);

    // Find callback method on JniBridge and invoke upcall
    jclass bridgeClass = env->GetObjectClass(bridgeObj);
    jmethodID onEventMethod = env->GetMethodID(
        bridgeClass, "onNativeEvent", "(Lcom/example/models/NativeData;)V");
    env->CallVoidMethod(bridgeObj, onEventMethod, dataObj);
}
```

In this case, you must tell R8 to keep the application type. Additionally, if
methods called from native code use your own classes in their signatures as
parameters or return types, you must also make sure that R8 doesn't rename
those classes.

Add the following keep rules to your [keep rules file](/topic/performance/app-optimization/keep-rules-overview#where-to-add-rules):

```
-keepclassmembers,includedescriptorclasses class com.example.app.JniBridge {
    public void onNativeEvent(com.example.models.NativeData);
}

-keep class com.example.models.NativeData {
    <init>(int, java.lang.String);
}
```

**Note:** If you're adopting R8 incrementally and have many JNI entry points to
migrate, you can temporarily isolate the JNI code in a dedicated package with a
package-wide keep rule, and then replace it with targeted rules or annotations.
For more information, see [Adopt optimizations incrementally](/topic/performance/app-optimization/adopt-optimizations-incrementally#use-package-wide).

These keep rules prevent R8 from removing or renaming the `onNativeEvent`
method and—critically—its parameter type.

* **`-keepclassmembers,includedescriptorclasses class
  com.example.app.JniBridge { public void
  onNativeEvent(com.example.models.NativeData); }`**: This rule keeps the
  `onNativeEvent` method with its original name and signature.
  + **`-keepclassmembers`**: Preserves specific members of a class only if
    the class itself is kept—for example, because your Kotlin or Java code
    instantiates it. R8 can still rename `JniBridge`, which works when
    native code gets the class from an object reference with
    `GetObjectClass`. If native code looks up `JniBridge` by name with
    `FindClass`, use `-keep` instead.
  + **`includedescriptorclasses`**: Also keeps the names of the classes in
    the method's signature, such as `NativeData`, so that the signature
    that native code passes to `GetMethodID` still matches. It doesn't keep
    the members of those classes.
  + **`class com.example.app.JniBridge`**: Targets the exact class that
    contains the method.
  + **`public void onNativeEvent(com.example.models.NativeData);`**:
    Specifies the exact Java signature of the method to preserve.
* **`-keep class com.example.models.NativeData { <init>(int,
  java.lang.String); }`**: This rule keeps the constructor that native code
  calls, and keeps the `NativeData` class with its original name so that
  native code can find it with `FindClass`. Any other members of `NativeData`
  that native code accesses, such as fields, need their own keep rules.
  + **`-keep class com.example.models.NativeData`**: Targets the class named
    `NativeData`, and the block specifies which members inside the class to
    keep.
  + **`<init>(int, java.lang.String)`**: Identifies the constructor that
    takes two parameters: the first is an `int` and the second is a
    `String`. Kotlin compiles a non-nullable `Int` parameter to the
    primitive `int` type.

**Warning:** If you forget these rules, your app crashes when the native code tries
to look up the missing class, method, or constructor—for example, with a
`NoSuchMethodError`. These crashes can be hard to debug because the error
originates in native code.

To confirm that the rules work, test a release build and run each code path
that makes an upcall. For more information, see [Test the optimization](/topic/performance/app-optimization/test-the-optimization).

## Use annotations to keep code that native code calls

Writing a keep rule for each class, method, and field that native code uses
becomes hard to maintain in larger codebases. Instead, you can annotate that
code, so that the information about what to keep stays next to the code itself.

### Define a custom annotation

You can define your own annotation, such as `@UsedByNative`, and write a set of
keep rules that apply to every class and member that has the annotation. Unlike
[Jetpack Keep](#jetpack-keep), this approach doesn't depend on an extra library or Gradle
plugin.

Define the annotation with `BINARY` or `RUNTIME` retention so that it's present
in the compiled bytecode, where R8 can match it. Target classes, functions,
constructors, and fields:

```
package com.example.annotations

@Retention(AnnotationRetention.BINARY)
@Target(
    AnnotationTarget.CLASS,
    AnnotationTarget.FUNCTION,
    AnnotationTarget.CONSTRUCTOR,
    AnnotationTarget.FIELD,
)
annotation class UsedByNative(val description: String = "")
```

#### Annotate the code that native code uses

Annotate the classes, constructors, methods, and fields that native code uses.
The optional `description` argument documents why the code is kept:

```
package com.example.models

import com.example.annotations.UsedByNative

@UsedByNative("Class found from C++ via FindClass")
data class NativeData @UsedByNative("Constructor called from C++ via NewObject") constructor(
    val id: Int,
    val payload: String,
)
```

```
package com.example.app

import com.example.annotations.UsedByNative
import com.example.models.NativeData

class JniBridge {
    @UsedByNative("Invoked from native C++ code via JNI upcall")
    fun onNativeEvent(data: NativeData) {
        Log.d(TAG, "Received event from native code: $data")
    }
}
```

#### Add keep rules for the annotation

Add the following reusable rules to your keep rules file, such as
`src/main/keepRules/custom-rules.keep` or `proguard-rules.pro`:

```
# Keep annotated classes with their original names.
-keep @com.example.annotations.UsedByNative class *

# Keep annotated methods, constructors, and fields with their original names,
# and protect the classes in their signatures.
-keepclassmembers,includedescriptorclasses class * {
    @com.example.annotations.UsedByNative <methods>;
    @com.example.annotations.UsedByNative <fields>;
}
```

The following table describes each part of these rules:

| Rule element | Purpose |
| --- | --- |
| `-keep @com.example.annotations.UsedByNative class *` | Keeps classes that have the annotation, with their original names, so that native code can find them with `FindClass`. |
| `-keepclassmembers` | Keeps the annotated members, but only if R8 keeps their class—for example, because your Kotlin or Java code uses the class. Unannotated members in the class can still be removed or optimized. If only native code uses a class, annotate the class too. |
| `includedescriptorclasses` | Keeps the names of the parameter and return types in the signatures of the annotated members, so that the signatures that native code passes to JNI functions such as `GetMethodID` continue to match. |
| `@com.example.annotations.UsedByNative <methods>;` | Selects the methods and constructors that have the annotation. The `<fields>` line selects annotated fields in the same way. |

When native code starts to use another class, constructor, method, or field,
annotate it with `@UsedByNative`. You don't need to change the keep rules.

### Use Jetpack Keep

Alternatively, you can annotate code that native code calls with the
[`@UnconditionallyKeep`](/reference/kotlin/androidx/annotation/keep/UnconditionallyKeep) annotation from [Jetpack Keep](/topic/performance/app-optimization/jetpack-keep-annotations) (in alpha)
instead of writing keep rules. Reserve `@UnconditionallyKeep` for external
entry points such as JNI because it keeps annotated code even if it's unused.
The annotation doesn't keep classes in a method's signature, such as
`NativeData`. Annotate those classes or the members that native code uses, or
add keep rules for them. Unlike the custom annotation rules, which keep an
annotated member only if R8 keeps its class, `@UnconditionallyKeep` on a member
also keeps its class with its original name, so in the following example,
annotating the constructor of `NativeData` keeps both:

```
package com.example.models

import androidx.annotation.keep.UnconditionallyKeep

data class NativeData @UnconditionallyKeep constructor(
    val id: Int,
    val payload: String,
)
```

```
package com.example.app

import androidx.annotation.keep.UnconditionallyKeep
import com.example.models.NativeData

class JniBridge {
    // Only native code calls this method, so keep it unconditionally.
    @UnconditionallyKeep
    fun onNativeEvent(data: NativeData) {
        Log.d(TAG, "Received event from native code: $data")
    }
}
```