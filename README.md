# AFTERSHOCK

A first-person city demolition game built with **Three.js** and **Cannon-es**. Tear apart a detailed city block, bring down structurally connected buildings, and hunt for hidden vaults in a timed heist — or switch to the sandbox and experiment without a clock.

[**Game source → `AfterShock.html`**](./AfterShock.html)

![Platform](https://img.shields.io/badge/platform-browser-24292f?logo=googlechrome&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-0.170.0-black?logo=threedotjs)
![Cannon-es](https://img.shields.io/badge/Physics-Cannon--es_0.20.0-blue)
![License](https://img.shields.io/badge/license-Apache--2.0-green)

## Features

### Two ways to play

- **Heist Mode** — You have **90 seconds** to destroy at least **75% of the block** and recover **3 of the 6 gold vaults**. Each recovered vault adds **$250,000** to your haul. Meet both objectives before the timer expires to make your getaway.
- **Free Sandbox** — No countdown or objective. Explore the block and demolish it at your own pace.

### Destruction with structural consequences

Buildings are assembled from individual structural elements rather than treated as single objects. Columns, floor slabs, walls, cores and other components are connected through support relationships. When enough support is lost, the structural solver checks the remaining loads and unsupported sections can detach and collapse.

The physics and destruction systems include:

- Rigid-body simulation for falling structural sections and debris.
- Support and load checks that can trigger progressive building failures.
- Impacts and explosions that can damage structural components.
- Breakable glass, fragments, dust, smoke, sparks and rubble.
- Debris that settles and contributes to the ground surface.
- Camera shake, hit-stop and slow-motion effects during major collapses.

### Four weapons

| Weapon | Gameplay role |
| --- | --- |
| **Rocket launcher** | Fire guided-by-aim projectiles at structures and other targets. |
| **Seismic charges** | Throw charges, place them on surfaces, then detonate the set together. |
| **Railgun** | Fire a penetrating shot that can punch through structural pieces. |
| **Bunker buster** | Mark a point on a surface for a delayed overhead strike. |

The seismic-charge system supports up to **16 placed charges** at a time. Switch weapons with the number keys or mouse wheel.

### A city that reacts

The playable block contains named locations including **Halden Loft Works**, **Meridian Tower**, **Hotel Calloway**, **Dock Street Garage**, **Corbel Building**, **First Harbor Bank**, **Civic Annex**, **Pike Street Walk-ups**, **Linden Court**, **Northlight Plaza** and **Night Owl Diner**, alongside **St. Brigid's** nave and bell tower and a fuel-stop canopy.

The surrounding streets are populated with vehicles, street furniture, trees, road markings and an elevated railway. A four-car train runs through the level; damaging the elevated line can derail it.

### Visuals, sound and feedback

- Evening lighting, a custom sky, distance fog and dynamic shadows.
- Custom screen-space ambient occlusion, light shafts, bloom and colour grading.
- Procedurally generated building materials, windows, glass and surface details.
- A live seismograph, destruction percentage, vault indicators and weapon HUD.
- Runtime-generated sound effects using the **Web Audio API** — no separate audio files are required.
- Positional audio, reverb, low-frequency ambience and impact sounds.
- Adjustable graphics quality, volume, mouse sensitivity and camera shake.
- Automatic quality reduction when frame rate remains low.
- Camera shake is disabled automatically when the operating system requests reduced motion.

## Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` or arrow keys | Move |
| Mouse | Look around |
| `Shift` | Sprint |
| `Space` | Jump |
| Left mouse button | Fire or throw the selected weapon |
| Right mouse button or `E` | Detonate placed seismic charges |
| `1` – `4` | Select a weapon |
| Mouse wheel | Cycle through weapons |
| `Q` | Ping to reveal vault locations temporarily |
| `R` | Rebuild the city block |
| `H` | Show or hide the controls and statistics panel |
| `P` or `Esc` | Pause |

**Tip:** In Heist Mode, look for the gold vaults. A vault must be exposed before it can be collected. Use `Q` to help locate vaults that are still hidden.

## Getting started

After cloning the repository, run a small local web server from the project directory. This serves the page over HTTP, which is more reliable for browser JavaScript modules than opening the HTML file directly.

```bash
git clone https://github.com/jenitzio/AfterShock.git
cd AfterShock
python3 -m http.server 8000
```

Then open:

[`http://localhost:8000/AfterShock.html`](http://localhost:8000/AfterShock.html)

Stop the server with `Ctrl+C`.

### Requirements

- A modern desktop browser with **WebGL** support.
- A mouse and keyboard.
- An internet connection when the game starts, so the browser can load its external JavaScript modules and font.

There is no npm install, bundler or build step. The game code, styles and interface are contained in `AfterShock.html`.

## Technology

| Technology | Purpose |
| --- | --- |
| [Three.js](https://threejs.org/) **0.170.0** | 3D rendering, geometry, materials, lighting, shadows and post-processing |
| [Cannon-es](https://github.com/pmndrs/cannon-es) **0.20.0** | Rigid-body physics and collisions |
| JavaScript ES modules | Game logic and loading the external libraries |
| Web Audio API | Procedural sound generation and spatial audio |
| HTML5 Canvas and CSS | Game display, HUD, menus and interface |
| [Archivo](https://fonts.google.com/specimen/Archivo) | Interface typography |

Three.js and Cannon-es are loaded at runtime from jsDelivr, with unpkg as a fallback. The Archivo font is loaded from Google Fonts. If both JavaScript CDNs are unavailable, the game cannot finish starting.

## Project structure

```text
AfterShock/
├── AfterShock.html   # Complete game: HTML, CSS, JavaScript and rendering logic
├── README.md         # Project documentation
└── LICENSE           # Apache License 2.0
```

## License

This project is distributed under the **Apache License 2.0**. See [LICENSE](./LICENSE) for the full license text.

---

**AfterShock** — bring the block down. Find the vaults. Make your getaway.
