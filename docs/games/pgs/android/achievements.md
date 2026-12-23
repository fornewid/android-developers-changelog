---
title: https://developer.android.com/games/pgs/android/achievements
url: https://developer.android.com/games/pgs/android/achievements
source: md.txt
---

> Documentation index: https://developer.android.com/games/llms.txt

This guide shows you how to use the achievements APIs in an Android application
to unlock and display achievements in your game. The APIs can be found
in the [`com.google.android.gms.games`](https://developers.google.com/android/reference/com/google/android/gms/games/package-summary) and
[`com.google.android.gms.games.achievement`](https://developers.google.com/android/reference/com/google/android/gms/games/achievement/package-summary) packages.

## Before you begin

If you haven't already done so, you might find it helpful to review the
[game concepts for achievements](https://developer.android.com/games/pgs/achievements.md.txt).

Before you start to code using the achievements API:

- Follow the instructions for installing and setting up your app to use
  Google Play Games Services in the [Set Up Google Play services SDK](https://developers.google.com/android/guides/setup) guide.

- Define the achievements that you want your game to unlock or display, by
  following the instructions to
  [Add achievements using the Google Play Console guide](https://developer.android.com/games/pgs/integrate-achievements.md.txt#add-achievements).

- Download and review the achievements code samples in the
  [Android samples page](https://github.com/playgameservices/android-basic-samples).

- Familiarize yourself with the recommendations described in
  [Quality Checklist](https://developer.android.com/games/pgs/quality.md.txt).

## Get an achievements client

To start using the achievements API, your game must first obtain an
[`AchievementsClient`](https://developers.google.com/android/reference/com/google/android/gms/games/AchievementsClient) object. You can do this by calling the
[`PlayGames.getAchievementsClient`](https://developers.google.com/android/reference/com/google/android/gms/games/PlayGames#getAchievementsClient(android.app.Activity)) method and passing in the activity.

> [!NOTE]
> **Note:** The [`AchievementsClient`](https://developers.google.com/android/reference/com/google/android/gms/games/AchievementsClient) class uses the Google Play services [`Task`](https://developers.google.com/android/reference/com/google/android/gms/tasks/Task) class to return results asynchronously. To learn more about using tasks to manage threaded work, see [The Task APIs](https://developers.google.com/android/guides/tasks) developer guide.

## Unlock achievements

To unlock an achievement, call the [`AchievementsClient.unlock`](https://developers.google.com/android/reference/com/google/android/gms/games/AchievementsClient#unlock(java.lang.String)) method and
pass in the achievement ID.

The following code snippet shows how your app can unlock achievements:

```
PlayGames.getAchievementsClient(this).unlock(getString(R.string.my_achievement_id));
```

If the achievement is of the *incremental* type (that is, several steps are
required to unlock it), call [`AchievementsClient.increment`](https://developers.google.com/android/reference/com/google/android/gms/games/AchievementsClient#increment(java.lang.String,%20int)) instead.

The following code snippet shows how your app can increment the player's
achievement:

```
PlayGames.getAchievementsClient(this).increment(getString(R.string.my_achievement_id), 1);
```

You don't need to write additional code to unlock the achievement; Google Play Games Services
automatically unlocks the achievement once it reaches its required number of
steps.

A good practice is to define the achievement IDs in the `strings.xml` file, so
your game can reference the achievements by resource ID. When making calls to
update and load achievements, make sure to also follow these
[best practices](https://developer.android.com/games/pgs/quality.md.txt) to avoid exceeding your API quota.

## Display achievements

To show a player's achievements, call
[`AchievementsClient.getAchievementsIntent`](https://developers.google.com/android/reference/com/google/android/gms/games/AchievementsClient#public-abstract-taskintent-getachievementsintent) to get an [`Intent`](https://developer.android.com/reference/android/content/Intent.md.txt) to
create the default achievements user interface. Your game can then bring up the
UI by calling [`startActivityForResult`](https://developer.android.com/reference/android/app/Activity.md.txt#startActivityForResult(android.content.Intent,%20int)).

The following code snippet shows how your app can display the default
achievement user interface. In the snippet, `RC_ACHIEVEMENT_UI` is an arbitrary
integer that the game uses as the request code.

```
private static final int RC_ACHIEVEMENT_UI = 9003;

private void showAchievements() {
  PlayGames.getAchievementsClient(this)
      .getAchievementsIntent()
      .addOnSuccessListener(new OnSuccessListener<Intent>() {
        @Override
        public void onSuccess(Intent intent) {
          startActivityForResult(intent, RC_ACHIEVEMENT_UI);
        }
      });
}
```

The following image shows an example of the default achievements UI.

The **Suggested** row shows the most common revealed achievement, which is the
one
the player hasn't unlocked yet but the highest percentage of other players have.
![The default achievements UI showing a suggested achievement and unlocked achievements.](https://developer.android.com/static/images/games/pgs/achievements_android.png) An example of the default achievements UI.