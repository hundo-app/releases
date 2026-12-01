<img src="logo.svg" alt="" width="96" align="right">

# Hundo

**Where you are in your games, read straight from your saves.**

Hundo is a desktop app for Linux, macOS and Windows. It finds your games and
their saves, reads each one with a module written for that game, and shows
your progress and what is left for 100 %.

![Your library, and the game you were playing](screenshots/home.png)

| | |
|---|---|
| ![A game's page: where you are, what is next](screenshots/game.png) | ![The game's own map, each thing at its spot](screenshots/map.png) |
| **Where you are, and what is next**, read from the save itself. | **The game's map**, with each thing at its spot, done or not. |
| ![Steam achievements, with how to get each](screenshots/achievements.png) | |
| **Steam achievements**, how rare each is, and how to get the ones that need more than their description. | |

## Download

Get the [latest release](https://github.com/hundo-app/releases/releases/latest):

| System | File |
|---|---|
| Linux | `.AppImage` (updates itself), `.deb`, `.rpm` |
| macOS | `.dmg`, Apple Silicon (`aarch64`) or Intel (`x64`) |
| Windows | `.msi` |

The app checks for updates and installs them for you (Windows, macOS,
AppImage). Game modules update on their own, without a new version of the app.

### First launch

The installers are not signed yet, so the system warns about them once:

- **Windows**: SmartScreen says it protected your PC. Click **More info**, then
  **Run anyway**.
- **macOS**: if it says Hundo "is damaged" or "cannot be opened", move it to
  Applications, then run `xattr -dr com.apple.quarantine /Applications/Hundo.app`
  in Terminal, or right-click the app and choose **Open**.

## Supported games

Hollow Knight · Hollow Knight: Silksong · Hades · Nine Sols · Schedule I ·
Clair Obscur: Expedition 33. Each is a module in [hundo-app/modules](https://github.com/hundo-app/modules),
where anyone can add one.

## Help Hundo

| | |
|---|---|
| 🐞 [Report a bug](https://github.com/hundo-app/releases/issues/new?template=bug.yml) | Something does not work as it should |
| 💡 [Suggest an idea](https://github.com/hundo-app/releases/issues/new?template=idea.yml) | A feature, an improvement |
| 🎮 [Ask for a game](https://github.com/hundo-app/releases/issues/new?template=game.yml) | A game Hundo should learn to read |
| 💾 [Share a save](https://github.com/hundo-app/releases/issues/new?template=save.yml) | The best way to get a game added |
| 🗺️ [Roadmap](https://github.com/hundo-app/releases/issues?q=label%3Aroadmap) | What is planned, and what is done |

All of these are also in the app, under **Improve Hundo**: it fills in your
version, your system and the game for you. Questions go to
[Discussions](https://github.com/hundo-app/releases/discussions).

## Privacy

Hundo reads your saves on your computer and keeps what it finds there. It asks
the Internet only for what you allow in **Settings → Internet**: game modules,
updates, achievement images, and the reports, roadmap and release notes on
GitHub. A report or a shared save leaves your computer only when you send it
yourself, from your browser.
