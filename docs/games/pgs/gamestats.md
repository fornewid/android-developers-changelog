---
title: https://developer.android.com/games/pgs/gamestats
url: https://developer.android.com/games/pgs/gamestats
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

Game Stats are cumulative statistics about your game that players can view on
their [Gamer profile](https://play.google.com/games/profile). These stats let
players track lifetime progress, see highlight moments, and compare with other
players, and power Google Play features such as Quests, Social Challenges and
more in the future.

Game stats must:

- Not require a purchase (For example, buy gems) that is they should not update as a result of any IAP purchase.
- Not require watching advertisements that is they should not update as a result of watching an advertisement.
- Not be generic use of the game (For example, open the game; use settings).
- Not include Personal and Sensitive User Data, as defined per Play Policy, including user Ids, passwords, precise location or health data, or any offensive, profane, sexually explicit, violent, or hateful content.
- Be available to all users (For example, not a team-specific action or available only to users of a certain level or limited to time limited liveops etc)

> [!NOTE]
> **Note:** Only a maximum of 50 stats can be configured for a game.

The image shows Game Stats in the Gamer Profile.
[![Game Stats in the gamer profile](https://developer.android.com/static/images/games/pgs/gamestats.png)](https://developer.android.com/static/images/games/pgs/gamestats.png) Game Stats with highlights in the gamer profile.

## Aggregation type

The aggregation type tells Google Play how to calculate a stat from the
per-event values that you send:

- **SUM:** Use for cumulative stats (such as total coins collected, total damage dealt). The game must send the discrete amount earned during each event instance.
- **COUNT:** Use for stats representing number of occurrences of an event (such as games played, games won). The game must send the discrete event occurrence instances.
- **MAX:** Use only for single-occurrence peak achievements (such as highest score in a single run, maximum combo streak, or highest single-match damage). Don't use MAX as a workaround to display lifetime totals from precomputed running values.

## Critical implementation requirement for repetitive stats

- **Send per-event values:** For each event, send only what happened in that event, such as the coins collected in a single run. Then set an aggregation type, such as SUM or COUNT, in your stat configuration. This ensures that repetitive stats are reusable across engagement mechanics and lets Google Play create the right player experiences.
- **Don't send lifetime totals:** For example, don't track the total coins a player has ever collected on your game client or server and send that total with MAX aggregation. Such stats will continue to be shown on Gamer Profile UI, but Google Play won't be able to use them for powering rewarding features like leagues, quests, and sprints to improve player experience and drive impact for your game.

For instructions and examples on correct event modeling, see [Player Events](https://developer.android.com/games/pgs/gamestats.md.txt#flexible-player-events)
and [Configure your stats](https://developer.android.com/games/pgs/gamestats.md.txt#configure-stats).

## Integration steps

Send data using Game Stats API as player events for repetitive stats
and a predefined event `progressUpdate` for the progression stat. You will also
need to configure the logic for calculating the stats that would appear on Gamer
profile and their display information.

**Player Events** represent distinct in-game moments, game loop completions, or
progression milestones.

A player event is defined and modeled as follows:

1. An event is represented by a specific action taken by the player such as completing a match, finishing a run, unlocking a chest, or saving progress in an area.
2. Each action results in certain outcomes or has certain characteristics defining the action. These are modeled as event properties that provide context about the event and its specific outcomes (for example, match type, coins collected during that run, match result, or headshot count).

The integration consists of the following steps:

- **Declare the raw data schema:** Define player events using a CSV upload in the Play Console. See [Create events](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#create-events).
- **Integrate with Game Stats API:** Send raw player data in the declared format for player events and `progressUpdate` event.
  - Send all defined events using client side or server side integration. For more information, see examples for [Player Events](https://developer.android.com/games/pgs/gamestats.md.txt#flexible-events-request-body) and [`progressUpdate` event](https://developer.android.com/games/pgs/gamestats.md.txt#progressupdate-event).
- **Upload a ZIP file:** Provide 3 CSV files and all icon image files that define 5 repetitive stats and 1 player progression level. For more information, see [ZIP file guidelines](https://developer.android.com/games/pgs/integrate-gamestats.md.txt#zip-file-stats-config). Include the following details:
  - **CSV file for repetitive stats:**
    - A unique ID for the stat.
    - Specify the event label to be used for stat calculation. You cannot use the `progressUpdate` event label here.
      - Specify the property label to be used for stat calculation. This must be a property of the specified event.
      - Specify the aggregation type (SUM, MAX, MIN, or COUNT) to determine how to calculate the stat on the selected property label.
      - Specify an optional filter condition to calculate the logic only when the condition is met. Define the property and event label, the operator (=, \<, \<=, \>=, or \>), and the threshold value.
    - Include a boolean flag to indicate whether the stat can be used for competitive features.
    - If the stat is competitive, specify genuine gameplay limits (`Min limit`, `Max limit`, and `Rate Unit`) and, for stats targeting a game loop event, specify whether to enforce optional per-game-loop limits (`Game Loop Limits`, `Min Per Game Loop`, and `Max Per Game Loop`). Google Play uses these limits to detect potential abuse in features such as leagues and social challenges. For more information, see [Competitive stat limits](https://developer.android.com/games/pgs/gamestats.md.txt#competitive-stat-limits).
    - Provide a unique display name for the stat that players see.
    - Provide unique text describing the stat. This description should provide details into how the player earns it and will be shown to players in the Gamer Profile UI.
    - Provide a unique icon representing the stat by entering the exact icon filename in the CSV file.
    - Provide an optional input whether an increasing value or decreasing value is good for the player. This input will be used for celebrating player movements.
    - Provide an optional unit of measurement for the stat such as km, miles, and seconds.
  - **CSV file for player progression stat:**
    - Provide a unique display name for the player progression that players see.
    - Provide a unique icon representing the stat.
    - Provide a description for the progression stat.
    - Provide an optional input whether an increasing value or decreasing value is good for the player. This input will be used for celebrating player movements only when the `currentProgress` property is of type INT.
    - Provide an optional unit of measurement for the stat such as km, miles, seconds.
  - **CSV file for localization:** Provide localized display names for all stats.
    - Add one row for each localization.
    - Use stat display name string as added in previous CSV to uniquely identify the stat against which the localization is being added.
    - Specify the language from a list of language codes.
    - Add localization for the display name in the specified language.
    - Add localization for the stat description in the specified language.

## Plan the schema

You can send two types of data using the Game Stats API: player events
and a predefined event for player progression stats.

The following examples illustrate how player events look across various game
types:

### Player Events

Player Events are defined by distinct in-game moments, game loop completions, or
progression milestones.

- **Define events** as specific in-game moments, game loop completions, or progression milestones:
  - Game loop completions, such as a completed match or run.
  - Progression milestones, such as saved area exploration progress or a completed level.
  - Since repetitive stats should truly represent repeatable actions by a player, the defined events should be associated with core gameplay.
- **Add properties** to provide context about the event and its outcomes, such as the level number, match type, weapon type, number of weapons, headshots, coins collected, match result, lap time, or car type.
- **Send events** within the gameplay session as soon as they occur. For example, send a game loop completion event immediately after the loop completes.

#### Game loop events

A game loop event represents a completed gameplay loop, such as a match, race,
round, or run. Marking an event as a game loop event lets you configure optional
per-game-loop limits for competitive stats that use that event.

To define and send a game loop event:

- Add the predefined `game_loop_duration` property of type `DURATION` to the event schema. You can add this property in Google Play Console by selecting **Add game loop duration** , or by including a `game_loop_duration` row with type `DURATION` in `PlayerGameEvent.csv`.
- Send one event per player each time a game loop completes, with `game_loop_duration` set to the elapsed duration of that loop. The `game_loop_duration` value must be greater than 0.
- Don't mark the predefined `progressUpdate` event as a game loop event or add `game_loop_duration` to it.

> [!CAUTION]
> Don't send precomputed lifetime running totals.
>
> Events must represent single discrete occurrences (for example, the number of coins collected during a single run). Google Play Games Services computes cumulative lifetime stats (from the time of integration) on your behalf using the aggregation type (such as SUM or COUNT) specified in your stat configurations.
>
> - Incorrect implementation (don't do this): Maintaining a lifetime sum of coins collected on your client or server (for example, \`total_coins_collected = 10,450\`) and firing an event with this precomputed total using MAX aggregation.
> - Correct implementation example: Fire a \`run_completed\` event at the end of each run with property \`coins_collected = 45\` (coins collected in that specific run) and configure a stat using SUM aggregation.

##### Examples

| Game type | Event Label | In-game moment / Progression Event Completion / Game Loop Completion | Outcome | Characteristics |
|---|---|---|---|---|
| Linear Progression Indie puzzle game | chapter_completed | Progression event completion | N/A | Chapter Number, Chapter Name, Number of try, number of screens, number of moves, chapter content |
| Linear Progression Indie puzzle game | screen_completed | Progression event completion |   | Chapter Number, Chapter Name, Number of try, number of moves, chapter content |
| 3D Endless runner | run_completed | Game Loop Completion | Coins collected, score | Run duration, coins collected from jetpack, booster used at run start, surfboards used, magnets used, jumper used, jetpack used |
| Open World Action RPG | areaExplorationProgress | Progression event completion | Enemies defeated, potions collected | Area number, Area name, Percentage progress |
| Open World Action RPG | questCompleted | Game loop completion | N/A | Quest name |
| Open World Action RPG | weaponUnlocked | In-game moment | N/A | Weapon Name, Weapon Level |
| Open World Action RPG | chestUnlocked | In-game moment | Enhancement ore collected |   |
| Casual puzzle with decorative meta | puzzleCompleted | Game loop completion / Progression event completion | Coins collected, Boosters collected | Number of moves, Butler's gift used?, Type of level, Level Number, color boosters used, dynamites used |
| Casual puzzle with decorative meta | cardsCollected | In-game moment | 1 star cards, 2 star cards, 3 star cards, total cards | Album number, Album name |
| Arcade Racing | raceCompleted | Game loop completion | Rank, NOS used, race_time | Type of race, rating, car_used |
| Arcade Racing | carUpgraded | In-game moment | Car characteristic that was upgraded, old level / value, new level / value | Type of car, current garage level |
| Third person Battle Royale Shooter | matchCompleted | Game loop completion | Eliminations, Headshots, Honor Value | Match type, survival time |
| eSports Management Simulation | matchCompleted | Game loop completion | Result, goals scored, goals | Opponent team name, playing team name |
| eSports Management Simulation | trainingCompleted | In-game moment | Drills done, teamplay_form_attack, teamplay_form_defense, teamplay_form_possession, teamplay_form_condition |   |

### `progressUpdate` Event

If your game has a primary progression mechanic, then use this event to send the
current progress of the player. The event has one predefined property called
"currentProgress" of type `INT` or `STRING`. You are expected to send the
current value of player progress in the primary progression mechanic using this
property. If you use this event, the predefined property "currentProgress" must
be present and a progression stat must be defined using this property.

You can send current value for other progression systems in your game like
`lifetime highest score` or `current coin balance` as other properties of this
event.

Since players could compare their profiles by the current progress within the
game, it is important that there is no delay in getting the current progress
value after the first integration. In order to represent the accurate current
progress to players, you should send the `progressUpdate` event at the start of
each game session as well as whenever there is an update to the current
progress.

##### Examples

| Game type | currentProgress property of \`progressUpdate\` event |
|---|---|
| Linear Progression Puzzle Game | Current Chapter Number Or Level Number |
| 3d Endless Runner | High Score, Current Boosters balance |
| Casual Puzzle | Current Level number, First Try Wins count, Areas Completed count, Number of Collections Completed |
| Arcade Racing | Current Level number, Currency Balance |
| Open World Action RPG | Current Character Rank, Current Level number |
| Third Person Shooter | Current Level number |
| Esports Simulation | Manager Level number, Club Level number |

## Configure your stats

You will need to configure your repetitive and progression stats by defining the
computation logic and display information about each stat. Examples of
repetitive stats from different Game Genres are included below. Repetitive stats
are usually stats that update repeatedly for any player across a very few (3-4)
game sessions and are associated with the core game loop.

To learn when to use SUM, COUNT, or MAX, see
[Choose the right aggregation type](https://developer.android.com/games/pgs/gamestats.md.txt#choose-aggregation).

| **Game Name** | **Game stat display name** | **Event Property** | **Calculation logic \[aggregation\]** | **Filter** |
|---|---|---|---|---|
| 3D Endless Runner | Runs completed | Any property of the event run_completed | Count | All values \[no filter\] |
| 3D Endless Runner | Coins collected | Coins_collected property of the event run_completed | Sum | N/A |
| 3D Endless Runner | Keys Collected | Keys_collected property of the event run_completed | Sum | N/A |
| 3D Endless Runner | Highest Run Score | Score property of the event run_completed | Max | N/A |
| 3D Endless Runner | High coins Runs completed | Coins_collected property of the event run_completed | Count | Value \> 5000 |
| Linear Progression Puzzle Game | Chapters completed | Any property of the event chapter_completed | Count | All values \[no filter\] |
| Linear Progression Puzzle Game | Screens completed | Any property of the event screen_completed | Count | All values \[no filter\] |
| Linear Progression Puzzle Game | Chapters completed in first try | Num_try property of the event chapter_completed | Count | Num_try = 1 |
| Linear Progression Puzzle Game | Screens completed in first try | Num_try property of the event screen_completed | Count | Num_try = 1 |
| Open World Action RPG | Quests completed | Any property of the event quest_completed | Count | All values \[no filter\] |
| Open World Action RPG | Areas Explored | Perc_progress property of area_exploration_progress event | Count | Value = 100 |
| Open World Action RPG | Swords unlocked | Weapon_type property of the event weapon_unlocked | Count | Value = "sword" |
| Open World Action RPG | Enemies defeated | Enemies_defeated property of the event area_exploration_progress | Sum | N/A |
| Open World Action RPG | Health Potions Collected | Enhancement_ores property of the event chest_unlocked | Sum | N/A |
| Casual Puzzle | Levels completed | Any property of the event level_completed | Count | All values \[no filter\] |
| Casual Puzzle | Levels completed in first try | Num_try property of the event level_completed | Count | Value = 1 |
| Casual Puzzle | Color Boosters Used | Color_booster_used property of the event level_completed | Sum | N/A |
| Casual Puzzle | Bomb Boosters Used | Bomb_booster_used property of the event level_completed | Sum | N/A |
| Casual Puzzle | Cards collected | Total_cards property of the event cards_collected | Sum | N/A |
| Arcade Racing | Races won | Rank property of the event race_completed | Count | Value = 1 |
| Arcade Racing | Fastest race | race_time property of the event race_completed | Min | N/A |
| Arcade Racing | NOS used | NOS_used property of the event race_completed | Sum | N/A |
| Arcade Racing | Races finished with Mustang | Car_type property of the event race_completed | Count | Value = "Mustang" |
| Arcade Racing | Car upgrades | Any property of the event car_upgraded | Count | All values \[no filter\] |
| Third person Battle Royale Shooter | Matches Won | Any property of the event match_completed | Count | Match_result = TRUE |
| Third person Battle Royale Shooter | Total eliminations | Eliminations property of the event match_completed | Sum | N/A |
| Third person Battle Royale Shooter | Highest survival time | Survival_time property of the event match_completed | Max | N/A |
| Third person Battle Royale Shooter | Total headshots | Headshots property of the event match_completed | Sum | N/A |
| Third person Battle Royale Shooter | Total Skill Value | Skill_value property of the event match_completed | Sum | N/A |
| eSports Management Simulation | Matches Won | Result property of the event match_completed | Count | Result = "Won" |
| eSports Management Simulation | Total Goals scored | Goals_scored property of the event match_completed | Sum | N/A |
| eSports Management Simulation | Hard matches won | Result property of the event hard_match_completed | Count | Result = "Won" |
| eSports Management Simulation | Highest goal difference win | Goal_difference property of the event match_completed | Max | Result = "Won" |
| eSports Management Simulation | Total training drills | Drills_done property of the event training_completed | Sum | N/A |
| eSports Management Simulation | Total trainings completed | Any property of the event training_completed | Count | N/A |

### Competitive stat limits

Competitive stats power features such as leagues and social challenges. Only
repetitive stats backed by numeric event properties (`INT64`, `DOUBLE`, or
`DURATION`) can be marked as competitive.

When you mark a stat as competitive, configure limits so Google Play can detect
anomalous gameplay and exclude players who exceed genuine bounds from
competitive features:

- **Genuine gameplay limits** : Specify finite numeric minimum and maximum values (where the minimum is less than the maximum), along with a rate unit (`Rate Unit` in `RepetitiveStatsConfig.csv`) that matches the stat's aggregation type:
  - For `SUM` and `COUNT` aggregations, enter **Min rate limit** and **Max rate limit** , and select **Per second** (`PER_SECOND`) or **Per hour** (`PER_HOUR`) to bound how fast a genuine player's stat value can change over time.
  - For `MAX` and `MIN` aggregations, enter **Min absolute value** and **Max absolute value** . Play Console sets the unit to **Absolute update
    value** (`ABSOLUTE` in `RepetitiveStatsConfig.csv`), which bounds the lowest and highest value that a single genuine update can set rather than a rate over time.
- **Game loop limits** : For competitive stats tied to a [game loop event](https://developer.android.com/games/pgs/gamestats.md.txt#game-loop-events), you can optionally enforce per-game-loop bounds (**Min per game loop limit** and **Max per game loop limit**, both finite numbers where the minimum is strictly less than the maximum) that define how much a genuine player's stat value can change in a single game loop. Before publishing a competitive stat on a game loop event, you must explicitly choose whether to enable or disable game loop limits. Non-competitive stats and stats on non-game-loop events can't configure game loop limits.

> [!NOTE]
> **Note:** For `DURATION` properties, you must specify both gameplay limits and per-game-loop limits in seconds.

#### Post-publish editability rules

After you publish your events and stats, the following rules apply:

- You can update genuine gameplay limits, the rate unit (within the units supported by the stat's aggregation type), and game loop limits at any time.
- You can upgrade a published non-competitive stat (backed by a numeric property) to a competitive stat by adding genuine gameplay limits. However, after a competitive stat is published, you can't change it back to non-competitive.
- After a game loop event is published, you can't remove `game_loop_duration` or revert it to a regular event.
- If you convert an existing event that has published competitive stats into a game loop event, Google Play moves *all* competitive stats back to draft while keeping their live versions unchanged. You must explicitly enable or disable game loop limits on each affected stat before republishing.

## Integration details

This section shows how to construct events and send them in both client side and
server side integrations.

### When should you send data

**Player Events** represent in-game actions related to game loop completions
or specific in-game moments. Submit these events as soon as they occur. For
example, submit the game loop completion event as soon as the loop completes.

**`progressUpdate` Event** represents the current progress level of a player.
The data for progression stat should be sent using this event in the following
situations:

1. Whenever there is an update to current progress send the latest value immediately
2. Whenever a player launches the game so as to ensure the presence of this stat for a player at all times.

#### Integration paths

There are two paths of integration - client and server to server.

### Server to server integration

A public API endpoint lets you send events in the request payload using the
following configurations:

##### HTTP request

`POST https://games.googleapis.com/games/v1/players/{playerId}/gameStats:
batchRecordEvents`

##### Path parameters

| Parameter | Data type | Description |
|---|---|---|
| playerId | String | The PGS ID of the player. |

#### Authorization and Authentication

Server-to-server API calls follow standard [Server-side access to Play Games
Services](https://developer.android.com/games/pgs/android/server-access) guidelines using OAuth 2.0. Requests must include a Bearer token
authorized with the `https://www.googleapis.com/auth/games` scope.

##### Events: Request Body

The backend API has strict structural validation limits:

- **Batch size:** A maximum of **30 events** per `BatchRecordEventsRequest`.
- **Property count:** A maximum of **25 custom properties** per `PlayerGameEvent`.
- **Length limits:** Event name (max 100 characters), property keys (max 100 characters), and property string values (max 1024 characters).
- **Event ID:** Must be a valid **36-character UUID string**.
- **Retry and caching:** Avoid caching or accumulating excessive events locally if the API fails, as batch retries exceeding 30 events will be rejected. Always chunk retries to respect the batch size limit.

> [!IMPORTANT]
> **Important:** Requests exceeding the limits fail validation.

**BatchRecordEventsRequest**

See [`BatchRecordEventsRequest`](https://developer.android.com/games/services/web/api/rest/v1/gameStats/batchRecordEvents.md.txt).

```json
{
  "packageName": string,
  "requestTime": string,
  "events": [
    {
      object (PlayerGameEvent)
    }
  ]
}
```

**PlayerGameEvent**

```json
{
  "eventId": string,
  "eventName": string,
  "eventProperties": {
    // keys (e.g., "matchId", "score")
    "": {
       object (PropertyValue)
    }
  },
  "eventTime": string // RFC 3339 formatted timestamp string (e.g., "2026-01-01T18:00:00Z").
}
```

**PropertyValue**

```json
// ONE of the following fields will be present:
{
// 64-bit integer formatted as a string to prevent data loss
"intValue": "string",
// Double-precision floating point number.
"doubleValue": number,
// Standard UTF-8 text string.
"stringValue": "string",
// Boolean value (true or false).
"boolValue": boolean,
// Duration in seconds suffixed with 's' (e.g., "240s" or "3.5s").
"durationValue": "string"
}
```

#### `progressUpdate` event: Request Body

**BatchRecordEventsRequest**

```json
{
  "packageName": string,
  "requestTime": string,
  "events": [
    {
      object (PlayerGameEvent)
    }
  ]
}
```

**PlayerGameEvent - `progressUpdate`**

```json
{
  "eventId": string,
  "eventName": "progressUpdate",
  "eventProperties": {
    "": {
       object (PropertyValue)
// Must have at least one property "currentProgress"  of  type  INT  or  STRING
    }
  },
  "eventTime": string // RFC 3339 formatted timestamp string (e.g., "2026-01-01T18:00:00Z")
}
```

#### Response Body

If successful, returns an HTTP 200 OK status with an empty JSON object.

##### Example Request Body

**Event: PlayerGameEvent**

```json
{
  "packageName": "com.example.awesomegame",//Your package name
  "requestTime": "2026-05-09T00:44:44Z",
  "events": [
    {
      "eventId": "123e1234-e29b-41d4-a123-446655440000", // UUID for deduplication and idempotency
      "eventName": "matchCompleted",
      "eventTime": "2026-05-09T01:44:44Z", // RFC 3339 formatted timestamp string (e.g., "2026-05-09T01:44:44Z").
      "eventProperties": {
        "matchId": {
          "stringValue": "Match_A"
        },
        "gameMode": {
          "stringValue": "Battle_B"
        },
        "locationId": {
          "stringValue": "Location_XYZ"
        },
        "playerElimination": {
          "intValue": 2
        },
        "isWinner": {
          "boolValue": true
        },
        "game_loop_duration": {
          "durationValue": "240s"
        }
      }
    }
  ]
}
```

**`progressUpdate` event**

```json
{
  "packageName": "com.example.awesomegame",//Your package name
  "requestTime": "2026-05-09T00:44:44Z",
  "events": [
    {
      "eventId": "123e1234-e29b-41d4-a123-446655440000", // UUID
      "eventName": "progressUpdate",
      "eventTime": "2026-05-09T01:44:44Z", // RFC 3339 formatted timestamp string (e.g., "2026-01-01T18:00:00Z").
      "eventProperties": {
        "currentProgress": {
          "intValue": 52
        },
//Add more properties as per your requirement
      }
    }
  ]
}
```

### Client implementations

To learn about the Game Stats client implementation for your platform, see the
following resources:

- [Android](https://developer.android.com/games/pgs/android/gamestats.md.txt)
- [Unity](https://developer.android.com/games/pgs/unity/gamestats.md.txt)
- [C++](https://developer.android.com/games/pgs/cpp/gamestats.md.txt)