# VishTank "Virtual Fish Tank"

A collection of self-contained **3D coral-reef aquarium screensavers**, built with Three.js / WebGL. Each version is a single standalone HTML file — open it in any modern browser, no build step or server needed.

## What it looks like

Every lighting mode, captured from the latest version (v12):

| Day | Dawn | Sunset |
|---|---|---|
| ![Day](screenshots/light-day.png) | ![Dawn](screenshots/light-dawn.png) | ![Sunset](screenshots/light-sunset.png) |

| Moon | Auto cycle | Sun-synced |
|---|---|---|
| ![Moon](screenshots/light-moon.png) | ![Auto](screenshots/light-auto.png) | ![Sunsync](screenshots/light-sunsync.png) |

## What's in the simulation

- **A living reef, not a loop.** Seven species of reef fish — Ocellaris clownfish, royal gramma, yellow tang, regal blue tang, Moorish idol, flame angelfish and copperband butterfly — plus schooling fish, all driven by an agent simulation with grazing, crevice-probing, cover-seeking, territory defense, pair bonding and schooling behaviors. Fish rest, explore, dart and regroup on their own.
- **Feed the fish.** Press <kbd>Space</kbd> (or the Feed button) to scatter pellets, or tap/click anywhere in the water to drop food right there. Fish break off whatever they're doing, track the food and take bites.
- **Six lighting moods.** Day (bright rippling sunlight), Dawn (soft amber from the left), Sunset (warm light as the sun drops), Moon (blue moonlight that brings out coral fluorescence), **Auto** (a full day–night cycle in six minutes) and **Sun-sync** (lighting follows your device's local clock).
- **Camera modes.** Tank view, Drift, Reef tour (a guided director camera), Garden, free Orbit, or hold a fish to follow it in close-up and watch its named behaviors as it swims.
- **Screen saver mode.** Press <kbd>S</kbd> for a cinematic, controls-free mode — perfect for a spare monitor or TV. Any key or tap brings the controls back.
- **Snapshots.** Press <kbd>K</kbd> to save a PNG of the current view.
- **Ambient water sound** (opt-in, with volume control), a reef clock widget, an optional tank-glass frame, pause, fullscreen, 0.5×/1×/1.4× speed, brightness, keep-awake (screen wake lock) and Eco/Balanced/Ultra quality presets. Settings persist between visits.

## Keyboard shortcuts

| Key | Action | | Key | Action |
|-----|-------|-|-----|-------|
| <kbd>Space</kbd> | Feed the fish | | <kbd>N</kbd> / <kbd>B</kbd> | Next / previous fish |
| <kbd>F</kbd> | Fullscreen | | <kbd>I</kbd> | Follow another of this species |
| <kbd>M</kbd> | Sound on/off | | <kbd>S</kbd> | Screen saver mode |
| <kbd>H</kbd> | Hide / show controls | | <kbd>K</kbd> | Save snapshot |
| <kbd>C</kbd> | Clock widget | | <kbd>G</kbd> | Tank glass frame |
| <kbd>P</kbd> | Pause | | <kbd>?</kbd> | Help |
| <kbd>Tab</kbd> | Restore controls | | <kbd>Esc</kbd> | Back to tank view |

## Versions

| Version | File | Edition | Created |
|--------:|------|---------|---------|
| v1  | `VishTank v1.html`  | Serene Reef · Living Reef (3D Coral Reef Aquarium Screensaver) | 2026-12-20 |
| v2  | `VishTank v2.html`  | Tidal Edition | 2026-12-20 |
| v3  | `VishTank v3.html`  | Current Edition | 2026-12-20 |
| v4  | `VishTank v4.html`  | Habitat Edition | 2026-12-20 |
| v5  | `VishTank v5.html`  | Surge Edition | 2026-12-20 |
| v6  | `VishTank v6.html`  | Surge Edition | 2026-12-20 |
| v7  | `VishTank v7.html`  | Surge Edition | 2026-12-20 |
| v8  | `VishTank v8.html`  | Surge Edition | 2026-12-20 |
| v9  | `VishTank v9.html`  | Natural Motion | 2026-12-20 |
| v10 | `VishTank v10.html` | Sunlit Lagoon | 2026-12-20 |
| v11 | `VishTank v11.html` | Reef Life | 2026-12-21 |
| v12 | `VishTank v12.html` | Living Coral | 2026-12-21 |

**Latest:** `VishTank v12.html`

## Usage

Download or clone this repo, then open any `VishTank vN.html` file directly in a browser. Everything (markup, styles, Three.js, shaders) is embedded in the single file.

## Notes

- Each file is fully self-contained (~9 MB), including the Three.js runtime and all reef assets.
- Versions are cumulative iterations on the same reef-aquarium concept, not separate projects.

## License

[MIT](LICENSE) — do whatever you like with it.