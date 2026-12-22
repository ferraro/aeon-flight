# AEON

Fly through 13.8 billion years in 30 seconds. Choose a spacecraft or a jetpack pilot and travel from the early universe through a molten Earth, the age of dinosaurs, ancient Rome, a New York cityscape and an imagined future. The black hole at the end leads back to the beginning.

## Play offline

Download [index.html](https://raw.githubusercontent.com/ferraro/aeon-flight/main/index.html), save it as an HTML file and open it in a browser with WebGL 2 enabled. No server, installation or internet connection is required. If the scene fails to load, check browser graphics acceleration and reload.

Choose **Raumschiff** (spacecraft) or **Jetpack**, then **Flug mit Ton starten** (start with sound) or **Ohne Ton** (silent). Move the pointer or tap to reveal playback controls. **Menü** returns to the vehicle selection. Switching tabs pauses the flight.

The timeline is an artistic montage. The 3D geometry, sky shaders and Web Audio soundtrack run locally. The HTML embeds Three.js r169 with its MIT notice. The main scene code follows the library in a separate module script.

## VEKTOR / 01 — Alpine air combat and free flight

Save [jet.html](https://raw.githubusercontent.com/ferraro/aeon-flight/main/jet.html) locally and open it in a desktop browser with WebGL 2. This self-contained flight simulator starts in midair over a fictional 16 km × 16 km valley. Click **Flug starten** to fly. The engine and score start with the flight. Toggle them independently using **Effekte** (engine, weather and gun sounds) and **Musik**.

- **Luftkampf** starts enabled. Click it to switch to **Freiflug** for a peaceful flight. Changing modes clears combat progress.
- Steer toward a red diamond. When it turns gold, hold Space for automatic lead. Three hits destroy an interceptor. Each incoming hit costs 5% hull. At zero hull, restart with R. The debris is visual only. [See the model review and explosion](docs/modelle/README.md#abfangjäger).
- Up lowers the nose. Down raises it. Left and right bank into a turn.
- W and S increase and decrease thrust. Tab toggles afterburner while flying. Switching it off restores manual throttle.
- M toggles the synthesized score. [Listen to Ridgeline](audio/Ridgeline.mp3) separately. The game synthesizes the track offline and needs no MP3 file.
- L toggles **Auto-LOD** (default) and **Volle Details**. The aircraft uses 40,000 triangles. Other models use up to 15,000 triangles each. For smoother flight, Auto-LOD simplifies distant trees and houses. Hover over the detail button for triangle counts.
- B cycles through automatic weather, clear skies, rain, snow and thunderstorms. Automatic weather changes every 22 seconds of flight.
- Tap Space for a single shot or hold it for continuous fire. The camera lifts during a burst to keep impacts visible. Soil, structures and water produce different particle effects. Buildings and bridges use approximate collision boxes and stay intact.
- P pauses and resumes. H toggles instruments. R restarts after impact or leaving the valley.

The simplified flight model uses speed, pitch, bank and thrust. Terrain contact and approximate building and bridge collisions end the flight. Trees are scenery.

See the [graphics checklist](CHECKLISTE.md) for all 36 techniques and their limitations. The renderer traces diffuse paths through the terrain at startup, with up to three bounces. It uses three shadow cascades, a local environment probe, moving volumetric clouds and temporal antialiasing during flight. HDR environment lighting requires WebGL 2 with EXT_color_buffer_float. The 8-bit fallback skips HDR environment prefiltering.

To see the cloud layer, climb above 770 m in the valley. The HUD shows clearance above terrain, so the displayed altitude at cloud entry varies. If the terrain fills the view, press R to reset.

For a rain flight, select **Regen** before takeoff or append `#regen` to the local file URL. The simulator synthesizes soft rain patter and wind noise locally. The mix follows flight speed and rain intensity. The rain fades as the jet climbs through the cloud layer.
