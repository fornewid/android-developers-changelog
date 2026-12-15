---
title: https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/concepts
url: https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/concepts
source: md.txt
---

> Documentation index: https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/llms.txt

The preload manager helps you give users a better experience by serving content
to them faster, with less waiting when they switch from one item to another. It
also lets you customize the duration and ranking of preloading per item.

A common situation in social media is, an app shows a list or carousel of media
choices to the user. For example, an app might show a carousel of short videos.
When one video finishes, the app switches to the next one. And if the user
doesn't like the video they're watching, they might swipe away to the next
video, or the previous one.

If you don't preload video content, this can result in a frustrating user
experience. The user finishes with some media and then has to wait for the next
media to load.

On the other hand, if you preload the content too aggressively,
that wastes power and network bandwidth loading content that the user may never
actually play.

[`DefaultPreloadManager`](https://developer.android.com/reference/androidx/media3/exoplayer/source/preload/DefaultPreloadManager.md.txt) helps your app balance these concerns. The preload
manager works with your app to decide how important each media item is, and
loads the appropriate amount in advance.

### Division of labor

If you use `DefaultPreloadManager`, some work is done by your code, and some by
the preload manager.

Your app has to do the following:

- Create the app's `ExoPlayer` objects by using the same `DefaultPreloadManager.Builder` object you use to create the preload manager. Call `DefaultPreloadManager.Builder.buildExoPlayer()` to create an `ExoPlayer`.
- [Tell the preload manager about each media item it should be tracking](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#add-items). This might not be all the content in the carousel; instead, you can just tell it about the first few items to be played. As the user navigates through the carousel, you can add [and remove](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#remove) media items from the preload manager's pool.
- [Respond to queries from the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/create.md.txt#create-tpsc), telling the manager *how
  much* content to preload for each item.
- [Fetch media from the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#fetch-play) when the user starts playing an
  item. The preload manager gives your app a `MediaSource` for that content.

  > [!IMPORTANT]
  > **Important:** The `MediaSource` returned by the preload manager must be played on an `ExoPlayer` created by that preload manager's builder.

- [Tell the preload manager the index of the currently playing item](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#fetch-play).
  This information is used by the preload manager to determine how close
  each media item is to the playing item, and dynamically prioritize
  preloading accordingly. When the user navigates to a new item, update that
  index with the preload manager.

- [Release the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#release) when you're done with it, freeing its
  resources.

The preload manager does the following:

- It keeps track of all the media items your app has added to it.
- Each time its priorities are updated, it queries your app by calling a [`TargetPreloadStatusControl`](https://developer.android.com/reference/androidx/media3/exoplayer/source/preload/TargetPreloadStatusControl.md.txt) implemented by your app. It calls this to find out *how much* of each media item to load.
- After it queries the app, it preloads the appropriate amount of each media item. The preload manager decides what order to load the item. It prioritizes items that are closest to the item the user's playing.
- When the app requests content, the preload manager provides a `MediaSource` with whatever content has already been loaded.

> [!NOTE]
> **Note:** Your app decides *how much* of each media item should be preloaded, and tells the preload manager where each media item is in the carousel, as well as which item is currently playing. The preload manager decides what order to load the items, based on how close each item is to the item that's currently playing.

### Preload manager workflow

This section describes a typical workflow for an app that uses the preload
manager. In this example, we assume the app displays a carousel of short videos.
The selected video plays automatically, but the user can scroll the carousel in
either direction, which stops the video that was playing and starts the video
they scroll to.

All these steps are discussed in detail in the following pages.

1. [The app creates a](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/create.md.txt#create-tpsc) [*target preload status control*](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/create.md.txt#create-tpsc). The preload manager queries this control to find out how much of each media item to load.
2. The app creates a `DefaultPreloadManager.Builder`, and passes the target preload status control. The app then [uses the builder to create the preload
   manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/create#create-dpm).
3. The app [adds media items to the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#add-items). The app provides an *index* for each item, specifying the item's position in the carousel.
4. For each media item, the preload manager calls the target preload control to query how much of the item should be loaded. The target preload control might say to load a certain duration of content, just fetch the item's metadata, or not fetch any of that item at this time. After the preload manager has gotten this information, it starts loading the media content.
5. When the user starts playing content, [the app calls the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#fetch-play) to request a `MediaSource` for that media item. The app also calls `setCurrentPlayingIndex()` to tell the preload manager which media item is being played, so that the priorities of the media items will be updated.
6. Whenever the preload manager's priorities are updated, it calls the target preload control once again to find out how much of each item to load.
7. When the app closes the carousel, it [releases the preload manager](https://developer.android.com/media/media3/exoplayer/preloading-media/preloadmanager/manage-play.md.txt#release) to free its resources.