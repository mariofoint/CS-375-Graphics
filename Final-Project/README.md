# Frogger 3D

A Frogger-inspired 3D browser game built with Three.js. Guide the frog past sliding snowmen to reach the campfire, then turn around and do it again, faster.

![Frogger 3D gameplay](../docs/frogger.jpg)

## Features

- **Grid-based movement** with a camera that follows the frog, plus an optional top-down view
- **Six lanes of obstacles** moving in alternating directions
- **Collision detection** using 3D bounding boxes
- **Rising difficulty:** each crossing speeds up the snowmen and allows more of them per lane
- **A goal that switches sides**, so every crossing reverses direction

## Controls

| Key | Action |
|---|---|
| `W` `A` `S` `D` | Move |
| `T` | Switch between the follow camera and top-down view |

Reach the campfire to score. Touching a snowman resets the game.

## Run it

Requires Node.js 18, 20, or 22 and newer.

```bash
npm install
npm run dev        # start the game at a local address
npm run build      # create a production build in dist/
```

## How it works

The game is in [`src/main.js`](src/main.js).

- **Board:** a 15 x 15 grid of textured tiles, surrounded by randomly placed trees.
- **Movement:** each key press moves the frog one tile and snaps it to the grid. Moves off the board are rejected.
- **Obstacles:** each lane spawns snowmen on its own timer. They wrap around when they leave the board.
- **Camera:** it eases toward a point behind the frog each frame, so turns and direction changes look smooth.

The original [presentation slides](https://docs.google.com/presentation/d/1fwEMfjLMjuTD5W2JgMNuh1krlBdY1biaMxhCaajd3gg/edit?usp=sharing) cover the design.

## Possible improvements

- Move the snowmen by elapsed time instead of by frame, so speed is the same on every display
- Add touch controls for phones
- Save the high score

## Credits

These models are from Sketchfab, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

- [Snow Man](https://sketchfab.com/3d-models/snow-man-0a7fb227e2c147178c576bdb6c1c5ea7) by Xillute | Dev
- [Low Poly Pine Tree](https://sketchfab.com/3d-models/low-poly-pine-tree-99fb6a37547840e3a295689df032ba28) by winwoods
- [Army_Campfire_01](https://sketchfab.com/3d-models/army-campfire-01-1a761fc79bd048879355a032b2ca43d9) by BlackSpire
