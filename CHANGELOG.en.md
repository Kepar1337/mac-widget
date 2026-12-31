# Varto changelog

[Українською](CHANGELOG.md)

## 1.16 · 2026-12-31

### What's new

- Make each tab your own: the sliders button at the top of the panel opens a list where you reorder and hide sections and pick what they show.
- Disks do more: choose a disk, see drive health (temperature, life left, written, read, hours in use), data read and written since launch, eject external disks and open quick tools.
- Two color modes: Vivid, the default, and Calmer, where blue marks only what is selected or clickable. General → Appearance.
- Clean links can now be customized: rules for each site, your own sites and tags, and cleaning a link by hand.
- If you like, Varto replaces Google, Facebook, Instagram, YouTube, Reddit and Steam redirect pages with the real address.
- Monitor speakers: Varto detects whether a monitor has them, shows their volume and can hand them the volume keys. No speakers, no slider.
- The “Beta” tag is blue, so it is easier to spot.

### Fixed

- “Update Homebrew” is active only when there really is a new version, and Varto shows its number. “Check” now only checks and no longer updates Homebrew itself.
- After an update only the new version's changes are open; earlier versions are collapsed and open with a click.
- Brightness keys for the display under the pointer also work with keyboards that send them differently. With ⌥⇧ the step is four times smaller.
- Option pickers use the same blue as the rest of Varto.

## 1.15 · 2026-12-31

### What's new

- Clipboard: point at an entry or select it with the arrow keys, and Varto shows a large picture or more of the text.
- Text is copied and pasted with its formatting: bold, colors, links and tables.
- The preview lists the app, the picture's dimensions and size or the number of characters, and the copy time. Pictures and files can be turned on in the clipboard settings.
- ⌘1–⌘9 now paste entries from the island too, and the Cards view works there as well.
- Varto tells you when a copy was not saved because it looks like a password or is too long.

### Fixed

- The clipboard switch in the island is no longer gray when it is on.
- Hyphenated words and years, such as “Jean-Pierre” or “2026”, are no longer taken for passwords.
- A copy made right before switching apps is now credited to the right app, so the “Don't record from apps” exception holds.
- ⌘⌫ while searching erases what you typed instead of the entry.
- Recording a shortcut stops when you move to another settings section.

## 1.14 · 2026-12-29

### What's new

- A mouse button can be a shortcut: the wheel or a side button, without ⌘, ⌃ or ⌥.

### Fixed

- Shortcuts: you can now record combinations that macOS uses, such as ⇧⌘4. Before, they never reached Varto.
- If macOS already uses a combination, Varto says so and opens the right settings.
- A hint shows what to press while a shortcut is being recorded.

## 1.13.1 · 2026-12-29

### Fixed

- Dock preview and window switcher: pop-ups such as Chrome’s “Translate this page?” no longer show up as separate windows.

## 1.13 · 2026-12-28

### What's new

- The island on the display you need: with the notch, main, external, wherever the pointer is, or on all of them at once. Choose it at the top of Settings… → Dynamic Island.

## 1.12.1 · 2026-12-28

### Fixed

- Power: plugging in the charger no longer makes consumption jump to billions of watts, and the graph stays correct.

## 1.12 · 2026-12-27

### What's new

- Activity: cost, tokens, model and project of the selected day now appear to the right of the squares, no more scrolling down.
- The calendar is interactive: a month with event dots, an event card, one-click joining of calls, moving and deleting. Add an event in one line: “Lunch tomorrow 13:00”.
- Window switcher: thumbnails, large icons or a list, four sizes, search by name, windows of one app with ⌘`, select on hover, exclusions and a pause for games. Close or minimize a window, hide or quit an app right from the switcher.
- Dock preview: its own size and background density, a look without titles, live thumbnails, open and hide delays, a full screen button, an action for clicking the active app, and exclusions.
- Mixer: balance, microphone mute with a hotkey, “Only this app” and “Reset all”. If you like, other apps get quieter by themselves while you talk.
- Editor: step history, tilt and resize, straightening a photographed sheet or screen, shadows and highlights, noise, color shift, sepia and negative, two-ended arrows, filled shapes and smooth blur.
- The editor opens images from disk: arrows go through the folder, and “Image Info” shows camera details.
- Feedback without a GitHub account: write right in Varto and click “Send”.
- Varto looks for a new version twice a day instead of once.

## 1.11 · 2026-12-27

### What's new

- “All features” section: what Varto can do, what is on and which permission is missing, in one list.
- A new player in Dynamic Island: real cover art with a matching background, volume at hand, shuffle and repeat, and 10-second jumps for videos. Choose the sound output from a list of connected devices, as in macOS.
- The clipboard has a quick window: search, pinned items, and ⌘1–⌘9 paste straight into your app. In settings: images and files, excluded apps, number of items, how long to keep them, list or cards, the last item in the menu bar and clearing the system clipboard.
- QR codes and barcodes: a card shows what's inside and offers the right action. Open a link, copy a Wi-Fi password, add a contact or an event.
- Read text from a selected area, not only from the whole screenshot.
- Display control: brightness of external monitors, their speaker volume, dimming and extra brightness on XDR displays.
- Fans: a temperature curve and a steady speed. The feature is marked as beta, and you can send readings to the author. The service needs to be installed again.
- The screenshot editor has a delete button.

### Fixed

- Long screenshots no longer scroll the page by themselves: only the “Auto” button does that.
- Auto enhance moves the sliders and marks the changed ones, so you can see what it did.
- QR codes are read even when they are pale, small, light on dark or have no white margin.

## 1.10 · 2026-12-27

### What's new

- Fan control next to the processor temperature: choose a sensor, a temperature and a speed, and Varto speeds up the fans when your Mac gets warm. It needs a separate service and an administrator password. Works on Macs with fans and an M5 chip or newer.

## 1.9 · 2026-12-26

### What's new

- Scrolling screenshots: pick a window or an area, and Varto scrolls the page itself or stitches it while you scroll.
- A built-in screenshot editor: arrows, boxes, highlighter, text, step numbers, emoji, pixelation, cover-up, spotlight, ruler, crop, rotation, layers, color adjustments, backgrounds with shadow, watermark, and compression that shows the file size first.
- After a screenshot, a card appears in the island: edit, copy, save, pin on top, grab the text, share, or drag it into another app.
- New Screenshots settings: capture delay, frozen screen, pointer, format, folder, subfolder and file name templates, plus the order and keys of the editor’s tools.
- Music now shows right in Dynamic Island. If AI is working at the same time, you choose what to see: AI agents or music.
- A redesigned player: larger artwork, a waveform, seeking and a sound output picker.
- Fan speeds appear next to the processor temperature, if your Mac has fans.

### Fixed

- Bluetooth now uses its proper symbol.

## 1.8 · 2026-12-26

### What's new

- Work Breaks: Varto reminds you to look into the distance or step away from the screen. It counts only the time you’re actually at your Mac and stays quiet during calls, video and typing. Turn it on in Settings.
- Menu bar: drag to reorder readings and panel tabs.
- You can replace the menu bar icon with one of 41 symbols.
- Homebrew has its own section: all packages with search and descriptions, Update All, and updating Homebrew itself.
- Bluetooth can turn off while your Mac sleeps, so headphones in your bag don’t connect. Turn it on in Settings.
- Now Playing shows a player even when it’s quiet: start music or open the app right there.
- Feedback: describe a problem or an idea right in Varto and see everything that will be sent.

### Fixed

- The “Mac stays awake” mark is lighter, lines up with the readings and matches the menu bar color. Choose outline or filled.

## 1.7 · 2026-12-25

### What's new

- English interface. Varto follows your Mac’s language, and you can choose it yourself in General.

### Fixed

- After an update, Varto sometimes closed and didn’t reopen.

## 1.6 · 2026-12-25

### What's new

- About: version, author, GitHub page and update controls. What’s New sits next to it with the changes in every version.
- While AI is working, Dynamic Island opens straight on AI agents. Below you can see when limits reset and any gifted Codex resets.
- When AI finishes, the island shows a card with the project name and duration.
- Point at a day in the activity calendar to see tokens, cost, number of replies, model and project.
- Menu bar: 14 readings instead of 7, your own order, three styles and a live preview. Click a reading to open its details.
- Keep Mac awake: a main switch, a set end time, automatic while AI is working or when Varto starts, your own mark icon and color.
- While the settings window is open, Varto appears in the Dock.

### Fixed

- Search in Dynamic Island closes when you click elsewhere or don’t use it for 12 seconds.

## 1.5 · 2026-12-25

### What's new

- The Claude limit appears without a separate sign-in if you use the Code tab of the Claude app.

### Fixed

- Dynamic Island is narrower in every size and takes less space beside the notch when idle.
- Words and numbers no longer break in the middle in the small and normal sizes.
- The section title and the Today, Week and Month buttons move below the notch when they don’t fit beside it.

## 1.4 · 2026-12-25

### What's new

- Clipboard history now keeps copied items for no longer than 10 minutes.
- Protection from foreign code: another app can’t inject its code into Varto.
- The Apps tab explains which sites Varto contacts to find new versions.

### Fixed

- More passwords stay out of clipboard history: simple passwords, logins with passwords, recovery phrases, password reset links, IBAN and CVV.
- One-time codes in notifications are hidden even when the text doesn’t contain the word “code”.
- If a helper process hangs, Varto ends it and data keeps updating.

## 1.3 · 2026-12-25

### What's new

- Real macOS glass for Dynamic Island that refracts what is behind it. Choose clear or frosted in Settings.
- A more compact island: smaller tiles, buttons and spacing, more comfortable on 13-inch displays.
- The icon at the top of the screen shows an arrow when a new version is out.

### Fixed

- The island no longer opens when the pointer just passes by.
- The Menu plate is narrower.
- The update notification appears only when there is a version newer than yours. The old notification disappears after updating.

## 1.2 · 2026-12-25

### What's new

- AI agents section: limits, who is working now, tokens and Claude Code activity on this Mac.
- While Claude, Codex or Antigravity is working, the collapsed Dynamic Island shows its icon and a timer. When nobody is working, it shows the limit of whoever worked last.
- A Menu plate on hover when the island opens on click.
- Dynamic Island settings in four tabs: custom size, side buttons, glass, outline, shape, first section, closing time.
- What’s new and what’s fixed is shown before you update.

### Fixed

- A second click on the icon closes the panel.
- Tools in the island no longer collapse right after opening.
- The “Memory” label no longer wraps to a new line.
- An open installer file is no longer counted as a disk.
- GPU temperature appears when the graphics wake up; without a sensor there is no tile.
- Claude Code from the Claude app is now found automatically, and Varto tells you if a sign-in is needed.

## 1.1 · 2026-12-24

### What's new

- New name, Varto, and a new icon.
