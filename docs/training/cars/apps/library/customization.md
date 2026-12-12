---
title: https://developer.android.com/training/cars/apps/library/customization
url: https://developer.android.com/training/cars/apps/library/customization
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

The Car App Library lets you customize the content of each template and some of
the styling for your app to let your brand stand out.

Customization follows a three-layer approach:

1. **Library defaults:** Standard templates built on Material Design providing adaptive breakpoints, platform-agnostic layouts, and neutral monochromatic styling.
2. **OEM overrides:** Vehicle OEM configurations that adapt layouts and sizing to specific vehicle cabin hardware and regional safety requirements.
3. **App expression:** An explicit developer opt-in choice to apply brand typography, color, and iconography.

Before declaring style overrides in code, you can use the
[Car App Library Figma design kit](https://www.figma.com/community/file/1506418622696735515/car-app-templates-design-kit?q_id=e7e7bdcc-a314-4187-b073-5d0a3d6cb278) to prototype token transformations and
test contrast fallbacks.

## Theming options

When integrating your app with the Car App Library, you declare your
customization intent upfront. You can opt in to app theming or adopt
the default vehicle theme.

- **Opt in to app theming:** By opting in, your custom color, shape, and typography tokens override default vehicle styling across actionable controls. Main background surfaces remain reserved to a monochromatic neutral to prevent visual clashes with vehicle cabin hardware.
- **Adopt default vehicle theming:** If your app has minimal custom branding requirements, you can adopt the default OEM theming, which will vary by vehicle OEM. This system theme applies universally across infotainment surfaces, including settings and launcher views.

### Opt in to app theming (Car App Library Version 1.9 and higher)

To opt in to app theming, you must declare a custom theme in your app's
manifest file. Starting in Car App API level 9, hosts on Android Automotive OS
can apply dynamic, OEM-provided styling to your app's templates. If you don't
declare a custom theme in the manifest, your app adopts the default vehicle
theming. To control whether your app adopts system styling or retains your
custom app theme, override [`getCarAppThemeSource()`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#getCarAppThemeSource()) in your
[`CarAppService`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt) implementation as follows:

> [!IMPORTANT]
> **Important:** Apps that add custom theming to Car App Library components with version 1.9 or higher **must support both light and dark themes** . For details, see the [Car app quality guidelines](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt#theming).

1. **Adopt system and OEM styling (default):** By default, `getCarAppThemeSource()` returns [`THEME_SOURCE_SYSTEM`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#THEME_SOURCE_SYSTEM()). On API 9 and higher hosts, your app automatically inherits the vehicle's system-provided theme.
2. **Retain custom app branding:** Override `getCarAppThemeSource()` in your
   `CarAppService` to return [`THEME_SOURCE_APP`](https://developer.android.com/reference/androidx/car/app/CarAppService.md.txt#THEME_SOURCE_APP()) to preserve your custom
   theme attributes and Car App Library default styling:


   ```kotlin
   @OptIn(ExperimentalCarApi::class)
   override fun getCarAppThemeSource(): Int {
       // Retain custom app styling and CAL defaults, bypassing dynamic OEM styling.
       return CarAppService.THEME_SOURCE_APP
   }
   ```

   <br />

3. Add a `<meta-data>` element under the `<application>` element in your
   `AndroidManifest.xml` file:

   ```xml
   <meta-data
       android:name="androidx.car.app.theme"
       android:resource="@style/MyCarAppTheme" />
   ```
4. Declare your style resource to set the attributes for your custom car app
   theme:


   ```xml
   <resources>
       <style name="MyCarAppTheme">
           <item name="carColorPrimary">@color/my_primary_car_color</item>
           <item name="carColorPrimaryDark">@color/my_primary_dark_car_color</item>
           <item name="carColorSecondary">@color/my_secondary_car_color</item>
           <item name="carColorSecondaryDark">@color/my_secondary_dark_car_color</item>
       </style>
   </resources>
   ```

   <br />

## Color customization

Apps can provide colors for elements of certain templates to accent their brand.

- Text color in the secondary line of list rows (the car maker controls the color of the primary line).
- Button text and background colors (except on action strips and map action strips).
- Place-list marker colors.
- Routing-card elements: background color, images, and color of the duration value in the trip estimate.
- Turn-by-turn notifications (background color).

### Choose colors for your app

For most custom styling, you can choose from the following color options.

- Provide one or two custom accent colors, with light and dark variants, in your theme using the `carColorPrimary` and `carColorSecondary` attributes.
- Choose from standard Android for Cars colors such as `CarColor.BLUE`, `CarColor.GREEN`, `CarColor.RED`, and `CarColor.YELLOW`.
- Create custom colors at runtime using `CarColor.createCustom(int, int)` with explicit light and dark theme values.

> [!NOTE]
> **Note:** For legibility while driving, elements must maintain a minimum color contrast ratio in both light and dark themes. If an app-provided color fails contrast requirements, default monochrome colors from the library palette are used as a fallback. For more details on contrast and theming requirements, see the [Car app quality guidelines](https://developer.android.com/docs/quality-guidelines/car-app-quality.md.txt#theming).

## Customization features in Car App Library 1.9

Car App Library 1.9 (Car App API level 9) introduces expanded component styling,
shape primitives, and layout options for [`SectionedItemTemplate`](https://developer.android.com/reference/androidx/car/app/model/SectionedItemTemplate.md.txt),
[`TabTemplate`](https://developer.android.com/reference/androidx/car/app/model/TabTemplate.md.txt), and [`MediaPlaybackTemplate`](https://developer.android.com/reference/androidx/car/app/media/model/MediaPlaybackTemplate.md.txt).

### Component shapes

You can customize the corner geometry of interactive components, containers, and
icons using the [`Shape`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt) class.

- [`Shape.NONE`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#NONE()): Sharp corners (`0dp` radius).
- [`Shape.CORNER_EXTRA_SMALL`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_EXTRA_SMALL()), [`Shape.CORNER_SMALL`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_SMALL()), [`Shape.CORNER_MEDIUM`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_MEDIUM()), [`Shape.CORNER_LARGE`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_LARGE()), and [`Shape.CORNER_EXTRA_LARGE`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_EXTRA_LARGE()): Rounded corners with progressively larger radii.
- [`Shape.CORNER_FULL`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt#CORNER_FULL()): A pill or circular shape (`50%` corner radius).

`Shape` can be applied to [`BannerStyle`](https://developer.android.com/reference/androidx/car/app/model/BannerStyle.md.txt), [`TabStyle`](https://developer.android.com/reference/androidx/car/app/model/TabStyle.md.txt),
[`ChipStyle`](https://developer.android.com/reference/androidx/car/app/model/ChipStyle.md.txt), [`CondensedItemStyle`](https://developer.android.com/reference/androidx/car/app/model/CondensedItemStyle.md.txt), and [`CarIconStyle`](https://developer.android.com/reference/androidx/car/app/model/CarIconStyle.md.txt). If no
shape is set, the component falls back to the host's default shape.

### Icon styling, tinting, and image sizing

Use [`CarIconStyle`](https://developer.android.com/reference/androidx/car/app/model/CarIconStyle.md.txt) and the factory methods on [`CarIcon`](https://developer.android.com/reference/androidx/car/app/model/CarIcon.md.txt) to control
whether icons are tinted by the host or retain their original colors, as well as
to customize their shape.

- Tinted icons: use [`CarIconStyle.TINTED`](https://developer.android.com/reference/androidx/car/app/model/CarIconStyle.md.txt#TINTED()) or [`CarIcon.createTintedIcon()`](https://developer.android.com/reference/androidx/car/app/model/CarIcon.md.txt#createTintedIcon(androidx.core.graphics.drawable.IconCompat,androidx.car.app.model.CarColor)) for monochrome vector icons that should adapt to the vehicle theme or use a custom [`CarColor`](https://developer.android.com/reference/androidx/car/app/model/CarColor.md.txt) tint.
- Original icons: use [`CarIconStyle.ORIGINAL`](https://developer.android.com/reference/androidx/car/app/model/CarIconStyle.md.txt#ORIGINAL()) or [`CarIcon.createOriginalIcon()`](https://developer.android.com/reference/androidx/car/app/model/CarIcon.md.txt#createOriginalIcon(androidx.core.graphics.drawable.IconCompat)) for assets that must retain their original colors without host-side tinting, such as user avatars, media album art, photos, or multi-color brand logos.


```kotlin
// Create an icon with a custom CarColor tint
val tintedIcon = CarIcon.createTintedIcon(
    IconCompat.createWithResource(carContext, R.drawable.ic_favorite),
    CarColor.PRIMARY
)

// Create an untinted avatar icon with a circular shape
val avatarIcon = CarIcon.Builder(
    IconCompat.createWithResource(carContext, R.drawable.user_avatar),
    CarIconStyle.Builder(CarIconStyle.ORIGINAL)
        .setShape(Shape.CORNER_FULL)
        .build()
).build()
```

<br />

> [!NOTE]
> **Note:** `CarIcon.Builder.setTint()` and `IMAGE_TYPE_ICON` are deprecated in Car App Library 1.9. Use `IMAGE_TYPE_SMALL` and `IMAGE_TYPE_MEDIUM` on [`Row`](https://developer.android.com/reference/androidx/car/app/model/Row.md.txt), [`GridItem`](https://developer.android.com/reference/androidx/car/app/model/GridItem.md.txt), [`Banner`](https://developer.android.com/reference/androidx/car/app/model/Banner.md.txt), and [`CondensedItem`](https://developer.android.com/reference/androidx/car/app/model/CondensedItem.md.txt). Images using `IMAGE_TYPE_SMALL` or `IMAGE_TYPE_MEDIUM` render untinted (`CarIconStyle.ORIGINAL`) by default; to tint them, pass a `CarIcon` configured with `CarIconStyle.TINTED` or `CarIcon.createTintedIcon()`.

### Banners

[`Banner`](https://developer.android.com/reference/androidx/car/app/model/Banner.md.txt) highlights important status messages, announcements, or
promotions in `SectionedItemTemplate` (using `setBanner()` or
[`BannerSection`](https://developer.android.com/reference/androidx/car/app/model/BannerSection.md.txt)) and `MediaPlaybackTemplate`.

Use [`BannerStyle`](https://developer.android.com/reference/androidx/car/app/model/BannerStyle.md.txt) to customize the banner's background color and container
shape. You can also configure leading and trailing images (`IMAGE_TYPE_SMALL`,
`IMAGE_TYPE_MEDIUM`, or edge-to-edge `IMAGE_TYPE_LARGE`), trailing actions (up
to two trailing elements total), and below-text actions:

> [!NOTE]
> **Note:** `BannerStyle` backgrounds must use a solid color set with `Background.Builder.setColor()` rather than `setImage()`. The host may adjust the color to maintain a safe contrast ratio with the banner content. `Banner.IMAGE_TYPE_LARGE` cannot be combined with `addBelowAction()`.


```kotlin
val bannerStyle = BannerStyle.Builder()
    .setBackground(
        Background.Builder()
            .setColor(CarColor.PRIMARY)
            .build()
    )
    .setShape(Shape.CORNER_LARGE)
    .build()

val banner = Banner.Builder()
    .setTitle("New route available")
    .setSubtitle("Save 10 minutes via I-280")
    .setStyle(bannerStyle)
    .setLeadingImage(
        CarIcon.createTintedIcon(
            IconCompat.createWithResource(carContext, R.drawable.ic_route),
            CarColor.SECONDARY
        ),
        Banner.IMAGE_TYPE_SMALL
    )
    .addBelowAction(
        Action.Builder()
            .setTitle("Preview")
            .setOnClickListener { /* Handle click */ }
            .build()
    )
    .build()
```

<br />

### Tab styling and global end actions

In [`TabTemplate`](https://developer.android.com/reference/androidx/car/app/model/TabTemplate.md.txt), you can customize the active tab indicator color, tab
text color, and container shape using [`TabStyle`](https://developer.android.com/reference/androidx/car/app/model/TabStyle.md.txt). You can also attach a
global action (such as Search or Settings) to the end of the tab bar using
[`setEndAction()`](https://developer.android.com/reference/androidx/car/app/model/TabTemplate.Builder.md.txt#setEndAction(androidx.car.app.model.Action)):


```kotlin
val tabStyle = TabStyle.Builder()
    .setSelectedBackgroundColor(CarColor.PRIMARY)
    .setTextColor(CarColor.SECONDARY)
    .setShape(Shape.CORNER_FULL)
    .build()

val tabTemplate = TabTemplate.Builder(tabCallback)
    .setHeaderAction(Action.APP_ICON)
    .addTab(homeTab)
    .addTab(libraryTab)
    .setActiveTabContentId(homeTab.contentId)
    .setTabContents(tabContents)
    .setStyle(tabStyle)
    .setEndAction(
        Action.Builder()
            .setIcon(
                CarIcon.createTintedIcon(
                    IconCompat.createWithResource(carContext, R.drawable.ic_search)
                )
            )
            .setOnClickListener { /* Open search */ }
            .build()
    )
    .build()
```

<br />

> [!NOTE]
> **Note:** Custom background colors on `TabStyle` apply only to the active (selected) tab; unselected tabs use a transparent background. To customize a tab icon's color, apply a tint to the icon's `CarIconStyle`.

### Chips and chip sections

Use [`ChipStyle`](https://developer.android.com/reference/androidx/car/app/model/ChipStyle.md.txt) to customize the background color, content color (text and
icons), outline stroke color, and corner shape of [`Chip`](https://developer.android.com/reference/androidx/car/app/model/Chip.md.txt) components inside
a [`ChipSection`](https://developer.android.com/reference/androidx/car/app/model/ChipSection.md.txt).

As a best practice, set a default `ChipStyle` on `ChipSection.Builder` to style
all unselected chips in the section, and override the style on individual
selected chips using `Chip.Builder.setStyle()`. When a custom `ChipStyle` is
applied, setting `setSelected(true)` does not automatically change the chip's
colors; you must provide a distinct `ChipStyle` for selected chips:


```kotlin
val defaultChipStyle = ChipStyle.Builder()
    .setOutlineColor(CarColor.SECONDARY)
    .setShape(Shape.CORNER_FULL)
    .build()

val selectedChipStyle = ChipStyle.Builder()
    .setBackgroundColor(CarColor.PRIMARY)
    .setContentColor(CarColor.DEFAULT)
    .setShape(Shape.CORNER_FULL)
    .build()

val chipSection = ChipSection.Builder()
    .setStyle(defaultChipStyle)
    .addItem(
        Chip.Builder()
            .setTitle("Fast chargers")
            .setSelected(true)
            .setStyle(selectedChipStyle)
            .setOnClickListener { /* Toggle filter */ }
            .build()
    )
    .addItem(
        Chip.Builder()
            .setTitle("Available now")
            .setSelected(false)
            .setOnClickListener { /* Toggle filter */ }
            .build()
    )
    .build()
```

<br />

### Progress bars and media playback styling

Use [`CarProgressBarStyle`](https://developer.android.com/reference/androidx/car/app/model/CarProgressBarStyle.md.txt) to customize the active indicator color,
unfilled track color, and [`StrokeCap`](https://developer.android.com/reference/androidx/car/app/model/StrokeCap.md.txt) (`StrokeCap.DEFAULT`,
`StrokeCap.ROUND`, or `StrokeCap.SQUARE`) of a [`CarProgressBar`](https://developer.android.com/reference/androidx/car/app/model/CarProgressBar.md.txt):


```kotlin
val progressBar = CarProgressBar.Builder(0.65f)
    .setStyle(
        CarProgressBarStyle.Builder()
            .setColor(CarColor.PRIMARY)
            .setTrackColor(CarColor.SECONDARY)
            .setStrokeCap(StrokeCap.ROUND)
            .build()
    )
    .build()
```

<br />

For media apps using [`MediaPlaybackTemplate`](https://developer.android.com/reference/androidx/car/app/media/model/MediaPlaybackTemplate.md.txt), use
[`MediaPlaybackStyle`](https://developer.android.com/reference/androidx/car/app/media/model/MediaPlaybackStyle.md.txt) to customize the accent color of interactive playback
controls (such as the play or pause button container and seekbar) and the
playback progress bar's stroke cap:


```kotlin
val mediaTemplate = MediaPlaybackTemplate.Builder()
    .setHeader(header)
    .setStyle(
        MediaPlaybackStyle.Builder()
            .setMediaAccentColor(CarColor.PRIMARY)
            .setProgressBarStrokeCap(StrokeCap.ROUND)
            .build()
    )
    .build()
```

<br />

> [!NOTE]
> **Note:** On Car App API level 9 and higher hosts, `Action.TYPE_MEDIA_PLAYBACK` is ignored when added as a template floating action button (FAB) because the host provides a persistent miniplayer for active playback. If you need an in-template playback action, attach it as a row end action instead.

### Customized section headers

You can attach a [`SectionHeader`](https://developer.android.com/reference/androidx/car/app/model/SectionHeader.md.txt) to any section in
`SectionedItemTemplate` using `setSectionHeader()`. `SectionHeader` supports a
required title, an optional headline (rendered as an eyebrow above the title) or
subtitle (rendered below the title), start and end icons (including
`content://` URI icons), and a click listener:

> [!NOTE]
> **Note:** `setHeadline()` and `setSubtitle()` are mutually exclusive on `SectionHeader.Builder`. Setting both throws an `IllegalStateException`.


```kotlin
val sectionHeader = SectionHeader.Builder("Recommended for you")
    .setHeadline("Updated daily")
    .setStartIcon(
        CarIcon.createTintedIcon(
            IconCompat.createWithResource(carContext, R.drawable.ic_sparkle),
            CarColor.PRIMARY
        ),
        SectionHeader.IMAGE_TYPE_SMALL
    )
    .setEndIcon(
        CarIcon.createTintedIcon(
            IconCompat.createWithResource(carContext, R.drawable.ic_chevron_right)
        )
    )
    .setOnClickListener { /* Navigate to full list */ }
    .build()
```

<br />

### Condensed layouts and spotlight sections

Use [`CondensedItem`](https://developer.android.com/reference/androidx/car/app/model/CondensedItem.md.txt) with [`CondensedSection`](https://developer.android.com/reference/androidx/car/app/model/CondensedSection.md.txt) or
[`SpotlightSection`](https://developer.android.com/reference/androidx/car/app/model/SpotlightSection.md.txt) to display compact, multi-column layouts in
`SectionedItemTemplate`:

- `CondensedSection`: displays `CondensedItem` elements in a multi-column grid. You can style individual item containers with [`CondensedItemStyle`](https://developer.android.com/reference/androidx/car/app/model/CondensedItemStyle.md.txt) (supporting a [`Shape`](https://developer.android.com/reference/androidx/car/app/model/Shape.md.txt) and a [`Background`](https://developer.android.com/reference/androidx/car/app/model/Background.md.txt) with a solid color set using `Background.Builder.setColor()` rather than `setImage()`) and display either secondary text or a [`CarProgressBar`](https://developer.android.com/reference/androidx/car/app/model/CarProgressBar.md.txt) (mutually exclusive).
- `SpotlightSection`: highlights a featured `CarIcon` image alongside `CondensedItem` elements.

> [!TIP]
> **Tip:** Combine `setIncompleteLastRowStrategy()` and `setIncompleteLastColumnStrategy()` with `ConstraintManager.getContentLimit()` so your multi-column sections respect host content limits without leaving partially filled trailing rows or columns. For details, see [Handle incomplete rows and columns in multi-column sections](https://developer.android.com/training/cars/apps/library/constraints-api.md.txt#incomplete-rows).


```kotlin
val condensedItemStyle = CondensedItemStyle.Builder()
    .setBackground(
        Background.Builder()
            .setColor(CarColor.SECONDARY)
            .build()
    )
    .setShape(Shape.CORNER_MEDIUM)
    .build()

val condensedItem = CondensedItem.Builder()
    .setTitle("Morning Commute")
    .setText("25 min")
    .setLeadingImage(
        CarIcon.createOriginalIcon(
            IconCompat.createWithResource(carContext, R.drawable.playlist_cover)
        ),
        CondensedItem.IMAGE_TYPE_MEDIUM
    )
    .setStyle(condensedItemStyle)
    .setOnClickListener { /* Handle item click */ }
    .build()

val condensedSection = CondensedSection.Builder()
    .setSectionHeader(sectionHeader)
    .addItem(condensedItem)
    .setIncompleteLastRowStrategy(CondensedSection.INCOMPLETE_LAST_ROW_TRUNCATE)
    .build()

val spotlightSection = SpotlightSection.Builder(
    CarIcon.createOriginalIcon(
        IconCompat.createWithResource(carContext, R.drawable.featured_banner)
    )
)
    .setSectionHeader(sectionHeader)
    .addItem(condensedItem)
    .setIncompleteLastColumnStrategy(
        SpotlightSection.INCOMPLETE_LAST_COLUMN_TRUNCATE
    )
    .build()
```

<br />

### Expanded headers and search headers

In Car App Library 1.9, [`Header.Builder`](https://developer.android.com/reference/androidx/car/app/model/Header.Builder.md.txt) supports a subtitle, a custom
start image displayed after the start header action, and a custom
[`Background`](https://developer.android.com/reference/androidx/car/app/model/Background.md.txt) (either a solid `CarColor` or a `CarIcon` image) that
collapses as the user scrolls:


```kotlin
val header = Header.Builder()
    .setStartHeaderAction(Action.BACK)
    .setStartHeaderImage(
        CarIcon.createOriginalIcon(
            IconCompat.createWithResource(carContext, R.drawable.brand_logo)
        )
    )
    .setTitle("Charging Stations")
    .setSubtitle("12 stations nearby")
    .setBackground(
        Background.Builder()
            .setImage(
                CarIcon.createOriginalIcon(
                    IconCompat.createWithResource(carContext, R.drawable.header_bg)
                )
            )
            .build()
    )
    .build()
```

<br />

To embed a search bar directly in the header of a `SectionedItemTemplate`, pass
a [`SearchHeader`](https://developer.android.com/reference/androidx/car/app/model/SearchHeader.md.txt) to `SectionedItemTemplate.Builder.setHeader()`:


```kotlin
val searchHeader = SearchHeader.Builder(searchCallback)
    .setStartHeaderAction(Action.BACK)
    .setSearchHint("Search stations or cities")
    .setShowKeyboardByDefault(false)
    .build()
```

<br />