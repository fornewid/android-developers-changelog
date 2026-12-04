---
title: https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects
url: https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects
source: md.txt
---

> Documentation index: https://developer.android.com/develop/ui/views/haptics/llms.txt

This page covers the examples of how to use different [haptics APIs](https://developer.android.com/develop/ui/views/haptics/haptics-apis.md.txt) to
create custom effects beyond the standard [vibration waveforms](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt) in an Android
app.

This page includes the following examples:

- [Timeline anchored compositions with `VibrationEffect.Builder`](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#composition-builder)
  - [Compose with presets](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#builder_presets): Sequence predefined haptic sensations.
  - [Compose with envelopes and presets](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#builder_envelopes): Combine envelopes and presets along a timeline.
  - [Reuse and shift events](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#builder_reuse_events): Shift and reuse existing composition events.
  - [Repeating compositions](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#builder_repeating): Create repeating timeline effects.
- [Custom vibration patterns](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#custom_vibration_patterns)
  - [Ramp up pattern](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#ramp_up_pattern): A pattern that begins smoothly.
  - [Repeating pattern](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#repeating_pattern): A pattern with no end.
  - [Pattern with fallback](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#pattern_with_fallback): A fallback demonstration.
- [Vibration primitives compositions](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#vibration_compositions)
  - [Resist](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#resist): A drag effect with dynamic intensity.
  - [Expand](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#expand): A rise then fall effect.
  - [Wobble](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#wobble): A wobbly effect using the `SPIN` primitive.
  - [Bounce](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#bounce): A bouncing effect using the `THUD` primitive.
- [Vibration waveform with envelopes](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#vibration-waveform-with-envelopes)
  - [Bouncing spring](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#bouncing-spring): A springy bouncing effect using basic envelope effects.
  - [Rocket launch](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#rocket-launch): A rocket launch effect using waveform envelope effects.

For additional examples, see [Add haptic feedback to events](https://developer.android.com/develop/ui/views/haptics/haptic-feedback.md.txt), and always
follow [haptics design principles](https://developer.android.com/develop/ui/views/haptics/haptics-principles.md.txt).

## Use fallbacks to handle device compatibility

When implementing custom haptic effects, device compatibility and fallback
behavior depend on the API surface you choose:

- **[`VibrationEffect.Builder`](https://developer.android.com/reference/android/os/VibrationEffect.Builder.md.txt) (Recommended):** Starting in Android 16 (26Q4), effects created using `VibrationEffect.Builder` include **automatic framework-level fallback** . If a device doesn't natively support a requested `Preset` or basic `Envelope`, the framework automatically translates it into an appropriate alternative at playback time with best effort. You don't need to manually check per-primitive device capabilities before playing effects composed with `VibrationEffect.Builder`.
  - *Exception:* Advanced waveform envelopes created with [`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt) don't support automatic fallback because they depend on specific hardware frequency mappings ([FOAM](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt#vibrator-output-acceleratio)). If unsupported, they won't play.
- **[`VibrationEffect.Composition`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt):** Compositions created with the `startComposition()` API don't have automatic fallbacks. If a composition contains even one unsupported primitive, the entire vibration fails to play. You must manually check capabilities using [`vibrator.arePrimitivesSupported()`](https://developer.android.com/reference/android/os/Vibrator.md.txt#getPrimitiveDurations(int...)).
- **Waveforms with amplitude control:** Non-zero amplitudes are rounded up to 100% on devices lacking amplitude control. Check [`vibrator.hasAmplitudeControl()`](https://developer.android.com/develop/ui/views/haptics/haptics-apis.md.txt#amplitude_control) and fall back to an explicitly designed ON/OFF pattern if needed.

## Usage of haptic primitives

Android includes several haptics *primitives* that vary in both amplitude and
frequency. You may use one primitive alone or multiple primitives in combination
to achieve rich haptic effects.

- Use delays of 50 ms or longer for discernible gaps between two primitives, also taking into account the [primitive duration](https://developer.android.com/reference/android/os/Vibrator.md.txt#getPrimitiveDurations(int...)) if possible.
- Use scales that differ by a ratio of 1.4 or more so the difference in intensity is better perceived.
- Use scales of 0.5, 0.7, and 1.0 to create a low, medium, and high intensity
  version of a primitive.

  > [!NOTE]
  > **Note:** A 0.0 `scale` parameter indicates minimum perceivable vibration, not off.

## Create custom vibration patterns

Vibration patterns are often used in attentional haptics, such as notifications
and ringtones. The [`Vibrator`](https://developer.android.com/reference/android/os/Vibrator.md.txt) service can play long vibration patterns
that change the vibration amplitude over time. Such effects are called
waveforms.

Waveform effects are usually perceivable, but sudden long vibrations can startle
the user if played in a quiet environment. Ramping to a target amplitude too
fast might also produce audible buzzing noises. Design waveform patterns to
smooth the amplitude transitions to create ramp up and down effects.

> [!IMPORTANT]
> **Important:** Start and end a waveform at zero amplitude whenever possible. This avoids any sudden changes in the input voltage amplitude to the actuator which may cause the actuator to resonate; in other words, vibrate at its resonance frequency. Also, some drivers apply *active braking* if the waveform ends at 0, so the vibration stops more quickly. See [Vibration actuators primer](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt) for details.

## Examples of vibration patterns

The following sections provide several examples of vibration patterns:

### Ramp-up pattern

Waveforms are represented as [`VibrationEffect`](https://developer.android.com/reference/android/os/VibrationEffect.md.txt) with three parameters:

1. **Timings:** an array of durations, in milliseconds, for each waveform segment.
2. **Amplitudes:** the wanted vibration amplitude for each duration specified in the first argument, represented by an integer value from 0 to 255, with 0 representing the vibrator "off state" and 255 being the device's maximum amplitude.
3. **Repeat index:** the index in the array specified in the first argument to start repeating the waveform, or -1 if it should play the pattern only once.

Here is an example waveform that pulses twice with a pause of 350 ms in between
pulses. The first pulse is a smooth ramp up to the maximum amplitude, and the
second is a quick ramp to hold maximum amplitude. Stopping at the end is defined
by the negative repeat index value.


```kotlin
val timings: LongArray = longArrayOf(
    50, 50, 50, 50, 50, 100, 350, 25, 25, 25, 25, 200
)
val amplitudes: IntArray = intArrayOf(
    33, 51, 75, 113, 170, 255, 0, 38, 62, 100, 160, 255
)
val repeatIndex = -1 // Don't repeat.

vibrator.vibrate(
    VibrationEffect.createWaveform(
        timings, amplitudes, repeatIndex
    )
)
```

<br />

### Repeating pattern

Waveforms can also be played repeatedly until cancelled. The way to create a
repeating waveform is to set a non-negative `repeat` parameter. When you play a
repeating waveform, the vibration continues until it's explicitly cancelled in
the service:


```kotlin
fun startVibrating() {
    val timings: LongArray = longArrayOf(50, 50, 100, 50, 50)
    val amplitudes: IntArray = intArrayOf(64, 128, 255, 128, 64)
    val repeat = 1 // Repeat from the second entry, index = 1.
    val repeatingEffect: VibrationEffect = VibrationEffect.createWaveform(
        timings, amplitudes, repeat
    )
    // repeatingEffect can be used in multiple places.

    vibrator.vibrate(repeatingEffect)
}

fun stopVibrating() {
    vibrator.cancel()
}
```

<br />

This is very useful for intermittent events that require user action to
acknowledge it. Examples of such events include incoming phone calls and
triggered alarms.

### Pattern with fallback

Controlling the amplitude of a vibration is a
[hardware-dependent capability](https://developer.android.com/develop/ui/views/haptics/haptics-apis.md.txt#amplitude_control). Playing a waveform on a low-end device
without this capability causes the device to vibrate at the maximum amplitude
for each positive entry in the amplitude array. If your app needs to accommodate
such devices, either use a pattern that doesn't generate a buzzing effect when
played in that condition, or design a simpler ON/OFF pattern that can be played
as a fallback instead.


```kotlin
if (vibrator.hasAmplitudeControl()) {
    vibrator.vibrate(
        VibrationEffect.createWaveform(
            smoothTimings, amplitudes, smoothRepeatIdx
        )
    )
} else {
    vibrator.vibrate(
        VibrationEffect.createWaveform(
            onOffTimings, onOffRepeatIdx
        )
    )
}
```

<br />

> [!NOTE]
> **Note:** The ON/OFF pattern is actually specified in the API as an OFF/ON sequence of durations. See more details in the [API reference documentation](https://developer.android.com/reference/android/os/VibrationEffect.md.txt#createWaveform(long%5B%5D,%20int)).

## Timeline anchored compositions with `VibrationEffect.Builder`

Starting in Android 16 (26Q4), [`VibrationEffect.Builder`](https://developer.android.com/reference/android/os/VibrationEffect.Builder.md.txt) is the
**preferred API** for creating complex vibration effects and compositions. It
lets you construct expressive haptic sensations by sequencing discrete haptic
elements along an absolute timeline with `startTimeMillis`.

`VibrationEffect.Builder` supports combining multiple vibration types:

- **Presets:** Predefined haptic pulses ([`VibrationEffect.Preset`](https://developer.android.com/reference/android/os/VibrationEffect.Preset.md.txt)) such as clicks and ticks.
- **Envelopes:** Dynamic continuous waveforms, including hardware-agnostic basic envelopes ([`BasicEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.BasicEnvelopeBuilder.md.txt)) and advanced frequency-modulated envelopes ([`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt)).
- **Existing VibrationEffects:** Primitive compositions ([`VibrationEffect.Composition`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt)), step waveforms ([`VibrationEffect.createWaveform`](https://developer.android.com/reference/android/os/VibrationEffect.md.txt#createWaveform(long%5B%5D,%20int))), predefined effects ([`VibrationEffect.createPredefined`](https://developer.android.com/reference/android/os/VibrationEffect.md.txt#createPredefined(int))), and one-shots ([`VibrationEffect.createOneShot`](https://developer.android.com/reference/android/os/VibrationEffect.md.txt#createOneShot(long,%20int))) imported using `addEvents()` or constructor copying.
- **Repeating sequences:** Continuous patterns configured with `setRepeatingEffect()`.

Vibrations built with `VibrationEffect.Builder` have built-in,
framework-level [automatic fallback](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#fallbacks) across their elements (including
presets, basic envelopes, and combined vibration effects), ensuring a
consistent user experience across different devices without requiring manual
capability checks. (Advanced waveform envelopes created with
`WaveformEnvelopeBuilder` require hardware support and don't have automatic
fallback support.)

### Compose with presets

Use [`VibrationEffect.Preset`](https://developer.android.com/reference/android/os/VibrationEffect.Preset.md.txt) to add common, predefined short haptic pulses
(such as `PRESET_CLICK`, `PRESET_TICK`, or `PRESET_LOW_TICK`) to a composition.
Presets are implemented by the device manufacturer to provide a crisp, short,
and pleasant vibration that aligns with [haptics principles](https://developer.android.com/develop/ui/views/haptics/haptics-principles.md.txt) for clear
haptics. For more details about these capabilities and how they work, see
[Vibration actuators primer](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt).

Presets replace the short primitives from the `VibrationEffect.Composition` API.
For longer or continuous haptic sensations---such as ramping up and down---use
[envelope waveforms](https://developer.android.com/reference/android/os/VibrationEffect.Envelope.md.txt) (PWLE) instead.

Each preset can be assigned an optional scale between `0.0f` and `1.0f` and is
placed at an explicit start time (in milliseconds) from the start of the
composition.

### Kotlin

```kotlin
val clickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_CLICK, /* scale= */ 0.8f
)
val tickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_TICK, /* scale= */ 0.5f
)

val effect = VibrationEffect.Builder()
    .addPreset(/* startTimeMillis= */ 0L, clickPreset)
    .addPreset(/* startTimeMillis= */ 100L, tickPreset)
    .build()

vibrator.vibrate(effect)
```

### Java

```java
VibrationEffect.Preset clickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_CLICK, /* scale= */ 0.8f
);
VibrationEffect.Preset tickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_TICK, /* scale= */ 0.5f
);

VibrationEffect effect = new VibrationEffect.Builder()
    .addPreset(/* startTimeMillis= */ 0L, clickPreset)
    .addPreset(/* startTimeMillis= */ 100L, tickPreset)
    .build();

vibrator.vibrate(effect);
```

### Compose with envelopes and presets

You can seamlessly combine [`VibrationEffect.Envelope`](https://developer.android.com/reference/android/os/VibrationEffect.Envelope.md.txt) instances (created
using [`BasicEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.BasicEnvelopeBuilder.md.txt) or [`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt)) with
presets to create rich, multi-segment haptic patterns.

Here is an example that plays a smooth ramp-up and fade-out envelope followed by
a sharp click preset:

### Kotlin

```kotlin
val basicEnvelope = VibrationEffect.Envelope.create(
    VibrationEffect.BasicEnvelopeBuilder()
        .setInitialSharpness(0.0f)
        .addControlPoint(1.0f, 1.0f, 300L)
        .addControlPoint(0.0f, 0.5f, 100L)
)
val clickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_CLICK, 0.9f
)

val mixedEffect = VibrationEffect.Builder()
    .addEnvelope(/* startTimeMillis= */ 0L, basicEnvelope)
    .addPreset(/* startTimeMillis= */ 450L, clickPreset)
    .build()

vibrator.vibrate(mixedEffect)
```

### Java

```java
VibrationEffect.Envelope basicEnvelope = VibrationEffect.Envelope.create(
    new VibrationEffect.BasicEnvelopeBuilder()
        .setInitialSharpness(0.0f)
        .addControlPoint(1.0f, 1.0f, 300L)
        .addControlPoint(0.0f, 0.5f, 100L)
);
VibrationEffect.Preset clickPreset = VibrationEffect.Preset.create(
    VibrationEffect.Preset.PRESET_CLICK, 0.9f
);

VibrationEffect mixedEffect = new VibrationEffect.Builder()
    .addEnvelope(/* startTimeMillis= */ 0L, basicEnvelope)
    .addPreset(/* startTimeMillis= */ 450L, clickPreset)
    .build();

vibrator.vibrate(mixedEffect);
```

### Reuse and shift existing events

To reuse or concatenate an existing `VibrationEffect` (including
`VibrationEffect.Composition`), retrieve its list of
[`VibrationEffect.Event`](https://developer.android.com/reference/android/os/VibrationEffect.Event.md.txt) objects using `getEvents()` and append them with
an offset using `addEvents(startTimeShiftMillis, events)` (or pass the effect
directly to the `VibrationEffect.Builder(effect)` constructor). When importing
`VibrationEffect.Composition` instances this way, the framework automatically
converts their primitives into presets, enabling runtime fallback support.

### Kotlin

```kotlin
val existingEffect = VibrationEffect.Builder()
    .addPreset(
        0L,
        VibrationEffect.Preset.create(VibrationEffect.Preset.PRESET_CLICK)
    )
    .addPreset(
        80L,
        VibrationEffect.Preset.create(VibrationEffect.Preset.PRESET_TICK)
    )
    .build()

// Shift and append the existing events 200ms into the new composition.
val combinedEffect = VibrationEffect.Builder()
    .addEvents(/* startTimeShiftMillis= */ 200L, existingEffect.events)
    .build()

vibrator.vibrate(combinedEffect)
```

### Java

```java
VibrationEffect existingEffect = new VibrationEffect.Builder()
    .addPreset(
        0L,
        VibrationEffect.Preset.create(VibrationEffect.Preset.PRESET_CLICK)
    )
    .addPreset(
        80L,
        VibrationEffect.Preset.create(VibrationEffect.Preset.PRESET_TICK)
    )
    .build();

// Shift and append the existing events 200ms into the new composition.
VibrationEffect combinedEffect = new VibrationEffect.Builder()
    .addEvents(/* startTimeShiftMillis= */ 200L, existingEffect.getEvents())
    .build();

vibrator.vibrate(combinedEffect);
```

### Create repeating compositions

Use `setRepeatingEffect(startTimeMillis, repeatingEffect, durationMillis)`
to add a repeating pattern to a composition:

### Kotlin

```kotlin
val repeatingPattern = VibrationEffect.Builder()
    .addPreset(
        0L,
        VibrationEffect.Preset.create(
            VibrationEffect.Preset.PRESET_CLICK, 1.0f
        )
    )
    .addPreset(
        150L,
        VibrationEffect.Preset.create(
            VibrationEffect.Preset.PRESET_LOW_TICK, 0.6f
        )
    )
    .build()

val repeatingEffect = VibrationEffect.Builder()
    .setRepeatingEffect(
        /* startTimeMillis= */ 0L,
        /* effect= */ repeatingPattern,
        /* durationMillis= */ 300L
    )
    .build()

vibrator.vibrate(repeatingEffect)
```

### Java

```java
VibrationEffect repeatingPattern = new VibrationEffect.Builder()
    .addPreset(
        0L,
        VibrationEffect.Preset.create(
            VibrationEffect.Preset.PRESET_CLICK, 1.0f
        )
    )
    .addPreset(
        150L,
        VibrationEffect.Preset.create(
            VibrationEffect.Preset.PRESET_LOW_TICK, 0.6f
        )
    )
    .build();

VibrationEffect repeatingEffect = new VibrationEffect.Builder()
    .setRepeatingEffect(
        /* startTimeMillis= */ 0L,
        /* effect= */ repeatingPattern,
        /* durationMillis= */ 300L
    )
    .build();

vibrator.vibrate(repeatingEffect);
```

### Timing, validation, and drift management

When designing compositions with `VibrationEffect.Builder`, keep the following
timing and validation rules in mind:

- **Strictly increasing start times:** Every element added to the builder must have a `startTimeMillis` that's strictly greater than or equal to the preceding element's start time.
- **Build-time validation:** The builder performs best-effort validation at `build()` time using known element durations (or a 1 ms minimum for presets). If an impossible overlap is detected, it throws an `IllegalArgumentException`.
- **Playback sequential shifting:** If a previous vibration element is still physically playing when the next element's start time arrives, the framework automatically shifts the next element to the earliest available time slot. This ensures that events don't overlap and no vibrations are dropped, though it may introduce slight timing drift if events are scheduled too close together. To minimize drift, allow sufficient time (e.g. 50 ms or more) between consecutive haptic events.

## Create vibration primitives compositions

> [!NOTE]
> **Note:** On Android 16 (26Q4) and higher, [`VibrationEffect.Builder`](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#composition-builder) is the preferred API for composing vibration effects. `VibrationEffect.Composition` was introduced in Android 11 and remains supported for compatibility with earlier Android versions.

This section presents how to compose vibrations using
[`VibrationEffect.Composition`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt). The composition [primitives](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#primitives), described
earlier on this page, are implemented by the device manufacturer. They provide a
crisp, short, and pleasant vibration that aligns with [haptics principles](https://developer.android.com/develop/ui/views/haptics/haptics-principles.md.txt)
for clear haptics. For more details about these capabilities and how they work,
see [Vibration actuators primer](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt).

Unlike `VibrationEffect.Builder`, the `VibrationEffect.Composition` API
doesn't have automatic fallbacks for unsupported primitives. Therefore:

1. Before activating your advanced haptics, check that a given device supports
   all the primitives you're using.

2. Disable the consistent set of experiences that are unsupported, not just the
   effects that are missing a primitive.

> [!NOTE]
> **Note:** On Android 16 (26Q4) and higher, you can enable automatic fallback for an existing `VibrationEffect.Composition` by converting it with `VibrationEffect.Builder`:

- **Kotlin:** `val fallbackEffect = VibrationEffect.Builder(compositionEffect).build()` (or `.addEvents(0L, compositionEffect.events)`)
- **Java:** `VibrationEffect fallbackEffect =` `new VibrationEffect.Builder(compositionEffect).build();` (or `.addEvents(0L, compositionEffect.getEvents())`)

When constructed with `VibrationEffect.Builder`, the framework converts the
composition primitives into presets and automatically provides runtime fallback
if any primitive isn't supported on the user's device.

### Composed vibration effects

You can create composed vibration effects with
[`VibrationEffect.Composition`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt). Here is an example of a slowly rising
effect followed by a sharp click effect:


```kotlin
vibrator.vibrate(
    VibrationEffect.startComposition().addPrimitive(
        VibrationEffect.Composition.PRIMITIVE_SLOW_RISE
    ).addPrimitive(
        VibrationEffect.Composition.PRIMITIVE_CLICK
    ).compose()
)
```

<br />

A composition is created by adding primitives to be played in sequence. Each
primitive is also scalable, so you can control the amplitude of the vibration
generated by each of them. The scale is defined as a value between 0 and 1,
where 0 actually maps to a minimum amplitude at which this primitive can be
(barely) felt by the user.

### Create variants in vibration primitives

If you'd like to create a weak and strong version of the same primitive, create
strength ratios of 1.4 or more, so the difference in intensity can be readily
perceived. Don't try to create more than three intensity levels of the same
primitive, because they aren't perceptually distinct. For example, use scales of
0.5, 0.7, and 1.0 to create low, medium, and high intensity versions of a
primitive.

### Add gaps between vibration primitives

The composition can also specify delays to be added in between consecutive
primitives. This delay is expressed in milliseconds since the end of the
previous primitive. In general, a 5 to 10 ms gap between two primitives is too
short to be detectable. Use a gap on the order of 50 ms or longer if you want to
create a discernible gap between two primitives. Here is an example of a
composition with delays:


```kotlin
val delayMs = 100
vibrator.vibrate(
    VibrationEffect.startComposition().addPrimitive(
        VibrationEffect.Composition.PRIMITIVE_SPIN, 0.8f
    ).addPrimitive(
        VibrationEffect.Composition.PRIMITIVE_SPIN, 0.6f
    ).addPrimitive(
        VibrationEffect.Composition.PRIMITIVE_THUD, 1.0f, delayMs
    ).compose()
)
```

<br />

### Check which primitives are supported

The following APIs can be used to verify the device support for specific
primitives:


```kotlin
val primitive = VibrationEffect.Composition.PRIMITIVE_LOW_TICK

if (vibrator.areAllPrimitivesSupported(primitive)) {
    vibrator.vibrate(
        VibrationEffect.startComposition()
            .addPrimitive(primitive).compose()
    )
} else {
    // Play a predefined effect or custom pattern as a fallback.
}
```

<br />

It's also possible to check multiple primitives and then decide which ones to
compose based on the device support level:


```kotlin
val primitives: IntArray = intArrayOf(
    VibrationEffect.Composition.PRIMITIVE_LOW_TICK,
    VibrationEffect.Composition.PRIMITIVE_TICK,
    VibrationEffect.Composition.PRIMITIVE_CLICK
)
val supported: BooleanArray = vibrator.arePrimitivesSupported(*primitives)
```

<br />

## Examples of vibration compositions

The following sections provide several examples of vibration compositions, taken
from the [haptics sample app](https://github.com/android/platform-samples/tree/main/samples/user-interface/haptics) on GitHub.

### Resist (with low ticks)

You can control the amplitude of the primitive vibration to convey useful
feedback to an action in progress. Closely-spaced scale values can be used to
create a smooth crescendo effect of a primitive. The delay between consecutive
[primitives](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#primitives) can also be dynamically set based on the user interaction. This
is illustrated in the following example of a view animation controlled by a drag
gesture and augmented with haptics.
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of a circle being dragged down.](https://developer.android.com/static/develop/ui/views/haptics/images/resist-demo.gif) ![Plot of input vibration waveform.](https://developer.android.com/static/develop/ui/views/haptics/images/resist-waveform.svg)

**Figure 1.** This waveform represents the
output acceleration of the vibration on a device.


```kotlin
@Composable
fun ResistScreen() {
    // Control variables for the dragging of the indicator.
    var isDragging by remember { mutableStateOf(false) }
    var dragOffset by remember { mutableFloatStateOf(0f) }

    // Only vibrates while the user is dragging
    LaunchedEffect(isDragging) {
        // Continuously run the effect for vibration to occur even when the view
        // is not being drawn, when user stops dragging midway through gesture.
        while (isDragging) {
            // Calculate the interval inversely proportional to the drag offset.
            val vibrationInterval = calculateVibrationInterval(dragOffset)
            // Calculate the scale directly proportional to the drag offset.
            val vibrationScale = calculateVibrationScale(dragOffset)

            delay(vibrationInterval)
            vibrator.vibrate(
                VibrationEffect.startComposition().addPrimitive(
                    VibrationEffect.Composition.PRIMITIVE_LOW_TICK,
                    vibrationScale
                ).compose()
            )
        }
    }

    Column(
        Modifier
            .draggable(
                orientation = Orientation.Vertical,
                onDragStarted = {
                    isDragging = true
                },
                onDragStopped = {
                    isDragging = false
                },
                state = rememberDraggableState { delta ->
                    dragOffset += delta
                }
            )
    ) {
        // Build the indicator UI based on how much the user has dragged it.
        ResistIndicator(dragOffset)
    }
}
```

<br />

### Expand (with rise and fall)

There are two [primitives](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#primitives) for ramping up the perceived vibration intensity:
[`PRIMITIVE_QUICK_RISE`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_QUICK_RISE) and [`PRIMITIVE_SLOW_RISE`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_SLOW_RISE). They both reach
the same target, but with different durations. There is only one primitive for
ramping down, [`PRIMITIVE_QUICK_FALL`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_QUICK_FALL). These primitives work better
together to create a waveform segment that grows in intensity and then dies off.
You can align scaled primitives to prevent sudden jumps in amplitude between
them, which also works well for extending the overall effect duration.
Perceptually, people always notice the rising portion more than the falling
portion, so making the rising portion shorter than the falling can be used to
shift the emphasis towards the falling portion.

Here is an example of an application of this composition for expanding and
collapsing a circle. The rise effect can enhance the feeling of expansion during
the animation. The combination of rise and fall effects helps emphasize the
collapsing at the end of the animation.
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of an expanding circle.](https://developer.android.com/static/develop/ui/views/haptics/images/expand-demo.gif) ![Plot of input vibration waveform.](https://developer.android.com/static/develop/ui/views/haptics/images/expand-waveform.svg)

**Figure 2.**This waveform represents the
output acceleration of the vibration on a device.


```kotlin
enum class ExpandShapeState {
    Collapsed,
    Expanded
}

@Composable
fun ExpandScreen() {
    // Control variable for the state of the indicator.
    var currentState by remember { mutableStateOf(ExpandShapeState.Collapsed) }

    // Animation between expanded and collapsed states.
    val transitionData = updateTransitionData(currentState)

    Column(
        Modifier
            .clickable(
                onClick = {
                    if (currentState == ExpandShapeState.Collapsed) {
                        currentState = ExpandShapeState.Expanded
                        vibrator.vibrate(
                            VibrationEffect.startComposition().addPrimitive(
                                VibrationEffect.Composition.PRIMITIVE_SLOW_RISE,
                                0.3f
                            ).addPrimitive(
                                VibrationEffect.Composition.PRIMITIVE_QUICK_FALL,
                                0.3f
                            ).compose()
                        )
                    } else {
                        currentState = ExpandShapeState.Collapsed
                        vibrator.vibrate(
                            VibrationEffect.startComposition().addPrimitive(
                                VibrationEffect.Composition.PRIMITIVE_SLOW_RISE
                            ).compose()
                        )
                    }
                }
            )
    ) {
        // Build the indicator UI based on the current state.
        ExpandIndicator(transitionData)
    }
}
```

<br />

### Wobble (with spins)

One of the key [haptics principles](https://developer.android.com/develop/ui/views/haptics/haptics-principles.md.txt) is to delight users. A fun way to
introduce a pleasant unexpected vibration effect is to use
[`PRIMITIVE_SPIN`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_SPIN). This primitive is most effective when it is called more
than once. Multiple spins concatenated can create a wobbling and unstable
effect, which can be further enhanced by applying a somewhat random scaling on
each primitive. You can also experiment with the gap between successive spin
[primitives](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#primitives). Two spins without any gap (0 ms in between) creates a tight
spinning sensation. Increasing the inter-spin gap from 10 to 50 ms leads to a
looser spinning sensation, and can be used to match the duration of a video or
animation.

Don't use a gap that is longer than 100 ms, as the successive spins no longer
integrate well and begin to feel like individual effects.

Here is an example of an elastic shape that bounces back after being dragged
down and then released. The animation is enhanced with a pair of spin effects,
played with varying intensities that are proportional to the bounce
displacement.
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of an elastic shape bouncing](https://developer.android.com/static/develop/ui/views/haptics/images/wobble-demo.gif) ![Plot of input vibration waveform](https://developer.android.com/static/develop/ui/views/haptics/images/wobble-waveform.svg)

**Figure 3.** This waveform represents the
output acceleration of the vibration on a device.


```kotlin
@Composable
fun WobbleScreen() {
    // Control variables for the dragging and animating state of the elastic.
    var dragDistance by remember { mutableFloatStateOf(0f) }
    var isWobbling by remember { mutableStateOf(false) }

    // Use drag distance to create an animated float value behaving like a spring.
    val dragDistanceAnimated by animateFloatAsState(
        targetValue = if (dragDistance > 0f) dragDistance else 0f,
        animationSpec = spring(
            dampingRatio = Spring.DampingRatioHighBouncy,
            stiffness = Spring.StiffnessMedium
        ),
        // The spring ends on its target. An end value of 0f means that the
        // shape is back at rest, so the wobble is over.
        finishedListener = { endValue -> if (endValue == 0f) isWobbling = false },
    )

    LaunchedEffect(isWobbling) {
        while (isWobbling) {
            val displacement = dragDistanceAnimated / MAX_DRAG_DISTANCE
            // Use some sort of minimum displacement so the final few frames
            // of animation don't generate a vibration.
            if (displacement > SPIN_MIN_DISPLACEMENT) {
                vibrator.vibrate(
                    VibrationEffect.startComposition().addPrimitive(
                        VibrationEffect.Composition.PRIMITIVE_SPIN,
                        nextSpinScale(displacement)
                    ).addPrimitive(
                        VibrationEffect.Composition.PRIMITIVE_SPIN,
                        nextSpinScale(displacement)
                    ).compose()
                )
            }
            // Delay the next check for a sufficient duration until the
            // current composition finishes. Note that you can use
            // Vibrator.getPrimitiveDurations API to calculcate the delay.
            delay(VIBRATION_DURATION)
        }
    }

    Box(
        Modifier
            .fillMaxSize()
            .draggable(
                onDragStopped = {
                    // Wobble only if the shape is far enough from rest to vibrate.
                    // It then springs back to 0f, and the finishedListener ends
                    // the wobble.
                    val displacement = dragDistanceAnimated / MAX_DRAG_DISTANCE
                    isWobbling = displacement > SPIN_MIN_DISPLACEMENT
                    dragDistance = 0f
                },
                orientation = Orientation.Vertical,
                state = rememberDraggableState { delta ->
                    isWobbling = false
                    dragDistance += delta
                }
            )
    ) {
        // Draw the wobbling shape using the animated spring-like value. The
        // lambda defers the read to the draw phase, so the animation doesn't
        // recompose this screen on every frame.
        WobbleShape { dragDistanceAnimated }
    }
}

// Calculate a random scale for each spin to vary the full effect.
fun nextSpinScale(displacement: Float): Float {
    // Generate a random offset in the range [-0.1, +0.1] to be added to the
    // vibration scale so the spin effects have slightly different values.
    val randomOffset: Float = Random.Default.nextFloat() * 0.2f - 0.1f
    return (displacement + randomOffset).absoluteValue.coerceIn(0f, 1f)
}
```

<br />

### Bounce (with thuds)

Another advanced application of vibration effects is to simulate physical
interactions. [`PRIMITIVE_THUD`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_THUD) can create a strong and reverberating
effect, which can be paired with the visualization of an impact, in a video or
animation for example, to augment the overall experience.

Here is an example of a ball drop animation enhanced with a thud effect played
each time the ball bounces off the bottom of the screen:
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of a dropped ball bouncing off the bottom of the screen.](https://developer.android.com/static/develop/ui/views/haptics/images/bounce-demo.gif) ![Plot of input vibration waveform.](https://developer.android.com/static/develop/ui/views/haptics/images/bounce-waveform.svg)

**Figure 4.** This waveform represents the
output acceleration of the vibration on a device.


```kotlin
enum class BallPosition {
    Start,
    End
}

@Composable
fun BounceScreen() {
    // Control variable for the state of the ball.
    var ballPosition by remember { mutableStateOf(BallPosition.Start) }
    // Plain holder for the bounce count. It's read only in the effect and in
    // the click handler, never in composition, so it needs no snapshot state.
    val bounceCount = remember { intArrayOf(0) }

    // Animation for the bouncing ball.
    val transitionData = updateTransitionData(ballPosition)
    val collisionData = updateCollisionData(transitionData)

    // Ball is about to contact floor. The effect runs only when the collision
    // state changes, so it vibrates once per collision. Nothing here suspends,
    // so a keyed SideEffect does the job without launching a coroutine.
    SideEffect(collisionData.collisionWithFloor) {
        if (collisionData.collisionWithFloor) {
            val vibrationScale = 0.7.pow(bounceCount[0]++).toFloat()
            vibrator.vibrate(
                VibrationEffect.startComposition().addPrimitive(
                    VibrationEffect.Composition.PRIMITIVE_THUD,
                    vibrationScale
                ).compose()
            )
        }
    }

    Box(
        Modifier
            .fillMaxSize()
            .clickable {
                if (transitionData.isAtStart) {
                    ballPosition = BallPosition.End
                } else {
                    ballPosition = BallPosition.Start
                    bounceCount[0] = 0
                }
            },
    ) {
        // Build the ball UI based on the current state.
        BouncingBall(transitionData)
    }
}
```

<br />

## Vibration waveform with envelopes

The process for [creating custom vibration patterns](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#custom_vibration_patterns) lets you control the
vibration amplitude to create smooth effects of ramping up and down. This
section explains how to create dynamic haptic effects using waveform envelopes
that allow for precise control of the vibration amplitude and frequency over
time. This lets you craft richer and more nuanced haptic experiences.

Starting in Android 16 (API level 36), the system provides the following APIs to
create a vibration waveform envelope by defining a sequence of control points:

- **[`BasicEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.BasicEnvelopeBuilder.md.txt):** An accessible approach to creating hardware-agnostic haptic effects.
- **[`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt):** A more advanced approach to creating haptic effects; requires familiarity with haptics hardware.

Android doesn't provide fallbacks for envelope effects. If you require this
support, complete the following steps:

1. Check a given device supports envelope effects using [`Vibrator.areEnvelopeEffectsSupported()`](https://developer.android.com/reference/android/os/Vibrator.md.txt#areEnvelopeEffectsSupported()).
2. Disable the consistent set of experiences that are unsupported, or use [custom vibration patterns](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#custom_vibration_patterns) or [compositions](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt#vibrator-output-acceleratio) as fallback alternatives.

To create more basic envelope effects, use the `BasicEnvelopeBuilder` with these
parameters:

- An **[intensity](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt#vibration-acceleration-levels)** value in the range \\( \[0, 1\] \\), which represents the perceived strength of the vibration. For example, a value of \\( 0.5 \\) is perceived as half the global maximum intensity that can be achieved by the device.
- A **sharpness** value in the range \\( \[0, 1\] \\), which represents the
  crispness of the vibration. Lower values translate to smoother vibrations,
  while higher values create a more sharp sensation.

  > [!NOTE]
  > **Note:** Setting an initial sharpness is optional. If omitted, the framework defaults the initial sharpness to the value of the first control point.

- A **duration** value, which represents the time, in milliseconds, taken to
  transition from the last control point (that is, an intensity and sharpness
  pair) to the new one.

> [!CAUTION]
> **Caution:** When using the basic envelope API for envelope based vibrations, check that your effect concludes with a control point of zero intensity. Otherwise, an [`IllegalStateException`](https://developer.android.com/reference/java/lang/IllegalStateException.md.txt) occurs.

Here is an example waveform that ramps up the intensity from a low-pitch to a
high-pitch, maximum-strength vibration over 500 ms and then ramps back down to
\\( 0 \\) (off) over 100 ms.


```kotlin
vibrator.vibrate(
    VibrationEffect.BasicEnvelopeBuilder()
        .setInitialSharpness(0.0f)
        .addControlPoint(1.0f, 1.0f, 500)
        .addControlPoint(0.0f, 1.0f, 100)
        .build()
)
```

<br />

If you have more advanced knowledge of haptics, you can define envelope effects
using `WaveformEnvelopeBuilder`. When using this object, you can access the
[frequency-to-output-acceleration mapping (FOAM)](https://developer.android.com/develop/ui/views/haptics/actuators.md.txt#vibrator-output-acceleratio) through the
[`VibratorFrequencyProfile`](https://developer.android.com/reference/android/os/vibrator/VibratorFrequencyProfile.md.txt).

- An amplitude value in the range \\( \[0, 1\] \\), which represents the achievable vibration strength at given frequency, as determined by the device FOAM. For example, a value of \\( 0.5 \\) generates half the maximum output acceleration that can be achieved at the given frequency.
- A **frequency** value, specified in Hertz.

  > [!NOTE]
  > **Note:** Setting an initial frequency for `WaveformEnvelopeBuilder` is optional. If omitted, the framework defaults the initial frequency to the value of the first control point.

- A **duration** value, which represents the time, in milliseconds, taken to
  transition from the last control point to the new one.

> [!NOTE]
> **Note:** To help your vibration patterns play correctly, use frequencies within the device's capabilities. The system completely ignores vibration effects that contain unsupported frequencies. Refer to the [`VibratorFrequencyProfile` API
> reference](https://developer.android.com/reference/android/os/vibrator/VibratorFrequencyProfile) to determine the supported frequency range. In addition, check device support for envelope effects using [`VibratorEnvelopeEffectInfo`](https://developer.android.com/reference/android/os/vibrator/VibratorEnvelopeEffectInfo.md.txt).

The following code shows an example waveform that defines a 400 ms vibration
effect. It begins with a 50 ms amplitude ramp, from off to full, at a constant
60 Hz. Then, the frequency ramps up to 120 Hz over the next 100 ms and remains
at that level for 200 ms. Finally, the amplitude ramps down to \\( 0 \\), and
the frequency returns to 60 Hz over the last 50 ms:


```kotlin
vibrator.vibrate(
    VibrationEffect.WaveformEnvelopeBuilder()
        .addControlPoint(1.0f, 60f, 50)
        .addControlPoint(1.0f, 120f, 100)
        .addControlPoint(1.0f, 120f, 200)
        .addControlPoint(0.0f, 60f, 50)
        .build()
)
```

<br />

The following sections provide several examples of vibration waveforms with
envelopes.

### Bouncing spring

A previous sample uses [`PRIMITIVE_THUD`](https://developer.android.com/reference/android/os/VibrationEffect.Composition.md.txt#PRIMITIVE_THUD) to simulate [physical bounce
interactions](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects#bounce). The [basic envelope API](https://developer.android.com/reference/android/os/VibrationEffect.BasicEnvelopeBuilder.md.txt) offers significantly finer
control, allowing you to precisely tailor vibration intensity and sharpness.
This results in haptic feedback that more accurately follows animated events.

Here's an example of a free-falling spring with the animation enhanced with a
basic envelope effect played each time the spring bounces off the bottom of the
screen:
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of a dropped spring bouncing off the bottom of the screen.](https://developer.android.com/static/develop/ui/views/haptics/images/bouncing-spring.gif) ![Plot of input vibration waveform.](https://developer.android.com/static/develop/ui/views/haptics/images/spring-waveform-graph.svg)

**Figure 5.** An output acceleration waveform graph for a vibration that
simulates a bouncing spring.


```kotlin
@Composable
fun BouncingSpringAnimation() {
    // The spring's height above the floor: 1f is the drop height, 0f is the floor.
    val springHeight = remember { Animatable(1f) }
    var isAnimating by remember { mutableStateOf(true) }

    LaunchedEffect(isAnimating) {
        if (!isAnimating) return@LaunchedEffect
        springHeight.snapTo(1f)

        // Each bounce reaches a fraction of the previous height.
        var bounceHeight = 1f
        while (bounceHeight > MIN_BOUNCE_HEIGHT) {
            // Fall to the floor, speeding up like a falling object. A fall from
            // a greater height takes longer.
            val fallDurationMs = (DROP_DURATION_MS * sqrt(bounceHeight)).toInt()
            springHeight.animateTo(0f, tween(fallDurationMs, easing = EaseInQuad))

            // The spring hits the floor: play a "boing" envelope effect that fades
            // out. A higher bounce gives a stronger and sharper vibration.
            vibrator.vibrate(
                VibrationEffect.BasicEnvelopeBuilder()
                    // Starting from zero sharpness here, will simulate a smoother
                    // "boing" effect.
                    .setInitialSharpness(0f)
                    // Add a control point to reach the target intensity and
                    // sharpness very quickly.
                    .addControlPoint(bounceHeight, bounceHeight * MAX_SHARPNESS, 20L)
                    // Add a control point to fade out the vibration intensity while
                    // maintaining sharpness.
                    .addControlPoint(0f, bounceHeight * MAX_SHARPNESS, fallDurationMs.toLong())
                    .build()
            )

            // Bounce back up to a lower height, slowing down like a thrown object.
            // When the next bounce is too small, the spring stays on the floor.
            bounceHeight *= BOUNCE_DAMPING
            if (bounceHeight > MIN_BOUNCE_HEIGHT) {
                val riseDurationMs = (DROP_DURATION_MS * sqrt(bounceHeight)).toInt()
                springHeight.animateTo(bounceHeight, tween(riseDurationMs, easing = EaseOutQuad))
            }
        }
        isAnimating = false
    }

    Box(
        modifier = Modifier
            .fillMaxSize()
            .clickable(enabled = !isAnimating) { isAnimating = true }
            .drawBehind {
                // Read the height in the draw phase, and scale it to the distance
                // between the top of the box and the floor.
                val floorTop = size.height - FLOOR_HEIGHT.toPx()
                val dropDistance = floorTop - SPRING_HEIGHT.toPx()
                drawSpring(topY = dropDistance * (1f - springHeight.value))
                drawFloor(top = floorTop)
            }
    ) {
        if (!isAnimating) {
            Text("Tap to restart", Modifier.align(Alignment.Center))
        }
    }
}
```

<br />

### Rocket launch

A previous sample shows how to use the basic envelope API to
simulate a bouncy spring reaction. The [`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt) unlocks
precise control over the device's full frequency range, enabling highly
customized haptic effects. By combining this with FOAM data, you can tailor
vibrations to specific frequency capabilities.

Here's an example which demonstrates a rocket launch simulation using a dynamic
vibration pattern. The effect goes from the minimum supported frequency
acceleration output, 0.1 G, to the resonant frequency, always maintaining a 10%
amplitude input. This lets the effect start with a reasonably strong output and
increase the perceived intensity and sharpness, even though the driving
amplitude is the same. Upon reaching resonance, the effect frequency descends
back to the minimum, which is perceived as descending intensity and sharpness.
This creates a sensation of initial resistance followed by a release, mimicking
a launch into space.

This effect isn't possible with the basic envelope API, as it abstracts away the
device-specific information about its resonant frequency and output acceleration
curve. Increasing sharpness can push the equivalent frequency beyond resonance,
potentially causing an unintended acceleration dip.
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Animation of a rocket ship taking off from the bottom of the screen.](https://developer.android.com/static/develop/ui/views/haptics/images/rocket-launch.gif) ![Plot of input vibration waveform.](https://developer.android.com/static/develop/ui/views/haptics/images/rocket-waveform-graph.svg)

**Figure 6.** An output acceleration waveform graph for a vibration that
simulates a rocket launch.


```kotlin
@Composable
fun RocketLaunchAnimation() {
    var isLaunched by remember { mutableStateOf(false) }
    val animation = remember { Animatable(0f) }

    val animationDuration = 3000
    LaunchedEffect(isLaunched) {
        if (isLaunched) {
            animation.animateTo(
                1.2f, // Overshoot so that the rocket goes off the screen.
                animationSpec = tween(
                    durationMillis = animationDuration,
                    // Applies an easing curve with a slow start and rapid acceleration
                    // towards the end.
                    easing = CubicBezierEasing(1f, 0f, 0.75f, 1f)
                )
            )
            animation.snapTo(0f)
            isLaunched = false
        }
    }

    Canvas(
        modifier = Modifier
            .fillMaxSize()
            .clickable {
                if (!isLaunched) {
                    // Play vibration with same duration as the animation, using 70% of
                    // the time for the rise of the vibration, to match the easing curve
                    // defined previously.
                    playVibration(vibrator, animationDuration.toLong(), 0.7f)
                    isLaunched = true
                }
            }
            .background(colorResource(R.color.background))
    ) {
        // Read the animation in the draw phase, and scale it to the canvas height.
        drawRocket(size.height * animation.value)
    }
}

private fun playVibration(
    vibrator: Vibrator,
    totalDurationMs: Long,
    riseBias: Float,
    minOutputAccelerationGs: Float = 0.1f,
) {
    require(riseBias in 0f..1f) { "Rise bias must be between 0 and 1." }

    if (!vibrator.areEnvelopeEffectsSupported()) {
        return
    }

    val resonantFrequency = vibrator.resonantFrequency
    if (resonantFrequency.isNaN()) {
        // Device doesn't have or expose a resonant frequency.
        return
    }

    val startFrequency = vibrator.frequencyProfile?.getFrequencyRange(minOutputAccelerationGs)?.lower ?: return

    if (startFrequency >= resonantFrequency) {
        // Vibrator can't generate the minimum required output at lower frequencies.
        return
    }

    val minDurationMs = vibrator.envelopeEffectInfo.minControlPointDurationMillis
    val rampUpDurationMs = (riseBias * totalDurationMs).toLong() - minDurationMs
    val rampDownDurationMs = totalDurationMs - rampUpDurationMs - minDurationMs

    vibrator.vibrate(
        VibrationEffect.WaveformEnvelopeBuilder()
            // Quickly reach the target output at the start frequency
            .addControlPoint(0.1f, startFrequency, minDurationMs)
            .addControlPoint(0.1f, resonantFrequency, rampUpDurationMs)
            .addControlPoint(0.1f, startFrequency, rampDownDurationMs)
            // Controlled ramp down to zero to avoid ringing after the vibration.
            .addControlPoint(0.0f, startFrequency, minDurationMs)
            .build()
    )
}
```

<br />

### LavaBeats

As in the [Rocket Launch](https://developer.android.com/develop/ui/views/haptics/custom-haptic-effects.md.txt#rocket-launch) example, the [`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt) API
enables the design of many complex haptic effects by enabling the control of
amplitude and frequency segments in a vibration. Another example of such a
design is the emulation of more abstract physical sensations, such as
"liveliness".

This can be accomplished by representing biomarkers of a typical
electrocardiogram (ECG) signal with vibration segments of certain amplitudes and
frequencies. `LavaBeats` is an example where two characteristic segments of an
ECG recording are represented as two pulses separated by a time delay. The
first characteristic pulse is the QRS complex, which shows as a sharp peak of
high amplitude and short duration. The second pulse is the T wave, which has
lower amplitude, longer duration, and a smoother shape (see Figure 7).

Use the [`WaveformEnvelopeBuilder`](https://developer.android.com/reference/android/os/VibrationEffect.WaveformEnvelopeBuilder.md.txt) to construct various repetitions of
these two pulses separated by a fixed first-to-second pulse delay. The first
pulse can be a chirp signal that starts at a low frequency and ends at a higher
frequency over a short duration. The second pulse can be represented as a single
period of a low frequency sinusoid. We can compose the two pulses into a beat,
and repeat the composition several times with delay in-between, following a
typical beats-per-minute (bpm) rate. The result is a haptic effect that
resembles a beating heart.

You can try `LavaBeats` in our [haptics sample app](https://github.com/android/platform-samples/tree/main/samples/user-interface/haptics) on GitHub and feel the
effect accompanied by a lava-lamp visualization that beats at the same rhythm as
the haptic effect. You can also change the settings of the effect to create
different beating sensations by modifying the amplitudes, frequencies, durations
and delays of the two pulses.
![](https://developer.android.com/static/develop/ui/views/haptics/images/demo-portrait.svg) ![Lava lamp animation that beats with a haptic heartbeat pattern.](https://developer.android.com/static/develop/ui/views/haptics/images/lavabeats-demo.gif) ![Plot of an ECG segment and its characteristic waveforms](https://developer.android.com/static/develop/ui/views/haptics/images/lavabeats-design.png)

**Figure 7.** A segment of an ECG recording
with the QRS complex and the T wave


```kotlin
private fun createEnvelopeEffect(
    beatParameters: List<BeatParameter>
): VibrationEffect =
    VibrationEffect.WaveformEnvelopeBuilder()
        .apply {
            repeat(beatParameters.getNumBeats()) {
                // First pulse chirp
                addControlPoint(
                    beatParameters.getFirstPulseAmplitude(),
                    beatParameters.getFirstPulseStartFreq(),
                    ENVELOPE_RAMP_DURATION_MILLIS,
                )
                addControlPoint(
                    beatParameters.getFirstPulseAmplitude(),
                    beatParameters.getFirstPulseEndFreq(),
                    beatParameters.getFirstPulseDurationMillis().toLong(),
                )
                addControlPoint(
                    0f,
                    beatParameters.getFirstPulseEndFreq(),
                    ENVELOPE_RAMP_DURATION_MILLIS,
                )

                // Delay between first and second pulse
                addControlPoint(
                    0f,
                    beatParameters.getFirstPulseEndFreq(),
                    beatParameters.getFirstToSecondPulseDelayMillis().toLong(),
                )

                // Second pulse
                addControlPoint(
                    beatParameters.getSecondPulseAmplitude(),
                    beatParameters.getSecondPulseFreq(),
                    ENVELOPE_RAMP_DURATION_MILLIS,
                )
                addControlPoint(
                    beatParameters.getSecondPulseAmplitude(),
                    beatParameters.getSecondPulseFreq(),
                    (1_000 / (2f * beatParameters.getSecondPulseFreq())).toLong(),
                )
                addControlPoint(
                    0f,
                    beatParameters.getSecondPulseFreq(),
                    ENVELOPE_RAMP_DURATION_MILLIS,
                )
                addControlPoint(
                    0f,
                    beatParameters.getSecondPulseFreq(),
                    beatParameters.getBeatDelayMillis().toLong(),
                )
            }
        }
        .build()

/** A parameter of a haptic beat effect that represents an ECG signal parameter */
data class BeatParameter(
    val description: String = "",
    val value: Float = 0f,
    val range: ClosedFloatingPointRange<Float> = 0f..1f,
    val steps: Int = 0,
    val isFrequencyType: Boolean = false,
)
```

<br />