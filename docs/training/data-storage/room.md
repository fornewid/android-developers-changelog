---
title: https://developer.android.com/training/data-storage/room
url: https://developer.android.com/training/data-storage/room
source: md.txt
---

> Documentation index: https://developer.android.com/training/data-storage/room/llms.txt

# Save data in a local database using Room
Part of [Android Jetpack](https://developer.android.com/jetpack.md.txt).


Try with Kotlin Multiplatform Kotlin Multiplatform allows sharing the database layer with other platforms. Learn how to set up and work with Room Database in KMP [Set up Room Database for KMP →](https://developer.android.com/kotlin/multiplatform/room.md.txt) ![](https://developer.android.com/static/images/android-kmp-logo.png)

<br />

Apps that handle non-trivial amounts of structured data can benefit greatly from
persisting that data locally. The most common use case is to cache relevant
pieces of data so that when the device can't access the network, your users can
still browse that content while they're offline.

The Room persistence library provides an abstraction layer over SQLite to allow
fluent database access while harnessing the full power of SQLite. In particular,
Room provides the following benefits:

- Compile-time verification of SQL queries.
- Convenience annotations that minimize repetitive and error-prone boilerplate code.
- Streamlined database migration paths.

We recommend using Room instead of [using the SQLite APIs directly](https://developer.android.com/training/data-storage/sqlite.md.txt).

> [!NOTE]
> **Note:** Room is designed for on-device data persistence. If your app needs to synchronize data across multiple devices, support real-time collaboration, or connect to a cloud backend with offline support, you can pair Room with [WorkManager](https://developer.android.com/develop/background-work/background-tasks/persistent.md.txt) and a custom backend, or use managed cloud solutions such as [Cloud Firestore](https://firebase.google.com/docs/firestore) or [Firebase SQL Connect](https://firebase.google.com/docs/sql-connect). For more information, see [Custom versus managed synchronization](https://developer.android.com/topic/architecture/data-layer/offline-first.md.txt#custom-vs-managed).

## Setup

To use Room in your app, add the following dependencies to your module's
`build.gradle.kts` file. Room 3.0 requires KSP for annotation processing.

### Kotlin

```kotlin
dependencies {
    val room_version = "3.0.3"

    implementation("androidx.room3:room3-runtime:$room_version")
    ksp("androidx.room3:room3-compiler:$room_version")
    implementation("androidx.room3:room3-common-iosarm64:3.0.3")
    implementation("androidx.room3:room3-common-iossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-common-js:3.0.3")
    implementation("androidx.room3:room3-common-jvm:3.0.3")
    implementation("androidx.room3:room3-common-linuxarm64:3.0.3")
    implementation("androidx.room3:room3-common-linuxx64:3.0.3")
    implementation("androidx.room3:room3-common-macosarm64:3.0.3")
    implementation("androidx.room3:room3-common-tvosarm64:3.0.3")
    implementation("androidx.room3:room3-common-tvossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-common-wasm-js:3.0.3")
    implementation("androidx.room3:room3-common-watchosarm64:3.0.3")
    implementation("androidx.room3:room3-common-watchosdevicearm64:3.0.3")
    implementation("androidx.room3:room3-common-watchossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-migration-iosarm64:3.0.3")
    implementation("androidx.room3:room3-migration-iossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-migration-js:3.0.3")
    implementation("androidx.room3:room3-migration-jvm:3.0.3")
    implementation("androidx.room3:room3-migration-linuxarm64:3.0.3")
    implementation("androidx.room3:room3-migration-linuxx64:3.0.3")
    implementation("androidx.room3:room3-migration-macosarm64:3.0.3")
    implementation("androidx.room3:room3-migration-tvosarm64:3.0.3")
    implementation("androidx.room3:room3-migration-tvossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-migration-wasm-js:3.0.3")
    implementation("androidx.room3:room3-migration-watchosarm64:3.0.3")
    implementation("androidx.room3:room3-migration-watchosdevicearm64:3.0.3")
    implementation("androidx.room3:room3-migration-watchossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-paging-android:3.0.3")
    implementation("androidx.room3:room3-paging-iosarm64:3.0.3")
    implementation("androidx.room3:room3-paging-iossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-paging-js:3.0.3")
    implementation("androidx.room3:room3-paging-jvm:3.0.3")
    implementation("androidx.room3:room3-paging-linuxarm64:3.0.3")
    implementation("androidx.room3:room3-paging-linuxx64:3.0.3")
    implementation("androidx.room3:room3-paging-macosarm64:3.0.3")
    implementation("androidx.room3:room3-paging-tvosarm64:3.0.3")
    implementation("androidx.room3:room3-paging-tvossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-paging-wasm-js:3.0.3")
    implementation("androidx.room3:room3-paging-watchosarm64:3.0.3")
    implementation("androidx.room3:room3-paging-watchosdevicearm64:3.0.3")
    implementation("androidx.room3:room3-paging-watchossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-android:3.0.3")
    implementation("androidx.room3:room3-runtime-iosarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-iossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-js:3.0.3")
    implementation("androidx.room3:room3-runtime-jvm:3.0.3")
    implementation("androidx.room3:room3-runtime-linuxarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-linuxx64:3.0.3")
    implementation("androidx.room3:room3-runtime-macosarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-tvosarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-tvossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-wasm-js:3.0.3")
    implementation("androidx.room3:room3-runtime-watchosarm64:3.0.3")
    implementation("androidx.room3:room3-runtime-watchosdevicearm64:3.0.3")
    implementation("androidx.room3:room3-runtime-watchossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-testing-android:3.0.3")
    implementation("androidx.room3:room3-testing-iosarm64:3.0.3")
    implementation("androidx.room3:room3-testing-iossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-testing-js:3.0.3")
    implementation("androidx.room3:room3-testing-jvm:3.0.3")
    implementation("androidx.room3:room3-testing-linuxarm64:3.0.3")
    implementation("androidx.room3:room3-testing-linuxx64:3.0.3")
    implementation("androidx.room3:room3-testing-macosarm64:3.0.3")
    implementation("androidx.room3:room3-testing-tvosarm64:3.0.3")
    implementation("androidx.room3:room3-testing-tvossimulatorarm64:3.0.3")
    implementation("androidx.room3:room3-testing-wasm-js:3.0.3")
    implementation("androidx.room3:room3-testing-watchosarm64:3.0.3")
    implementation("androidx.room3:room3-testing-watchosdevicearm64:3.0.3")
    implementation("androidx.room3:room3-testing-watchossimulatorarm64:3.0.3")
}
```

### Groovy

```groovy
dependencies {
    def room_version = "3.0.3"

    implementation "androidx.room3:room3-runtime:$room_version"

    ksp "androidx.room3:room3-compiler:$room_version"
    implementation "androidx.room3:room3-common-iosarm64:3.0.3"
    implementation "androidx.room3:room3-common-iossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-common-js:3.0.3"
    implementation "androidx.room3:room3-common-jvm:3.0.3"
    implementation "androidx.room3:room3-common-linuxarm64:3.0.3"
    implementation "androidx.room3:room3-common-linuxx64:3.0.3"
    implementation "androidx.room3:room3-common-macosarm64:3.0.3"
    implementation "androidx.room3:room3-common-tvosarm64:3.0.3"
    implementation "androidx.room3:room3-common-tvossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-common-wasm-js:3.0.3"
    implementation "androidx.room3:room3-common-watchosarm64:3.0.3"
    implementation "androidx.room3:room3-common-watchosdevicearm64:3.0.3"
    implementation "androidx.room3:room3-common-watchossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-migration-iosarm64:3.0.3"
    implementation "androidx.room3:room3-migration-iossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-migration-js:3.0.3"
    implementation "androidx.room3:room3-migration-jvm:3.0.3"
    implementation "androidx.room3:room3-migration-linuxarm64:3.0.3"
    implementation "androidx.room3:room3-migration-linuxx64:3.0.3"
    implementation "androidx.room3:room3-migration-macosarm64:3.0.3"
    implementation "androidx.room3:room3-migration-tvosarm64:3.0.3"
    implementation "androidx.room3:room3-migration-tvossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-migration-wasm-js:3.0.3"
    implementation "androidx.room3:room3-migration-watchosarm64:3.0.3"
    implementation "androidx.room3:room3-migration-watchosdevicearm64:3.0.3"
    implementation "androidx.room3:room3-migration-watchossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-paging-android:3.0.3"
    implementation "androidx.room3:room3-paging-iosarm64:3.0.3"
    implementation "androidx.room3:room3-paging-iossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-paging-js:3.0.3"
    implementation "androidx.room3:room3-paging-jvm:3.0.3"
    implementation "androidx.room3:room3-paging-linuxarm64:3.0.3"
    implementation "androidx.room3:room3-paging-linuxx64:3.0.3"
    implementation "androidx.room3:room3-paging-macosarm64:3.0.3"
    implementation "androidx.room3:room3-paging-tvosarm64:3.0.3"
    implementation "androidx.room3:room3-paging-tvossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-paging-wasm-js:3.0.3"
    implementation "androidx.room3:room3-paging-watchosarm64:3.0.3"
    implementation "androidx.room3:room3-paging-watchosdevicearm64:3.0.3"
    implementation "androidx.room3:room3-paging-watchossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-android:3.0.3"
    implementation "androidx.room3:room3-runtime-iosarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-iossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-js:3.0.3"
    implementation "androidx.room3:room3-runtime-jvm:3.0.3"
    implementation "androidx.room3:room3-runtime-linuxarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-linuxx64:3.0.3"
    implementation "androidx.room3:room3-runtime-macosarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-tvosarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-tvossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-wasm-js:3.0.3"
    implementation "androidx.room3:room3-runtime-watchosarm64:3.0.3"
    implementation "androidx.room3:room3-runtime-watchosdevicearm64:3.0.3"
    implementation "androidx.room3:room3-runtime-watchossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-testing-android:3.0.3"
    implementation "androidx.room3:room3-testing-iosarm64:3.0.3"
    implementation "androidx.room3:room3-testing-iossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-testing-js:3.0.3"
    implementation "androidx.room3:room3-testing-jvm:3.0.3"
    implementation "androidx.room3:room3-testing-linuxarm64:3.0.3"
    implementation "androidx.room3:room3-testing-linuxx64:3.0.3"
    implementation "androidx.room3:room3-testing-macosarm64:3.0.3"
    implementation "androidx.room3:room3-testing-tvosarm64:3.0.3"
    implementation "androidx.room3:room3-testing-tvossimulatorarm64:3.0.3"
    implementation "androidx.room3:room3-testing-wasm-js:3.0.3"
    implementation "androidx.room3:room3-testing-watchosarm64:3.0.3"
    implementation "androidx.room3:room3-testing-watchosdevicearm64:3.0.3"
    implementation "androidx.room3:room3-testing-watchossimulatorarm64:3.0.3"
}
```

## Primary components

There are three major components in Room:

- The [database class](https://developer.android.com/reference/kotlin/androidx/room3/Database.md.txt) that holds the database and serves as the main access point for the underlying connection to your app's persisted data.
- The [data entities](https://developer.android.com/training/data-storage/room/defining-data.md.txt) that represent tables in your app's database.
- The [data access objects (DAOs)](https://developer.android.com/training/data-storage/room/accessing-data.md.txt) that provide functions that your app can use to query, update, insert, and delete data in the database.

The database class provides your app with instances of the DAOs associated with
that database. In turn, the app can use the DAOs to retrieve data from the
database as instances of the associated data entity objects. The app can also
use the defined data entities to update rows from the corresponding tables, or
to create new rows for insertion. Figure 1 illustrates the relationship between
the different components of Room.
![](https://developer.android.com/static/images/training/data-storage/room_architecture.png) **Figure 1.** Diagram of Room library architecture.

## Sample implementation

This section presents an example implementation of a Room database with a single
data entity and a single DAO.

### Data entity

The following code defines a `User` data entity. Each instance of `User`
represents a row in a `user` table in the app's database.


```kotlin
@Entity
data class User(
    @PrimaryKey val uid: Int,
    @ColumnInfo(name = "first_name") val firstName: String,
    @ColumnInfo(name = "last_name") val lastName: String
)
```

<br />

To learn more about data entities in Room, see [Defining data using Room
entities](https://developer.android.com/training/data-storage/room/defining-data).

### Data access object (DAO)

The following code defines a DAO called `UserDao`. `UserDao` provides the
functions that the rest of the app uses to interact with data in the `user`
table.


```kotlin
@Dao
interface UserDao {
    @Query("SELECT * FROM user")
    suspend fun getAll(): List<User>

    @Query("SELECT * FROM user WHERE uid IN (:userIds)")
    suspend fun loadAllByIds(userIds: IntArray): List<User>

    @Query(
        """
        SELECT * FROM user
        WHERE first_name LIKE :first AND last_name LIKE :last LIMIT 1
        """
    )
    suspend fun findByName(first: String, last: String): User

    @Insert
    suspend fun insertAll(vararg users: User)

    @Delete
    suspend fun delete(user: User)
}
```

<br />

To learn more about DAOs, see [Accessing data using Room
DAOs](https://developer.android.com/training/data-storage/room/accessing-data).

### Database

The following code defines an `AppDatabase` class to hold the database.
`AppDatabase` defines the database configuration and serves as the app's main
access point to the persisted data. The database class must satisfy the
following conditions:

- The class must be annotated with a [`@Database`](https://developer.android.com/reference/kotlin/androidx/room3/Database.md.txt) annotation that includes an [`entities`](https://developer.android.com/reference/kotlin/androidx/room3/Database.md.txt#entities()) array that lists all of the data entities associated with the database.
- The class must be an abstract class that extends [`RoomDatabase`](https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.md.txt).
- For each DAO class associated with the database, the database class must define an abstract function that takes no arguments and returns an instance of the DAO class.


```kotlin
@Database(entities = [User::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}
```

<br />

**Note:** If your app runs in a single process, you should follow the
singleton design pattern when instantiating an `AppDatabase`
object. Each `RoomDatabase` instance is fairly expensive, and you
rarely need access to multiple instances within a single process.

If your app runs in multiple processes, include
`enableMultiInstanceInvalidation()` in your database builder
invocation. That way, when you have an instance of `AppDatabase`
in each process, you can invalidate the shared database file in one process,
and this invalidation automatically propagates to the instances of
`AppDatabase` within other processes.

### Usage

After you have defined the data entity, the DAO, and the database object, you
can use the following code to create an instance of the database:


```kotlin
val db =
    Room.databaseBuilder<AppDatabase>(applicationContext, "database-name")
        .setDriver(AndroidSQLiteDriver())
        .build()
```

<br />

You can then use the abstract functions from the `AppDatabase` to get an
instance of the DAO. In turn, you can use the functions from the DAO
instance to interact with the database:


```kotlin
val userDao = db.userDao()
val users: List<User> = userDao.getAll()
```

<br />

## Additional resources

To learn more about Room, see the following additional resources:

### Samples