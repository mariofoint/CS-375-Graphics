# Assignment 3: One Cube, Three Ways

The same spinning cube implemented with three drawing strategies and shown side by side.

<img src="../docs/assignment-3.png" alt="Three cube implementations side by side" width="420">

| File | Strategy | Vertices stored | Indices | Draw call |
|---|---|---:|---:|---|
| `BasicCube.js` | Separate triangles | 36 | 0 | `drawArrays`, `TRIANGLES` |
| `IndexedCube.js` | Shared vertices | 8 | 36 | `drawElements`, `TRIANGLES` |
| `ExperimentalCube.js` | Single triangle strip | 8 | 14 | `drawElements`, `TRIANGLE_STRIP` |

The strip version covers all 12 triangles with 14 indices. It also uses raw WebGL buffer calls instead of the course's helper classes.

Triangles facing away from the camera are drawn in black, which makes winding-order mistakes easy to spot.

Open `cubes.html` to see all three, or `cubeTest.html` to view one at a time. The course supplied the code in `Common/`.
