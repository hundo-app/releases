![Hundo: where you are in your games, read straight from your saves](screenshots/hero.jpg)

# Hundo

**Where you are in your games, read straight from your saves.**

Hundo is a desktop app for Linux, macOS and Windows. It finds your games and
their saves, reads each one with a module written for that game, and shows
your progress and what is left for 100 %.

## Screenshots

| Your library | A game's page |
|---|---|
| ![The home page: the game you were playing and your library](screenshots/home.png) | ![A game's page: where you are and what is next](screenshots/game.png) |

| The game's map | Steam achievements |
|---|---|
| ![The top of Hallownest, each thing at its spot](screenshots/map.png) | ![Steam achievements, how rare each is, and how to get it](screenshots/achievements.png) |

| Dark or light, as you like |
|---|
| ![The same page in the dark and the light theme](screenshots/themes.png) |

## Download

Get the [latest release](https://github.com/hundo-app/releases/releases/latest):

| System | File |
|---|---|
| Linux | `.AppImage` (updates itself), `.deb`, `.rpm`, `.flatpak` |
| macOS | `.dmg`, one for Apple Silicon and Intel |
| Windows | `setup.exe` or `.msi` |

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

Each game is a module in [hundo-app/modules](https://github.com/hundo-app/modules),
where anyone can add one. Modules update on their own, without a new version
of the app.

| Game | What Hundo reads | Map | Achievement guides | Status |
|---|---|:---:|:---:|---|
| Hollow Knight | Official 112 %, charms, equipment, spells, bosses, warrior dreams, Grimm, pantheons, Hunter's Journal | ✓ | 48 | ✅ Checked on real saves (game 1.5.12620) |
| Hollow Knight: Silksong | 100 % completion (crests, tools, skills, fragments, upgrades), fleas, mementos, keys, Hunter's Journal | ✓ | 31 | ✅ Exact to the percent on two real saves (game 1.0.30000) |
| Hades | Infernal arms and Aspects, keepsakes, realms reached, Fated List, relationships, resources | ✓ | 43 | ✅ Checked on a real save (game 38290) |
| Nine Sols | Seals, key items, root nodes, map chips, jades, skills, arrows, tools, collectibles, poisons, the database | ✓ | 22 | ✅ Checked on a real save |
| Schedule I | Rank, quests and steps, regions, products, properties, businesses, customers | | 9 | ✅ Checked on a real save (game 0.4.7f12) |
| Clair Obscur: Expedition 33 | Weapons, pictos, outfits and haircuts per character, expedition journals, area by area | | 32 | 🟡 Not yet checked on a real save: [share yours](https://github.com/hundo-app/releases/issues/new?template=save.yml) |

Achievement guides say how to get the Steam achievements whose description
is not enough, in English and French.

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
