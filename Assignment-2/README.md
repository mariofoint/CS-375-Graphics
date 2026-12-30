# Assignment 2: Matrix Stack Animation

Three animated objects drawn in one WebGL 2 scene. Each has its own transformation, isolated with `push()` and `pop()` on a matrix stack.

<img src="../docs/assignment-2.png" alt="Animated axes, sphere and tetrahedron" width="420">

| Object | Animation |
|---|---|
| Axes | Rotate around a diagonal axis |
| Sphere | Slides back and forth along a diagonal |
| Tetrahedron | Rotates while growing, then starts again |

Open `shapes.html` in a browser that supports WebGL 2. My work is in `shapes.js`. The course supplied the code in `Common/`.
