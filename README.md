# Primordial Lab

Choose a study from the menu above the title. Each study has its own presets and saved views.

[Study 07 — Folds](https://harborbio.github.io/primordial/?study=folds)

Thin red membranes overlap along a crease. Try **Petal** and lower Layers to follow one edge through the stack.

[Study 06 — Traces](https://harborbio.github.io/primordial/?study=traces)

A seeded branching drawing on a blue ground. Raise Branch depth to reveal smaller forks, or turn Pulse and Sway down to zero to examine the still drawing.

[Study 05 — Cells](https://harborbio.github.io/primordial/?study=cells)

Nested rings form a translucent section. **Section** opens up larger spaces and **Lace** brings the fine walls forward.

[Study 04 — Filament](https://harborbio.github.io/primordial/?study=filament)

Follow a strand through the bundle. Start with **Crossing** and move Focus depth to separate overlapping threads, or try **Silk** for smoother curves. Sway controls how far the bundles flex.

[Study 03 — Horizon](https://harborbio.github.io/primordial/?study=horizon)

Follow the dust above the illuminated edge and zoom into the shaded cavities below it. Try **Porous** for larger cavities. Turn Relief down to zero to compare the smooth silhouette, keeping the same film grain. Drift controls the slow movement of the surface and light.

[Study 02 — Tremor](https://harborbio.github.io/primordial/?study=tremor)

Start with **Aftershock**. The folds stay anchored while individual grains wander, dart away and return on independent paths. **Energy** controls the extent of continuous motion. **Bursts** controls how far grains break away. Try **Fracture** for longer excursions or **Static** for restless grains without bursts. Set both to zero to inspect the underlying shape. Each study keeps its own presets.

[Study 01 — Emergence](https://harborbio.github.io/primordial/)

Dunefield gathers the grains into overlapping ridges around a recessed valley. Move **Landform** toward zero to dissolve that silhouette into a loose field. **Golden drift** preserves the original view. Older saved presets start with Landform at zero.

## Controls

Pause the loop and sweep **Cohesion** from loose to tight. The same grains gather into folds. Change **Field scale** to alter the spacing between folds, then drag to orbit and scroll or use the zoom buttons to inspect a ridge. Click the zoom percentage to recenter. Dragging the timeline pauses the loop.

Save a named preset with the bookmark button. It keeps the seed, field, camera and loop position in this browser. Reset restores the selected preset. Use **H** to hide or show the interface and **Escape** to bring it back. Export PNG captures only the field at the current aspect ratio, 3840 pixels on the long edge.

## Running it

Open index.html directly in a WebGL 2 browser, or serve the repository root with a static server. No dependencies or build step. GitHub Pages serves the root of main.

Horizon shades three scales of cellular ridges on a sphere. Filament draws translucent strips along seeded curves at different depths. In Emergence and Tremor, the vertex shader hashes a seed and particle index into a stable position on a folded surface or in its surrounding cloud. Periodic displacement creates a one-minute loop. The result is generative artwork. It does not represent measured data or a physical simulation.
