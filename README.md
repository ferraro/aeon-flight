# AEON

Fly through 13.8 billion years in 30 seconds. Choose a spacecraft or a jetpack pilot and travel from the early universe through a molten Earth, the age of dinosaurs, ancient Rome, a New York cityscape and an imagined future. The black hole at the end leads back to the beginning.

## Play offline

Download [index.html](https://raw.githubusercontent.com/ferraro/aeon-flight/main/index.html), save it as an HTML file and open it in a browser with WebGL 2 enabled. No server, installation or internet connection is required. If the scene fails to load, check browser graphics acceleration and reload.

Choose **Raumschiff** (spacecraft) or **Jetpack**, then **Flug mit Ton starten** (start with sound) or **Ohne Ton** (silent). Move the pointer or tap to reveal playback controls. **Menü** returns to the vehicle selection. Switching tabs pauses the flight.

The timeline is an artistic montage. The 3D geometry, sky shaders and Web Audio soundtrack run locally. The HTML embeds Three.js r169 with its MIT notice. The main scene code follows the library in a separate module script.
