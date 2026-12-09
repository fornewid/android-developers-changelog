---
title: https://developer.android.com/health-and-fitness/health-connect/device-data-sources
url: https://developer.android.com/health-and-fitness/health-connect/device-data-sources
source: md.txt
---

> Documentation index: https://developer.android.com/health-and-fitness/health-connect/llms.txt

Health Connect lets apps interact with physical health and fitness
hardware. This guide explains how to identify, attribute, and manage data from
these **Device Data Sources**.

> [!NOTE]
> **Note:** Device Data Sources are supported starting with the Health Connect May 2026 release.

## Understand device data sources

Previously, Health Connect attributed all data to the package name of the
app that wrote it. Starting with the May 2026 update, Health Connect
supports **Device Data Providers (DDPs)**. These DDPs are specialized
system-level apps, typically provided by OEMs, that represent physical
hardware---such as smartwatches, scales, or heart rate monitors---as distinct data
sources.

To distinguish these hardware sources, Health Connect represents each physical
device using a unique **Synthetic Package Name (SPN)**. This SPN allows your app
to filter data or attribute it to specific hardware in your UI.

An SPN looks similar to a package name. For example:
`com.android.healthconnect.phone.jd5bdd37e1a8d3667a05d0abebfc4a89e`.
The system generates these SPNs, and they are unique to each device source,
so you shouldn't hardcode them in your app.

## Identify and attribute devices

To help you build a richer user experience, Health Connect provides the
`getDeviceDataSources` API. Use this API to retrieve physical device metadata,
such as manufacturer and model, and associate it with the data your app reads.

### Use getDeviceDataSources

The `getDeviceDataSources` API returns a list of all devices contributing data
that your app has permission to read.

The following example shows how to use this API:


```kotlin
healthConnectManager.getDeviceDataSources(executor) { response ->
    for (source in response.deviceDataSources) {
        // Obtain the Synthetic Package Name (SPN) for attribution and filtering
        val deviceSpn = source.deviceDataOrigin.packageName

        // Obtain the high-quality metadata for UI display
        val device = source.device
        val label = device.displayName

        // Check specific data types supported by this device
        for (typeSource in source.deviceDataTypeSources) {
            if (typeSource.dataType == StepsRecord::class.java) {
                // isAvailable: Is the hardware connected/in-range?
                val available = typeSource.isAvailable
                // isUserEnabled: Has the user allowed this device to write this type?
                val enabled = typeSource.isUserEnabled
            }
        }
    }
}
```

<br />

### Device attribution

While `Record` objects contain `Device` metadata, use the following steps for
accurate and consistent attribution:

1. **Read the record** : Get the package name from the record's `DataOrigin`.
2. **Look up in data sources** : Compare that package name against the SPNs retrieved from `getDeviceDataSources`.
3. **Use source metadata** : For your app's UI, use the `Device` metadata, especially the `displayName`, from the `DeviceDataSource` object, as it represents the source of truth managed by the system.

## Filter data by device

To display data only from a specific device, such as showing steps only from a
user's smartwatch, use the device's SPN to filter your data request.

The following example shows how to build a `ReadRecordsRequestUsingFilters`
that includes a `DataOrigin` filter for a specific device:


```kotlin
// After identifying the correct deviceSpn for the user's watch
val watchSpn = "<your-watch-spn>"

val request =
    ReadRecordsRequestUsingFilters.Builder(StepsRecord::class.java)
        .addDataOrigins(DataOrigin.Builder().setPackageName(watchSpn).build())
        .build()

healthConnectManager.readRecords(request, executor, callback)
```

<br />

## Matchmaking and onboarding

Matchmaking is a system flow designed to help users connect their devices to
Health Connect. Your app can check whether matchmaking is possible for specific
data types and then launch the system UI to guide the user through the
connection process.

### Filter by device in MatchmakingRequest

Use `MatchmakingRequest` to help a user onboard a specific piece of hardware by
including or excluding specific data sources using their SPNs.

The following example shows how to use `MatchmakingRequest` for a specific
device:


```kotlin
val deviceSpn = "<your-device-spn>"

// Check if matchmaking is possible for a specific device
val request =
    MatchmakingRequest.Builder()
        .addRecordType(StepsRecord::class.java)
        .setIncludedDataSources(
            setOf(DataOrigin.Builder().setPackageName(deviceSpn).build())
        )
        .build()

healthConnectManager.isMatchmakingPossible(request, executor) { response ->
    if (response.isMatchmakingPossible) {
        // If matchmaking is possible, launch the matchmaking UI
        val intent = healthConnectManager.createMatchmakingIntent(request)
        startActivityForResult(intent, MATCHMAKING_REQUEST_CODE)
    }
}
```

<br />

## General guidance

- **Runtime identification** : Always use `getDeviceDataSources` or `getCurrentDeviceDataSource` at runtime to find device SPNs.
- **Respect user state** : Use `isUserEnabled` and `isAvailable` to understand the current connection and permission status of a physical device.
- **Leverage matchmaking** : Use the `MatchmakingRequest` APIs to provide a seamless onboarding experience for users with new hardware.