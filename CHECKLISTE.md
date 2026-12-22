# VEKTOR · Checkliste für die Grafik

Die Kästchen beziehen sich auf die Umsetzung in `jet.html`. Prüfe die sichtbare Wirkung im Flug anhand der jeweiligen Beschreibung.

## 2. Beleuchtung und Reflexionen

- [ ] **Path Tracing** – Lichtwege mit mehreren diffusen Reflexionen verbinden benachbarte Hänge.
- [ ] **Raytracing** – Schattenstrahlen prüfen, ob Gelände die Sonne verdeckt.
- [ ] **Global Illumination** – Indirektes Licht hellt verschattete Hänge auf.
- [ ] **Image Based Lighting** – Ein HDR-Umgebungsbild beleuchtet den Jet.
- [ ] **Contact Shadows** – Kleine Schlagschatten zeichnen sich nahe an Objekten ab.
- [ ] **Cascaded Shadow Maps** – Mehrere Schattenkarten decken den Nah- und Fernbereich ab.
- [ ] **Subsurface Scattering** – Sonnenlicht scheint durch die Vegetation.
- [ ] **Reflection Probes** – Die Umgebung spiegelt sich auf Lack und Cockpithaube.

[Technische Dokumentation zu Lumen und Global Illumination](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine)

## 3. Atmosphäre und Wetter

- [ ] **Rayleigh Scattering** – Luftmoleküle streuen blaues Licht stärker als rotes.
- [ ] **Mie Scattering** – Dunst streut Sonnenlicht besonders stark in Blickrichtung zur Sonne.
- [ ] **Volumetric Clouds** – Die Kamera kann durch dreidimensionale Wolken fliegen.
- [ ] **Volumetric Fog** – Die Nebeldichte ändert sich mit Ort und Höhe.
- [ ] **God Rays** – Zwischen Wolken oder Bergen erscheinen Lichtstrahlen.
- [ ] **Cloud Shadows** – Wolkenschatten wandern über die Landschaft.
- [ ] **Aerial Perspective** – Ferne Berge verlieren Kontrast und nehmen die Farbe der Atmosphäre an.
- [ ] **Heat Haze** – Die Luft hinter den Triebwerken flimmert.
- [ ] **Dynamic Weather** – Regen, Schnee und Gewitter wechseln mit klarerem Wetter.

[Unreal Engine – Sky Atmosphere](https://dev.epicgames.com/documentation/en-us/unreal-engine/sky-atmosphere-component-in-unreal-engine)

## 4. Realistische Landschaften

- [ ] **Hydraulic Erosion** – Fließendes Wasser trägt Material ab und lagert es entlang der Abflusswege ab.
- [ ] **Thermal Erosion** – Lose Erde und Geröll rutschen an steilen Hängen ab.
- [ ] **Terrain Splatting** – Gras, Fels, Kies und Schnee gehen ineinander über.
- [ ] **Procedural Vegetation** – Höhe, Hangneigung und Feuchtigkeit beeinflussen den Bewuchs.
- [ ] **GPU Instancing** – Viele Bäume teilen sich Geometrie und Zeichenaufruf.
- [ ] **Wind Simulation** – Baumkronen bewegen sich im Wind.
- [ ] **Virtual Texturing** – Die Kamera bestimmt, welche hochauflösenden Texturkacheln im Speicher liegen.
- [ ] **Level of Detail** – Nahe Bäume haben mehr Geometriedetails als entfernte.

## 5. Kamera und filmische Nachbearbeitung

- [ ] **Motion Blur** – Schnelle Bewegungen verwischen die Landschaft.
- [ ] **Depth of Field** – Objekte außerhalb der Fokusebene erscheinen unschärfer.
- [ ] **Bloom** – Helle Bereiche strahlen in benachbarte Bildpunkte aus.
- [ ] **Lens Flare** – Bei sichtbarer Sonne entstehen Reflexe entlang der optischen Achse.
- [ ] **Auto Exposure** – Die Belichtung passt sich allmählich an Helligkeitswechsel an.
- [ ] **ACES Tone Mapping** – Eine filmische Kurve komprimiert helle und dunkle Bildbereiche.
- [ ] **Color Grading** – Schatten und Lichter erhalten eine gezielte Farbabstimmung.
- [ ] **Chromatic Aberration** – Farbkanäle verschieben sich am Bildrand leicht gegeneinander.
- [ ] **Film Grain** – Feines, zeitlich wechselndes Korn überlagert das Bild.
- [ ] **Camera Inertia** – Die Verfolgerkamera folgt Kurven und Nickbewegungen verzögert.
- [ ] **Temporal Anti-Aliasing** – Mehrere zeitlich versetzte Abtastungen reduzieren Kantenflimmern.
