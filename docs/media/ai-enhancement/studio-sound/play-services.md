---
title: https://developer.android.com/media/ai-enhancement/studio-sound/play-services
url: https://developer.android.com/media/ai-enhancement/studio-sound/play-services
source: md.txt
---

> Documentation index: https://developer.android.com/media/llms.txt

This page shows how to call the Studio Sound API in Google Play services
directly to separate a recorded audio clip into stems (individual tracks for
speech, music, noise, and other sounds) on the device, and remix the stems in
your app. For an overview of Studio Sound capabilities, scenarios, and
requirements, see the [Studio Sound overview](https://developer.android.com/media/ai-enhancement/studio-sound/overview.md.txt).

> [!NOTE]
> **Note:** Use [Studio Sound in Media3](https://developer.android.com/media/ai-enhancement/studio-sound/media3.md.txt) instead of this API unless a technical limitation prevents your app from using Media3. Media3 extracts and decodes the media, converts the audio to the required PCM format, and remixes and exports the stems in a variety of encodings and containers. Media3 also manages the Studio Sound session, including the module download and installation, error handling, and release. Calling the Google Play services API directly is an advanced integration in which your app implements all of these steps itself.

The Studio Sound API is in beta and might change in future versions of the
library.

## Add the Studio Sound dependency

Studio Sound is distributed as a Google Play services library on Google's Maven
repository.

### Declare the Gradle dependencies

Add the Studio Sound library to your app module's `build.gradle.kts` file. The
code examples on this page also use [`ContextCompat`](https://developer.android.com/reference/androidx/core/content/ContextCompat.md.txt) from
`androidx.core` and the `kotlinx-coroutines-play-services` library to await
Google Play services [`Task`](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task) results in coroutines:

```kotlin
dependencies {
    // Google Play services Studio Sound library (beta)
    implementation("com.google.android.gms:play-services-media-effect-studiosound:16.0.0-beta03")
    // Kotlin coroutines support for Google Play services tasks
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services:1.10.2")
}
```

For package details, see [`play-services-media-effect-studiosound`](https://maven.google.com/web/index.html?q=com.google.android.gms#com.google.android.gms:play-services-media-effect-studiosound) in
Google's Maven repository. For the complete API, see the [Studio Sound API
reference](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/package-summary). For brevity, the examples on this page omit
imports.

## Check device compatibility and module availability

Before you show Studio Sound controls or create a `StudioSoundSession`, make
sure that the device and your input audio meet the following requirements and
limits:

- **Android version** : The device must run Android 8.1 (API level 27) or
  higher. API level 27 is a device requirement, not your app's minimum SDK
  version. The library's `minSdkVersion` is 24, and only the Studio Sound
  APIs require API level 27. Before you call them, check that
  `Build.VERSION.SDK_INT` is at least [`Build.VERSION_CODES.O_MR1`](https://developer.android.com/reference/android/os/Build.VERSION_CODES.md.txt#O_MR1).

- **Device support** : [`isDeviceSupported`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient#isDeviceSupported()) must return
  `true`. It returns `true` only if the device is supported and its Google
  Play services can provide the module. Support varies by device hardware and
  Google Play services, and the set of supported devices can change over time,
  so gate Studio Sound features on `isDeviceSupported`. A `false` result can
  change after an update to Google Play services or to the Studio Sound
  library, so don't cache it permanently.

- **Module installation** : [`isModuleInstalled`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient#isModuleInstalled()) must
  return `true` before you create a session. Google Play services doesn't
  download the module until your app calls [`installModule`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient#installModule()).
  The download needs a network connection and can be pending or paused, so
  start it before the user needs the feature. On an unsupported device,
  `installModule` returns `false`.

- **Audio format** : Input audio must use 32-bit float linear PCM encoding
  ([`ENCODING_PCM_FLOAT`](https://developer.android.com/reference/android/media/AudioFormat.md.txt#ENCODING_PCM_FLOAT)) with interleaved samples in native byte
  order. It must be mono or stereo, with a sample rate from 8,000 Hz to
  48,000 Hz. The output stems use the same format as the input.

- **Clip length** : Each call to `queueInputBuffer` accepts up to 2 minutes
  (120 seconds) of audio. `dequeueInputBuffer` returns a buffer that's sized
  to hold 2 minutes of PCM audio in the session's format. Writing more data
  than the buffer can hold throws a `BufferOverflowException`. Studio Sound
  processes each clip independently, so if you split a longer recording into
  clips, the stems aren't guaranteed to join seamlessly at the clip
  boundaries.

- **Memory use**: Each session allocates buffers for 120 seconds of audio
  when you create it, which is about 415 MB at 48 kHz stereo.

> [!NOTE]
> **Note:** Emulators always return `false` from `isDeviceSupported`. To test Studio Sound, use a supported physical device.

### Prepare Studio Sound on the device

The following example verifies the Android version, device support, and module
installation, and then requests the module download with progress updates if
needed. Because each task can fail, the example also catches exceptions from
each `await` call:

```kotlin
private const val TAG = "StudioSoundSetup"

/**
 * Returns true if Studio Sound is ready to use on this device. Call this function before the
 * user needs the feature, because the module download needs a network connection.
 */
suspend fun ensureStudioSoundReady(
    context: Context,
    onDownloadProgress: (Int) -> Unit = {}
): Boolean {
    // Studio Sound APIs require API 27+, though the library minSdkVersion is 24.
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.O_MR1) {
        return false
    }
    val client = StudioSound.getClient(context)
    try {
        // Don't cache a false result permanently; support can change after a
        // Google Play services or library update.
        if (!client.isDeviceSupported().await()) {
            // Don't show Studio Sound features on this device.
            return false
        }
        // Skip the download request when the optional module is already on the device.
        if (client.isModuleInstalled().await()) {
            return true
        }
        // Play services doesn't auto-download the module, so request it explicitly.
        return client.installModule(
            object : StudioSoundClient.InstallStatusCallback {
                override fun onDownloadPending() {
                    // The download request is queued.
                }

                override fun onDownloadPaused() {
                    // The download is paused. For example, let the user know.
                }

                override fun onDownloadProgressUpdate(progress: Int) {
                    // progress is a percentage from 0 to 100.
                    onDownloadProgress(progress)
                }

                override fun onError(description: String) {
                    Log.w(TAG, "Couldn't install the Studio Sound module: $description")
                }
            }
        ).await()
    } catch (e: CancellationException) {
        throw e
    } catch (e: Exception) {
        // The task failed, for example, because Google Play services isn't available.
        Log.w(TAG, "Couldn't check Studio Sound availability", e)
        return false
    }
}
```

## Separate audio with a `StudioSoundSession`

The Studio Sound API centers on [`StudioSoundClient`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient) and
[`StudioSoundSession`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundSession). Your app uses them with a
[`StudioSoundCallback`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundCallback) in a producer-consumer pattern:

- **`StudioSoundClient`** : Checks device support, manages the module, and creates sessions. To get a client, call `StudioSound.getClient`.
- **`StudioSoundSession` (input buffer producer)** : Manages an active processing session and its shared memory buffers. Call `dequeueInputBuffer` to get a `ByteBuffer` that can hold up to 2 minutes of audio, write raw PCM audio that matches `getAudioFormat` into the buffer, and then submit the buffer with `queueInputBuffer`.
- **`StudioSoundCallback` (asynchronous result consumer)** : Receives the results for each clip. Register it with `registerCallback` before you queue any audio, because `queueInputBuffer` throws an `IllegalStateException` if no callback is registered. Studio Sound calls `onProcessed` with a list of [`ProcessingResult`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/ProcessingResult) objects when separation finishes, or it calls `onError` or `onCancelled` with a status code.
- **`ProcessingResult` (separated output stem)** : Represents one separated stem. Each `ProcessingResult` exposes two methods:
  - `getAudioType`: Returns the stem's audio type, which is one of the [`StudioSoundAudioType`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundAudioType) values `SPEECH`, `CROWD`, `MUSIC`, `NATURE`, `WIND`, `NOISE`, or `UNSPECIFIED`. Your app can map each type to interactive UI controls.
  - `getByteBuffer`: Returns a `ByteBuffer` that contains the stem's raw PCM audio in the same format as the input.

`onProcessed` returns only the stems that Studio Sound detects in the clip, and
Studio Sound drops near-silent stems. `UNSPECIFIED` stems contain sounds that
don't fit the other types. Studio Sound can also return more than one stem with
the same audio type, such as two `SPEECH` stems for two speakers. Don't assume
that every audio type is present or that each type appears only once.

Each stem has the same format and length as the input. If processing fails,
Studio Sound calls `onError` instead and doesn't return the unprocessed audio.

Most apps start from a video file. To get PCM input, decode the file's audio
track with [`MediaExtractor`](https://developer.android.com/reference/android/media/MediaExtractor.md.txt) and [`MediaCodec`](https://developer.android.com/reference/android/media/MediaCodec.md.txt).
After your app remixes the stems, use `MediaCodec` to encode the result. When
you decode user media, account for the following:

- **Sample format** : Most decoders output 16-bit PCM and can ignore [`MediaFormat.KEY_PCM_ENCODING`](https://developer.android.com/reference/android/media/MediaFormat.md.txt#KEY_PCM_ENCODING), so convert the decoded samples to 32-bit float yourself instead of relying on the decoder.
- **Channel count and sample rate** : Downmix sources with more than two channels and resample sources above 48,000 Hz before you build the `AudioFormat`, because Studio Sound accepts only mono or stereo audio at 8,000 Hz to 48,000 Hz.
- **Re-muxing**: When you mux the remixed audio back with the original video, keep the first decoded audio presentation timestamp so that the audio stays in sync, and copy the video's rotation metadata to the output.

When you use a session, follow these guidelines:

- **Reuse one session**: Creating a session loads the Studio Sound models, so it's expensive. Create one session when editing starts, reuse it to process clips one after another, and release it when editing finishes. Don't create a session for each clip. A session's audio format is fixed when you create it, so to process clips in a different format, create a new session.
- **Release the session when editing finishes** : Only one Studio Sound session can be active on a device at a time, across all apps. While another session is active, including another app's session, `createSession` fails with `MAX_SESSIONS_REACHED`. If you get this error, retry later. After you call `release`, wait for `onSessionDestroyed` before you call `createSession` again, because the service frees the session slot asynchronously.
- **Process one clip at a time** : Only one input buffer can be dequeued at a time, and `dequeueInputBuffer` returns `null` until you queue the buffer that you dequeued. When Studio Sound calls `onProcessed`, `dequeueInputBuffer` returns a buffer again, so you can submit the next clip from inside the callback.

### Create a session and process clips

The following example creates a session that it reuses for every clip and
submits clips one at a time. It passes a main-thread executor to the
three-argument `createSession` method so that
[`StudioSoundSessionCallback`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundSessionCallback) runs on the main thread. The
two-argument `createSession` method runs the callback on a Binder thread, so if
you use that overload, keep the callback short. The
example also copies the separated stems and releases the session when editing
finishes:

```kotlin
private const val TAG = "StudioSoundProcessor"
private const val MAX_CLIP_SECONDS = 120

/** One separated stem: its audio type and a copy of its interleaved float PCM samples. */
class SeparatedStem(
    @StudioSoundAudioType val audioType: Int,
    val samples: FloatArray
)

@RequiresApi(Build.VERSION_CODES.O_MR1)
class StudioSoundProcessor(context: Context) {
    private val client = StudioSound.getClient(context)
    // Copying stem PCM buffers is heavy work, so run StudioSoundCallback off the main thread.
    private val callbackExecutor = Executors.newSingleThreadExecutor()
    // Session callbacks only update UI/session state, so run them safely on the main thread.
    private val mainExecutor = ContextCompat.getMainExecutor(context)
    private val clipInProgress = AtomicBoolean(false)
    @Volatile private var activeSession: StudioSoundSession? = null

    /**
     * Creates one session to process all clips in an editing session. Creating a session loads
     * the models, so reuse the session for every clip instead of creating one per clip.
     *
     * @param onStemsSeparated called on a background thread with the stems of each clip
     * @param onSessionEnded called on the main thread when the session ends, including after
     *     release(). Create a new session only after this call.
     * @return true if the session is ready
     */
    suspend fun startSession(
        onStemsSeparated: (List<SeparatedStem>) -> Unit,
        onSessionEnded: () -> Unit = {}
    ): Boolean {
        if (activeSession != null) return true

        // Studio Sound requires ENCODING_PCM_FLOAT, 1 or 2 channels, and 8,000 to 48,000 Hz.
        // AudioFormat is com.google.android.gms.media.effect.studiosound.AudioFormat.
        val audioFormat = AudioFormat.Builder()
            .setSampleRate(48_000)
            .setEncoding(android.media.AudioFormat.ENCODING_PCM_FLOAT)
            .setChannelCount(2)
            .build()
        val options = StudioSoundOptions.Builder(audioFormat).build()

        // Without an executor, the session callback runs on a Binder thread and must stay short.
        val sessionTask = client.createSession(
            options,
            mainExecutor,
            object : StudioSoundSessionCallback {
                override fun onSessionDisconnected(statusCode: Int) {
                    // The session failed, for example, with BINDER_DIED or
                    // SERVICE_RELEASED.
                    endSession()
                    onSessionEnded()
                }

                override fun onSessionDestroyed() {
                    // The service freed the session, for example, after release().
                    endSession()
                    onSessionEnded()
                }
            }
        )
        val session = try {
            sessionTask.await()
        } catch (e: ApiException) {
            when (e.statusCode) {
                // Another session is active on the device, possibly in another app.
                StudioSoundStatusCodes.MAX_SESSIONS_REACHED -> Log.i(TAG, "Busy. Retry later.")
                // The module isn't installed, or Studio Sound isn't available on this device.
                CommonStatusCodes.API_NOT_CONNECTED -> Log.i(TAG, "Studio Sound is unavailable.")
                // Studio Sound couldn't load on this device.
                StudioSoundStatusCodes.SESSION_INIT_FAILED,
                StudioSoundStatusCodes.GLOBAL_INIT_FAILED -> Log.w(TAG, "Studio Sound couldn't load.")
                // The service rejected the device, even though isDeviceSupported() returned true.
                StudioSoundStatusCodes.DEVICE_NOT_SUPPORTED -> Log.i(TAG, "Device isn't supported.")
                // The StudioSoundOptions are invalid, for example, an unsupported audio format.
                StudioSoundStatusCodes.INVALID_OPTIONS -> Log.w(TAG, "Invalid Studio Sound options.")
                else -> Log.w(TAG, StudioSoundStatusCodes.getStatusCodeString(e.statusCode))
            }
            return false
        } catch (e: UnsupportedApiCallException) {
            // Google Play services on this device doesn't include the Studio Sound feature.
            Log.i(TAG, "Studio Sound isn't supported by this version of Google Play services.")
            return false
        } catch (e: CancellationException) {
            // await() doesn't cancel the Task, so release the session if creation still succeeds.
            sessionTask.addOnSuccessListener { it.release() }
            throw e
        } catch (e: Exception) {
            // The task can also fail with other exceptions, such as a RemoteException.
            Log.w(TAG, "Couldn't create a Studio Sound session", e)
            return false
        }

        // queueInputBuffer() throws IllegalStateException if no callback is registered yet.
        try {
            session.registerCallback(
                callbackExecutor,
                object : StudioSoundCallback {
                    override fun onProcessed(processingResults: List<ProcessingResult>) {
                        // The result buffers stay readable until this method returns, even if
                        // release() is called meanwhile. Copy them before you return.
                        val stems = copyStems(processingResults)
                        clipInProgress.set(false)
                        // dequeueInputBuffer() now returns a buffer, so onStemsSeparated can
                        // submit the next clip.
                        onStemsSeparated(stems)
                    }

                    override fun onError(statusCode: Int) {
                        // Processing failed for this clip, for example, with INTERNAL_ERROR.
                        Log.w(TAG, StudioSoundStatusCodes.getStatusCodeString(statusCode))
                        clipInProgress.set(false)
                    }

                    override fun onCancelled(statusCode: Int) {
                        // Studio Sound discarded this clip's results after a call to cancel() or
                        // release().
                        clipInProgress.set(false)
                    }
                }
            )
        } catch (e: IllegalStateException) {
            // The session was released before the callback was registered, for example, if
            // onSessionDisconnected() ran first.
            Log.w(TAG, "Studio Sound session ended before it was ready", e)
            return false
        }
        activeSession = session
        return true
    }

    /**
     * Submits one clip of interleaved 32-bit float PCM samples in native byte order. Clips can be
     * up to 120 seconds long.
     *
     * @return false if the clip wasn't submitted because no session is active or another clip is
     *     still processing. In that case, submit the clip again after the current clip finishes.
     */
    fun processAudioClip(clip: ByteBuffer): Boolean {
        val session = activeSession ?: return false
        val format = session.audioFormat
        val bytesPerFrame = format.channelCount * Float.SIZE_BYTES
        val maxClipBytes = MAX_CLIP_SECONDS * format.sampleRate * bytesPerFrame
        // Writing more data than the input buffer can hold throws BufferOverflowException.
        require(clip.remaining() in 1..maxClipBytes) {
            "Clip must not be empty or longer than 120 seconds."
        }
        require(clip.remaining() % bytesPerFrame == 0) {
            "Clip byte count must be a multiple of the frame size."
        }

        // Only one input buffer can be dequeued at a time, so reject overlapping clips.
        if (!clipInProgress.compareAndSet(false, true)) return false
        try {
            val inputBuffer = session.dequeueInputBuffer()
            if (inputBuffer == null) {
                clipInProgress.set(false)
                return false
            }
            inputBuffer.put(clip)
            inputBuffer.flip()
            session.queueInputBuffer(inputBuffer)
            return true
        } catch (e: Throwable) {
            clipInProgress.set(false)
            throw e
        }
    }

    /** Releases the session when editing finishes, which frees its memory and session slot. */
    fun release() {
        activeSession?.release()
        activeSession = null
        clipInProgress.set(false)
    }

    /** Shuts down the background callback executor when this processor is no longer needed. */
    fun close() {
        release()
        callbackExecutor.shutdown()
    }

    private fun endSession() {
        activeSession = null
        clipInProgress.set(false)
    }

    /**
     * Copies the samples of each stem. The service owns the buffers and can overwrite them when it
     * processes the next clip or after you release the session, so copy any data that you need
     * before onProcessed() returns.
     */
    private fun copyStems(processingResults: List<ProcessingResult>): List<SeparatedStem> =
        processingResults.map { result ->
            val buffer = result.byteBuffer.duplicate().order(ByteOrder.nativeOrder())
            val samples = FloatArray(buffer.remaining() / Float.SIZE_BYTES)
            buffer.asFloatBuffer().get(samples)
            SeparatedStem(result.audioType, samples)
        }
}
```

> [!CAUTION]
> **Caution:** Copying stems into `FloatArray` objects, as `copyStems` does, is only practical for short clips. For a 2-minute clip at 48 kHz stereo, each stem is about 46 MB, so up to 8 stems plus the remixed clip can use about 415 MB of heap while the open session holds another 415 MB of shared memory. For clips near the 2-minute limit, write each `ProcessingResult.byteBuffer` to a temporary file in native byte order before `onProcessed` returns, and remix the files in small blocks.

When your app no longer needs Studio Sound, such as when the user turns off the
feature that uses it, call [`releaseModule`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundClient#releaseModule()) on the client.
Google Play services can then reclaim the module's storage if no other app
needs the module.

## Handle errors

Studio Sound reports errors through failed tasks and through callbacks:

- **`createSession`** : The returned task usually fails with an [`ApiException`](https://developers.google.com/android/reference/com/google/android/gms/common/api/ApiException) whose status code is a [`StudioSoundStatusCodes`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundStatusCodes) value, such as `MAX_SESSIONS_REACHED` when another session is active on the device, `SESSION_INIT_FAILED` or `GLOBAL_INIT_FAILED` when Studio Sound can't load on the device, `DEVICE_NOT_SUPPORTED` when the service rejects the device, or `INVALID_OPTIONS` when the `StudioSoundOptions` are invalid. If the module isn't installed or Studio Sound isn't available, the connection to Google Play services fails with [`ConnectionResult.API_UNAVAILABLE`](https://developers.google.com/android/reference/com/google/android/gms/common/ConnectionResult#API_UNAVAILABLE()), and the status code is [`CommonStatusCodes.API_NOT_CONNECTED`](https://developers.google.com/android/reference/com/google/android/gms/common/api/CommonStatusCodes). Google Play services doesn't install the module automatically, so call `installModule` before you create a session. If Google Play services on the device doesn't include the Studio Sound feature, the task fails with an [`UnsupportedApiCallException`](https://developers.google.com/android/reference/com/google/android/gms/common/api/UnsupportedApiCallException). The task can also fail with other exceptions, such as a `RemoteException`.
- **`isDeviceSupported`, `isModuleInstalled`, and `installModule`**: These tasks can also fail, so catch exceptions when you await them.
- **`StudioSoundCallback.onError`** : Processing failed for a clip, for example, with `INTERNAL_ERROR`. Studio Sound doesn't return the unprocessed audio when processing fails. If you queue a buffer while a clip is still processing, Studio Sound calls `onError` with `MAX_SESSIONS_REACHED`.
- **`StudioSoundCallback.onCancelled`** : Processing of a clip was canceled. Calling `StudioSoundSession.cancel` discards the current clip's results and calls `onCancelled` once processing stops, which can take up to the clip's processing time. You can call `StudioSoundSession.release` at any time. If a clip is processing when you call `release`, Studio Sound calls `onCancelled`.
- **`StudioSoundSessionCallback.onSessionDisconnected`** : The session disconnected or the service failed, for example, with `BINDER_DIED` or `SERVICE_RELEASED`. Create a new session before you process more clips.
- **`StudioSoundSessionCallback.onSessionDestroyed`** : The session was destroyed and the service freed its resources, including after your app calls `release`. Because the service frees the device-wide session slot asynchronously, wait for `onSessionDestroyed` before you call `createSession` again.

For the complete list of status codes, see the
[`StudioSoundStatusCodes`](https://developers.google.com/android/reference/com/google/android/gms/media/effect/studiosound/StudioSoundStatusCodes) reference.

## Remix separated stems in your app

Each `ProcessingResult` that `StudioSoundCallback.onProcessed` returns contains
one separated stem and its `StudioSoundAudioType`. Studio Sound doesn't mix the
stems for you. Your app remixes them to support creator workflows such as the
following:

- **Build interactive channel mixers** : Render a gain slider for each audio type in the results, such as **Speech** , **Music** , and **Noise** . Studio Sound can return more than one stem with the same audio type, such as several `SPEECH` stems, so apply each type's gain to all of the stems of that type before you sum them.
- **Map editing commands to gains** : Translate an editing command, such as *"Enhance the speech and remove the background noise,"* into a gain for each audio type, and then remix the stems with those gains. Studio Sound doesn't interpret commands, so your app does this mapping. Before a preset mutes the other audio types to isolate speech, check that the results contain a `SPEECH` stem, so a clip without speech isn't silenced.

### Build a channel mixer

The following example uses the `SeparatedStem` objects from the preceding
example. It renders a slider for each detected audio type and maps an editing
command to gains with keyword matching. When the creator releases a slider or
applies the command, the example remixes the stems into one buffer of 32-bit
float PCM samples. You can then play the result with [`AudioTrack`](https://developer.android.com/reference/android/media/AudioTrack.md.txt)
or encode it with `MediaCodec`:

```kotlin
/** Returns a UI label for an audio type. Studio Sound returns audio types, not labels. */
fun labelFor(@StudioSoundAudioType audioType: Int): String = when (audioType) {
    StudioSoundAudioType.SPEECH -> "Speech"
    StudioSoundAudioType.CROWD -> "Crowd"
    StudioSoundAudioType.MUSIC -> "Music"
    StudioSoundAudioType.NATURE -> "Nature"
    StudioSoundAudioType.WIND -> "Wind"
    StudioSoundAudioType.NOISE -> "Noise"
    else -> "Other sounds"
}

/**
 * Mixes stems into one clip of interleaved float PCM samples. Each stem is scaled by the gain for
 * its audio type, so stems that share a type, such as two SPEECH stems, use the same gain.
 */
fun remix(stems: List<SeparatedStem>, gains: Map<Int, Float>): FloatArray {
    val mix = FloatArray(stems.maxOfOrNull { it.samples.size } ?: 0)
    for (stem in stems) {
        val gain = gains[stem.audioType] ?: 1f
        for (i in stem.samples.indices) {
            mix[i] += stem.samples[i] * gain
        }
    }
    // Keep the mix within the nominal float PCM range of -1.0 to 1.0. Hard clipping distorts
    // loud peaks, so this example caps gains at 1.5. For higher gains, use soft clipping.
    for (i in mix.indices) {
        mix[i] = mix[i].coerceIn(-1f, 1f)
    }
    return mix
}

class StudioSoundMixerViewModel : ViewModel() {
    private var stems: List<SeparatedStem> = emptyList()
    private var remixJob: Job? = null

    // Maps each detected audio type to a gain from 0.0 (muted) to 1.5.
    private val _gains = MutableStateFlow<Map<Int, Float>>(emptyMap())
    val gains: StateFlow<Map<Int, Float>> = _gains.asStateFlow()

    // The latest remixed clip, ready for playback or encoding.
    private val _mixedAudio = MutableStateFlow(FloatArray(0))
    val mixedAudio: StateFlow<FloatArray> = _mixedAudio.asStateFlow()

    /** Receives the stems from StudioSoundProcessor. */
    fun onStemsSeparated(newStems: List<SeparatedStem>) {
        viewModelScope.launch {
            stems = newStems
            // Show a slider only for the audio types that Studio Sound detected.
            _gains.value = newStems.map { it.audioType }.distinct().associateWith { 1f }
            remixStems()
        }
    }

    /** Updates the gain for an audio type while the creator drags its slider. */
    fun setGain(@StudioSoundAudioType audioType: Int, gain: Float) {
        _gains.update { it + (audioType to gain) }
    }

    /**
     * Maps an editing command to gains. Studio Sound doesn't interpret commands, so this example
     * uses keyword matching. Your app can use its own parser instead.
     */
    fun applyCommand(command: String) {
        val text = command.lowercase()
        _gains.update { current ->
            current.mapValues { (audioType, gain) ->
                when {
                    audioType == StudioSoundAudioType.SPEECH &&
                        "enhance the speech" in text -> 1.5f
                    audioType == StudioSoundAudioType.NOISE &&
                        "remove the background noise" in text -> 0f
                    else -> gain
                }
            }
        }
        remixStems()
    }

    /** Remixes the stems with the current gains on a background thread. */
    fun remixStems() {
        val currentStems = stems
        val currentGains = _gains.value
        remixJob?.cancel()
        remixJob = viewModelScope.launch {
            _mixedAudio.value = withContext(Dispatchers.Default) {
                remix(currentStems, currentGains)
            }
        }
    }
}

@Composable
fun StudioSoundChannelMixer(
    viewModel: StudioSoundMixerViewModel,
    modifier: Modifier = Modifier
) {
    val gains by viewModel.gains.collectAsStateWithLifecycle()
    Column(
        modifier = modifier.padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp)
    ) {
        Text(text = "Channel mixer", style = MaterialTheme.typography.titleMedium)
        // Only detected audio types are in gains, avoiding sliders for absent stems.
        gains.forEach { (audioType, gain) ->
            Column(modifier = Modifier.fillMaxWidth()) {
                Text(text = labelFor(audioType), style = MaterialTheme.typography.bodyLarge)
                Slider(
                    value = gain,
                    onValueChange = { viewModel.setGain(audioType, it) },
                    // Remixing sums full-clip PCM buffers, so wait until the drag finishes.
                    onValueChangeFinished = { viewModel.remixStems() },
                    valueRange = 0f..1.5f
                )
            }
        }
        // Studio Sound doesn't parse commands, so the app maps the prompt to gains.
        Button(
            onClick = {
                viewModel.applyCommand("Enhance the speech and remove the background noise")
            },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Enhance speech and remove background noise")
        }
    }
}
```