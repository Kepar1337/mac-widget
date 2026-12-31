<p align="center"><img src="assets/en/hero.png" alt="Varto: the panel in dark and light themes" width="100%"></p>

<h1 align="center">Varto</h1>

<p align="center"><b>English</b> · <a href="README.uk.md">Українська</a></p>

<p align="center">System load, battery, disks, AI limits, sound, screenshots, clipboard and Dynamic Island in one menu bar icon.</p>

<p align="center">
  <a href="https://github.com/Kepar1337/mac-widget/releases/latest"><img src="https://badgen.net/github/release/Kepar1337/mac-widget/latest?label=version&color=24439B" alt="Latest version"></a>
  <a href="https://github.com/Kepar1337/mac-widget/releases"><img src="https://raw.githubusercontent.com/Kepar1337/mac-widget/badges/downloads.svg" alt="Downloads"></a>
  <img src="https://badgen.net/badge/macOS/14.2%2B/24439B" alt="macOS 14.2 or later">
  <img src="https://badgen.net/badge/Apple%20silicon/M1%2B/24439B" alt="Apple silicon, M1 or newer">
</p>

<h3 align="center"><a href="https://github.com/Kepar1337/mac-widget/releases/latest/download/mac-widget.dmg">Download for Mac</a> · <a href="https://varto.pages.dev/en/">Try it on the site</a></h3>

<p align="center"><a href="#features">Features</a> · <a href="#install">Install</a> · <a href="#updates">Updates</a> · <a href="#privacy">Privacy</a> · <a href="#questions">Questions</a></p>

## Features

### Panel

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/en/panels-dark.png">
  <img src="assets/en/panels-light.png" alt="The System tab, its section editor and the Disks tab">
</picture>

| | |
|---|---|
| **System** | CPU, GPU, memory, network and temperatures with charts. See which apps are loading your Mac |
| **Power** | Battery charge, health and temperature, and power use in watts. Keeps your Mac awake for a set time or while AI is working |
| **Disks** | Free space, read and write speed, drive health: temperature, life left, data written. External disks can be ejected here |
| **AI&nbsp;limits** | How much of your Claude, Codex and Antigravity limits you have used, when they reset, and your activity by day |
| **Sound** | Pick devices, set volume, balance and output for each app, mute the microphone with a shortcut |
| **Apps** | Versions and updates of your apps, including those from Homebrew |

The sliders button at the top of the panel lets you reorder and hide the sections of each tab and choose what they show.

### Dynamic Island

<img src="assets/en/island.png" alt="Dynamic Island: the section menu, the player and the calendar">

- **Player** with cover art, seeking and a choice of sound output.
- **Calendar**: join a call in one click or add an event in one line, such as “Lunch tomorrow 13:00”.
- **Also there**: timer, notifications, AI agents, clipboard, downloads and recent screenshots.
- **On the display you need**: with the notch, the main one, an external one or all of them.

You don’t need a Mac with a notch. Turn the island on in Settings.

### Screenshots and clipboard

<img src="assets/en/tools.png" alt="The screenshot editor and the clipboard window">

- **Screenshots** of an area, a window, the whole screen or a long page that scrolls.
- **Editor**: arrows, text, step numbers, blur, crop, color adjustments and backgrounds.
- **Text, QR codes and barcodes** read right from the screen.
- **Clipboard history** with search, pinned items, large previews and pasting with ⌘1–⌘9. Text keeps its formatting.
- **Clean links**: tracking tags are removed when you copy an address. You can set your own rules for each site.

### Windows, displays and more

- **Window switcher** with thumbnails, search and exclusions, and window previews in the Dock.
- **Displays**: brightness of external monitors, dimming, and extra brightness on XDR screens.
- **Fans** (beta): a steady speed or a temperature curve. For Macs with fans and an M5 chip or newer.
- **Work breaks** that stay quiet during calls and videos.
- **Protection from an accidental ⌘Q or ⌘W**, and Bluetooth that turns off while your Mac sleeps.
- **Your own shortcuts**, including mouse buttons.

### Settings

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/en/settings-dark.png">
  <img src="assets/en/settings-light.png" alt="Varto settings, the All features section" width="620">
</picture>
</p>

All features are in one list, with a note when one needs a permission. A feature that is off doesn’t run in the background.

Choose a light, dark or system theme, vivid or calmer colors, the menu bar icon and the readings next to it.

The interface is in English and Ukrainian. Varto is in Ukrainian if Ukrainian is among your Mac’s languages, and in English otherwise. To change this, open Settings… → General → Language.

<a id="встановлення"></a>

## Install

<sub>Українською: <a href="README.uk.md#встановлення">як установити</a></sub>

You need a Mac with Apple silicon (M1 or newer) and macOS 14.2 or later.

1. [Download Varto](https://github.com/Kepar1337/mac-widget/releases/latest/download/mac-widget.dmg), open the file and drag the app onto the Applications folder. If your Mac is in English, that folder may be labeled “Програми” in this window.
2. Open Varto from the Applications folder. macOS will say it can’t verify the app. Click Done.
3. Open System Settings → Privacy & Security, scroll down to Security and click Open Anyway. You will need your Mac’s password.
4. A V icon with a dot appears at the top right. Click it to open the panel.

> [!NOTE]
> You only need step 3 once. Varto is signed with the author’s own certificate but isn’t notarized by Apple, so macOS asks you to confirm the first launch.

## Updates

Varto looks for a new version twice a day and shows a notification. To check right away, open Settings… → About → Check for Updates.

Before installing an update, Varto checks its signature and rejects a file signed by anyone else. The [releases page](https://github.com/Kepar1337/mac-widget/releases) lists what changed.

## Privacy

- Data about your Mac stays on it. There is no sign-up and no analytics.
- Twice a day, Varto asks GitHub for the latest version number.
- Feedback is sent only when you click Send. The author receives it in Telegram, and the server stores nothing.
- The Apps tab and Homebrew, if you have them, look up the latest versions online.
- AI limits come from Claude Code, Codex and Antigravity installed on your Mac. Varto doesn’t see your passwords.
- Clipboard history is off until you turn it on. It is kept in memory and disappears when you quit. Only the texts you pin stay on your Mac’s disk. Anything that looks like a password, key or token is skipped, but no app can recognize every simple password.

### macOS permissions

All of them are optional. Without one, only the feature that needs it won’t work.

| Permission | What it’s for |
|---|---|
| Accessibility | Window switcher, Dock previews, notifications in the island, pasting from the clipboard history, ⌘Q and ⌘W protection |
| Screen Recording | Window thumbnails, screenshots, text and codes from the screen |
| System Audio Recording | Separate volume for each app |
| Calendar | Events in the island: view, add, move |
| Downloads and Desktop folders | New downloads and recent screenshots in the island |
| Bluetooth | Turning it off while your Mac sleeps |
| Notifications | Alerts and news about a new version |

Fan control also needs a separate service. Varto installs it only when you ask, with an administrator password, and you can remove it in Settings… → Fans.

## Questions

<details>
<summary><b>Why don’t I see my AI limits?</b></summary>

You need Claude Code, Codex or Antigravity on your Mac, and you need to be signed in to it. The chat websites and apps don’t share these numbers.
</details>

<details>
<summary><b>Why is there no Apps tab?</b></summary>

It shows app versions and updates, and appears only on a Mac with Apple’s developer tools installed.
</details>

<details>
<summary><b>An update didn’t install. What should I do?</b></summary>

Click Quit at the bottom of the panel, [download the latest version](https://github.com/Kepar1337/mac-widget/releases/latest/download/mac-widget.dmg) and drag it onto Applications, replacing the old one.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

If you installed the fan service, first remove it in Settings… → Fans. Then quit Varto and drag it from the Applications folder to the Trash.
</details>

Something not working? Write to the author in Settings… → Feedback, no account needed, or [report a problem on GitHub](https://github.com/Kepar1337/mac-widget/issues/new/choose).

Every version’s changes: [changelog](CHANGELOG.en.md).

---

<sub>The data in the screenshots is made up. This repository holds the ready-to-use app, not its source code. Claude, Codex and Antigravity are product names of their owners. Varto is not affiliated with them.</sub>
