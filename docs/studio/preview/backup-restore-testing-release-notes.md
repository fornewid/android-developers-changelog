---
title: https://developer.android.com/studio/preview/backup-restore-testing-release-notes
url: https://developer.android.com/studio/preview/backup-restore-testing-release-notes
source: md.txt
---

> Documentation index: https://developer.android.com/studio/preview/llms.txt

> [!WARNING]
> **Experimental:** Automated backup and restore testing is in active development, and its features and APIs might change between alpha releases. Report feedback and issues through the [issue tracker](https://issuetracker.google.com/issues/new?component=2258505&template=2395410).

For the complete list of changes in each library version, see the
[`androidx.test.backup` release notes](https://developer.android.com/jetpack/androidx/releases/test-backup.md.txt).

### 1.0.0-alpha05

December 2, 2026

- Added structured step details, device metadata, and host logs to test reports, along with failure notices that identify the failed step. With AGP 9.6.0-alpha04 or higher, failure notices also diagnose backup rule issues, and you can attach logcat for passing tests or raw backup archives. For more information, see [Inspect test reports](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#test-reports).
- Updated the `runBackupRestoreFlow` method to batch consecutive built-in `StorageDomain` seed and verify actions on the same device into a single device run.
- Updated the `BackupRestoreController` interface to skip stopping the app or launching its UI before backup unless the app is in the stopped state.
- Improved backup and restore speed for the `BackupTransportMode.LOCAL` mode in the `performBackup`, `performRestore`, and `runBackupRestoreFlow` methods.
- Upgraded Guava in the `androidx.test.backup:backup-host` library to version `33.7.2-jre` to address a security vulnerability.

To use this version, set the `backupTestLibraryVersion` property to
`"1.0.0-alpha05"` in your test suite.

### 1.0.0-alpha04

November 4, 2026

- Added `StorageDomain` types for `runBackupRestoreFlow`: `DataStorePreference` for Preferences DataStore, `CustomData` for [custom device actions](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#custom-actions), and `ExcludedData` to check that excluded data isn't restored. For more information, see [Built-in storage types](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#storage-types).
- Added `isDeviceProtectedStorage` to built-in `StorageDomain` types to test device-protected storage. Added `Set<String>` value support to `StorageDomain.Preference`.
- Added `restoreOn` to `runBackupRestoreFlow` for [transfers between devices](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#device-to-device), `uninstallApp` to `BackupRestoreController`, and `minApi` and `maxApi` bounds to `@Device`. For more information, see [Choose devices](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#choose-devices).
- Added `BackupActionResult.data` and `BackupActionResult.getOrThrow` to read data returned by device actions and fail when an action fails.
- Updated `BackupRestoreExtension` to save logcat from each device when a test fails and list the file paths in the failure output. To turn off log saving, pass `-Dandroidx.test.backup.device.logs.enabled=false`. For more information, see [Inspect test reports](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#test-reports).
- Registered `BackupRestoreTestRunner` with `InstrumentationRegistry` so device actions can call `getInstrumentation`. Added an optional `testApplicationId` value to `@BackupRestoreConfig` and made `applicationId` optional.
- Removed `BackupDeviceAction.phase`, `PHASE_POPULATE`, `PHASE_VERIFY`, and the `BackupRestoreExtension(AdbSession)` constructor. Remove `override val phase` from custom device actions.

To use this version, set `backupTestLibraryVersion` to `"1.0.0-alpha04"` in your
test suite.

### 1.0.0-alpha03

October 21, 2026

- Tests in a backup test suite run against the app variant that the suite targets, so they no longer need `@BackupRestoreConfig`.
- You can bind a `@Device` role to a device with the `androidx.test.backup.device.serial.{role}` system property. For more information, see [Choose devices](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#choose-devices).
- When Google Play services skips your app or needs an update to restore it, the restore fails with an error message that says why. For more information, see [Troubleshoot failed restores](https://developer.android.com/studio/preview/backup-restore-testing.md.txt#troubleshoot-restores).
- Bug fixes and reliability improvements.

To use this version, set `backupTestLibraryVersion` to `"1.0.0-alpha03"` in
your test suite.

### 1.0.0-alpha02

October 7, 2026

Bug fixes and improved integration with AGP test suites.

### 1.0.0-alpha01

September 23, 2026

Initial release for the [automated backup and restore testing](https://developer.android.com/studio/preview/backup-restore-testing.md.txt) libraries,
`androidx.test.backup:backup` and `androidx.test.backup:backup-host`.