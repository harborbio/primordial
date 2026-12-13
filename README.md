# Primordial Lab

[Study 02 — Tremor](https://harborbio.github.io/primordial/?study=tremor)

Start with **Aftershock**. Vibration controls the fast shiver of the grains. Slip sends short, staggered jolts through neighboring bands, followed by a decaying oscillation. Lower Slip to isolate the vibration, or try Fracture for stronger shifts. Both controls at zero recover the smooth motion of Study 01 with the same field settings. Each study keeps its own presets.

[Study 01 — Emergence](https://harborbio.github.io/primordial/)

An interactive study of scale and texture. When does a collection of points become a landscape?

## Controls

Pause the loop and sweep **Cohesion** from loose to tight. The same grains gather into folds. Change **Field scale** to alter the spacing between folds, then drag to orbit and scroll or use the zoom buttons to inspect a ridge. Click the zoom percentage to recenter. Dragging the timeline pauses the loop.

Save a named preset with the bookmark button. It keeps the seed, field, camera and loop position in this browser. Reset restores the selected preset. Use **H** to hide or show the interface and **Escape** to bring it back. Export PNG captures only the field at the current aspect ratio, 3840 pixels on the long edge.

## Running it

Open index.html directly in a WebGL 2 browser, or serve the repository root with a static server. No dependencies or build step. GitHub Pages serves the root of main.

The vertex shader hashes a seed and particle index into a stable position on a folded surface or in its surrounding cloud. Periodic displacement creates a one-minute loop. The result is generative artwork. It does not represent measured data or a physical simulation.
