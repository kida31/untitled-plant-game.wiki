# Water

> Der Shader-Code hierzu liegt in der water.gdshader Datei.

Simuliert 2D-Wasser mit Verzerrung und Lichteffekten. Ideal für Wasseroberflächen in 2D-Spielen.

## Einstellbare Parameter

* Texturen `noise1` und `noise2`: Zwei Noise-Texturen für die Wellenverzerrung. Werden gescrollt, um Bewegung zu erzeugen.
* Scrollgeschwindigkeit `scroll1` und `scroll2`: Steuern die Scrollgeschwindigkeit der Noise-Texturen. Höhere Werte = schnellere Wellen.
* Verzerrung `distortion_strength`: Stärke der Verzerrung (Range: -1 bis 1). Positive Werte = Wellenberge, negative Werte = Wellentäler.
* Farben
  * `tone_color`: Färbt den verzerrten Bildschirminhalt (z. B. für Wassertönung).
  * `top_color`: Farbe des Lichteffekts (z. B. Sonnenreflexionen).
* Lichteffekt `light_start` und `light_end`: Definiert den Bereich des Lichteffekts basierend auf der Noise-Intensität. Je nach Start und Ende des Effekts

## Anwendung

1. Shader auf ein Sprite oder TextureRect anwenden.
1. Noise-Texturen zuweisen.
1. Parameter anpassen:
  * `scroll1`/`scroll2` für Wellengeschwindigkeit.
  * `distortion_strength` für Wellenstärke.
  * `tone_color` und `top_color` für Farbgebung.
  * `light_start`/`light_end` für Lichtposition.