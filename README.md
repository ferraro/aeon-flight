# AEON

Fly through 13.8 billion years in 30 seconds. Choose a spacecraft or a jetpack pilot and travel from the early universe through a molten Earth, the age of dinosaurs, ancient Rome, a New York cityscape and an imagined future. The black hole at the end leads back to the beginning.

## Play offline

Download [index.html](https://raw.githubusercontent.com/ferraro/aeon-flight/main/index.html), save it as an HTML file and open it in a browser with WebGL 2 enabled. No server, installation or internet connection is required. If the scene fails to load, check browser graphics acceleration and reload.

Choose **Raumschiff** (spacecraft) or **Jetpack**, then **Flug mit Ton starten** (start with sound) or **Ohne Ton** (silent). Move the pointer or tap to reveal playback controls. **Menü** returns to the vehicle selection. Switching tabs pauses the flight.

The timeline is an artistic montage. The 3D geometry, sky shaders and Web Audio soundtrack run locally. The HTML embeds Three.js r169 with its MIT notice. The main scene code follows the library in a separate module script.

## VEKTOR / 01 — Alpine free flight

Save [jet.html](https://raw.githubusercontent.com/ferraro/aeon-flight/main/jet.html) locally and open it in a desktop browser with WebGL 2. This self-contained flight simulator starts in midair over a fictional 16 km × 16 km valley. Click **Flug starten** to fly. Click **Ton an** for the synthesized engine.

- Up and down pitch the nose up and down. Left and right bank into a turn.
- W and S increase and decrease thrust.
- Space pauses and resumes. H toggles instruments. R restarts after impact or leaving the valley.

The simplified flight model uses speed, pitch, bank and thrust. Terrain contact and approximate building and bridge collisions end the flight. Trees are scenery.

Three.js PBR, filtered shadow maps, screen-space ambient occlusion and reflections, single-scattering haze and filmic tone mapping run in WebGL. A height-field ray pass computes terrain sunlight visibility and a single diffuse bounce at startup. Reflections outside the visible frame use an approximate environment. The renderer uses a half-float HDR target where supported and an 8-bit fallback elsewhere. The scene uses procedural geometry and textures.
