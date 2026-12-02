---
title: https://developer.android.com/ndk/reference
url: https://developer.android.com/ndk/reference
source: md.txt
---

> Documentation index: https://developer.android.com/ndk/reference/llms.txt

# Android NDK API Reference

| ## Modules ||
|---|---|
| [API Levels](https://developer.android.com/ndk/reference/group/apilevels.md.txt) | Defines functions for working with Android API levels. |
| [Android Image Decoder](https://developer.android.com/ndk/reference/group/image-decoder.md.txt) | Functions for converting encoded images into RGBA pixels. |
| [Asset](https://developer.android.com/ndk/reference/group/asset.md.txt) |   |
| [Audio](https://developer.android.com/ndk/reference/group/audio.md.txt) |   |
| [Bitmap](https://developer.android.com/ndk/reference/group/bitmap.md.txt) |   |
| [Camera](https://developer.android.com/ndk/reference/group/camera.md.txt) |   |
| [Choreographer](https://developer.android.com/ndk/reference/group/choreographer.md.txt) | Choreographer coordinates the timing of frame rendering. |
| [Configuration](https://developer.android.com/ndk/reference/group/configuration.md.txt) |   |
| [Data Space](https://developer.android.com/ndk/reference/group/a-data-space.md.txt) | ADataSpace describes how to interpret colors. |
| [Dynamic Linker](https://developer.android.com/ndk/reference/group/libdl.md.txt) |   |
| [File Descriptor](https://developer.android.com/ndk/reference/group/file-descriptor.md.txt) |   |
| [Font](https://developer.android.com/ndk/reference/group/font.md.txt) |   |
| [ICU4C](https://developer.android.com/ndk/reference/group/icu4c.md.txt) |   |
| [Input](https://developer.android.com/ndk/reference/group/input.md.txt) |   |
| [Logging](https://developer.android.com/ndk/reference/group/logging.md.txt) |   |
| [Looper](https://developer.android.com/ndk/reference/group/looper.md.txt) |   |
| [Media](https://developer.android.com/ndk/reference/group/media.md.txt) |   |
| [Memory](https://developer.android.com/ndk/reference/group/memory.md.txt) |   |
| [Midi](https://developer.android.com/ndk/reference/group/midi.md.txt) |   |
| [NPU manager buffer](https://developer.android.com/ndk/reference/group/a-npu-buffer.md.txt) |   |
| [Native Activity](https://developer.android.com/ndk/reference/group/native-activity.md.txt) |   |
| [Native Hardware Buffer](https://developer.android.com/ndk/reference/group/a-hardware-buffer.md.txt) | AHardwareBuffer objects represent chunks of memory that can be accessed by various hardware components in the system. |
| [Native Window](https://developer.android.com/ndk/reference/group/a-native-window.md.txt) | ANativeWindow represents the producer end of an image queue. |
| [NativeService](https://developer.android.com/ndk/reference/group/native-service.md.txt) | ANativeService APIs allow you to implement Services declared as. |
| [NdkBinder](https://developer.android.com/ndk/reference/group/ndk-binder.md.txt) |   |
| [Networking](https://developer.android.com/ndk/reference/group/networking.md.txt) |   |
| [NeuralNetworks](https://developer.android.com/ndk/reference/group/neural-networks.md.txt) |   |
| [Performance Hint Manager](https://developer.android.com/ndk/reference/group/a-performance-hint.md.txt) | APerformanceHint allows apps to create performance hint sessions for groups of threads, and provide hints to the system about the workload of those threads, to help the system more accurately allocate resources for them. |
| [Permission](https://developer.android.com/ndk/reference/group/permission.md.txt) | Structures and functions related to permission checks in native code. |
| [Sensor](https://developer.android.com/ndk/reference/group/sensor.md.txt) | Structures and functions to receive and process sensor events in native code. |
| [Storage](https://developer.android.com/ndk/reference/group/storage.md.txt) |   |
| [SurfaceTexture](https://developer.android.com/ndk/reference/group/surface-texture.md.txt) |   |
| [Sync](https://developer.android.com/ndk/reference/group/sync.md.txt) |   |
| [SystemHealth](https://developer.android.com/ndk/reference/group/system-health.md.txt) | SystemHealth provides access to data about how various system resources are used by applications. |
| [Thermal](https://developer.android.com/ndk/reference/group/thermal.md.txt) |   |
| [Tracing](https://developer.android.com/ndk/reference/group/tracing.md.txt) |   |

| ## Structs ||
|---|---|
| [AAdditionalInfoEvent](https://developer.android.com/ndk/reference/struct/a-additional-info-event.md.txt) |   |
| [AAudioPlaybackParameters](https://developer.android.com/ndk/reference/struct/a-audio-playback-parameters.md.txt) | Structure for common playback params. |
| [ACameraCaptureFailure](https://developer.android.com/ndk/reference/struct/a-camera-capture-failure.md.txt) | Struct to describe a capture failure. |
| [ACameraCaptureSession_captureCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-capture-callbacks.md.txt) | ACaptureCaptureSession_captureCallbacks structure used in [ACameraCaptureSession_capture](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1ga6099baf4316e44db1d5f133cdf02c838) and [ACameraCaptureSession_setRepeatingRequest](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1ga07aa2f8bb53c7c0d88c59c33848bb2d6). |
| [ACameraCaptureSession_captureCallbacksV2](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-capture-callbacks-v2.md.txt) | This has the same functionality as [ACameraCaptureSession_captureCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-capture-callbacks.md.txt#struct_a_camera_capture_session__capture_callbacks), with the exception that captureCallback_startV2 callback is used, instead of captureCallback_start, to support retrieving the frame number. |
| [ACameraCaptureSession_logicalCamera_captureCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-logical-camera-capture-callbacks.md.txt) | This has the same functionality as [ACameraCaptureSession_captureCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-capture-callbacks.md.txt#struct_a_camera_capture_session__capture_callbacks), with the exception that an onLogicalCameraCaptureCompleted callback is used, instead of onCaptureCompleted, to support logical multi-camera. |
| [ACameraCaptureSession_logicalCamera_captureCallbacksV2](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-logical-camera-capture-callbacks-v2.md.txt) | This has the same functionality as [ACameraCaptureSession_logicalCamera_captureCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-logical-camera-capture-callbacks.md.txt#struct_a_camera_capture_session__logical_camera__capture_callbacks), with the exception that an captureCallback_startV2 callback is used, instead of captureCallback_start, to support retrieving frame number. |
| [ACameraCaptureSession_stateCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-capture-session-state-callbacks.md.txt) | Capture session state callbacks used in [ACameraDevice_createCaptureSession](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1ga2d2cc252a4c3cb60ca0a85cb9d408191) and [ACameraDevice_createCaptureSessionWithSessionParameters](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1ga622c05d72ab1fcee2c5d9de91e4f0730). |
| [ACameraDevice_StateCallbacks](https://developer.android.com/ndk/reference/struct/a-camera-device-state-callbacks.md.txt) | Applications' callbacks for camera device state changes, register with [ACameraManager_openCamera](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1ga56ec3decad6c0734be7cc504b03acc41). |
| [ACameraIdList](https://developer.android.com/ndk/reference/struct/a-camera-id-list.md.txt) | Struct to hold list of camera device Ids. |
| [ACameraManager_AvailabilityListener](https://developer.android.com/ndk/reference/struct/a-camera-manager-availability-listener.md.txt) | A listener for camera devices becoming available or unavailable to open. |
| [ACameraManager_ExtendedAvailabilityListener](https://developer.android.com/ndk/reference/struct/a-camera-manager-extended-availability-listener.md.txt) | A listener for camera devices becoming available/unavailable to open or when the camera access permissions change. |
| [ACameraMetadata_const_entry](https://developer.android.com/ndk/reference/struct/a-camera-metadata-const-entry.md.txt) | A single read-only camera metadata entry. |
| [ACameraMetadata_entry](https://developer.android.com/ndk/reference/struct/a-camera-metadata-entry.md.txt) | A single camera metadata entry. |
| [ACameraMetadata_rational](https://developer.android.com/ndk/reference/struct/a-camera-metadata-rational.md.txt) | Definition of rational data type in [ACameraMetadata](https://developer.android.com/ndk/reference/group/camera.md.txt#group___camera_1gabd236e2a05c30cf024d0a2b69dbed9f2). |
| [AColor_xy](https://developer.android.com/ndk/reference/struct/a-color-xy.md.txt) | Color is defined in CIE XYZ coordinates. |
| [ADoubleRange](https://developer.android.com/ndk/reference/struct/a-double-range.md.txt) | A uitlity structure describing the range of two double values. |
| [ADynamicSensorEvent](https://developer.android.com/ndk/reference/struct/a-dynamic-sensor-event.md.txt) |   |
| [AHardwareBuffer_Desc](https://developer.android.com/ndk/reference/struct/a-hardware-buffer-desc.md.txt) | Buffer description. |
| [AHardwareBuffer_Plane](https://developer.android.com/ndk/reference/struct/a-hardware-buffer-plane.md.txt) | Holds data for a single image plane. |
| [AHardwareBuffer_Planes](https://developer.android.com/ndk/reference/struct/a-hardware-buffer-planes.md.txt) | Holds all image planes that contain the pixel data. |
| [AHdrMetadata_cta861_3](https://developer.android.com/ndk/reference/struct/a-hdr-metadata-cta861-3.md.txt) | CTA 861.3 "HDR Static Metadata Extension" static metadata. |
| [AHdrMetadata_smpte2086](https://developer.android.com/ndk/reference/struct/a-hdr-metadata-smpte2086.md.txt) | SMPTE ST 2086 "Mastering Display Color Volume" static metadata. |
| [AHeadTrackerEvent](https://developer.android.com/ndk/reference/struct/a-head-tracker-event.md.txt) |   |
| [AHeadingEvent](https://developer.android.com/ndk/reference/struct/a-heading-event.md.txt) |   |
| [AHeartRateEvent](https://developer.android.com/ndk/reference/struct/a-heart-rate-event.md.txt) |   |
| [AImageCropRect](https://developer.android.com/ndk/reference/struct/a-image-crop-rect.md.txt) | Data type describing an cropped rectangle returned by [AImage_getCropRect](https://developer.android.com/ndk/reference/group/media.md.txt#group___media_1gac59fac1adf2e9b2333b4ad4b7a255226). |
| [AImageReader_BufferRemovedListener](https://developer.android.com/ndk/reference/struct/a-image-reader-buffer-removed-listener.md.txt) | A listener to the AHardwareBuffer removal event, use [AImageReader_setBufferRemovedListener](https://developer.android.com/ndk/reference/group/media.md.txt#group___media_1ga067af6087a020665eaf4eb6c4f756977) to register the listener object to AImageReader. |
| [AImageReader_ImageListener](https://developer.android.com/ndk/reference/struct/a-image-reader-image-listener.md.txt) |   |
| [AIntRange](https://developer.android.com/ndk/reference/struct/a-int-range.md.txt) | A uitlity structure describing the range of two integer values. |
| [ALimitedAxesImuEvent](https://developer.android.com/ndk/reference/struct/a-limited-axes-imu-event.md.txt) |   |
| [ALimitedAxesImuUncalibratedEvent](https://developer.android.com/ndk/reference/struct/a-limited-axes-imu-uncalibrated-event.md.txt) |   |
| [ALogicalCameraCaptureFailure](https://developer.android.com/ndk/reference/struct/a-logical-camera-capture-failure.md.txt) | Struct to describe a logical camera capture failure. |
| [AMediaCodecBufferInfo](https://developer.android.com/ndk/reference/struct/a-media-codec-buffer-info.md.txt) |   |
| [AMediaCodecOnAsyncNotifyCallback](https://developer.android.com/ndk/reference/struct/a-media-codec-on-async-notify-callback.md.txt) |   |
| [AMediaCodecSupportedMediaType](https://developer.android.com/ndk/reference/struct/a-media-codec-supported-media-type.md.txt) | The media type definition with bitfeids indicating if it is supported by decoders/ encoders/ both. |
| [AMediaDrmByteArray](https://developer.android.com/ndk/reference/struct/a-media-drm-byte-array.md.txt) |   |
| [AMediaDrmKeyStatus](https://developer.android.com/ndk/reference/struct/a-media-drm-key-status.md.txt) |   |
| [AMediaDrmKeyValuePair](https://developer.android.com/ndk/reference/struct/a-media-drm-key-value-pair.md.txt) | Data type containing {key, value} pair. |
| [AMemoryBudgetEvent](https://developer.android.com/ndk/reference/struct/a-memory-budget-event.md.txt) | Container for parsed cgroup v2 memory.events. |
| [AMetaDataEvent](https://developer.android.com/ndk/reference/struct/a-meta-data-event.md.txt) |   |
| [ANativeActivity](https://developer.android.com/ndk/reference/struct/a-native-activity.md.txt) | This structure defines the native side of an android.app.NativeActivity. |
| [ANativeActivityCallbacks](https://developer.android.com/ndk/reference/struct/a-native-activity-callbacks.md.txt) | These are the callbacks the framework makes into a native application. |
| [ANativeWindow_Buffer](https://developer.android.com/ndk/reference/struct/a-native-window-buffer.md.txt) | Struct that represents a windows buffer. |
| [ANeuralNetworksOperandType](https://developer.android.com/ndk/reference/struct/a-neural-networks-operand-type.md.txt) | [ANeuralNetworksOperandType](https://developer.android.com/ndk/reference/struct/a-neural-networks-operand-type.md.txt#struct_a_neural_networks_operand_type) describes the type of an operand. |
| [ANeuralNetworksSymmPerChannelQuantParams](https://developer.android.com/ndk/reference/struct/a-neural-networks-symm-per-channel-quant-params.md.txt) | Parameters for ANEURALNETWORKS_TENSOR_QUANT8_SYMM_PER_CHANNEL operand. |
| [ARect](https://developer.android.com/ndk/reference/struct/a-rect.md.txt) | Rectangular window area. |
| [ASensorEvent](https://developer.android.com/ndk/reference/struct/a-sensor-event.md.txt) | Information that describes a sensor event, refer to [SensorEvent](https://developer.android.com/reference/android/hardware/SensorEvent.md.txt) for additional documentation. |
| [ASensorVector](https://developer.android.com/ndk/reference/struct/a-sensor-vector.md.txt) | A sensor event. |
| [AThermalHeadroomThreshold](https://developer.android.com/ndk/reference/struct/a-thermal-headroom-threshold.md.txt) | This struct defines an instance of headroom threshold value and its status. |
| [AUncalibratedEvent](https://developer.android.com/ndk/reference/struct/a-uncalibrated-event.md.txt) |   |
| [AndroidBitmapInfo](https://developer.android.com/ndk/reference/struct/android-bitmap-info.md.txt) | Bitmap info, see [AndroidBitmap_getInfo()](https://developer.android.com/ndk/reference/group/bitmap.md.txt#group___bitmap_1ga80292ee39d8a675928e38849742b54bf). |
| [PsshEntry](https://developer.android.com/ndk/reference/struct/pssh-entry.md.txt) | mapping of crypto scheme uuid to the scheme specific data for that scheme |
| [PsshInfo](https://developer.android.com/ndk/reference/struct/pssh-info.md.txt) | list of crypto schemes and their data |
| [UParseError](https://developer.android.com/ndk/reference/struct/u-parse-error.md.txt) | A [UParseError](https://developer.android.com/ndk/reference/struct/u-parse-error.md.txt#struct_u_parse_error) struct is used to returned detailed information about parsing errors. |
| [UReplaceableCallbacks](https://developer.android.com/ndk/reference/struct/u-replaceable-callbacks.md.txt) | A set of function pointers that transliterators use to manipulate a UReplaceable. |
| [UTransPosition](https://developer.android.com/ndk/reference/struct/u-trans-position.md.txt) | Position structure for [utrans_transIncremental()](https://developer.android.com/ndk/reference/group/icu4c.md.txt#group__icu4c_1ga67160f7c04dc1af49d1f1aad2bcb0d49) incremental transliteration. |
| [__android_log_message](https://developer.android.com/ndk/reference/struct/android-log-message.md.txt) | Logger data struct used for writing log messages to liblog via __android_log_write_logger_data() and sending log messages to user defined loggers specified in [__android_log_set_logger()](https://developer.android.com/ndk/reference/group/logging.md.txt#group___logging_1ga0e29961fa7bd5904bfc142d795af1fd6). |
| [android_dlextinfo](https://developer.android.com/ndk/reference/structandroid/dlextinfo.md.txt) | Used to pass Android-specific arguments to [android_dlopen_ext()](https://developer.android.com/ndk/reference/group/libdl.md.txt#group__libdl_1ga30dee587d0ce38e881572a1e5a99f17c). |
| [cryptoinfo_pattern_t](https://developer.android.com/ndk/reference/structcryptoinfo/pattern-t.md.txt) |   |