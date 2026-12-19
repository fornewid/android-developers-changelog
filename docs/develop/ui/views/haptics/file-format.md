---
title: https://developer.android.com/develop/ui/views/haptics/file-format
url: https://developer.android.com/develop/ui/views/haptics/file-format
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/views/haptics/llms.txt

The Android Haptic File Format is an XML-based specification that allows
designers and developers to author, serialize, store, and share rich haptic
vibration patterns across Android apps and tooling.

This decoupling of haptic design from application source code makes it possible
to integrate with visual haptic design tools, exchange haptic assets with
collaborative teams, and reuse high-fidelity touch feedback across multiple
apps.

Instead of authoring complex vibration waveforms purely in code using
`VibrationEffect.Builder` or `VibrationEffect.Composition`, you can declare
haptic patterns as structured XML resources inside an app package or parse them
dynamically from input streams at runtime.

## File structure

The Android Haptic File Format conforms to the `vibration-v2` XML schema. Every
document begins with a root `hapticPattern` element specifying `version="2.0"`,
containing a `hapticEffect` container that coordinates one or more `event`
elements over a common timeline.

### File hierarchy

    hapticPattern (root, version="2.0")
      └── hapticEffect (durationMillis="...")
            ├── event (startTimeMillis="...")
            │     └── preset
            ├── event (startTimeMillis="...")
            │     └── basicEnvelope
            │           ├── controlPoint
            │           └── controlPoint
            └── event (startTimeMillis="...")
                  └── advancedEnvelope
                        ├── controlPoint
                        └── controlPoint

1. **Root element** : `<hapticPattern>`
   - The top-level container for the haptic document.
   - `version` (required, string): Must be `"2.0"`.
2. **Container element** : `<hapticEffect>`
   - Defines a sequence of one or more `<event>` elements played along a timeline.
   - `repetitions` (optional, integer): Controls playback repetition. Supported values are `1` (plays once, default) and `-1` (repeats indefinitely until canceled).
   - `durationMillis` (optional, positive integer): The total duration of the effect in milliseconds. Must be greater than 0.
3. **Timeline event element** : `<event>`
   - Specifies an individual haptic event positioned at a particular point in time.
   - `startTimeMillis` (required, non-negative integer): The start time offset in milliseconds from the beginning of the `hapticEffect`.

`<event>` elements must appear in strictly increasing `startTimeMillis` order
and must not overlap.

### Event types

Inside an `<event>` element, include exactly one of the following event types:

- `<preset>`: Triggers a predefined device haptic primitive. These map to standard system vibration primitives that are tuned by device manufacturers for consistent and crisp tactile feedback.
- `<basicEnvelope>`: Represents a continuous piecewise linear envelope (PWLE) parameterized by perceptual qualities: intensity and sharpness. This format is recommended for broad device compatibility because the Android framework maps these perceptual values to the target actuator's capabilities. A basic envelope always starts at an intensity of 0.0.
- `<advancedEnvelope>`: Represents a continuous PWLE with direct physical actuator controls: amplitude and frequency in Hertz (Hz). Use this format when targeting specific actuator frequency characteristics. An advanced envelope always starts at an amplitude of 0.0.

The following table lists the attributes for each event type and shows a sample
XML declaration:

| Event type | Attributes | XML example |
|---|---|---|
| **Preset Event** | - **presetEnum** (required, string): Identifier of the haptic primitive to trigger. - **scale** (optional, float): Intensity scale from 0.0 to 1.0 (default is 1.0). | ``` <event startTimeMillis="0"> <preset presetEnum="CLICK" scale="1.0"/> </event> ``` |
| **Basic Envelope Event** | **Attributes on \<basicEnvelope\>:** - **initialSharpness** (optional, float): Initial sharpness from 0.0 to 1.0 (default: 0.0). **Child \<controlPoint\> Attributes:** - **intensity** (required, float): Target strength from 0.0 to 1.0. - **sharpness** (required, float): Crispness from 0.0 to 1.0. - **durationMillis** (required, positive integer): Ramp duration in ms. | ``` <event startTimeMillis="50"> <basicEnvelope initialSharpness="0.5"> <controlPoint intensity="0.2" sharpness="0.5" durationMillis="40"/> <controlPoint intensity="0.8" sharpness="0.7" durationMillis="60"/> <controlPoint intensity="0.0" sharpness="0.2" durationMillis="50"/> </basicEnvelope> </event> ``` |
| **Advanced Envelope Event** | **Attributes on \<advancedEnvelope\>:** - **initialFrequency** (optional, float): Starting frequency in Hz. **Child \<controlPoint\> Attributes:** - **amplitude** (required, float): Output level from 0.0 to 1.0. - **frequencyHz** (required, float): Physical vibration frequency in Hz. - **durationMillis** (required, positive integer): Ramp duration in ms. | ``` <event startTimeMillis="100"> <advancedEnvelope initialFrequency="130.0"> <controlPoint amplitude="0.4" frequencyHz="150.0" durationMillis="30"/> <controlPoint amplitude="0.9" frequencyHz="180.0" durationMillis="80"/> <controlPoint amplitude="0.0" frequencyHz="120.0" durationMillis="40"/> </advancedEnvelope> </event> ``` |

### Complete XML example

The following example combines a `CLICK` preset with a basic envelope on a
single timeline:

<br />

```xml
<hapticPattern version="2.0">
  <hapticEffect>
    <event startTimeMillis="0">
      <preset presetEnum="CLICK" scale="1.0"/>
    </event>
    <event startTimeMillis="50">
      <basicEnvelope initialSharpness="0.5">
        <controlPoint intensity="0.2" sharpness="0.5" durationMillis="40"/>
        <controlPoint intensity="0.8" sharpness="0.7" durationMillis="60"/>
        <controlPoint intensity="0.0" sharpness="0.2" durationMillis="50"/>
      </basicEnvelope>
    </event>
  </hapticEffect>
</hapticPattern>
```

<br />

## Load a haptic file in code

Android provides two primary APIs to load haptic XML files into
`VibrationEffect` instances.

### Inflate bundled XML resources

For static vibration assets bundled in your APK under `res/xml/`, use
`VibrationEffectInflater` as shown in the following example.


```kotlin
fun playBundledHaptic(context: Context) {
    try {
        // Inflate the haptic pattern from res/xml/haptic_success.xml
        val effect: VibrationEffect = VibrationEffectInflater.from(context)
            .inflate(R.xml.haptic_success)
    } catch (e: InflateException) {
        // Handle invalid or malformed XML resource
    }
}
```

<br />

### Parse dynamic XML streams at runtime

If your app downloads haptic patterns from a server, receives them over the
network, or loads them from external storage, use
`VibrationEffect.parseFromXml` as shown in the following example.


```kotlin
// Call this function from a background (worker) thread.
fun playDynamicHaptic(context: Context, inputStream: InputStream) {
    try {
        // Parse a dynamic haptic XML stream (for example, from network or external storage)
        val effect: VibrationEffect = inputStream.use { stream ->
            VibrationEffect.parseFromXml(stream)
        }
    } catch (e: VibrationEffect.VibrationParseException) {
        // Handle malformed XML or invalid haptic values
    } catch (e: IOException) {
        // Handle stream reading errors
    }
}
```

<br />

## Tools

To convert raw pulse-code modulation (PCM) haptic waveforms into Android Haptic
File Format XML files, use the open-source [`pcm2pwle` command-line
tool](https://github.com/android/haptics-tools).