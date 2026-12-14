---
title: https://developer.android.com/kotlin/parcelize
url: https://developer.android.com/kotlin/parcelize
source: md.txt
---

> Documentation index: https://developer.android.com/kotlin/llms.txt

The [`kotlin-parcelize` plugin](https://plugins.gradle.org/plugin/org.jetbrains.kotlin.plugin.parcelize)
provides a
[`Parcelable`](https://developer.android.com/reference/android/os/Parcelable.md.txt) implementation generator.

To include support for `Parcelable`, declare the Parcelize Gradle plugin in your
[version catalog](https://developer.android.com/build/migrate-to-catalogs.md.txt#migrate-plugins) (`gradle/libs.versions.toml`):

```toml
[versions]
kotlin = "2.4.10"

[plugins]
kotlin-parcelize = { id = "org.jetbrains.kotlin.plugin.parcelize", version.ref = "kotlin" }
```

Then add the plugin to your top-level and module-level `build.gradle.kts` or
`build.gradle` files:

### Groovy

```groovy
// Top-level build.gradle
plugins {
    alias(libs.plugins.kotlin.parcelize) apply false
}

// Module-level build.gradle
plugins {
    alias(libs.plugins.kotlin.parcelize)
}
```

### Kotlin

```kotlin
// Top-level build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.parcelize) apply false
}

// Module-level build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.parcelize)
}
```

When you annotate a class with `@Parcelize`, a `Parcelable` implementation
is automatically generated, as shown in the following example:


```kotlin
// import kotlinx.parcelize.Parcelize

@Parcelize
class User(val firstName: String, val lastName: String, val age: Int) : Parcelable
```

<br />

`@Parcelize` requires all serialized properties to be declared in the
primary constructor. The plugin issues a warning on each property
with a backing field declared in the class body. By default, you can't
apply `@Parcelize` if some of the primary constructor parameters are
not properties (see
[Non-`val` or `var` parameters in primary constructor](https://developer.android.com/kotlin/parcelize.md.txt#non_val_or_var_parameters_in_primary_constructor)).

If your class requires more advanced serialization logic, write it inside a
companion object:


```kotlin
@Parcelize
data class User(val firstName: String, val lastName: String, val age: Int) : Parcelable {
    private companion object : Parceler<User> {
        override fun User.write(parcel: Parcel, flags: Int) {
            // Custom write implementation
        }

        override fun create(parcel: Parcel): User {
            // Custom read implementation
        }
    }
}
```

<br />

## Supported types

`@Parcelize` supports a wide range of types:

- Primitive and unsigned types (and their boxed versions)
- Objects and enums
- `String`, `CharSequence`
- `SpannableString` (available since Kotlin 2.5.0)
- `kotlin.time.Duration`
- `kotlin.uuid.Uuid`
- `CharRange`, `IntRange`, `LongRange`
- `Size`, `SizeF`, `Bundle`, `PersistableBundle`, `IBinder`, `FileDescriptor`
- `SparseArray`, `SparseIntArray`, `SparseLongArray`, `SparseBooleanArray`
- All `Serializable` (including `Date` and `Exception`) and `Parcelable` implementations
- Collections of all supported types:
  - `List` and `MutableList` (mapped to `ArrayList`), `Set` and `MutableSet` (mapped to `LinkedHashSet`), `Map` and `MutableMap` (mapped to `LinkedHashMap`)
  - Concrete and specialized collections: `ArrayList`, `ArrayDeque`, `SortedSet` and `NavigableSet` (mapped to `TreeSet`), `HashSet`, `LinkedHashSet`, `SortedMap`, `NavigableMap`, `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`
  - `kotlinx.collections.immutable` collections: `ImmutableList`, `PersistentList`, `ImmutableSet`, `PersistentSet`, `ImmutableMap`, `PersistentMap`
- Arrays of all supported types
- Nullable versions of all supported types

## Custom `Parceler`s

If your type is not supported directly, you can write a `Parceler`
mapping object for it.


```kotlin
class ExternalClass(val value: Int)

object ExternalClassParceler : Parceler<ExternalClass> {
    override fun create(parcel: Parcel) = ExternalClass(parcel.readInt())

    override fun ExternalClass.write(parcel: Parcel, flags: Int) {
        parcel.writeInt(value)
    }
}
```

<br />

You can apply external parcelers using `@TypeParceler` or `@WriteWith`
annotations:


```kotlin
// Class-local parceler
@Parcelize
@TypeParceler<ExternalClass, ExternalClassParceler>()
class MyClass(val external: ExternalClass) : Parcelable
```

<br />


```kotlin
// Property-local parceler
@Parcelize
class MyClass(@TypeParceler<ExternalClass, ExternalClassParceler>() val external: ExternalClass) : Parcelable
```

<br />


```kotlin
// Type-local parceler
@Parcelize
class MyClass(val external: @WriteWith<ExternalClassParceler>() ExternalClass) : Parcelable
```

<br />

Starting in Kotlin 2.4.20, a `Parceler<T>` for a non-nullable type can also be
used for nullable `T?` properties with `@TypeParceler` or `@WriteWith`.
Parcelize handles null values automatically, so you don't need to write a
separate `Parceler<T?>`.

## Create data from Parcel

In Java code, you can access the `CREATOR` field directly.

```java
class UserCreator {
    static User fromParcel(Parcel parcel) {
        return User.CREATOR.createFromParcel(parcel);
    }
}
```

In Kotlin, you can't use the `CREATOR` field directly. Instead, use
`kotlinx.parcelize.parcelableCreator`.


```kotlin
// import kotlinx.parcelize.parcelableCreator

fun userFromParcel(parcel: Parcel): User {
    return parcelableCreator<User>().createFromParcel(parcel)
}
```

<br />

## Skip properties from serialization

If you want to skip some property from being parcelized, use the
`@IgnoredOnParcel` annotation. It can also be used on properties within a
class's body to silence warnings about the property not being serialized.
Constructor properties annotated with `@IgnoredOnParcel` must have a default
value.


```kotlin
@Parcelize
class MyClass(
    val include: String,
    // Don't serialize this property
    @IgnoredOnParcel val ignore: String = "default"
) : Parcelable {
    // Silence a warning
    @IgnoredOnParcel
    val computed: String = include + ignore
}
```

<br />

## Use `android.os.Parcel.writeValue` for serializing a property

You can annotate a type with `@RawValue` to make Parcelize use
`Parcel.writeValue` for that property.


```kotlin
@Parcelize
class MyClass(val external: @RawValue ExternalClass) : Parcelable
```

<br />

This might fail at runtime if the value of the property is not
[natively supported by Android](https://developer.android.com/reference/android/os/Parcel.md.txt#writeValue(java.lang.Object)).

Parcelize might also require you to use this annotation when there is no other
way to serialize the property.

## Parcelize with sealed classes and sealed interfaces

Parcelize requires a class to parcelize to not be abstract. This limitation does
not hold for sealed classes and sealed interfaces. When the `@Parcelize`
annotation is used on a sealed class or sealed interface, it does not need to be
repeated for the deriving classes.


```kotlin
@Parcelize
sealed class SealedClass : Parcelable {
    class A(val a: String) : SealedClass()
    class B(val b: Int) : SealedClass()
}

@Parcelize
class MyClass(val a: SealedClass.A, val b: SealedClass.B, val c: SealedClass) : Parcelable
```

<br />

By default, annotating a sealed class or sealed interface with `@Parcelize` only
propagates the annotation to concrete subclasses and doesn't generate a
`CREATOR` field on the sealed parent. To generate a polymorphic `CREATOR` on the
sealed root, see [Polymorphic sealed hierarchies](https://developer.android.com/kotlin/parcelize.md.txt#polymorphic-sealed).

## Setup Parcelize for Kotlin multiplatform

> [!CAUTION]
> **Caution:** The Parcelize library is designed specifically for Android. While it's possible to include this library in multiplatform projects, note that features will be significantly limited.

In Kotlin 2.0 and higher, you can't alias annotations that trigger compiler
plugins with `expect` and `actual`. Instead, define a new `Parcelize`
annotation and pass it to the plugin with the `additionalAnnotation` parameter:

```kotlin
// Gradle build configuration
kotlin {
    androidTarget {
        compilerOptions {
            // ...
            freeCompilerArgs.addAll("-P", "plugin:org.jetbrains.kotlin.parcelize:additionalAnnotation=example.MyParcelize")
        }
    }
}
```


```kotlin
// Common code
// package example

@Target(AnnotationTarget.CLASS)
@Retention(AnnotationRetention.BINARY)
// No `expect` keyword here
annotation class MyParcelize()

expect interface MyParcelable

@Target(AnnotationTarget.PROPERTY)
@Retention(AnnotationRetention.SOURCE)
expect annotation class MyIgnoredOnParcel()

@MyParcelize
class MyClass(
    val x: String,
    @MyIgnoredOnParcel val y: String = ""
) : MyParcelable
```

<br />


```kotlin
// Platform code
// package example

// No typealias for MyParcelize here
actual typealias MyParcelable = android.os.Parcelable
actual typealias MyIgnoredOnParcel = kotlinx.parcelize.IgnoredOnParcel
```

<br />

Because the `Parcel` interface is only available on Android, Parcelize won't
generate any code on other platforms, so any `actual` implementations
there can be empty. It is also not possible to use any annotation that
requires referencing the `Parcel` class, for example
[`@WriteWith`](https://developer.android.com/kotlin/parcelize.md.txt#custom_parcelers), in common code.

## Experimental features

> [!CAUTION]
> **Caution:** Features described in this section are not guaranteed to be stable and may change in future versions without warning. Feel free to [provide feedback](https://developer.android.com/kotlin/parcelize.md.txt#feedback) if you encounter any issues.

### Polymorphic sealed hierarchies

Available since Kotlin 2.5.0.

When paired with `@Parcelize`, the `@PolymorphicSealed` annotation instructs the
compiler to generate a static polymorphic `CREATOR` field on a `sealed class` or
`sealed interface` and prepend an integer discriminator tag in each subclass's
`writeToParcel()` implementation. Both `@PolymorphicSealed` and `@ParcelTag`
require the `kotlinx.parcelize.Experimental` opt-in.


```kotlin
@OptIn(kotlinx.parcelize.Experimental::class)
@Parcelize
@PolymorphicSealed
sealed class ScreenState : Parcelable {
    data object Loading : ScreenState()
    data class Content(val data: String) : ScreenState()
    data class Error(val message: String) : ScreenState()
}
```

<br />

Generating a `CREATOR` on the sealed parent enables direct deserialization
without reflection---including `parcelableCreator<T>()`, typed `Parcel` APIs,
AIDL, and reflection-free serialization when the sealed type is used in another
`@Parcelize` class:


```kotlin
fun writeHistory(parcel: Parcel, history: List<ScreenState>) {
    parcel.writeTypedList(history)
}

fun readHistory(parcel: Parcel): List<ScreenState>? {
    return parcel.createTypedArrayList(parcelableCreator<ScreenState>())
}
```

<br />

By default, Parcelize auto-assigns integer tags (`0`, `1`, `2`, ...) based on
subclass declaration order. To assign stable tags that don't change if
subclasses are reordered, annotate subclasses with `@ParcelTag`:


```kotlin
@OptIn(kotlinx.parcelize.Experimental::class)
@Parcelize
@PolymorphicSealed
sealed class ScreenState : Parcelable {
    @ParcelTag(0)
    data object Loading : ScreenState()

    @ParcelTag(1)
    data class Content(val data: String) : ScreenState()

    @ParcelTag(2)
    data class Error(val message: String) : ScreenState()
}
```

<br />

`@PolymorphicSealed` enforces the following rules:

- **Direct nesting:** All subclasses must be declared directly inside the body of the annotated `sealed class` or `sealed interface` (top-level, cross-file, and externally nested subclasses are not supported).
- **Flat concrete hierarchy:** Subclasses must be final, concrete types (`class`, `data class`, `object`, or `data object`). Nested `sealed`, `abstract`, and `open` subclasses are not supported.
- **Single polymorphic hierarchy:** A subclass can belong to at most one `@PolymorphicSealed` hierarchy.
- **Tag assignment:** `@ParcelTag` is all-or-nothing---if any subclass uses `@ParcelTag`, every subclass in the hierarchy must have a unique `Int` tag (negative values and `const val` expressions are supported).

### Data class serializer

Available since Kotlin 2.1.0.

The `DataClass` annotation allows for serializing data classes as if they were
themselves annotated with `Parcelize`. This annotation requires the
`kotlinx.parcelize.Experimental` opt-in.


```kotlin
// @file:OptIn(kotlinx.parcelize.Experimental::class)

data class C(val a: Int, val b: String)

@Parcelize
class P(val c: @DataClass C) : Parcelable
```

<br />

The primary constructor and all of its properties must be accessible from the
`Parcelable` class. Additionally, all primary constructor properties of the
data class must be supported by `Parcelize`.
[Custom Parcelers](https://developer.android.com/kotlin/parcelize.md.txt#custom_parcelers), if chosen, should be specified on the
`Parcelable` class, *not* the data class.
If the data class implements `Serializable` at the same time, the `@DataClass`
annotation takes priority:
[`android.os.Parcel.writeSerializable`](https://developer.android.com/reference/android/os/Parcel.md.txt#writeSerializable(java.io.Serializable))
won't be used.

A practical use case for this is serializing [`kotlin.Pair`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-pair/).
Another useful example is simplifying
[multiplatform code](https://developer.android.com/kotlin/parcelize.md.txt#setup_parcelize_for_kotlin_multiplatform):
common code could declare the data layer as data classes, which Android code
could then augment with serialization logic, removing the need for
Android-specific annotations and type aliases in common code.


```kotlin
// Common code:
data class MyData(val x: String, val y: MoreData)
data class MoreData(val a: String, val b: Int)

// Platform code:
@OptIn(kotlinx.parcelize.Experimental::class)
@Parcelize
class DataWrapper(val wrapped: @DataClass MyData) : Parcelable
```

<br />

### Non-`val` or `var` parameters in primary constructor

Available since Kotlin 2.1.0.

To enable this feature, add `experimentalCodeGeneration=true` to the Parcelize
plugin arguments.

```kotlin
kotlin {
    compilerOptions {
        // ...
        freeCompilerArgs.addAll("-P", "plugin:org.jetbrains.kotlin.parcelize:experimentalCodeGeneration=true")
    }
}
```

This feature lifts the restriction on primary constructor arguments having to be
`val` or `var`. This solves one pain point of using Parcelize with inheritance,
which earlier required using `open` properties.


```kotlin
// base parcelize
@Parcelize
open class Base(open val s: String) : Parcelable

@Parcelize
class Derived(
    val x: Int,
    // all arguments have to be `val` or `var` so we need to override
    // to not introduce new property name
    override val s: String
) : Base(s)
```

<br />

```kotlin
// experimental code generation enabled
@Parcelize
open class Base(val s: String): Parcelable

@Parcelize
class Derived(val x: Int, s: String): Base(s)
```

Such parameters are only allowed to be used in arguments to the base class
constructor. Referencing them in the body of the class is not allowed.

```kotlin
@Parcelize
class Derived(s: String): Base(s) { // allowed
    @IgnoredOnParcel
    val x: String = s // ERROR: not allowed.
    init {
        println(s) // ERROR: not allowed
    }
}
```

## Feedback

If you encounter any issues with the `kotlin-parcelize` Gradle plugin, you can
[file a bug](https://issuetracker.google.com/issues/new?component=971607).