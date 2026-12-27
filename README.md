<p align="center"><img src="assets/en/hero.png" alt="Varto: the panel in dark and light themes" width="100%"></p>

<h1 align="center">Varto</h1>

<p align="center"><b>English</b> · <a href="README.uk.md">Українська</a></p>

<p align="center">System load, battery, disks, AI limits, sound and Dynamic Island in one menu bar icon.</p>

<p align="center">
  <a href="https://github.com/Kepar1337/mac-widget/releases/latest"><img src="https://badgen.net/github/release/Kepar1337/mac-widget/latest?label=version&color=24439B" alt="Latest version"></a>
  <a href="https://github.com/Kepar1337/mac-widget/releases"><img src="https://raw.githubusercontent.com/Kepar1337/mac-widget/badges/downloads.svg" alt="Downloads"></a>
  <img src="https://badgen.net/badge/macOS/14.2%2B/24439B" alt="macOS 14.2 or later">
  <img src="https://badgen.net/badge/Apple%20silicon/M1%2B/24439B" alt="Apple silicon, M1 or newer">
</p>

<h3 align="center"><a href="https://github.com/Kepar1337/mac-widget/releases/latest/download/mac-widget.dmg">Download for Mac</a> · <a href="https://varto.pages.dev/en/">Try it on the site</a></h3>

<p align="center"><a href="#features">Features</a> · <a href="#install">Install</a> · <a href="#updates">Updates</a> · <a href="#privacy">Privacy</a> · <a href="#questions">Questions</a></p>

## Features

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/en/panels-dark.png">
  <img src="assets/en/panels-light.png" alt="The System, Power and Limits tabs">
</picture>

| | |
|---|---|
| **System** | CPU, GPU, memory, network and temperatures with charts. See which apps are loading your Mac |
| **Power** | Battery charge, health and temperature, and power use in watts. Can keep your Mac awake for as long as you set |
| **Disks** | Free space, read and write speed, and SMART status for internal and external disks |
| **AI limits** | How much of your Claude, Codex and Antigravity limits you have used, and when they reset |
| **Sound** | Choose devices and set the volume of each app separately |
| **Windows** | A window switcher with thumbnails, and window previews in the Dock |
| **Tools** | Screenshots, text from images, a color picker and links without tracking |

### Dynamic Island

<img src="assets/en/island.png" alt="The expanded Dynamic Island: the section menu and the timer">

Music, timer, notifications, clipboard, calendar and recent screenshots at the top of the screen. Turn it on in Settings.

### Settings

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/en/settings-dark.png">
  <img src="assets/en/settings-light.png" alt="The Varto settings window" width="620">
</picture>
</p>

Light, dark or system theme. You can hide the tabs you don’t need and set keyboard shortcuts.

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
- The Apps tab, if you have it, looks up the latest versions of your apps online.
- AI limits come from Claude Code, Codex and Antigravity installed on your Mac. Varto doesn’t see your passwords.
- Clipboard history is off until you turn it on. It is kept only in memory and disappears when you quit. Anything that looks like a password, key or token is skipped.

### macOS permissions

All of them are optional. Without one, only the feature that needs it won’t work.

| Permission | What it’s for |
|---|---|
| Accessibility | Window switcher, Dock previews, notifications in the island |
| Screen Recording | Window thumbnails, screenshots, text from images |
| System Audio Recording | Separate volume for each app |
| Calendar | Events in the island: view, add, move |
| Downloads and Desktop folders | New downloads and recent screenshots in the island |
| Notifications | Alerts and news about a new version |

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

Quit Varto and drag it from the Applications folder to the Trash.
</details>

Something not working? [Report a problem](https://github.com/Kepar1337/mac-widget/issues/new/choose).

Every version’s changes: [changelog](CHANGELOG.en.md).

---

<sub>The data in the screenshots is made up. This repository holds the ready-to-use app, not its source code. Claude, Codex and Antigravity are product names of their owners. Varto is not affiliated with them.</sub>
