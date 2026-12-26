# Bedroom Black Hole

**I opened a black hole in my bedroom. Big mistake.**

A black hole the size of a marble floats above a desk. It grows. Papers, books, a guitar, the bed: one by one everything in the room is lifted, stretched and swallowed. Then silence. Then a flash, and a small galaxy turns in the empty room. Only one thing comes back: the teddy bear.

By **Vishesh AI & Code** (Vishesh_Ai_Code) · BUILD BEYOND LIMITS.

## Features

- Bent light: the code follows light rays around the black hole step by step
- A glowing disc that is brighter on the side that moves towards you
- 88 things to swallow, from pencils and fairy lights to the bed and the wardrobe
- Tides: things get longer and thinner the closer they come
- A galaxy with 42,000 stars
- Click on a thing to feed it to the black hole
- No image files, no 3D model files, no video footage

## Technologies

JavaScript, Three.js and WebGL (GLSL shaders).

## Dependencies

To watch: nothing to install. You need a current version of Chrome, Edge or Firefox and a computer with a reasonably fast graphics card.

To change the code: Node.js 18 or newer. `npm install` downloads Three.js and esbuild.

## Installation

Unzip `Bedroom_Black_Hole.zip` anywhere.

## Run it

**Easy way:** double-click `index.html`. The finished program is already built in `hole.js`, so it also works offline.

**After changing the code in `src`:**

```bash
npm install
npm run build
```

Then reload `index.html`. Or run `npm run watch` and open http://localhost:5173

## Controls

| Control | What it does |
|---|---|
| Click on a thing | Feed it to the black hole now |
| Drag | Move the camera |
| Scroll | Zoom |
| Buttons, or `1` to `4` | Jump to Room, Pull, Swallow or Reborn |
| `Space` | Pause |
| `R` | Start again |

The page has no sound: the music in the reel was made separately.

**Slow computer?** Make the browser window smaller.

## Project structure

```
Bedroom_Black_Hole/
├── index.html
├── style.css
├── hole.js             the finished, built program
├── package.json
├── README.md
└── src/
    ├── main.js         light, galaxy, drawing order, controls
    ├── story.js        timing, orbits and camera
    ├── room.js         the bedroom, and how things fall
    ├── lens.js         bent light and the glowing disc
    └── finish.js       glow, film colour and grain
```

## What is real, and what is not

- **Real:** the bending of light uses the equation for light near a black hole that does not turn (Schwarzschild). The thin bright ring and the disc that you see above and below the hole come out of this equation by themselves.
- **Simplified:** the effect ends at a distance of nine radii, so that the rest of the room stays readable. The brightness of the disc is an approximation.
- **Invented:** the paths and the timing of the things, the galaxy at the end, and the survival of anyone who tries this at home. A real black hole of this size would weigh more than the Earth.

## Make it yours

- Growth of the hole: `radius` in `src/story.js`
- When a thing falls: the numbers after each `drop(...)` in `src/room.js`
- Colour of the disc: `hot` in `src/lens.js`

## Licence note

`hole.js` contains Three.js, which is published under the MIT licence.
