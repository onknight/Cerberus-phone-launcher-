# Cerberus Launcher

<img src="https://github.com/onknight/Cerberus-phone-launcher-/blob/main/1Cerberus%20Launcher_%20Infernal%20Gatekeeper.png" width="160" alt="Cerberus Launcher icon">

*Version 1.2.** A lean Android home screen for phones and tablets from Onknight Studios. Portrait or landscape, bottom dock, swipe-up app drawer with search, and widgets you can drag around. Written natively in Java with no third-party libraries. It is the phone companion to Onknight Launcher for Android TV, and a separate app.

## Features (1.2)
- **Lock the dock.** Once your dock is how you like it, hold empty space > Lock dock (or hold a dock app > Lock dock). While locked, dock apps can't be dragged, added, removed or sorted; holding a dock app just opens its menu. Unlock it the same way.
- **Screen direction.** Hold empty space > Screen direction: turn with the device, always upright (portrait) or always sideways (landscape).
- **Built for Android 15** (target SDK 35), so Android no longer warns that the app was made for an older version.
- **Landscape and tablets.** The screen turns with the device on phones and tablets (follows the system auto-rotate setting). Tablets (smallest screen side 600dp or more) get bigger dock and drawer icons. The app drawer adds columns on wide screens, the dock stays centred and no wider than 720dp, and the news stories stay in a readable centred column. Each block remembers one spot for upright and one for sideways: the first time you turn the screen, blocks are laid out in rows in the same order, and after that you can arrange each orientation separately. Turning the screen keeps the page, news screen or app drawer you had open, and doesn't reload the weather or news.
- **Arrange the dock your way.** Hold a dock app and drag it sideways to any spot; the other icons slide aside and the dock scrolls when you drag near either end. Hold and let go without moving for the app's menu. **Sort dock A to Z** is in that menu and in the hold-empty-space menu.
- **News feed.** From the first home page, swipe right to pull in your news screen from the left. A large lead story with its photo, then headlines with thumbnails, source, time and a short summary from RSS feeds you choose; tap a story to read it in your browser. Tap **Feeds** to add, rename or remove feeds (paste a website or feed address; the app finds the feed and checks it before saving), or **Refresh** to reload. Back, Home or a swipe left returns to the launcher. Everything is local: no accounts, no subscriptions. Starting feeds: CBC Toronto, CBC Technology, CBC Sports, Sportsnet, CBS Sports NFL, MobileSyrup, TWiT News.
- **Scrolling dock.** Up to 20 apps; scroll the dock sideways when they don't all fit. The all-apps button stays pinned at the end.

## Also in 0.2
- **Home pages.** Swipe sideways between pages. Tap the **+** above the dock to add a page. Hold a block against the left or right screen edge while dragging to carry it to the next page; it makes a new page if you're on the last one. Hold empty space > Remove this page. Up to 9 pages.
- **Hosts real Android widgets.** Hold empty space > Add widget. Symfonium's music widget is listed first. Android asks once to allow the launcher to show widgets.
- **Drag and drop.** Hold any block to move it. In edit mode, drag the bottom-right handle to resize, tap the top-right X to remove, tap outside to finish.
- **Built-in blocks.** Clock (always 12-hour) and weather (icons drawn in code, Celsius or Fahrenheit by country, automatic location or "Set my city"). Text and the forecast scale with the block size.
- **Dock.** Up to 20 apps plus an all-apps button. Defaults to phone, messages, browser, camera and Symfonium if found. Add or remove apps from their hold menu.
- **App drawer.** Swipe up (or tap the dots). Search as you type, Enter launches the first match. Hold an app for Add to dock, App info or Uninstall.
- **Wallpaper.** Cerberus artwork by default, or choose any photo. Shows the whole picture with a soft blurred fill around it; switch to "Fill the screen" in the Wallpaper menu to crop instead.
- **Home app.** Menu > Set as home app (uses Android's own prompt).

## Install
Build with Android Studio and sideload. For a release copy use Build > Generate Signed App Bundle / APK > APK, with your own keystore (keep the keystore and its passwords out of the repo, and back them up: updates must be signed with the same key). It uses the QUERY_ALL_PACKAGES permission to list your apps, so it is meant for sideloading rather than the Play Store.

## Version history
- **1.2** - Lock the dock; Screen direction setting (auto, portrait, landscape); targets Android 15 so installs without the "built for an older version" warning.
- **1.1** - Landscape on phones and tablets, tablet-size icons, separate upright and sideways layouts, centred dock, wider app drawer, side navigation bar and camera cut-out handled.
- **1.0** - Dock reordering: hold and drag a dock app to move it anywhere, or Sort dock A to Z. Release fixes: updating an app no longer drops it from the dock; the clock stays 12-hour even if the phone is set to 24-hour; a newly added weather block loads straight away and retries sooner after a failed lookup; smoother swipe-left to close the news feed; the news date header stays current; tidier network code.
- **0.3.2 beta** - Add feed now accepts a normal website address and finds its RSS feed for you (the page's advertised feed link first, then common spots like /feed and /rss).
- **0.3.1 beta** - Prettier news feed: a large lead-story card with its picture, thumbnails on every story that has one, date header, softer cards and type.
- **0.3 beta** - Swipe-right-from-page-1 RSS news feed with editable feeds. Dock holds up to 20 apps and scrolls.
- **0.2 beta** - Multiple home pages (swipe, + button, page dots, drag a block to the edge to move it to another page). Wallpaper no longer zoomed in: whole picture with blurred fill, plus a Fill option.
- **0.1 beta** - First phone release.

## Known limits in 1.2
- Turning the screen rebuilds the home screen for a moment (widgets redraw).
- Some widgets cannot be resized smaller than their minimum and may clip.
- Swiping up over a scrolling widget can open the drawer; use the dots button if that gets in the way.
- Google Discover is not supported (Google only allows it through companion apps that can break with Google app updates); the RSS feed is the news screen.
- Some sites change or remove their RSS addresses. If a feed stops loading, the news screen says which one.
- No app icons on home pages yet (widgets, clock and weather only).
- Not compiled by its author yet: the first Android Studio build is the real test.
