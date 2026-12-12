---
title: https://developer.android.com/training/cars/apps/library/constraints-api
url: https://developer.android.com/training/cars/apps/library/constraints-api
source: md.txt
---

> Documentation index: https://developer.android.com/training/cars/apps/library/llms.txt

Different cars can allow for differing numbers of
[`Item`](https://developer.android.com/reference/androidx/car/app/model/Item.md.txt) instances to be displayed to the user at a time. Use the
[`ConstraintManager`](https://developer.android.com/reference/androidx/car/app/constraints/ConstraintManager.md.txt) to check the content limit at runtime and to set the
appropriate number of items in your templates.

> [!IMPORTANT]
> **Important:** The host sets these limits, which can't be modified by client apps. To see minimum values, see the [`integers.xml`](https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:car/app/app/src/main/res/values/integers.xml) resource file.

Get a `ConstraintManager` from the `CarContext`:


```kotlin
val manager = carContext.getCarService(ConstraintManager::class.java)
```

<br />

Query the retrieved `ConstraintManager` object for the relevant content limit.
For example, to get the number of items that can be displayed in a grid, call
[`getContentLimit`](https://developer.android.com/reference/androidx/car/app/constraints/ConstraintManager.md.txt#getContentLimit(int)) with [`CONTENT_LIMIT_TYPE_GRID`](https://developer.android.com/reference/androidx/car/app/constraints/ConstraintManager.md.txt#CONTENT_LIMIT_TYPE_GRID()):


```kotlin
val gridItemLimit = manager.getContentLimit(ConstraintManager.CONTENT_LIMIT_TYPE_GRID)
```

<br />

## Handle incomplete rows and columns in multi-column sections

Although `ConstraintManager.getContentLimit()` tells your app the maximum number
of items a host allows in a template or section, the number of items rendered
per row or column varies dynamically across vehicle screen sizes, aspect ratios,
and OEM configurations. When displaying items in a multi-column layout inside a
[`SectionedItemTemplate`](https://developer.android.com/reference/androidx/car/app/model/SectionedItemTemplate.md.txt), capping your item list solely with
`getContentLimit()` can leave a partially filled trailing row or column.

In Car App Library 1.9 and higher, instead of guessing the
host's column count at runtime, configure the section builder to automatically
truncate incomplete trailing rows or columns:

- **Condensed sections:** use [`CondensedSection.Builder.setIncompleteLastRowStrategy()`](https://developer.android.com/reference/androidx/car/app/model/CondensedSection.Builder.md.txt#setIncompleteLastRowStrategy(int)) with [`CondensedSection.INCOMPLETE_LAST_ROW_TRUNCATE`](https://developer.android.com/reference/androidx/car/app/model/CondensedSection.md.txt#INCOMPLETE_LAST_ROW_TRUNCATE()) to hide the last row if it isn't completely filled (unless it's the only row), or [`CondensedSection.INCOMPLETE_LAST_ROW_AS_IS`](https://developer.android.com/reference/androidx/car/app/model/CondensedSection.md.txt#INCOMPLETE_LAST_ROW_AS_IS()) (the default) to display all items as-is.
- **Grid sections:** use [`GridSection.Builder.setIncompleteLastRowStrategy()`](https://developer.android.com/reference/androidx/car/app/model/GridSection.Builder.md.txt#setIncompleteLastRowStrategy(int)) with [`GridSection.INCOMPLETE_LAST_ROW_TRUNCATE`](https://developer.android.com/reference/androidx/car/app/model/GridSection.md.txt#INCOMPLETE_LAST_ROW_TRUNCATE()) or [`GridSection.INCOMPLETE_LAST_ROW_AS_IS`](https://developer.android.com/reference/androidx/car/app/model/GridSection.md.txt#INCOMPLETE_LAST_ROW_AS_IS()).
- **Spotlight sections:** use [`SpotlightSection.Builder.setIncompleteLastColumnStrategy()`](https://developer.android.com/reference/androidx/car/app/model/SpotlightSection.Builder.md.txt#setIncompleteLastColumnStrategy(int)) with [`SpotlightSection.INCOMPLETE_LAST_COLUMN_TRUNCATE`](https://developer.android.com/reference/androidx/car/app/model/SpotlightSection.md.txt#INCOMPLETE_LAST_COLUMN_TRUNCATE()) to hide an incomplete trailing column (unless it's the only column), or [`SpotlightSection.INCOMPLETE_LAST_COLUMN_AS_IS`](https://developer.android.com/reference/androidx/car/app/model/SpotlightSection.md.txt#INCOMPLETE_LAST_COLUMN_AS_IS()).