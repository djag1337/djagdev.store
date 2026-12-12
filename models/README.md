# Hero scene models

The homepage hero (Three.js scene in `index.html`) floats wireframe versions
of actual Hearthwick pack models. It looks for these files in this folder:

- `well.glb`
- `cart.glb`
- `market-stall.glb`
- `lantern.glb`

Drop any of them in here (export GLB from Blockbench, same models as the
itch packs) and the site picks them up automatically — a random few are
placed on each load, materials are replaced with the gold wireframe
on the fly, so textures don't matter. Keep each file small (under ~2 MB
is plenty for wireframe).

If none of these files exist, the scene falls back to wireframe
prop-shaped primitives (lantern, well, cart) so the hero never looks
broken.

To use different models, edit the `MODEL_CANDIDATES` list in `index.html`
to match the filenames you put here.
