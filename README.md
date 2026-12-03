<p align="center">
  <img src="Ad.png" alt="Cerberus Launcher" width="100%">
</p>

<p align="center">
  <b>A fast, good-looking home screen for Android phones and tablets.</b><br>
  From Onknight Studios.
</p>

<p align="center">
  <img alt="Version 1.5.2" src="https://img.shields.io/badge/version-1.5.2-ff8a3d">
  <img alt="Android 8 and up" src="https://img.shields.io/badge/Android-8%2B-3ddc84">
  <img alt="Built for Android 15" src="https://img.shields.io/badge/target-Android%2015-3ddc84">
  <img alt="Java, no libraries" src="https://img.shields.io/badge/Java-no%20libraries-b07219">
</p>

---

Cerberus Launcher swaps your phone's home screen for one you arrange yourself: pages of widgets and apps, a dock you can lock, a news feed one swipe away, and the three-headed hound guarding it all. It's written in plain Java with **no third-party libraries**, so it stays small and quick.

It's the phone and tablet companion to **Onknight Launcher** for Android TV, and a separate app.

> 🧪 **This is the free test version, and testers are wanted.** Install it, use it every day, and [tell us what breaks](https://github.com/onknight/Cerberus-phone-launcher-/issues). The 1.x test builds stay free. Version 3.0 will be the paid release.

## Contents

- [Highlights](#highlights)
- [Quick guide](#quick-guide)
- [All features](#all-features)
- [Install](#install)
- [Testing and feedback](#testing-and-feedback)
- [Your privacy](#your-privacy)
- [Known limits](#known-limits)
- [Project layout](#project-layout)
- [Version history](#version-history)

## Highlights

| | |
|---|---|
| 🧩 **Real Android widgets** | Add any widget from a picture grid, then drag and resize it. Symfonium comes first. |
| 📄 **Home pages** | Swipe between up to 9 pages. Drag a widget to the screen edge to carry it to the next page. |
| 📱 **App icons anywhere** | Put apps on the home pages, in the dock, or in dock folders. |
| 🔒 **Lockable dock** | Up to 20 apps and folders. Drag to reorder or sort A to Z, then lock it. |
| 📰 **News feed** | Swipe right from the first page for headlines with pictures from the RSS feeds you choose. |
| 🎨 **Make it yours** | Icon packs, your own wallpaper, Android-style menus with icons. |
| 🔄 **Phones and tablets** | Portrait or landscape, with a separate layout for each. |
| 💾 **Backup and restore** | Save your whole setup to one file and copy it to another device. |

## Quick guide

| To do this | Do this |
|---|---|
| Open the home menu | Hold any empty spot on the home screen |
| Add a widget, clock or weather | Home menu > **Widgets** |
| Move or resize a block | Hold it, then drag. Use the bottom-right handle to resize, the ✕ to remove. Tap outside to finish. |
| Move a block to another page | Hold it and keep your finger against the left or right edge for a moment |
| Add a page | Tap **+** above the dock |
| See all apps | Swipe up, or tap the dots at the end of the dock |
| Put an app on the home screen | Hold the app > **Add to home screen** |
| Reorder the dock | Hold a dock app and slide it left or right |
| Make a dock folder | Hold an app > **Put in a dock folder** |
| Lock the dock | Home menu > **Home settings** > **Lock dock** |
| Hide an app | Hold the app > **Hide from app drawer** |
| Read the news | Swipe right from the first page |
| Change wallpaper or icons | Home menu > **Wallpaper & style** |
| Back up your setup | Home menu > **Home settings** > **Backup and restore** |

## All features

### Home screen
- **Pages.** Swipe sideways between pages and tap **+** above the dock to add one. To remove the page you're on, use the home menu. Dots above the dock show where you are.
- **Real Android widgets.** Home menu > **Widgets** > **Android widgets** opens a full-screen grid of every widget's preview picture, with its name, app and size underneath. Symfonium comes first, and there's a search box. Android asks once for permission to show widgets.
- **Built-in clock and weather.** The clock always shows 12-hour time. Weather uses drawn icons and a 5-day forecast, in Celsius or Fahrenheit. It finds your location automatically, or you can set your city. Both scale with the size of their block.
- **App icons on the home pages.** Hold an app > **Add to home screen**. It goes in the first free spot, and you can move and resize it like any block. If the app is uninstalled, its icon goes too.
- **Drag and drop everything.** Hold any block to edit it. Drag to move it, use the corner handle to resize and the ✕ to remove.

### Dock and app drawer
- **Dock.** Holds up to 20 apps and folders and scrolls sideways when they don't all fit. The all-apps button stays at the end.
- **Reorder.** Hold a dock app and drag it to any spot; the others slide aside. **Sort dock A to Z** is in the app's menu and in Home settings.
- **Folders.** Hold an app > **Put in a dock folder**. A folder shows its first four apps. Tap to open it; hold an app inside to take it out. You can rename a folder, or remove it and its apps go back to the dock.
- **Lock.** Once the dock looks right, lock it. Nothing can be dragged, added, removed or sorted until you unlock it.
- **App drawer.** Swipe up. Search as you type, and Enter opens the first match. Hold an app to add it to the dock, home screen or a folder, hide it, see App info or uninstall it.
- **Hidden apps.** Hidden apps disappear from the drawer and its search. To bring them back: Home settings > **Hidden apps**.

### News feed
- Swipe right from the first page. A big lead story with its photo comes first, then headlines with pictures, the source, the time and a short summary.
- Tap **Feeds** to add, rename or remove feeds. Paste any website address and the app finds the feed for you.
- Starting feeds: CBC Toronto, CBC Technology, CBC Sports, Sportsnet, CBS Sports NFL, MobileSyrup and TWiT News.
- There are no accounts or subscriptions; everything stays on your device.

### Look and feel
- **Wallpaper.** The Cerberus artwork by default, or any photo of yours. It shows the whole picture with a soft blurred fill around it, or you can choose to fill the screen.
- **Icon packs.** Wallpaper & style > **Icon pack** works with the standard packs from the Play Store (the ones made for Nova, ADW or Lawnchair). Apps a pack doesn't cover are put on the pack's own background when it has one.
- **Android-style menus.** Holding something opens a small rounded card right by your finger, with an icon on every row and the app's own icon at the top.
- **Screen direction.** Turn with the device, always upright, or always sideways.

### Phones and tablets
- Works upright or sideways. Each block remembers one spot for each, so you can arrange both your own way.
- Tablets (screens 600dp or wider on their short side) get bigger icons, more app-drawer columns, a centred dock and a readable news column.
- It allows for side navigation bars and camera cut-outs in landscape.

### Backup and restore
- Saves one small file, named like `cerberus-backup-12-02-26.json`. It includes your pages, block positions, home icons, dock, folders, hidden apps, news feeds, weather place and units, icon pack and screen direction.
- Copy the file to another device and restore it there.
- Android widgets belong to the device they were added on, and the wallpaper photo isn't included, so add those again after restoring.

## Install

**The easy way:** download the latest `.apk` from the [Releases page](https://github.com/onknight/Cerberus-phone-launcher-/releases), open it on your phone or tablet, and allow installs from that app if Android asks. Then open Cerberus and go to the home menu > **Home settings** > **Set as home app**.

**Build it yourself:**

1. Open the project in **Android Studio**.
2. Choose **Build > Build APK(s)**.
3. Copy `app/build/outputs/apk/debug/app-debug.apk` to your phone or tablet and open it to install.
4. Open Cerberus, then go to the home menu > **Home settings** > **Set as home app**.

> **Tip:** Don't install a file ending in `-unsigned.apk`; Android refuses those. Release builds are signed with your computer's debug key, so they install over earlier versions. Before sharing the app with others, sign it with your own release key (**Build > Generate Signed App Bundle / APK**). Keep that key and its passwords backed up and out of the repo, because every update must be signed with the same key.

**Needs:** Android 8.0 or newer. Tested on a OnePlus 13 and a BPad 10 (Android 14).

Cerberus asks to see all installed apps (the `QUERY_ALL_PACKAGES` permission) so it can list them. That makes it a sideload app rather than a Play Store one.

## Testing and feedback

Found a bug, or have an idea? [Open an issue](https://github.com/onknight/Cerberus-phone-launcher-/issues) and include:

- your device and Android version (for example, OnePlus 13, Android 15)
- the Cerberus version (home menu > **Home settings** > **About**)
- what you did, what you expected, and what happened instead
- a screenshot if you can (they help the most)

## Your privacy

Cerberus has no accounts, ads or tracking. It only goes online for:

| What | Where | Why |
|---|---|---|
| Weather | open-meteo.com | Current weather and forecast |
| Your rough location | ipapi.co | Only if you haven't set a city |
| News | The feeds you choose | Headlines and pictures |

Everything else, including your layout, dock, folders, feeds and settings, stays on your device unless you save a backup file yourself.

## Known limits

- Turning the screen rebuilds the home screen for a moment, so widgets redraw.
- Some widgets can't shrink below their minimum size and may get cut off.
- Swiping up over a scrolling widget can open the app drawer. Use the dots button if that gets in the way.
- Google Discover isn't supported. Google only allows it through companion apps that break with Google app updates, so the RSS news feed takes its place.
- Sites sometimes move their RSS feeds. If one stops loading, the news screen tells you which.

## Project layout

```
app/src/main/java/studio/onknight/cerberus/
  MainActivity.java   home screen, pages, dock, folders, drawer, menus, backup
  WidgetFrame.java    the drag / resize / remove frame around every block
  HomePager.java      swiping between pages
  ClockPanel.java     built-in clock
  WeatherPanel.java   built-in weather (Open-Meteo)
  WeatherIcon.java    weather icons drawn in code (shared with the TV launcher)
  FeedScreen.java     the news screen
  FeedStore.java      saved feed list
  FeedFinder.java     finds a site's RSS feed from its address
  RssParser.java      reads RSS and Atom feeds
  ImageLoader.java    loads news pictures
  IconPack.java       reads Play Store icon packs
  MenuIcons.java      menu icons drawn in code
  Backup.java         backup and restore file
Ad.png                the banner at the top of this page
docs/
  icon-512.png        app icon
```

Licensed under the MIT licence (see `LICENSE`) for the free 1.x test builds.

Native Java with the UI built in code (no layout XML) and no third-party libraries. AGP 8.7.3, Gradle 8.9, compileSdk 35, targetSdk 35, minSdk 26.

## Version history

| Version | What changed |
|---|---|
| **1.5.2** | Android-style menus: a card by your finger with an icon on every row. Home menu reorganised into Widgets, Wallpaper & style and Home settings. |
| 1.5.1 | Dark menus and pop-ups throughout. |
| 1.5.0 | App icons on home pages, dock folders, hidden apps, backup and restore. |
| 1.4.1 | Install fix: release builds are signed, and the version code was raised. |
| 1.4 | Icon pack support. |
| 1.3 | Widget picker with preview pictures and search. |
| 1.2 | Lockable dock, Screen direction setting, built for Android 15. |
| 1.1 | Landscape and tablet support, with separate upright and sideways layouts. |
| 1.0 | Drag to reorder the dock and Sort A to Z, plus release fixes (apps no longer fall out of the dock when they update, the clock always shows 12-hour time, weather loads straight away). |
| 0.3.2 beta | Add a feed by pasting any website address. |
| 0.3.1 beta | Prettier news feed with a lead story and pictures. |
| 0.3 beta | News feed screen, and a scrolling dock of up to 20 apps. |
| 0.2 beta | Home pages, and a wallpaper that's no longer zoomed in. |
| 0.1 beta | First release. |

---

<p align="center">
  <img src="docs/icon-512.png" width="72" alt=""><br>
  <sub>Cerberus Launcher · Onknight Studios</sub>
</p>
