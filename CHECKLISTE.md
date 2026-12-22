# VEKTOR · Checkliste für die Grafik

Alle 36 Techniken sind in [jet.html](jet.html) eingebunden. Ein Häkchen bestätigt die im Code geprüfte Umsetzung, einschließlich der unten beschriebenen Näherungen. Die Beschreibungen dienen als Prüfhilfe für den Flug.

Mit **B** wechselst du zwischen Automatik, klarem Himmel, Regen, Schnee und Gewitter. Die Automatik wechselt alle 22 Flugsekunden. Mit **↓** steigst du in die Wolken, mit **↑** sinkst du. **R** setzt den Flug zurück. Mit der **Leertaste** feuerst du, mit **P** pausierst du.

## 2. Beleuchtung und Reflexionen

- [x] **Path Tracing** – Lichtwege mit mehreren diffusen Reflexionen verbinden benachbarte Hänge.
- [x] **Raytracing** – Schattenstrahlen prüfen, ob Gelände die Sonne verdeckt.
- [x] **Global Illumination** – Indirektes Licht hellt verschattete Hänge auf.
- [x] **Image Based Lighting** – Ein HDR-Umgebungsbild beleuchtet den Jet.
- [x] **Contact Shadows** – Kleine Schlagschatten zeichnen sich nahe an Objekten ab.
- [x] **Cascaded Shadow Maps** – Mehrere Schattenkarten decken den Nah- und Fernbereich ab.
- [x] **Subsurface Scattering** – Sonnenlicht scheint durch die Vegetation.
- [x] **Reflection Probes** – Die Umgebung spiegelt sich auf Lack und Cockpithaube.

[Technische Dokumentation zu Lumen und Global Illumination](https://dev.epicgames.com/documentation/en-us/unreal-engine/lumen-global-illumination-and-reflections-in-unreal-engine)

## 3. Atmosphäre und Wetter

- [x] **Rayleigh Scattering** – Luftmoleküle streuen blaues Licht stärker als rotes.
- [x] **Mie Scattering** – Dunst streut Sonnenlicht besonders stark in Blickrichtung zur Sonne.
- [x] **Volumetric Clouds** – Die Kamera kann durch dreidimensionale Wolken fliegen.
- [x] **Volumetric Fog** – Die Nebeldichte ändert sich mit Ort und Höhe.
- [x] **God Rays** – Zwischen Wolken oder Bergen erscheinen Lichtstrahlen.
- [x] **Cloud Shadows** – Wolkenschatten wandern über die Landschaft.
- [x] **Aerial Perspective** – Ferne Berge verlieren Kontrast und nehmen die Farbe der Atmosphäre an.
- [x] **Heat Haze** – Die Luft hinter den Triebwerken flimmert.
- [x] **Dynamic Weather** – Regen, Schnee und Gewitter wechseln mit klarerem Wetter.

[Unreal Engine – Sky Atmosphere](https://dev.epicgames.com/documentation/en-us/unreal-engine/sky-atmosphere-component-in-unreal-engine)

## 4. Realistische Landschaften

- [x] **Hydraulic Erosion** – Fließendes Wasser trägt Material ab und lagert es entlang der Abflusswege ab.
- [x] **Thermal Erosion** – Lose Erde und Geröll rutschen an steilen Hängen ab.
- [x] **Terrain Splatting** – Gras, Fels, Kies und Schnee gehen ineinander über.
- [x] **Procedural Vegetation** – Höhe, Hangneigung und Feuchtigkeit beeinflussen den Bewuchs.
- [x] **GPU Instancing** – Viele Bäume teilen sich Geometrie und Zeichenaufruf.
- [x] **Wind Simulation** – Baumkronen bewegen sich im Wind.
- [x] **Virtual Texturing** – Die Kamera bestimmt, welche hochauflösenden Texturkacheln im Speicher liegen.
- [x] **Level of Detail** – Nahe Bäume haben mehr Geometriedetails als entfernte.

## 5. Kamera und filmische Nachbearbeitung

- [x] **Motion Blur** – Schnelle Bewegungen verwischen die Landschaft.
- [x] **Depth of Field** – Objekte außerhalb der Fokusebene erscheinen unschärfer.
- [x] **Bloom** – Helle Bereiche strahlen in benachbarte Bildpunkte aus.
- [x] **Lens Flare** – Bei sichtbarer Sonne entstehen Reflexe entlang der optischen Achse.
- [x] **Auto Exposure** – Die Belichtung passt sich allmählich an Helligkeitswechsel an.
- [x] **ACES Tone Mapping** – Eine filmische Kurve komprimiert helle und dunkle Bildbereiche.
- [x] **Color Grading** – Schatten und Lichter erhalten eine gezielte Farbabstimmung.
- [x] **Chromatic Aberration** – Farbkanäle verschieben sich am Bildrand leicht gegeneinander.
- [x] **Film Grain** – Feines, zeitlich wechselndes Korn überlagert das Bild.
- [x] **Camera Inertia** – Die Verfolgerkamera folgt Kurven und Nickbewegungen verzögert.
- [x] **Temporal Anti-Aliasing** – Mehrere zeitlich versetzte Abtastungen reduzieren Kantenflimmern.

## Umfang und Grenzen

- **Licht** · Beim Laden berechnet der Simulator drei Pfade je Geländepunkt mit bis zu drei diffusen Treffern. Sonnenrichtung und indirektes Geländelicht bleiben im Flug konstant. Der Jet und die Umgebung verwenden im Flug Rasterisierung. Die drei Schattenkarten reichen bis 3,6 km. Die Vegetation verwendet ein dünnes, lichtdurchlässiges Materialmodell.
- **Reflexionen** · Eine lokale Cubemap erfasst Himmel und vereinfachtes Gelände. Der Simulator erneuert sie nach 1,3 km oder bei größeren Wetteränderungen. Die HDR-Umgebungsbeleuchtung setzt `EXT_color_buffer_float` voraus. Ohne diese Erweiterung bleibt die einfachere Spiegelung verfügbar.
- **Wetter** · Rayleigh- und Mie-Streuung sind analytische Näherungen. Die Wolkenschicht liegt zwischen 770 und 1.740 m über dem Nullniveau der Karte. Das HUD zeigt die Höhe über Grund. Regentropfen bewegen sich im Raum. Der Tiefenpuffer verdeckt Tropfen hinter dem Jet und dem Gelände. Fluggeschwindigkeit und Regenstärke steuern die metallischen Tropfengeräusche. Schnee bleibt ein Bildschirmeffekt. Das Gewitter erzeugt Lichtblitze.
- **Gelände** · Die virtuelle Textur besteht aus 64 × 64 prozedural erzeugten Kacheln. Bis zu 25 liegen gleichzeitig im Speicher. Im Modus Auto-LOD wechseln Baumgruppen bei 475 und 1.160 m die Detailstufe, Häuser bei 850 m. Die Entfernung bezieht sich auf die Gruppenmitte.
- **Kamera** · Die Tiefenschärfe nutzt vorgefilterte Bildstufen. Die Tonwertkurve nähert ACES an. Die zeitliche Kantenglättung nutzt acht Abtastpositionen. Die Bewegungsberechnung unterscheidet den Jet anhand seiner Materialien vom Gelände. Auch die in die Flügelspitzen eingelassenen Positionslichter tragen eine Materialkennung.

## Modellgeometrie

**Auto-LOD** ist beim Start aktiv. **L** schaltet die automatische Detailwahl ein und wieder aus. Die angegebenen Werte gelten pro vollständigem sichtbarem Modell, unabhängig von der Anzahl der Instanzen.

| Modell | Dreiecke |
|---|---:|
| Jet | 40.000 |
| [Fichte · vier Varianten](docs/fichten/README.md) | 14.380 |
| [Sechs Haustypen](docs/modelle/README.md) | 1.924 bis 11.584 |
| Brücke | 11.208 |
| Gelände | 14.976 |
| Wasser | 14.112 |
| Himmel | 14.160 |

Die Prüfung zählt Dreiecke mit endlicher, positiver Fläche. Einzelteile wie Flügel oder Fenster gehören zum jeweiligen Gesamtmodell. Hilfsgeometrien für Schatten, Spiegelungen und Bildschirmeffekte sind von der Obergrenze ausgenommen. Auto-LOD reduziert die Dreieckszahl entfernter Bäume und Häuser.

## Prüfumfang

Ein unabhängiger Code-Review hat alle 36 Techniken und ihre Einbindung in die Renderdurchläufe geprüft. Im Offline-Browsertest wurden die Lichtpfade, alle drei Schattenkarten, alle drei Baumdetailstufen, der Texturcache, die Flugrichtungen sowie Szenen mit klarem Himmel, Regen, Schnee, Gewitter und innerhalb und oberhalb der Wolkenschicht geprüft. Eine isolierte visuelle Vergleichsmessung für jeden einzelnen Effekt steht aus.
