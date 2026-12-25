---
tags: [rally, grafik, shader, threejs]
erstellt: 2026-12-11
version: v14.33
---
# Grafik (Shader und Bildnachbearbeitung)

Was das Spiel an Grafik-Effekten hat, was mit v14.23 bis v14.33 dazugekommen ist, wo man es einstellt und was es kostet.
Stand: bis v14.27 seit dem 24.12.2026 auf `main`, v14.28 und v14.29 seit dem 25.12.2026. v14.30 bis v14.32 ebenfalls seit dem 25.12.2026. v14.33 liegt auf dem Arbeitszweig.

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
| **Himmelsblau** (bis v14.29, siehe „Neu in v14.30“) | der Himmel wird nach oben hin mit einem Blauton multipliziert, der Horizont bleibt unverändert (passt weiter zum Nebel); wird einmal pro Etappe mit dem Himmel gebacken, auch ins Spiegelbild für Lack und Wasser | keine |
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

## Neu in v14.25
| Was | Wie | Grafikstufe |
|---|---|---|
| **Ein Lack-Look für alle Autos** | Farben gedeckter, Weiß brennt nicht mehr aus, Flanken und Schweller dunkler als Haube und Dach, Lack ungleichmäßig glatt, Waldrand als Saum in der Spiegelung, unten immer etwas Straßenstaub | alle, Spiegelung nur „Schön“ und „Ultra“ |
| **Scheiben** | dunkle Flächen bleiben glatt und spiegeln klarer als der Lack; allein aus der Texturfarbe, ohne Sonderwerte je Auto | „Schön“ und „Ultra“ |
| **Felgen** | werden mit dreckig, sauber leicht metallisch | alle |
| **Winterboden Monte-Carlo** | geschlossenere Schneedecke, bereiftes statt gelbes Gras | alle |
| **Dämmerung im Schnee** | rosa Licht und blaue Schatten statt Orange (Sisteron, Umeå) | alle |
| **Umgebungsverdeckung berichtigt** | wirkte nur auf Grün und färbte lila; jetzt neutral und etwas kräftiger | „Schön“ und „Ultra“ |

### Durchsichtige Scheiben: gebaut und verworfen
Glas mit Innenraum, Helmen und je Auto vermessenen B-Säulen sah nicht gut aus: Fenster und Lack liegen in derselben 512er-Textur, die Ränder wurden stufig oder wellig, schwarze Verkleidung wurde zu Glas.
Sauber ginge es nur mit eigenen Scheiben im Modell. Robert hat sich stattdessen für einen allgemeinen Look entschieden.

### Ansagen geprüft
15 Etappen gegen v14.22 verglichen: Jede Eisplatte in Monte-Carlo hat genau eine Ansage, in allen anderen Ländern sind die Ansagen unverändert. Pfützen wurden nie angesagt.
Die nassen Stellen in Mitteleuropa SS1 und SS3 kosten Grip und haben ebenfalls keine Ansage (war schon immer so).

### Lehre
Der Farbsaum holte Rot und Blau neu aus dem Rohbild und überschrieb damit alles davor (Verdeckung, Glättung, Schärfe). Effekte, die mehrere Abtastungen mischen, nur als Differenz aufaddieren.

Bilder: `docs/grafik-v14.25/`

## Neu in v14.24
| Was | Wie | Grafikstufe |
|---|---|---|
| **Schmutz am Auto** | Lack und Reifen werden während der Etappe dreckig, auch die Lauffläche; die Farbe richtet sich nach dem Untergrund. Neustart setzt zurück | alle |
| **Reifenspuren in 3D** | alle vier Räder drücken eine Rinne mit aufgeworfenem Rand in losen Boden (Höhenfunktion im Shader, Parallaxe, Selbstschatten) | alle, Parallaxe und Schatten nur „Schön“ und „Ultra“ |
| **Spurfarbe** | Schatten in der Rinne haben die Farbe des Bodens (Schnee hellblau, Erde braun) und werden nie schwarz | alle |
| **Profilabdruck** | nur schwach und stellenweise verwischt, je Untergrund verschieden: feuchte Erde am deutlichsten, heller Schotter fast nichts | alle |
| **Asphalt** | rollende Reifen hinterlassen nichts, auch keine eingebackenen Fahrspuren mehr. Nur Driften, durchdrehende oder blockierte Räder schreiben schwarzen Gummi | alle |
| **Boden am Straßenrand** | Bankett und Gelände rechnen denselben Boden aus Weltkoordinaten (keine Naht), Schneedecke aus Rauschen mit nassen Rändern | alle |
| **Eis und Pfützen** | neues Aussehen, dazu Spiegelung der Umgebung im Bildraum (SSR) | SSR nur „Schön“ und „Ultra“, sonst Himmelsspiegelung |
| **Pfützen** | nur noch auf den Etappen mit Nebel und bedecktem Himmel in Mitteleuropa, mit unregelmäßigem Rand; Trockene haben keine mehr | alle |
| **Umgebungsverdeckung (AO)** | dunkle Übergänge, wo Dinge aufeinandertreffen | „Schön“ und „Ultra“ |

### Bäume je Land
| Land | Bäume | Geändert |
|---|---|---|
| Monte-Carlo | verschneite Fichte, Kiefer, kahler Laubbaum | kahle Laubbäume neu, weniger Kiefern |
| Schweden | verschneite Fichte, Kiefer, kahle Birke | vorher nur Fichten |
| Kenia | Schirmakazie | passte |
| Griechenland | Olive, Zypresse, Pinie | Zypresse und Pinie waren fast schwarz, jetzt grün |
| Mitteleuropa | Fichte, Laubbaum und Birke im Herbst | Fichte aufgehellt |
| Finnland | Fichte, Kiefer, Birke | Kiefern neu, Fichte aufgehellt |

### Stellschrauben v14.24
| Wert | Wo | Wirkung |
|---|---|---|
| `uLug` | `SKID.reset` | Stärke des Profilabdrucks (Schnee 0,07 · Kenia 0,11 · Griechenland 0,06 · Erde 0,14) |
| `uDepth` | `SKID.reset` | Tiefe der Rinne in m (Schnee 0,11, sonst 0,075) |
| `uTint`, `uShade` | `SKID.reset` | Farbe der Rinne und ihres Schattens |
| `sstep(0.45, 1.1, slide)` | `effects` | ab wann Reifen auf Asphalt Gummi lassen |
| `trees: {…}` | Rallye-Themen | Baumarten und Anteile |

### Leistung v14.24 (Software-Grafik, „Schön“, nur als Vergleich)
| Etappe | v14.22 | v14.24 | Unterschied |
|---|---|---|---|
| Finnland SS1 | 490 ms | 638 ms | +30 % |
| Schweden SS1 | 521 ms | 662 ms | +27 % |
| Monte-Carlo SS2 | 482 ms | 580 ms | +20 % |

Je ein Lauf. Das ist spürbar mehr als bei v14.23. Auf einem echten Handy nicht gemessen; ruckelt es dort, zuerst AO und SSR abschalten oder „Schnell“ wählen.

Bilder: `docs/grafik-v14.24/`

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
| `PLUME`, `PCOL` | vor `effects` | Menge, Deckkraft und Größe der Wolken je Untergrund, dazu ihre Farbe |
| `NIGHT_DUST` | vor `PLUME` | Helligkeit von Staub, Schnee und Rauch bei Nacht (0,72), alle Grafikstufen |
| `BODY_DIRT` | Autolack | Verlauf des Schmutzes; 1,15 m = wie weit er vom Heck nach vorn reicht |
| `LIGHTS` → `sky` | Abschnitt „Himmel“ | Himmelsverlauf je Lichtstimmung: Zenit, Mitte, Horizont (zugleich Nebelfarbe), Schein um die Sonne |
| `HAZE_GROUND` | vor `ENV_GROUND` | Farbe des fernen Landes je Boden |
| `woods` | `THEMES` | Höhe der bewaldeten Hügel am Horizont |
| `DUSK_SNOW` | nach `LIGHTS` | derselbe Verlauf für den Sonnenuntergang im Schnee |
| `amb` | `THEMES` | mehr Streulicht im Wald (Mitteleuropa 1,45, Finnland 1,25) |
| `top`, `rug`, `wl` | Abschnitt „Berge am Horizont“ | Gipfelhöhe, Schroffheit und Breite der Berge je Land |
| `patchLeaf(sh, trans, rim)` | `World` | Stärke von Durchleuchten (`trans`) und Kronenrand (`rim`); Bäume 1,6 / 0,7, Gras 1,2 / 0 |
| `clearcoat`, `clearcoatRoughness` | `loadCar` → `mk` | Glanz des Lacks (0,1; größer = weichere, mattere Spiegelung). Die Glanzlichter sind im Shader auf 1,2 (Sonne) und 1,5 (Spiegelbild) begrenzt, sonst überstrahlt die Haube |
| `uAA` | `GradeShader` | Kantenglättung 0 = aus, 1 = an |
| `WIND` | vor `World`, Takt in `render()` | Tempo des Winds; Ausschlag im `card`-Shader (0,05) |
| Glitzern | `groundMat(..., spark)` | Dichte (`sh1 > 0.975`), Reichweite (5–16 m), Helligkeit (1,6) |

Test-Hilfe: `window.__light('dusk')` schaltet auf der geladenen Etappe die Lichtstimmung um.

## Neu in v14.26: Bäume und Handy-Fehler
| Was | Wie |
|---|---|
| **Schnee auf Fichten und Kiefern** | weiche Polster auf den Ästen mit bläulichem Schatten, grüne Spitzen und Nadeln schauen heraus (`TEX.foliage`, `spruceS`/`pineS`) |
| **Helle Striche in den Kronen weg** | das waren echte Risse, durch die der Himmel schien. `jag()` verschiebt Ecken an derselben Stelle jetzt gemeinsam |
| **Kronen weniger kugelig** | stärkere Beulen und abstehende Blattbüschel (`tufts()`), nur bei nahen Bäumen |
| **Schwarzer Hintergrund auf dem Handy** | in Menü und Autowahl blieb das 3D-Bild bei Handy-Auflösung schwarz (auch schon in v14.23). `fitDepth()` bringt die Tiefentextur vor dem ersten Zeichnen auf die richtige Größe |

Vorher (oben) und nachher (unten): `grafik-v14.27/Baeume-vorher-nachher.jpg`

## Neu in v14.27: Röhrenfernseher und Berge
Einstellungen → Grafik → **Röhrenfernseher**: Aus (Standard), PS2, PS1. Bilder: `grafik-v14.27/PS1-Modus.jpg`

| | PS2 | PS1 |
|---|---|---|
| Bildzeilen | rund 450 | rund 240 |
| Farben | voll | 15 Bit mit Punktraster |
| Ecken | glatt | rasten auf ganze Bildpunkte ein und zittern |
| Texturen | normal | grob und ungefiltert |
| Leuchten, Spiegelung im Bild, Kantenglättung | an | aus |
| Schrift und Knöpfe | normal | Pixelschrift, eckig |
| Umschalten | sofort | sofort, auch mitten im Rennen (seit v14.29) |

- Beide haben Wölbung, Bildzeilen, Farbmaske, laufende Farben und dunkle runde Ecken, auch über Menü und Anzeigen.
- Code: Objekt `CRT`, gemeinsamer Wert `PXU` (Uniform `uPX` in allen eingebauten Materialien, `PXU.x = 0` heißt aus), CSS `body.ps1`. Material mit `NOSNAP` rastet nicht ein (Drehscheibe, sonst Flimmern).
- Schrift: Jersey 10 (SIL Open Font License), liegt mit Lizenz in `fonts/`.
- **Berge am Horizont** neu: Rippen und Rinnen, Licht- und Schattenseite, Schneegrenze nach Höhe, blasse zweite Kette dahinter, Fuß geht in den Dunst über. Vorher wechselte die Farbe je Spalte hart, das gab die senkrechten Schlieren. Bild: `grafik-v14.27/Berge.jpg`

Kosten v14.26 gegen v14.25 (Software-Grafik, „Schön“, je ein Lauf): Finnland 650 → 694 ms, Schweden 633 → 705 ms, Monte-Carlo 559 → 604 ms, also rund 7 bis 11 % mehr. v14.27 ist nicht extra gemessen.

## Neu in v14.28: Kontaktschatten
Das Auto schien zu schweben: Der alte Schatten war ein blasses Oval, ausgerechnet an den Reifen am schwächsten.
- Neu: Schatten in Form des Wagenbodens, dazu eine fast schwarze Aufstandsfläche an jedem Rad (`blob` in `buildCar`, einmal je Auto berechnet, weiter nur ein Zeichenaufruf).
- Im Sprung bleibt er am Boden, trennt sich vom Auto und verblasst bis 1,1 m Höhe.
- Auch in der Autowahl auf der Drehscheibe.
- Die Reifen sinken 1 cm ein, damit die eckige Reifenkante nicht über dem Boden steht.
- Bild (links vorher, rechts nachher): `grafik-v14.28/Kontaktschatten-vorher-nachher.jpg`

## Neu in v14.29: Look im Rennen wechseln, ruhigeres Dach
**Look wechseln:** Pause → Einstellungen → Grafik → Röhrenfernseher → Fertig → Weiter. Nichts lädt neu, Position, Zeit und Tempo laufen weiter.
- Die PS1-Teile stecken jetzt immer in den Shadern und hängen an `PXU`. Leuchten und Spiegelungen schaltet `CRT.draw` nur für das jeweilige Bild ab.
- Die Grafikstufe (Schnell, Schön, Ultra) lädt weiterhin neu.
- Bild (Aus, PS1, PS2, wieder Aus): `grafik-v14.29/Look-im-Rennen-wechseln.jpg`

**Dach:** Lack und Dachspiegelung wurden im Takt einzelner Baumschatten hell und dunkel.
- Das Sonnenlicht am Auto ist jetzt ein Mittel über 20 m und reagiert träger. Die gespiegelten Baumkronen ziehen langsamer mit.
- Gemessen über 62 Bilder bei Startwert 28 m/s: Helligkeitsspanne in Finnland SS2 28 → 9, in Mitteleuropa SS4 43 → 11 bis 14 (von 255). Der langsamere Kronenzug trägt nur wenig bei.
- Bleibt: Die vordere Dachkante mit dem Aufkleber flimmert in „Schnell“ und „Schön“ leicht, das ist Kantenflimmern und keine Spiegelung.

**Tempo:** gegen v14.28 kein klarer Unterschied. „Schön“ lag im ersten Durchgang 5 bis 14 % langsamer, im zweiten zwischen 22 % schneller und 4 % langsamer; die Messung streut also zu stark für eine genaue Zahl. „Schnell“ (ein Durchgang): −3 bis +8 %.

## Neu in v14.33: Staub und Auspufffeuer bei Nacht
- **Staub, Schnee und Rauch** leuchteten nachts auf „Schön“ und „Ultra“ fast weiß, weil sie eine feste Helligkeit hatten. Jetzt bekommen sie das Mond- und Himmelslicht der Etappe (`sun`, `hemi`), also dieselbe Dunkelheit wie der Boden. Gilt für alle Grafikstufen.
- **Auspufffeuer** war nachts ein weißer Ball, jetzt ein schwaches Glimmen. **Blitzlicht der Fotografen** ist nachts kleiner und schwächer.
- Der Tag ist unverändert.

Geprüft: alle 6 Nachtetappen, geradeaus und im Drift, auf „Schön“ und „Schnell“; „Ultra“ auf einer Nachtetappe; drei Tagetappen.

![Links v14.32, rechts v14.33](grafik-v14.33/nacht-staub.jpg)

## Neu in v14.32: Schmutz am Heck, Staub und Schnee
| Was | Ursache / vorher | Jetzt |
|---|---|---|
| **Harte Schmutzkante** an der Heckklappe | Schmutz hing an der Richtung der Fläche: senkrecht dreckig, waagerecht sauber | Schmutz nimmt mit dem Abstand vom Wagenende ab (`uRearZ`) und läuft über Klappe, Spoiler und Seiten weich aus |
| **Leuchten stechen heraus** | sie leuchteten unter dem Dreck unverändert weiter | Rücklichter und Scheinwerfer werden mit dem Schmutz matter, Bremsen bleibt erkennbar |
| **Staub, Schnee, Reifenrauch** | wenige runde Bälle | unregelmäßige Wolken an allen vier Rädern, Sonnenseite warm, Schattenseite kühl, laufen am Boden weich aus und zerfasern |
| **Kleinteile** | kleine Punkte | drehende Steine, Erdklumpen, Schneebrocken; Laub auf Herbstasphalt; Glitzern im Schnee; Gischt auf nassem Asphalt |
| **Senkrechte Kante am Horizont** (Griechenland SS1, auch schon in v14.31) | Geländekacheln wurden im Dunst sichtbar abgeschnitten | fernes Gelände sinkt im Dunst unter den Horizont |

Geprüft: Heck aller 17 Autos, alle 30 Etappen aus Fahrersicht, Menü, Cockpit und Nacht in allen drei Grafikstufen, PS1/PS2-Wechsel im Rennen auf PC und in Handy-Ansicht. Danach kam noch die Staubfarbe auf „Schnell“ dazu, damit wurden 8 Etappen auf „Schnell“ und eine auf „Schön“ nachgeprüft. Bildzeit auf „Schön“ gegenüber v14.31 im Vergleichslauf (Software-Grafik): Finnland +1 %, Schweden −3 %, Monte-Carlo +4 %. Gemessen wurde kurz nach dem Losfahren, ein langer Drift in voller Wolke kann mehr kosten. Nicht auf einem echten Handy geprüft.

![Links v14.31, rechts v14.32](grafik-v14.32/schmutz-und-aufwirbelung.jpg)
![Heck aller Autos, verschmutzt](grafik-v14.32/alle-autos-heck.jpg)

## Neu in v14.31: unschöne Übergänge
| Was störte | Ursache | Lösung |
|---|---|---|
| **Weißes Band** zwischen Hügelkuppe und Bergen, Berge schweben | der Dunst hatte genau die helle Farbe des Himmelshorizonts, fernes Land verschwand darin | Dunst trägt einen Teil der Bodenfarbe (`HAZE_GROUND`), der Himmel geht unter dem Horizont weich hinein (`uF`), Vorberge beginnen in der Bodenfarbe |
| **Leerer Himmel** hinter Kuppen in Schweden, Mitteleuropa, Finnland | dort gab es keine Ferne | niedrige, bewaldete Hügel am Horizont (`woods`), nicht auf den Nebeletappen |
| **Dünne helle Linien** im Gelände | Ritzen zwischen grob und fein gerasterten Geländekacheln | Schürze am Rand jeder Kachel, Normalen am Rand gemittelt |
| **Weiße Glanzstreifen** an der Böschung bei tiefer Sonne | der Randstreifen glänzte wie die Fahrbahn | Glanz endet dort, wo der Boden beginnt (`offK`) |
| **Lachsfarbener Hang** auf „Schnell“ | Nebel lief dort nicht durch die Tonwertkurve, Himmel und Berge schon | Nebelfarbe wird vorab umgerechnet (`aces`) |
| **Rostrote Farne im Schnee** (Monte-Carlo) | Herbstfarn im Winterthema | entfernt |

Geprüft: Kuppenblicke in 13 Etappen, dazu alle 30 Etappen aus Fahrersicht (danach kamen noch die Böschung und der Alpendunst dazu, damit wurden 9 Etappen nachgeprüft), alle drei Grafikstufen, PS1/PS2-Wechsel auf PC und Handy-Ansicht, Tempo gleich wie v14.30. Nicht auf einem echten Handy.

![Übergänge vorher und nachher](grafik-v14.31/uebergaenge.jpg)
![„Schnell“ in der Dämmerung, links vorher](grafik-v14.31/schnell-daemmerung.jpg)

## Neu in v14.30: eine Farbwelt, neuer Himmel, neue Berge
Linie: warmes Licht, kühle farbige Schatten, gedeckte Töne, keine Etappe nur in einer Farbe.

**Himmel und Licht**
- Der Himmel ist jetzt ein Farbverlauf je Lichtstimmung (`SkyMat`) statt des three.js-Himmelsmodells. Der Nebel nimmt immer die Horizontfarbe, dadurch gibt es keine Kante zwischen Landschaft und Himmel.
- Alle 13 Lichtstimmungen neu abgestimmt, Nächte dunkelblau statt schwarz.
- Farblook je Rallye mit weicherem Kontrast und getönten Schatten.

**Farben:** Kenias Straße nicht mehr blutrot, Asphalt und Waldboden in Mitteleuropa heller, Tannen heller, Laub und Farn in Finnland ohne Neongrün, Jacken der Zuschauer gedeckt.
- Bild: `grafik-v14.30/Farben-Licht-Himmel-vorher-nachher.jpg`

**Berge:** echtes Höhenrelief mit Graten, Tälern und Vorbergen statt einer gezackten Kammlinie. Alpen schroff mit Fels und Schnee (Schneegrenze je Bildpunkt), Griechenland mittelhoch und ohne Schnee, Kenia flach und rund.
- Bild: `grafik-v14.30/Berge.jpg`

**Reifenspuren direkt am Rad:** Spuren und Staub wurden gesetzt, bevor das Auto auf seine neue Stelle rückte, sie hingen also ein Bild zurück. Reihenfolge in `loop` getauscht.
- Gemessen (Finnland SS2): 18 cm bei 8 m/s und 47 cm bei 28 m/s → 7 cm bei beiden Tempi, auch in Schweden SS1.

**Dreck am Auto:** runde Spritzer mit geglättetem Rand in zwei Größen und ein feinerer Film statt grober Kästchen (`cS`, `cF`).
- Bild: `grafik-v14.30/Dreck-am-Heck-vorher-nachher.jpg`

**Kontaktschatten:** folgt der Wölbung der Straße. Vorher tauchte er in der Mitte unter die Fahrbahn, das gab einen hellen Keil unter dem Heck.

**Tempo** gegen v14.29 (Software-Grafik, „Schön“, je ein Lauf, beide gleichzeitig): Finnland 852 → 771 ms, Schweden 734 → 739 ms, Monte-Carlo 672 → 711 ms. Kein klarer Unterschied.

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

- **Immer auch im Handyformat mit hoher Pixeldichte testen.** Der schwarze Hintergrund fiel am PC-Format nie auf.

## Geprüft und nicht geprüft
- Geprüft: im Browser (Chromium mit Software-Grafik) alle drei Grafikstufen, Menü, Showroom, Cockpit, Nacht und Etappen aus allen sechs Rallyes, ohne Shader- oder Skriptfehler. Vorher-Nachher-Bilder verglichen.
- v14.27: alle drei Stufen mit je acht Szenen ohne Fehler, PS1 auf „Schön“ und im Handyformat auf „Schnell“, PS2 im Handyformat, Umschalten in den Einstellungen samt Neuladen.
- v14.29: alle drei Stufen mit je acht Szenen, dazu Look-Wechsel mitten im Rennen (Aus → PS1 → PS2 → PS1 → Aus) auf allen Stufen und im Handyformat auf „Schön“, ohne Fehler.
- v14.30: alle 30 Etappen auf „Schön“ einzeln angesehen, alle drei Stufen mit je acht Szenen, Look-Wechsel im Rennen am PC- und Handyformat, ohne Fehler.
- **Nicht geprüft: echtes Handy.** Bildrate und Aussehen auf dem Gerät muss Robert selbst ansehen.

## Ideen / offen
- [ ] Auf dem Handy prüfen: Bildrate auf „Schön“, Lack, Kanten, neues Icon
- [ ] Nasse Straße mit Spiegelung für Mitteleuropa
- [ ] Hitzeflimmern über der Piste (Griechenland „Mittagshitze“, Kenia)
- [ ] Zuschauer ansehnlicher machen
- [ ] Nasse Stellen vom Beifahrer ansagen lassen
- [ ] Echte Autoscheiben mit eigenem Material
- [ ] Bäume im Wind (bisher nur Gras und Farn)
- [ ] Weiche Staubwolken ohne harte Kante am Boden
- [ ] Tiefenunschärfe für den Fotomodus
