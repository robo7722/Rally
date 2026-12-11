---
tags: [rally, grafik, shader, threejs]
erstellt: 2026-12-11
version: v14.23
---
# Grafik (Shader und Bildnachbearbeitung)

Was das Spiel an Grafik-Effekten hat, was mit v14.23 dazugekommen ist, wo man es einstellt und was es kostet.
Stand: v14.23 liegt auf dem Branch `claude/awesome-allen-0gw24s`, noch nicht auf `main`.

## Ausgangslage (bis v14.22)
Das Spiel hatte schon viel: three.js 0.160, HDR-Bild mit ACES-Tonemapping, Himmel aus dem three.js-Himmelsmodell (einmal pro Etappe in eine Würfeltextur gebacken),
eingebackenes Licht und Schatten für die Welt, Echtzeitschatten nur fürs Auto, Lichtstrahlen durch Bäume, Leuchten (Bloom), Linsenreflexe,
Farblook je Rallye, Vignette, Tempo-Unschärfe, Geschwindigkeitslinien, Dreck auf der Linse, Filmkorn.

Was in den Bildern trotzdem störte:
- **Blasser Himmel**: meist weiß überstrahlt statt blau.
- **Bunte Ränder** an Bäumen und Zuschauern bei Tempo (grün und pink).
- **Treppenkanten** auf „Schön“ (dort gab es gar keine Kantenglättung).
- **Schwarze Bäume** im Gegenlicht, vor allem Fichten in Finnland und Mitteleuropa.
- **Matter Autolack**, das Auto wirkte wie aus Pappe.

## Neu in v14.23
| Was | Wie | Kosten im Rennen |
|---|---|---|
| **Himmelsblau** | der Himmel wird nach oben hin mit einem Blauton multipliziert, der Horizont bleibt unverändert (passt weiter zum Nebel); wird einmal pro Etappe mit dem Himmel gebacken, auch ins Spiegelbild für Lack und Wasser | keine |
| **Kantenglättung (FXAA)** | im letzten Bilddurchgang, teilt sich vier Abtastungen mit dem Nachschärfen | nur an Kanten vier Abtastungen mehr |
| **Farbsäume weg** | der Linsen-Farbsaum wird in der Tempo-Unschärfe ausgeblendet | spart dort zwei Abtastungen |
| **Laub und Gras im Gegenlicht** | Blick gegen die Sonne lässt Blätter durchleuchten, Baumkronen bekommen einen hellen Rand | ein paar Rechenschritte je Bildpunkt, keine Textur |
| **Klarlack** aufs Auto | `MeshPhysicalMaterial` mit `clearcoat`, im Baumschatten spiegelt sich weniger Himmel | nur auf den Bildpunkten des Autos |
| **Gras im Wind** | Spitzen wiegen sich im Vertex-Shader | praktisch keine |
| **Schnee glitzert** | einzelne Kristalle blitzen je nach Blickwinkel auf (Schweden, Schneeflecken in Monte-Carlo) | ein paar Rechenschritte auf Schneeboden |

Auf „Schnell“ gibt es Himmelsblau, Gegenlicht, Wind und Glitzern ebenfalls; Kantenglättung und Farbsaum gehören zur Nachbearbeitung (nur „Schön“ und „Ultra“), der Klarlack ist dort aus.

### Wolken: gebaut und wieder entfernt
Zuerst gab es auch Haufen- und Schleierwolken (eigener Shader, je Lichtstimmung und Land, einmal pro Etappe gebacken).
Robert wollte sie nach den Vergleichsbildern nicht: am 11.12.2026 wieder ausgebaut, der Rest des Pakets blieb.
Der Code steht noch im Commit `f620e9d` (`cloudMat`, `CLOUDS`, `CLOUD_LAND`), falls er je wieder gebraucht wird.

## Bilder
- `docs/grafik-v14.23/Vorher-Nachher-1.jpg`: Monte-Carlo, Finnland, Kenia
- `docs/grafik-v14.23/Vorher-Nachher-2.jpg`: Finnland bei Tempo (Farbsäume, Kanten), Mitteleuropa (Gegenlicht), Schweden
- `docs/grafik-v14.23/Lack.jpg`: Autolack vorher und nachher

## Neues App-Icon
Seit v14.23 ist **Entwurf A** das App-Icon (`icons/icon-192.png`, `icons/icon-512.png`): Quattro groß im Abendlicht in Kenia, Schriftzug „RALLY“ mit Farbstreifen.
Zur Wahl standen drei Entwürfe, sie liegen in `docs/icon-entwuerfe/` (je 512 × 512, dazu `Uebersicht.png` mit dem alten Icon und der Wirkung in Handy-Größe):
A · Kenia im Abendlicht, B · das gelbe Kurvenschild aus dem Spiel, C · Quattro im Schnee ohne Schrift.
- Das Bild für A wurde gerendert, als es die Wolken noch gab; am Himmel des Icons sind sie deshalb zu sehen.
- Die Android-App hat ihr eigenes Icon im Projekt `rallyapp`; dort muss es getrennt getauscht und die APK neu gebaut werden.

## Stellschrauben (alle in `index.html`)
| Wert | Wo | Wirkung |
|---|---|---|
| `SKY_BLUE` | Abschnitt „Himmel“ | Himmelsblau je Lichtstimmung, 0 = aus (Nebel, Schneefall, bewölkt und Nacht haben keins) |
| `_skyBlue` | vor `applyLight` | Blauton des Himmels |
| `patchLeaf(sh, trans, rim)` | `World` | Stärke von Durchleuchten (`trans`) und Kronenrand (`rim`); Bäume 1,6 / 0,7, Gras 1,2 / 0 |
| `clearcoat`, `clearcoatRoughness` | `loadCar` → `mk` | Glanz des Lacks (0,1; größer = weichere, mattere Spiegelung). Die Glanzlichter sind im Shader auf 1,2 (Sonne) und 1,5 (Spiegelbild) begrenzt, sonst überstrahlt die Haube |
| `uAA` | `GradeShader` | Kantenglättung 0 = aus, 1 = an |
| `WIND` | vor `World`, Takt in `render()` | Tempo des Winds; Ausschlag im `card`-Shader (0,05) |
| Glitzern | `groundMat(..., spark)` | Dichte (`sh1 > 0.975`), Reichweite (5–16 m), Helligkeit (1,6) |

Test-Hilfe: `window.__light('dusk')` schaltet auf der geladenen Etappe die Lichtstimmung um.

## Leistung
Gemessen im Browser mit Software-Grafik (ohne Grafikchip, 1280×720, Stufe „Schön“), jeweils dieselbe Stelle, Mittel aus zwei Läufen.
Die absoluten Zeiten sind dort riesig und sagen nichts über ein Handy; brauchbar ist nur der Vergleich alt gegen neu.

| Etappe | v14.22 | v14.23 | Unterschied |
|---|---|---|---|
| Finnland SS1 (Wald) | 405 ms | 420 ms | +4 % |
| Kenia SS1 (offen) | 401 ms | 404 ms | +1 % |
| Schweden SS1 (Schnee) | 385 ms | 409 ms | +6 % |
| Mitteleuropa SS4 (Wald, Asphalt) | 464 ms | 471 ms | +1 % |

- Im Mittel rund 3 % mehr Rechenzeit je Bild. Die Läufe streuen selbst um etwa ±3 %, der Unterschied liegt also am Rand des Messbaren.
- Ladezeit der Etappen unverändert (rund 2 s).
- Gemessen wurde, als es die Wolken noch gab. Sie waren gebacken und kosteten im Rennen nichts, die Zahlen gelten deshalb weiter; neu gemessen wurde nicht.
- Zeichenaufrufe und Dreiecke unverändert.
- **Auf dem Handy nicht gemessen.** Fällt die Bildrate dort, zuerst `uAA` auf 0 und den Klarlack aus probieren.

## Lehren
- **`fract(sin(x) * 43758.5)` als Zufallsfunktion ist unzuverlässig**, wenn `x` aus großen Weltkoordinaten kommt: Je nach Grafikchip liefert `sin()` dann Unsinn. Das Glitzern war deshalb zuerst unsichtbar. Lösung: Zufallswert ohne Sinus und Koordinaten vorher mit `mod` klein halten.
- **Der three.js-Himmel ist mit ACES-Tonemapping bei Belichtung 1 viel zu hell** (weiß statt blau). Das Himmelsblau dunkelt ihn nach oben hin ab.
- **Farbsaum nach der Unschärfe ist ein Fehler**: Rot und Blau kamen aus einer scharfen Abtastung, Grün aus dem verwischten Bild. Das gab die bunten Ränder.
- **In der Verfolgerkamera sieht man nur die untersten 20–25° des Himmels**, im Wald noch weniger. Änderungen am Himmel wirken deshalb vor allem in Kenia, Griechenland, Monte-Carlo und Schweden; im Wald bringen Gegenlicht und Kantenglättung mehr.
- Zeichenaufrufe und Dreiecke sind gegenüber v14.22 gleich geblieben (gemessen in Menü, Showroom, Cockpit und sechs Etappen).

## Geprüft und nicht geprüft
- Geprüft: im Browser (Chromium mit Software-Grafik) alle drei Grafikstufen, Menü, Showroom, Cockpit, Nacht und Etappen aus allen sechs Rallyes, ohne Shader- oder Skriptfehler. Vorher-Nachher-Bilder verglichen.
- **Nicht geprüft: echtes Handy.** Bildrate und Aussehen auf dem Gerät muss Robert selbst ansehen.

## Ideen / offen
- [ ] Auf dem Handy prüfen: Bildrate auf „Schön“, Lack, Kanten, neues Icon
- [ ] Nasse Straße mit Spiegelung für Mitteleuropa
- [ ] Hitzeflimmern über der Piste (Griechenland „Mittagshitze“, Kenia)
- [ ] Bäume im Wind (bisher nur Gras und Farn)
- [ ] Weiche Staubwolken ohne harte Kante am Boden
- [ ] Tiefenunschärfe für den Fotomodus
