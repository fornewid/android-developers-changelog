---
title: https://developer.android.com/games/pgs/integrate-gamestats
url: https://developer.android.com/games/pgs/integrate-gamestats
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

This document explains how to integrate Game Stats into your game using the
Google Play Console. It covers the essential CSV and ZIP files formats, and
describes how to create, import, and manage them.

## Create or import events

There are two ways to add events for the first time using the
Google Play Console:

- [Create an event](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#create-events): Add one event at a time.
- [Import events](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#import-events): Import multiple events.

### Create an event

To create an event for a game, complete these steps:

1. In the [Google Play Console](https://play.google.com/console), select a game.
2. In the **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats** ), select **Add an event \> Create an event**.
3. In the **Create an event** page, complete the form.
   - If the event represents a completed game loop (such as a match, race, round, or run), select **Add game loop duration** . This adds the `game_loop_duration` property of type `DURATION` to the event so you can configure per-game-loop limits on competitive stats. This option isn't available for the predefined `progressUpdate` event.
4. Click **Save changes**.

### Import events

To add multiple events to your game at once, use the following steps:

1. Create the events CSV file [PlayerGameEvent.csv](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#player-game-event-format).
2. In the [Google Play Console](https://play.google.com/console), select a game.
3. In the **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats** ), select **Add an event \> Import via CSV**.
4. In the **Events configuration** page, drop the CSV file to upload.
5. After you create an event, [set up stats](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#set-up-stats).

## Create or import stats

There are two ways to add stats for the first time using the
Google Play Console:

- [Create a stat](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#create-stats): Add one stat at a time.
- [Import stats](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#import-stats): Import multiple stats.

### Create a stat

To create a stat for a game, complete these steps:

1. In the [Google Play Console](https://play.google.com/console), select a game.
2. In the **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats** ), select **Add a stat \> Create a stat**.
3. In the **Create a stat** page, complete the form.
   - If you mark a numeric stat (`INT64`, `DOUBLE`, or `DURATION`) as competitive, see [Competitive stats limits](https://developer.android.com/games/pgs/gamestats.md.txt#competitive-stat-limits).
4. Click **Save as draft**.
5. After you create a stat, publish your game.

### Import stats

To import stats, follow these steps:

1. Create the ZIP file containing stats, localizations, and icon files according to the [ZIP file guidelines for stats](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#zip-file-stats-config).
2. In the [Google Play Console](https://play.google.com/console), select a game.
3. In the **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats** ), select **Add a stat \> Import via ZIP**.
4. In the **Game Stats configuration** page, drop the ZIP file to upload.
5. After you upload all the stats, publish your game.

## Test Game Stats

To verify that the Game Stats work as intended, follow the steps to test them:

- Open the **Google Play Store** app.
- Sign in to your Play Games profile on the **Google Play Store** app.
- View your **Game stats** in your gamer profile.

### View the logs on your device

To verify that the Game Stats work as designed, turn on logs in your device:

1. [Enable adb debugging on your device](https://developer.android.com/tools/adb.md.txt#Enabling) and run the
   following commands in a terminal:

   ```bash
   adb shell setprop log.tag.Games INFO
   adb logcat -s "PlayGamesServices[GameStatsAgent]:I"
   ```
2. Verify that a successful log message appears, as shown in the following
   example:

   ```
   Successfully uploaded batch of X events.
   ```

   *Note: Because the API supports partial uploads, this info log indicates
   the batch was processed. If any individual events within the batch failed
   schema validation, an error log will precede this message.*
3. If any submitted events fail validation, you will see an error message detailing the failure:

   ```
   BatchRecordEvents validation failed for X event(s): ...
   ```

## Publish the Game Stats

Once you finish testing, you must publish your game.
All of your game's events and stats are published with it.

To publish, follow these steps:

1. In the [Google Play Console](https://play.google.com/console), select a game.
2. In the **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats** ), click **Review and publish**.
3. In the **Play Games Services - Publishing** page (**Grow users \> Play Games Services \> Setup and management \> Publishing**), review the actions and fix the issues.
4. Click **Publish**. All of your Game Stats are published.

## Edit Game Stats

If you have existing Game Stats that you want to edit, complete these steps:

1. In the [Google Play Console](https://play.google.com/console), select a game.
2. Go to the **Play Games Services \> Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats**).
3. To edit an **Event** :
   1. In the **Events configuration** section, select an event.
   2. Add or delete **Event properties** , or select **Add game loop duration** to mark a custom event as a game loop event by adding the `game_loop_duration` (`DURATION`) property.
      - You can't edit the **Event Name**. You cannot delete a published event.
      - After a game loop event is published, you can't remove `game_loop_duration` or revert it to a regular event.
      - If you convert an existing event with published competitive stats into a game loop event, all the competitive stats move back to draft state until you explicitly enable or disable game loop limits on each stat and republish.
   3. Click **Save changes**.
4. To edit a **Stat** :
   1. In the **Game Stats configuration** section, select a stat.
   2. Edit the supported fields:
      - **Display metadata** : You can edit **Stat name** , **Stat description** , and **Stat icon**.
      - **Competitive configuration** : For competitive stats, see [Competitive stats limits](https://developer.android.com/games/pgs/gamestats.md.txt#competitive-stat-limits).
      - **Read-only fields** : You can't edit **Stat ID** , **Progression direction** , **Stat unit** , or **Associated event details**.
   3. Click **Save as draft**.
5. In the **Play Games Services - Game Stats** page, the edited stat is in the **Available to testers** status.
6. After you test the stat, click **Review and publish**. This republishes your game, along with all your updated stats.

## Delete Game Stats

After the Game Stats has been published, it can't be deleted.

You can delete an Event or Stat in the **Available to testers** status.

1. In the [Google Play Console](https://play.google.com/console), select a game.
2. Go to **Play Games Services - Game Stats** page (**Grow users \> Play Games Services \> Setup and management \> Game Stats**).
3. To delete an **Event** :
   1. In the **Events configuration** section, select an event.
   2. Click **Delete event**.
4. To delete a **Stat** :
   1. In the **Game Stats configuration** , select the stat you want to delete.
   2. Click **Delete game stat**.

## CSV file guidelines for events

The first row of the CSV file is a header row. You must import events using the
events CSV file, for example, `PlayerGameEvent.csv`.

#### PlayerGameEvent.csv format

The CSV contains declared event and its properties as comma separated values in
the following order:

     Event Name,Property Name,Property Type

If you send the `progressUpdate` event for the `progressionStat`, add a row for
this event. This event must contain at least a `currentProgress` property of
type INT or STRING, plus any other properties you want to send.

These fields are described in the following table:

| CSV column headers | Required or Optional | Accepted values |
| CSV column headers | Required or Optional | Accepted values |
|---|---|---|
| Event Name | Required | Maximum of 50 characters Must consist only of letters, numbers, and underscores. If the special event name `progressUpdate` is used, it must include a property named `currentProgress` of type INT64 or STRING. |
| Property Name | Required | Maximum of 50 characters Must consist only of letters, numbers, and underscores. **Unique per Event:** Property names must be unique within the same event. **Don't use the following reserved keywords:** `id`, `count`, `key`, `value`, `where`, `from`, `and`, `or`, `true`, or `false`. **Game loop events** : Include a property named `game_loop_duration` with type `DURATION` to mark an event as a game loop event. You can't add `game_loop_duration` to the predefined `progressUpdate` event. |
| Property Type | Required | Case-sensitive enum string matching one of the supported data types: `INT64`, `DOUBLE`, `STRING`, `BOOL`, `DURATION`. |

PlayerGameEvent.csv file requirements:

- The file supports a maximum of 20 unique event name, with up to 20 properties per event.
- The file content can't be empty and must have at least 1 row.

##### Example table

| Event Name | Property Name | Property Type |
|---|---|---|
| matchCompleted | duration | DOUBLE |
| matchCompleted | kills | INT64 |
| matchCompleted | isWinner | BOOL |
| matchCompleted | matchType | STRING |
| matchCompleted | game_loop_duration | DURATION |
| itemCollected | coinsAmount | INT64 |
| itemCollected | weaponType | STRING |
| progressUpdate | currentProgress | INT64 |

## ZIP file guidelines for stats


You can import stats at once using a ZIP file. Refer to the
table for the precise filenames to use in your ZIP file:

| Filename | Required or Optional | Accepted values |
| Filename | Required or Optional | Accepted values |
|---|---|---|
| [`RepetitiveStatsConfig.csv`](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#repetitive-stats-config-format) | Required | A repetitive stat represents regularly occurring in-game actions performed by players. |
| [`ProgressionStatConfig.csv`](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#progression-stat-config-format) | Required | A progression stat represents a player's progress in a game. |
| [`StatLocalizations.csv`](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#statlocalizations-csv-format) | Optional | Provides translations for Game Stats names and descriptions. |
| [Icon files](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#icon-files) | Required | Icons in 512 x 512 PNG, JPEG, or JPG format. |

The ZIP file must meet the following requirements:

- **ZIP file size limit:** Maximum total uncompressed size is 10 MB.
- **Max files:** Maximum 53 (3 CSV and 50 icons) total files inside the ZIP archive.
- **Max combined stats limit:** Maximum 50 total stats across `ProgressionStatConfig.csv` and `RepetitiveStatsConfig.csv`.
- **Supported CSV files:** `ProgressionStatConfig.csv`, `RepetitiveStatsConfig.csv`, and `StatLocalizations.csv` (optional). If you want to upload only progression stat, don't include the repetitive stats CSV file in the ZIP; otherwise, the console emits an error. The same applies if you want to upload only repetitive stats.
- **Icon image files:** PNG (.png) or JPEG (.jpg, .jpeg).
  - All icons referenced in the CSVs must exist in the root of the ZIP file.
  - All image files present in the ZIP must be referenced by at least one stat.
- **Directory structure:** All files must reside at the root of the ZIP file. Subdirectories aren't allowed.

### RepetitiveStatsConfig.csv format

Play Console matches columns in `RepetitiveStatsConfig.csv` by header name
(case-insensitive, trimmed whitespace) rather than fixed position. Include all
required headers; optional headers (`Unit`, `Format`, `Rate Unit`,
`Game Loop Limits`, `Min Per Game Loop`, and `Max Per Game Loop`) can appear in
any order or be omitted when not needed.

The default template uses the following header order:

    Stat Id,Event Name,Event Property Name,Aggregation Type,Stat Display Name,Stat Description,Filter Property,Filter Operator,Filter Value,Is Competitive,Min limit,Max limit,Icon File Name,Good value direction,Unit,Format,Rate Unit,Game Loop Limits,Min Per Game Loop,Max Per Game Loop

These fields are described in the following table:

| CSV column headers | Required or Optional | Accepted values |
| CSV column headers | Required or Optional | Accepted values |
|---|---|---|
| Stat Id | Required | Maximum of 100 characters Must consist only of letters, numbers, and underscores. Must be unique across all stats in the game. |
| Event Name | Required | Maximum of 50 characters Must reference the Event Name defined in the [PlayerGameEvent.csv format](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#player-game-event-format). |
| Event Property Name | Required | Maximum of 50 characters |
| Stat Display Name | Required | Maximum of 50 characters Default display name for the stat (default locale). Must be unique across stats. |
| Stat Description | Required | Maximum of 500 characters Default description for the stat. |
| Aggregation Type | Required | Maximum of 50 characters `SUM`, `MAX`, `MIN`, `COUNT`. |
| Filter Property | Optional | Maximum of 50 characters Must be a Property Name defined in the [PlayerGameEvent.csv](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#player-game-event-format). |
| Filter Operator | Optional | `=, !=, >, <, >=, <=` Filter comparison operators. |
| Filter Value | Optional | Compared with the Filter Property. Filter value must be `INT64, DOUBLE, BOOL, STRING`. |
| Is Competitive | Required | `true` or `false`. Only stats backed by numeric properties (`INT64`, `DOUBLE`, or `DURATION`) can be set to `true`. After a competitive stat is published, you can't change it back to `false`. |
| Min limit | Required when `Is Competitive` is `true` | Finite number specifying the minimum genuine gameplay limit for a competitive stat. Must be strictly less than `Max limit`. For `DURATION` properties, enter this value in seconds, regardless of the configured `Unit`. Leave blank when `Is Competitive` is `false`. |
| Max limit | Required when `Is Competitive` is `true` | Finite number specifying the maximum genuine gameplay limit for a competitive stat. Must be strictly greater than `Min limit`. For `DURATION` properties, enter this value in seconds, regardless of the configured `Unit`. Leave blank when `Is Competitive` is `false`. |
| Icon File Name | Required | Filename of the icon image included in the root of the ZIP file. Can't conflict with icon file names used in repetitive stats. |
| Good value direction | Required | Specifies whether higher values `INCREASING` or lower values `DECREASING` are better. |
| Unit | Optional | Unit of measurement for raw numerical or duration values. For example, KILOMETER, SECOND, PERCENTAGE, UNITLESS. |
| Format | Optional (required for `DURATION` properties) | Display format category for `DURATION` stats. Only applicable for `DURATION`, leave blank for all other property types. For more information, see [Unit specification](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#unit-format-spec). |
| Rate Unit | Optional column; required when column is present and `Is Competitive` is `true` | Case-insensitive unit used to evaluate genuine gameplay limits: - `PER_SECOND` or `PER_HOUR` for `SUM` and `COUNT` aggregations. - `ABSOLUTE` for `MAX` and `MIN` aggregations (bounds the value of a single genuine update rather than a rate over time). Leave blank when `Is Competitive` is `false`. Legacy CSV files that omit the `Rate Unit` column remain valid: `MAX` and `MIN` stats default to `ABSOLUTE`, and `SUM` and `COUNT` stats default to `PER_HOUR`. |
| Game Loop Limits | Optional column; required when `Is Competitive` is `true` and the event is a game loop event | `true` or `false`, indicating whether to enforce per-game-loop limits for a competitive stat on a game loop event. Leave blank when `Is Competitive` is `false` or when the referenced event isn't a game loop event. |
| Min Per Game Loop | Optional column; required when `Game Loop Limits` is `true` | Finite number specifying the minimum genuine change allowed in a single game loop. Must be strictly less than `Max Per Game Loop`. For `DURATION` properties, enter this value in seconds, regardless of the configured `Unit`. Leave blank when `Game Loop Limits` is `false` or blank. |
| Max Per Game Loop | Optional column; required when `Game Loop Limits` is `true` | Finite number specifying the maximum genuine change allowed in a single game loop. Must be strictly greater than `Min Per Game Loop`. For `DURATION` properties, enter this value in seconds, regardless of the configured `Unit`. Leave blank when `Game Loop Limits` is `false` or blank. |

In case you don't want to use the filter condition, keep the cell as blank.

##### Example table

| Stat Id | Event Name | Event Property Name | Aggregation Type | Stat Display Name | Stat Description | Filter Property | Filter Operator | Filter Value | Is Competitive | Min limit | Max limit | Icon File Name | Good value direction | Unit | Format | Rate Unit | Game Loop Limits | Min Per Game Loop | Max Per Game Loop |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | matchCompleted | game_loop_duration | MAX | Longest Match Survival | This denotes the survival time of a player in any match | isWinner | = | TRUE | TRUE | 0 | 3600 | stat1.png | INCREASING | SECOND | UNIT_BASED | ABSOLUTE | FALSE |   |   |
| 2 | matchCompleted | kills | COUNT | Matches Won | This denotes the number of matches a player has won | isWinner | = | TRUE | TRUE | 0 | 20 | stat3.png | INCREASING |   |   | PER_HOUR | TRUE | 0 | 1 |
| 3 | matchCompleted | kills | SUM | 1-on-1 match kills | Number of kills made across 1-on-1 matches | matchType | = | "1-on-1" | FALSE |   |   | stat4.png | INCREASING |   |   |   |   |   |   |
| 4 | itemCollected | coinsAmount | SUM | Total Gold Collected | Player collects coins while playing in a match | weaponType | = | "sword" | TRUE | 0 | 50 | stat2.png | INCREASING |   |   | PER_SECOND |   |   |   |

### ProgressionStatConfig.csv format

The csv contains declared event and its properties as comma separated values in
the following order:

    Stat Id,Event Property Name,Stat Display Name,Stat Description,Icon File Name,Good value direction,Unit

The progression stat will be shown as the first stat to a player in their Gamer
Profile.

These fields are described in the following table:

| CSV column headers | Required or Optional | Accepted values |
| CSV column headers | Required or Optional | Accepted values |
|---|---|---|
| Stat Id | Required | Maximum of 100 characters Must consist only of letters, numbers, and underscores. Must be unique across all stats in the game. |
| Event Property Name | Required | Maximum of 50 characters Must be a Property Name defined in the [PlayerGameEvent.csv](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#player-game-event-format). |
| Stat Display Name | Required | Must be a unique name. |
| Stat Description | Required | Maximum of 50 characters Default description for the stat. |
| Icon File Name | Required | Filename of the icon image included in the root of the ZIP file. Can't conflict with icon file names used in repetitive stats. |
| Good value direction | Required | Specifies whether higher values `INCREASING` or lower values `DECREASING` are better. |
| Unit | Optional | Unit of measurement for raw numerical or duration values. For example, KILOMETER, SECOND, PERCENTAGE, UNITLESS. |

##### Example table

| **Stat ID** | **Event Property Name** | **Stat Display Name** | **Stat Description** | **Icon File Name** | **Good value direction** |
|---|---|---|---|---|---|
| 5 | currentProgress | Level | Players accumulate xp by playing matches and level up. | Level.png | increasing |

### StatLocalizations.csv format

The csv contains declared event and its properties as comma separated values in
the following order:

    Stat Id,Stat Display Name,Locale,Localized Stat Display Name,Localized Stat Description

These fields are described in the following table:

| CSV column headers | Required or Optional | Accepted values |
| CSV column headers | Required or Optional | Accepted values |
|---|---|---|
| Stat Id | Required | Maximum of 100 characters Must consist only of letters, numbers, and underscores. Must be unique across all stats in the game. |
| Stat Display Name | Required | Must be a unique name. |
| Locale | Required | The locale code such as en-US. [Add translations](https://developer.android.com/games/pgs/console/enable-features.md.txt#add_translations) for your game before specifying a locale. Note that you can't specify the default locale. Supported locale codes can be found in the list of [supported languages](https://support.google.com/googleplay/android-developer/table/4419860). |
| Localized Stat Display Name | Optional | Maximum 50 characters. Translated stat display name for the given locale. |
| Localized Stat Description | Optional | Maximum 500 characters. Translated stat description for the given locale. |

##### Example table

| Stat ID | Stat Display Name | Language Code | Localized Stat Name (UTF-8) | Localized Stat Description (UTF-8) |
|---|---|---|---|---|
| 1 | Longest Match Survival | es | Supervivencia más larga en partidos | Esto denota el tiempo de supervivencia de una jugadora en cualquier partido. |
| 1 | Longest Match Survival | fr | Survie du match le plus long | Cela indique la durée de survie d'un joueur dans n'importe quel match. |
| 4 | Total Gold Collected | es | Oro total recolectado | La jugadora recoge monedas mientras juega en un partido |
| 4 | Total Gold Collected | fr | Or total collecté | Le joueur collecte des pièces en jouant un match |

### Icon files

Icons you reference in CSV file must exist in the
current ZIP archive you import.

Icon validation rules are:

| Validation property | Enforced constraint / rule |
| Validation property | Enforced constraint / rule |
|---|---|
| Max file size | 1 MB (1,048,576 bytes) maximum per icon file. |
| Dimensions | Exactly 512 × 512 pixels (width = 512, height = 512) |
| Aspect Ratio | Strictly 1:1 (Square aspect ratio) |
| Allowed Formats | PNG (.png) and JPEG (.jpg, .jpeg) |
| Placement in ZIP | Must be located in the root directory in the ZIP file. |
| Referenced Check | All icon filenames specified in Icon File Name columns must exist in the ZIP. |
| Orphan Check | All image files inside the ZIP must be referenced by at least one stat. |
| Conflict Check | Icon filenames in `ProgressionStatConfig.csv` can't conflict with `RepetitiveStatsConfig.csv`. |
| Visual Duplicates | Duplicate icons are flagged. |

#### Icon guidelines

Icons should be created as 512 x 512 PNG, JPEG, or JPG files with transparent
backgrounds.

The same icon is used in all locales, so we recommend against including any
text or localized content in an icon.

## Unit specification

The Unit columns control how raw stat values are formatted and
localized for players.

### Numeric stat properties (INT64, DOUBLE)

|---|---|
| **Allowed Unit Value** | **Example Raw Value** |
| *(Empty)* / UNITLESS / NONE | 1234567 |
| % / PERCENTAGE / PERCENT | 0.857 |
| **Distance/Length**: CENTIMETER, METER, KILOMETER, FOOT, INCH, MILE, YARD, MILLIMETER, NANOMETER | 15 (KILOMETER) |
| **Speed**: KILOMETER_PER_HOUR, METER_PER_SECOND, MILE_PER_HOUR | 60 (MILE_PER_HOUR) |

### Duration stat properties (DURATION)

|---|---|---|---|
| **Format Category Value** | **Allowed Unit Values** | **Example Raw Value** | **Formatted Output Example** |
| UNIT_BASED / DURATION | **Required**: SECOND, MINUTE, HOUR, DAY, WEEK, MONTH, YEAR | 5400 seconds (HOUR) | 1.5 hours |
| COMPONENT_NUMERIC / HH:MM:SS / CLOCK | Granularity (Optional, default WHOLE_SECONDS): WHOLE_MINUTES, WHOLE_SECONDS, MILLISECONDS_ONE_DIGIT, MILLISECONDS_TWO_DIGITS, MILLISECONDS_THREE_DIGITS | 3661 seconds | 01:01:01 |
| COMPONENT_TEXT / TEXT | Smallest Unit (Optional, default SECONDS): SECONDS, MINUTES, HOURS, DAYS, MONTHS, YEARS | 90000 seconds | 1d 1h |

### Non-Numeric Stat Properties (STRING, BOOL)

Unit columns must be left empty.