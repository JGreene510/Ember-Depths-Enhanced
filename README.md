# Ember Depths Enhanced

[![MIT License](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)

**Play:** [jgreene510.github.io/Ember-Depths-Enhanced](https://jgreene510.github.io/Ember-Depths-Enhanced/)

Ember Depths Enhanced is a browser-based, first-person fantasy dungeon crawler. Explore 25 torchlit floors, collect equipment and magic, open locked vaults, visit merchants, and face three major bosses.

*Designed by AI, directed by John Greene.*

## Screenshots

### The title screen

![Ember Depths title screen](assets/screenshots/title-screen.png)

### Exploring the dungeon

![First-person dungeon gameplay with the character HUD, action bar, and minimap](assets/screenshots/dungeon-gameplay.png)

### The ending

![Ending cutscene showing the defeated Warlock bound in chains](assets/screenshots/ending-cutscene.png)

## Features

- **25-floor adventure** through torchlit, procedurally laid-out dungeon levels.
- **Three major boss encounters:** the drake on floor 10, the possessed Princess on floor 20, and the Warlock on floor 25.
- **Bonus floors** before each boss encounter, offering a quieter change of pace.
- **Elemental magic:** fire, frost, and storm spells.
- **Equipment progression:** weapons, wands, armor, character levels, and upgrades.
- **Exploration and discovery:** hidden finds, brass keys, locked vaults, treasure, and missable opportunities. Choices in exploration matter.
- **Merchant stops** along the descent, with items purchased using collected gold.
- **First-person combat** against dungeon creatures, including ranged skeleton archers.
- **Fantasy cutscenes** for the major story moments and ending.
- **Customizable mouse turning sensitivity**, pointer-lock mouse look, and click-and-drag turning.
- **Controller support** through the browser Gamepad API.
- **Touch controls** for touch-screen devices.
- **Sound and music** generated with the Web Audio API.
- **Character HUD** with health, mana, armor, target information, action slots, combat log, and minimap.
- **Optional FPS counter** (F3).

## Design approach

Ember Depths is intended to be a **long adventure, not a punishing one**. Combat is deliberately approachable, while exploration still has consequences: a player who overlooks a useful discovery may have to continue without it. The goal is to reward curiosity, preparation, and steady character growth without turning the dungeon into an execution test.

## Controls

### Keyboard

| Input | Action |
|---|---|
| `W` / `S` | Move forward / backward |
| `A` / `D` | Sidestep left / right |
| `Q` / `E` or arrow keys | Turn |
| `Space` / `Enter` | Strike |
| `F` | Cast the selected spell |
| `1` / `2` / `3` | Select a spell |
| `P` | Pause / resume |
| `M` | Toggle sound |
| `C` | Collapse / expand the character panel |
| `R` | Restart |
| `F3` | Toggle the FPS counter |

### Mouse

| Input | Action |
|---|---|
| Click the game view | Capture the mouse for mouse-look |
| `Esc` | Release the captured mouse |
| Move mouse while captured | Turn the view |
| Click and drag | Turn without pointer lock |
| Left-click | Strike |
| Right-click | Cast the selected spell |
| Mouse turn slider | Adjust turning sensitivity |

### Xbox-style controller

| Input | Action |
|---|---|
| Left stick | Move and sidestep |
| Right stick | Turn |
| Right trigger or `A` | Strike |
| Left trigger, `B`, or `X` | Cast |
| Left / right bumper | Cycle spells |
| Back / Select | Pause during play; mute outside active play |
| Start | Begin or resume |

On touch-screen devices, the on-screen controls provide movement, turning, striking, casting, spell selection, and pause.

## Dungeon layout

| Floor | Event |
|---:|---|
| 9 | Bonus floor |
| 10 | Drake boss |
| 19 | Bonus floor |
| 20 | Possessed Princess boss |
| 24 | Bonus floor |
| 25 | Warlock final boss |

The first floor contains a wand to discover. Brass keys open locked vaults, treasure supports equipment purchases, and merchants appear at stairway transitions.

## Technology

The game is built with standard browser technologies: HTML, CSS, vanilla JavaScript, and the Canvas 2D API. Audio uses the Web Audio API; controller input uses the Gamepad API; mouse capture uses the Pointer Lock API. The game has no framework or package-manager dependency.

The project includes a web app manifest, application icons, and social preview art for the GitHub Pages site.

## Project structure

```text
Ember-Depths-Enhanced/
├── index.html
├── manifest.webmanifest
├── favicon.ico
├── .nojekyll
├── LICENSE
├── README.md
└── assets/
    ├── icons/
    │   ├── favicon.svg
    │   ├── favicon-16.png
    │   ├── favicon-32.png
    │   ├── favicon-48.png
    │   ├── apple-touch-icon.png
    │   ├── icon-192.png
    │   ├── icon-512.png
    │   └── icon-512-maskable.png
    ├── screenshots/
    │   ├── title-screen.png
    │   ├── dungeon-gameplay.png
    │   └── ending-cutscene.png
    └── social-preview.png
```

## License

This project is released under the [MIT License](LICENSE).
