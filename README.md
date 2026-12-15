# DroidIsland

A dynamic-island style status bar for Android, drawn as an overlay above the system status bar. It mimics the iOS "Dynamic Island" but adapts to whatever Android lets a third-party app do: it hosts a compact pill at the top of the screen, shows live status (clock, battery, network, signal icons, media, timers), and expands into a notification / media / quick-tools / battery panel.

Built with Kotlin, no Jetpack Compose, no external UI libraries. Single Activity, single foreground Service, one optional AccessibilityService for trusted window overlays.

---
- **Screenshots**
<br><img src="docs/ui1.png" alt="UI" width="15%" height="15%" />&nbsp; &nbsp;&nbsp;&nbsp;<img src="docs/ui2.png" alt="UI" width="15%" height="15%" />&nbsp; &nbsp;&nbsp;&nbsp;<img src="docs/ui3.png" alt="UI" width="15%" height="15%" />&nbsp; &nbsp;&nbsp;&nbsp;<img src="docs/ui4.png" alt="UI" width="15%" height="15%" />

## Features

### The island

- **Collapsed pill** in the status bar strip, above the system bar, that shows (each item can be switched off, see *Island items*):
  - Clock and date (configurable format)
  - Battery percentage and a dynamically-drawn battery icon
  - Wi-Fi signal-level icon (0 to 4 arcs) when connected to Wi-Fi
  - Mobile network type (`5G`, `LTE`, `3G`, `2G`, or `Cell`) when on cellular
  - Status icons: airplane mode, Do Not Disturb, silent, vibrate, alarm, location, VPN, Bluetooth, battery saver
  - Live network down-speed
  - Notification icons for pending notifications: one per app that has a notification listed on the page, so when you clear the last one from an app, its icon goes away
  - Navigation: the maneuver arrow and the distance to the next turn while Google Maps is navigating
  - Weather: an icon for the current conditions and the temperature (°F or °C)
  - Live activity: just the icon of your most recent live activity, to show something is running (hidden while navigation is showing). Open the popup to see the details
- **Expanded island** with multiple pages. The status bar stays at the top of every popup, stretched to the popup's full width, and its icons and text stay exactly where the position settings put them (alignment, offsets, padding):
  - **Notifications**: a replacement for the Android shade. Everything waiting is listed newest first, flipped through with the arrows ("2/5"). Each one shows large icons (the app's, and the sender's photo or artwork). Notifications from the same app are kept together as a group: the header shows the app with its count ("Messages (3)") and your place in the group ("2 of 3"), and each one keeps the app icon, picture and text, the time ("5 min. ago"), the title, the full message and earlier chat or inbox lines, and a **big picture** when the notification has one (photos, screenshots).
    - **The app's own buttons** (Reply, Mark as read, Archive, Delete and so on) are shown and work. **Reply** opens a small box to type in over whatever you were doing, and the answer goes back to the app just as it does from the shade.
    - **Clearing**: swipe a notification left or right (or up) and it is cleared from the Android shade too, like swiping it away there. (A swipe along the bar at the very top still changes page.) **Dismiss** clears one, **Clear <app> (n)** clears every notification from the same app at once, **Clear all (n)** clears everything clearable, **Mute** stops that app, **Snooze** (the clock) hides it for an hour, and the gear opens that app's notification settings. Ongoing notifications cannot be dismissed (the button says **Close**)
    - **Everything is listed**: ordinary notifications first, then ongoing ones (marked "Ongoing", switch them off with **Show ongoing notifications**). A group's summary is shown when it has no children. Media notifications are listed too. Under the notification switches in the settings, a status line says how many notifications Android has, how many the island lists, and, for any app where those differ, how many it has in Android against how many are listed and why (muted, or ongoing ones switched off). Changing the muted apps rebuilds the list straight away. Notifications with no standard text still appear, using the app's own layout when it has one, so they can be opened
    - **Take over notifications** (experimental, off by default): removes notifications from the Android shade and status bar as soon as the island has them, so only the island shows them. Because they then exist only inside DroidIsland, they are lost if it stops or is killed, and some apps treat a notification being cleared as "read". Notification icons Android puts in the status bar cannot be hidden any other way, except by the status bar cover
    - **Always in step with the shade**: if a notification is cleared anywhere else it disappears here, **Dismiss** clears it from the shade too, and opening one from the island clears it just as tapping it in the shade would. Silent notifications are listed but do not pop the island open. An app updating the same notification pops it again whenever the text changed (even if the app asked to alert only once, as chats do), and an urgent ongoing notification, such as an alarm, pops up too. **Hide notification text** also hides the picture and buttons
  - **Navigation**: while Google Maps is navigating, a big maneuver arrow, the distance to the next turn, the instruction and the trip/ETA line. Tap the page to jump back to Maps. **Details** switches to a fuller view (trip info split into lines, any extra lines Maps sent, and the last few steps), **Hide** stops showing directions until the next navigation starts, and **Exit** appears when Maps offers its own exit action
  - **Media**: album art, title, artist, and play/pause/skip controls
  - **Timer**: stopwatch with start/pause/reset
  - **Quick tools**: flashlight, internet panel, Bluetooth settings, DroidIsland settings, each with an icon above its label
  - **Audio**: the visualizer drawn large and live, under it the name of the current style with previous and next buttons (the choice is saved and is the same one the settings app uses) and the on/off button, then the volume slider (drag it to change the media volume). The visualizer keeps running while this page is open, and the page stays open until you tap outside the island (or swipe up), like the navigation page
  - **Weather**: the current day or a 7-day forecast, switched with the button on the page
  - **Live activities**: ongoing notifications from apps you pick (Clock timers, calls, downloads, rides, workouts and similar), each with its icon, title, text, a timer or progress bar when the app provides one. Tap a row to open that app
  - **Battery**: percentage, charging state
- **Gestures**
  - Tap the pill, or swipe down on it, to expand. It opens on navigation while Google Maps navigation is active, then on the visualizer while it is playing, otherwise on the notifications if any are waiting, and otherwise on the quick tools (internet, Bluetooth, settings). A new notification still pops up by itself
  - Swipe left/right to change page
  - Swipe up to collapse or dismiss a notification
  - Tap a notification to open its app
  - Long-press a notification to mute that app
  - Long-press the pill to open the settings app
- **Hidden on the lock screen**: the island, the cover bar and the pet disappear the moment the screen turns off, and the lock state is re-checked several times as the screen wakes, so nothing flashes on the lock screen

### Settings

The settings app is organised in cards:

- **Permissions**: everything that needs an Android permission, each with a status badge and a button: draw over apps, notification access, accessibility service, usage access, phone state, location, audio capture, and running in the background (battery). It also holds the ADB command that hiding system icons and the system heads-up switch need.
- **Island**: start, stop and restart the island, and **Start on boot**.
- **Position & padding**: alignment (left, center, right), horizontal offset, up/down offset, left padding (after the camera) and right padding, with **Reset position & padding**.
- **Appearance**:
  - Nine preset colors, a row of **Primary colors** (orange, amber, yellow, lime, green, teal, blue, purple, pink), a **Basics** row (black, white, grey) and three colors sampled from the current wallpaper (recalculated on startup and when the wallpaper changes)
  - **Glass** (a see-through island) and **Liquid glass (Apple style)**, a separate frosted look with a highlight across the top and a bright edge that fades toward the bottom right, which also finishes the popups. They are independent, so you can compare them. The **Glass transparency** slider is only enabled while either one is on. Android does not let a floating window blur what is behind it reliably, so this look uses translucency and highlights, not a true background blur
  - **Text size** and **Corner roundness**
- **Clock & date**: the **Clock** switch with **Clock format** (system, 12-hour, 24-hour) underneath, and the **Date** switch with **Date format** (`Mon 26 Oct`, `26 Oct`, `10/26`) underneath. Each format is dimmed and disabled while its switch is off.
- **Island items**: individual on/off switches for battery, notification icons, network speed, Wi-Fi, mobile data, Bluetooth, airplane mode, Do Not Disturb, silent/vibrate, next alarm, location, VPN and battery saver.
- The rest of the options are in cards of their own: **Pages (popups)**, **Notifications**, **Navigation**, **Live activities**, **Audio visualizer**, **Weather**, **Behavior**, **Hide system icons** (with the status bar cover), **Pixel pet**, **Hide in apps**, **Backup & reset** and **Gestures**. Options that depend on another one (for example the navigation options under the Navigation switch, or everything under the Pixel pet switch) are dimmed and disabled while that switch is off. They are described below.
- **Pages, notifications and extras** (each is now its own card):
  - **Media controls**, **Stopwatch timer**, **Audio page** and **Quick tools page**: turn each page on or off
  - **Navigation (Google Maps)** is the master switch for the whole feature, and under it are **Arrow and distance in the bar** (the collapsed pill) and **Keep the navigation popup open**. The popup page and the arrow in the bar are two different things, so both options are there. Keeping the page open opens it when navigation starts and holds it open, even after other pop-ups, until navigation ends or you tap Hide. Navigation reads the Google Maps notification, so it needs Notification access and works only while Maps is navigating. Maps shares only the next maneuver and trip info, not the full route list, and the wording can vary by Maps version
  - **Live activities popup**, **Live activity icon in the bar** and **Choose live activity apps** (the popup lists everything running, the bar only shows one small icon to tell you something is): shows the ongoing notifications of the apps you choose, using only what each app puts in its notification. Nothing is shown until you pick at least one app. Apps that draw a custom notification layout may show less than they do in the shade
  - **Audio spectrum**, **Spectrum for all apps** and **Choose spectrum apps**: while audio plays, the island's text and icons are replaced by a 20-band spectrum analyzer. It steps aside while the popup is open (audio capture stops too) and returns when the island collapses. It reacts to any audio (including video apps that have no media controls, like TikTok), not just music players. It appears only while real sound is coming through and goes away after about 1.5 seconds of silence. Choose from eight styles (Mirrored, Bars, Dots, Line, Blocks, Peaks, Area, Circles) and a **Spectrum width**. "Spectrum for all apps" on means any app, off means only the apps you choose. Turn **Audio spectrum** off to never use it. The real spectrum reads the audio output and needs the `RECORD_AUDIO` permission (add `<uses-permission android:name="android.permission.RECORD_AUDIO" />` and `MODIFY_AUDIO_SETTINGS` to the manifest, then tap **Allow audio access**, or grant it over ADB). If the permission is missing or your phone refuses audio capture, nothing is shown (the Features card says why). The optional **Fallback animation** switch shows a decorative animation in that case, which does not follow the sound.
  - **Weather**, **Temperature unit**, **Weather popup detail** and **Weather location**: shows a weather icon and the temperature in the island, plus a weather page. The popup is the current day (temperature, feels like, high and low, humidity, wind, chance of rain) or a 7-day forecast, and you can switch between them on the page itself. Set a city (reliable) or leave it empty to use the phone's last known location. Data comes from Open-Meteo (free, no account) and refreshes about every 30 minutes. It needs `<uses-permission android:name="android.permission.INTERNET" />` in the manifest
  - **Notification pop-ups**: expand the island when a notification arrives, with **Pop-up time** and **Auto-close time** sliders
  - **Respect Do Not Disturb**: no pop-ups while Do Not Disturb is on
  - **Hide notification text**: pop-ups show only the app name
  - **Haptic feedback**: a tiny vibration when the island opens
  - **Low battery alert** (opens the battery page at 20%) and **Full charge alert** (tracks the state at 100%, no pop-up)
  - **Hide in landscape**
  - **Transparent over apps**: while an app is in front, the island background goes fully transparent. If the status bar cover is on, it is lifted while an app is in front so the transparency shows, and comes back on the home screen, lock screen and system UI. Needs Usage access. The text color switches between light and dark automatically by measuring the screen behind the pill (see the note under Requirements). Only when that measurement is not available do text and icons get a flat contrasting outline (black around light content, white around dark) so they stay readable. The measurement runs once each time an app comes to the front, so it adds almost no load and the color does not change while you scroll.
  - **Choose apps to show**: filter which apps appear in the island
  - **Stop pop-ups for an app**: pick an app and its own notification settings open, so you can turn off its system pop-up
  - **System heads-up pop-ups**: a global on/off switch for the system banner, shown only once `WRITE_SECURE_SETTINGS` is granted. If you turn them off, they are only off while the island is running and visible. They come back when the island stops, is hidden, or after a reboot where it doesn't start, and go off again when the island restarts.
  - **Send test notification**
- **Hide system icons**:
  - **Hide system icons** via `icon_blacklist`, so the real status bar's icons don't duplicate the island's. Every icon slot Android has a name for is hidden, so the system bar is left with only what Android refuses to let apps hide (the notification icons and the camera and microphone privacy dot), with **Also hide system clock** and **Also hide system battery**
  - **Copy command** (the ADB grant command) and **Restore system icons now**
  - **Cover the status bar**: an optional full-width bar drawn behind the pill to hide HUD chips (screen recording, USB connection, drag targets) from the top strip. The pull-down still works. The raised-button bevel around the pill is drawn only when the cover is off.
  - **Island with the cover on**: the island keeps its solid background, so the cat can hide behind it and the text on top stays easy to read, but its ends are square instead of rounded (the cover is the bar behind it) and it shrinks to just the width of its icons and text. Only the sides change, the height does not. Its contents stay exactly where your position settings put them, and the freed space on each side is room for the cat. While an app is in front with **Transparent over apps** on, the cover is lifted and the island goes back to its normal rounded, padded shape
  - **Cover color**: **Island color** makes the cover match the island. **Wallpaper** uses the average color of the wallpaper strip the cover sits on. This is an approximation: it assumes a center-cropped portrait wallpaper and ignores launcher scrolling and custom crops. If the wallpaper image can't be read (live wallpapers, or no read access on some Android versions), it falls back to the wallpaper's primary color.
  - **Pixel pet**: a pixel-art cat or dog lives on the cover bar. It mostly sits up facing you and stares, blinks (the dog turns to the side when it walks or does a trick, then turns back to face you), and now and then strolls to a new spot. Tap the bar and it trots over to you. Choose **Pet**: Cat or Dog (a wiener dog: long body, short legs, floppy ears).
    - **Colors:** cat: orange, gray, black, white or tuxedo (black with a white muzzle, chest and paws). Dog (dachshund): red, black and tan, chocolate or cream.
    - **Sleeping:** left alone for a while (you choose how long) it lies down and sleeps until you tap again. **Pet sleeps** picks where: where it is, or it walks to the left or right corner of the bar first.
    - **Music:** while the audio spectrum is showing, the pet faces you with headphones on, closes its eyes and nods along, and stays awake. If it is behind the island when the music starts (the island is the spectrum), it walks out and stands beside it (8 px clear of it) on the nearer side, so you can see it groove
    - **Peek-a-boo:** now and then, not every time, if the pet is sitting behind the island it creeps out to the edge and peeks its head out for a moment.
    - **Idle tricks:** besides walking and sitting it sometimes does a play-bow stretch (head and front paws down, back end up), a yawn, looks left and right, lies down for a while awake, scratches its ear (the dog digs at the ground instead), chases a butterfly across the bar (the dog gets a bouncing ball instead, see below), or walks to the island's edge and bats at it. Some longer walks stop part-way for a stretch, then carry on. The dog also sits with its tongue out and wags its tail, and now and then lies down and rolls over onto its back with its paws in the air.
    - **The ball (dog):** a ball bounces in from one side of the bar. The dog turns its head to watch it, follows it as it passes, then runs after it. The ball bounces off the far edge, and the dog stops dead where its area ends, sniffs around, turns away sadly, and then either wanders off or just sits.
    - **Cost and limits:** it stays on one side of the camera cutout and is only animated while it moves, so it costs very little. Tapping the bar needs the cover to be touchable, which blocks the real pull-down, so a swipe down on the bar opens the notification shade instead (this needs the DroidIsland accessibility service). Without the accessibility service the bar stays untouchable and the pet just wanders by itself
- **Hide in apps**: hide the island while chosen apps are in front, for example games or video players. Needs Usage access.
- **Backup & reset**: **Copy settings** to the clipboard as JSON, **Paste settings** to restore them, and **Reset all settings**.
- **Gestures**: a cheat sheet of the gestures above.

---

## Requirements

- Android 12 or newer (works from Android 8, but overlay reliability is much better from 12)
- The app needs to be given a few permissions that Android does not allow normal apps to grant themselves. All of them are covered below.

| Permission | Why |
|---|---|
| **Draw over other apps** (`SYSTEM_ALERT_WINDOW`) | Required to display any overlay window |
| **Notification access** | Required to read notifications and media metadata |
| **Accessibility service** | Required for `TYPE_ACCESSIBILITY_OVERLAY` windows, which are the only overlays the Android 12+ untrusted-touch filter allows to receive reliable touches |
| **Phone state** (`READ_PHONE_STATE`) | Required to read `dataNetworkType` for the `5G`/`LTE`/`3G`/`2G` label |
| **Fine location** (`ACCESS_FINE_LOCATION`) | Required on Android 10+ for `WifiManager.connectionInfo.rssi` to be non-redacted |
| **`WRITE_SECURE_SETTINGS`** | Optional. Needed only for the "Hide system icons" feature (`icon_blacklist`) and the in-app global heads-up switch (`heads_up_notifications_enabled`). Must be granted via ADB |
| **Usage access** | Optional. Needed only for the "Hide in apps" and "Transparent over apps" features, and for choosing which apps show the audio spectrum (they need to know which app is in front) |
| **`INTERNET`** | Optional. Needed only for Weather (Open-Meteo, free, no account). Declare it in the manifest. There is no button for it |
| **`RECORD_AUDIO`** and **`MODIFY_AUDIO_SETTINGS`** | Optional. Needed only for the real audio spectrum. Declare both in the manifest, then grant `RECORD_AUDIO` with the **Allow audio access** button or `adb shell pm grant com.example.island android.permission.RECORD_AUDIO`. Without them nothing is shown unless you turn on the decorative fallback animation |

**Automatic text color over apps** reads the screen behind the island using the accessibility service's screenshot ability, which needs Android 11 or newer. If you build from source, make sure the accessibility service config in `res/xml` has `android:canTakeScreenshot="true"`, then turn the service off and on again in Accessibility settings. Until a measurement works, the text color follows the system light/dark theme and the outline is used for contrast.

---

## Downloading a release

If a release `.apk` is published:

1. Go to the [Releases](../../releases) page.
2. Download the latest `droidisland.apk`.
3. Follow the **Install** section below.

---

## Install

### Android (manual)

1. Copy the APK to the phone.
2. Open it in your file manager. Allow "Install unknown apps" for the file manager when prompted.
3. Tap install.
4. Launch **DroidIsland**. The setup screen shows every required permission with a status badge and a **Grant** button. Grant them all, then tap **Start island**.

### Installing ADB

ADB (Android Debug Bridge) is needed to install the APK from a computer and, more importantly, to grant the [required `WRITE_SECURE_SETTINGS` permission](#️-required-adb-command). Pick your operating system below.

#### Windows

1. Download the **SDK Platform-Tools for Windows** ZIP from the [official download page](https://developer.android.com/tools/releases/platform-tools).
2. Extract the ZIP, for example to `C:\platform-tools`. The folder contains `adb.exe`.
3. *(Optional but recommended)* Add the folder to your `PATH` so you can run `adb` from anywhere:
   - Press **Win**, search for **Edit the system environment variables**, and open it.
   - Click **Environment Variables…**, select **Path** under *User variables*, and click **Edit**.
   - Click **New**, enter `C:\platform-tools`, and confirm with **OK**.
   - Close and reopen any Command Prompt / PowerShell windows.
4. Verify the install:
   ```powershell
   adb version
   ```
   If you skipped step 3, open PowerShell in the extracted folder and run `.\adb version` instead.

> **Tip:** If you have Android Studio installed, `adb.exe` is already at `%LOCALAPPDATA%\Android\Sdk\platform-tools` (PowerShell: `$env:LOCALAPPDATA\Android\Sdk\platform-tools`).

#### Linux

**Option A: package manager (easiest)**

```bash
# Debian / Ubuntu / Linux Mint
sudo apt update && sudo apt install adb

# Fedora
sudo dnf install android-tools

# Arch / Manjaro
sudo pacman -S android-tools

# openSUSE
sudo zypper install android-tools
```

**Option B: official Platform-Tools ZIP (always the latest version)**

```bash
cd ~
wget https://dl.google.com/android/repository/platform-tools-latest-linux.zip
unzip platform-tools-latest-linux.zip
echo 'export PATH="$HOME/platform-tools:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

If you use zsh, replace `~/.bashrc` with `~/.zshrc`.

Verify the install:

```bash
adb version
```

### Preparing the phone for ADB

1. Enable **Developer options**: Settings → About phone → tap **Build number** seven times.
2. Enable **USB debugging**: Settings → System → Developer options → **USB debugging** → On.
3. Plug the phone into the computer with a USB **data** cable (some cables are charge-only).
4. On the phone, accept the **Allow USB debugging?** prompt and check **Always allow from this computer**.
5. Confirm the phone is detected:
   ```bash
   adb devices
   ```
   The phone should be listed with the status `device`. If it says `unauthorized`, re-check the prompt on the phone. If the list is empty, try another cable or USB port.

### Installing the APK with ADB

Windows (PowerShell / Command Prompt) and Linux use the same command. Replace the path with the location of your APK:

```bash
adb install droidisland.apk
```

To update an existing installation and keep its settings, add `-r`:

```bash
adb install -r droidisland.apk
```

Then launch **DroidIsland** on the phone and continue with the setup screen. Don't forget the [required ADB command](#️-required-adb-command) below.

### Troubleshooting ADB

| Problem | Fix |
|---|---|
| `adb: command not found` / `'adb' is not recognized` | The Platform-Tools folder is not on your `PATH`. Add it (see above) or run the binary by its full path. |
| `adb devices` shows nothing (Windows) | Install your phone manufacturer's USB driver, or the [Google USB driver](https://developer.android.com/studio/run/win-usb). |
| `no permissions` or `insufficient permissions` (Linux) | Your user lacks USB access. Install udev rules (`sudo apt install android-sdk-platform-tools-common` on Debian/Ubuntu) and replug the phone. Or run `adb kill-server && sudo adb start-server` as a quick test. |
| Device shows as `unauthorized` | Unlock the phone and accept the **Allow USB debugging?** prompt. If it doesn't appear, revoke USB debugging authorizations in Developer options and reconnect. |
| Device shows as `offline` | Run `adb kill-server`, unplug and replug the cable, then run `adb devices` again. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | The installed copy was signed with a different key. Uninstall it first, then install again. |

---

## ⚠️ Required ADB command

DroidIsland needs one permission that Android does not allow normal apps to grant themselves: **`WRITE_SECURE_SETTINGS`**. This is required for the "Hide system icons" feature, which is the whole point of the app — replacing the real status bar with the island.

After install:
Open a terminal with `adb` available (see [Install](#install) for setup) and run:

```bash
adb shell pm grant com.example.island android.permission.WRITE_SECURE_SETTINGS
```

After Uninstall:
Open a terminal with `adb` available (see [Install](#install) for setup) and run:

```bash
adb shell pm revoke com.example.island android.permission.WRITE_SECURE_SETTINGS
```

---

## Silencing system pop-ups

DroidIsland shows its own pop-ups, but Android's normal heads-up banners still drop down over the island. There are three ways to stop them, from gentlest to strongest.

### 1. Per app (no ADB needed)

Open DroidIsland, go to **Features**, and tap **Stop pop-ups for an app**. Pick an app and its notification settings open. Turn off the pop-up (heads-up / "pop on screen") option for that app or for the channel you care about.

### 2. Global switch in the app (needs `WRITE_SECURE_SETTINGS`)

Once the [required ADB command](#️-required-adb-command) has been run, a **System heads-up pop-ups** switch appears in the **Features** card. It turns the system pop-up banner off or on for every app.

The banner is only off while DroidIsland is running and visible. When you stop the island, hide it (Hide in apps, lock screen), or the phone reboots without starting it, the banner is switched back on, and it goes off again when the island comes back. If pop-ups were already off the first time DroidIsland sees the permission, it treats that as your choice and manages them the same way.

### 3. The nuclear option: turn off all pop-up notifications globally with ADB

This works without granting DroidIsland anything. With the phone connected and `adb` available, run:

    adb shell settings put global heads_up_notifications_enabled 0

To get pop-ups back:

    adb shell settings put global heads_up_notifications_enabled 1

Notes:

- This affects every app on the phone, not only DroidIsland.
- If you use the nuclear option and also grant `WRITE_SECURE_SETTINGS`, DroidIsland adopts the "off" state the first time it runs and from then on re-enables pop-ups whenever it stops. To keep them off permanently, run the ADB command again after stopping the island.
- Notifications still arrive in the shade and on the island. Only the system pop-up banner is suppressed.
- Some phone makers ignore this setting, in the same way some ignore `icon_blacklist`.
