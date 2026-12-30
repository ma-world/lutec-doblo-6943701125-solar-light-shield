# LUTEC Doblo (6943701125) geht nach 1–2 Sekunden wieder aus: Lichtblende aus dem 3D-Drucker

**🇬🇧 [English version of this guide](README.md)**

Deine Solar-Wandleuchte LUTEC Doblo (Art.-Nr. 6943701125) geht im Dunkeln an und nach ein, zwei Sekunden wieder aus? In diesem Fall hat die Leuchte ihr eigenes Solarpanel geblendet. Diese 3D-gedruckte Blende hat das behoben, ohne Eingriff in die Elektronik.

**Druckdatei:** [light-shield-v3.3mf](models/light-shield-v3.3mf) oder [light-shield-v3.stl](models/light-shield-v3.stl)

**Auch auf MakerWorld:** [LUTEC Doblo Solar Light Fix](https://makerworld.com/de/models/3974121-lutec-doblo-solar-light-fix-shield-6943701125)

| | |
|---|---|
| Leuchte | LUTEC Doblo, Art.-Nr. 6943701125, LED 12 W, IP44, Akku 3,7 V / 1500 mAh |
| Getesteter Drucker | Bambu Lab X1 Carbon (X1C), mit PLA (Passproben) und Bambu ASA (v3) |
| Material | PLA für Passproben, ASA für die Endversion |
| Stand | 27.12.2026: v3 in Bambu ASA gedruckt, passt und funktioniert perfekt. |

## 1. Problem

Die Leuchte ging im Dunkeln an und nach 1–2 Sekunden wieder aus. Mit einer provisorischen Abschirmung um das Solarpanel funktionierte sie normal.

**Ursache:** eine Lichtrückkopplung. Die Leuchte erkennt offenbar über das Solarpanel, ob es Tag oder Nacht ist. Ein separater Lichtsensor war auf der Platine nicht zu sehen.

1. Es wird dunkel, die Leuchte schaltet ein.
2. Ihr Licht gelangt auf das Panel direkt über der Leuchthaube.
3. Die Elektronik hält das für Tageslicht und schaltet aus.

**Randbedingungen:** Das Panel ist fest eingebaut. Die Blende darf es tagsüber möglichst nicht verschatten, Regen muss ablaufen, und das Teil muss auf den X1C passen. Kleben ist erlaubt.

## 2. Prototypen aus Pappe

### Hochkant stehender Kragen

![Pappkragen, der rund um das Solarpanel nach oben steht](images/01-cardboard-upright.jpg)

Etwa 4,5–5 cm hoch, vorne und an beiden Seiten, zur Wand offen.

- **Ergebnis:** Die Leuchte bleibt an, die Ursache ist damit bestätigt.
- **Nachteil:** Die hohen Wände können tagsüber Schatten auf das Panel werfen.

### Flacher Schirm

![Flacher Pappschirm rund um die Oberkante der Leuchte](images/02-cardboard-flat.jpg)

Die Pappe liegt waagerecht um die Oberkante und schirmt das Licht nach oben ab.

- **Ergebnis:** funktioniert ebenfalls.
- **Vorteil:** Nichts ragt über das Panel hinaus. Dieses Prinzip ist die Grundlage für das 3D-Modell.

## 3. Passender Rand

Die ersten Maße stammten von Zollstockfotos. Bevor die ganze Blende gedruckt wurde, prüften dünne Probedrucke die Passform.

### Passring v1: zu eng

![Grüner Passring, der vorne klemmt und dessen Arme sich nach hinten spreizen](images/03-fit-ring-v1.jpg)

Der Ring klemmte vorne an den Seiten, die Arme spreizten sich nach hinten auf. Mit dem Ring als Maßstab im Foto wurden die Maße neu berechnet:

| Maß | v1 | ab v2 |
|---|---|---|
| Breite des Lampenkopfs | 147 mm | **149 mm** |
| Tiefe des Lampenkopfs | 87 mm | **91 mm** |
| Spiel je Seite | 0,5 mm | **0,8 mm** |
| Innenbreite der Blende | 148 mm | **150,6 mm** |
| Eckradius der Lampe | 10 mm | 10 mm |

### Schablone v2 in voller Größe: passt

Statt eines weiteren schmalen Rings entstand eine 1,2 mm dünne Schablone mit der kompletten Grundfläche. Sie verbiegt sich kaum und eignet sich auch für den Lichttest.

![Schablone sitzt an der Lampenkante, hinten bleibt ein kleiner Absatz](images/04-template-fit.jpg)

![Montierte Leuchte leuchtet im Dunkeln mit der grünen Schablone](images/05-template-light-test.jpg)

- **Passform:** passt.
- **Licht:** Die Leuchte bleibt an, 46 mm Schirmbreite reichen aus.
- **Verbesserung:** Die Arme sollten hinten etwa 1 mm länger sein. Das ist in v3 umgesetzt.

## 4. Endversion v3

**Ergebnis:** auf dem X1C in Bambu ASA gedruckt, passt und funktioniert perfekt. Die Leuchte bleibt an.

![Montierte Leuchte mit der dunklen Blende v3, von vorne unten gesehen](images/07-mounted-front.jpg)

| | |
|---|---|
| ![Montierte Leuchte mit der Blende v3, von links unten gesehen](images/08-mounted-left.jpg) | ![Montierte Leuchte mit der Blende v3, von rechts unten gesehen](images/09-mounted-right.jpg) |

*Die Blende v3 an der Wand.*

![Vier Ansichten des 3D-Modells der Blende auf der Leuchte](images/06-model-v3.png)

| Merkmal | Wert |
|---|---|
| Außenmaße | 242,6 × 135,8 × 8 mm |
| Schirmbreite | 46 mm vorne und seitlich |
| Abstand zur Wand | 2 mm (vorher 3 mm) |
| Dünnste Wand | 1,4 mm |
| Gewicht | etwa 48 g ASA |

**Konstruktion**

- **Gefälle:** Die Oberseite fällt nach außen ab. Die Täler zwischen den 24 Strahlen leiten Regen weg.
- **Tropfnut:** Eine Nut an der Unterseite soll verhindern, dass Wasser zur Leuchte zurückkriecht.
- **Wandabstand:** Wasser kann hinter der Blende ablaufen, und sie stößt nicht am rauen Putz an.
- **Klebetasche:** Innen läuft eine 0,6 mm tiefe Tasche für Silikon um.

### Empfehlung zum Drucken in ASA

Die 3MF-Datei enthält nur Wände, Infill und Schichthöhe. **Ein ASA-Profil ist nicht enthalten**, der Rest muss in Bambu Studio ausgewählt werden.

| Einstellung | Empfehlung |
|---|---|
| Drucker | Bambu Lab X1 Carbon, Düse 0,4 mm |
| Filamentprofil | „Bambu ASA“ (getestet), bei anderen Marken „Generic ASA“ |
| Farbe | dunkel und blickdicht, z. B. Anthrazit |
| Prozessprofil | „0.20mm Standard“ |
| Wände / Infill | 3 / 20 % (in der 3MF enthalten) |
| Druckplatte | z. B. Textured PEI, passend zur eingelegten Platte |
| Stützen | keine |
| Haftung | Bambu-Klebestift auf der Druckplatte |
| Brim | keiner, mit Klebestift nicht nötig |
| Ausrichtung | flache Seite aufs Bett, Strahlen nach oben, mittig auf der Platte |

**Vor dem Druck**

- Filament trocknen, wenn es länger offen lag. Feuchtes ASA zieht Fäden und haftet schlechter zwischen den Schichten. Temperatur und Dauer stehen auf der Spule.
- Druckplatte entfetten und die Druckfläche dünn und gleichmäßig mit dem Bambu-Klebestift bestreichen. Damit ist kein Brim nötig, und die Innenkante bleibt sauber für die Passung.
- Nach dem Slicen prüfen: Als Filament steht ASA, das Bett liegt bei etwa 90–100 °C. Bei 55–65 °C ist noch PLA ausgewählt.

**Während und nach dem Druck**

- Tür und Deckel geschlossen halten, Zugluft vermeiden.
- Raum gut lüften und nicht daneben aufhalten, ASA setzt beim Drucken Dämpfe frei.
- Das Teil bei geschlossener Tür langsam abkühlen lassen und erst dann von der Platte nehmen.

**Wenn sich Ecken abheben:** Platte reinigen, Klebestift neu auftragen und die Kammer vor dem Start etwa 10–15 Minuten über das Druckbett vorwärmen.

PLA eignet sich nur für Proben, es wird in der Sonne weich.

### Montage

1. Klebestiftreste mit Wasser abwaschen, trocknen lassen und die Blende ohne Silikon anprobieren. ASA schrumpft etwas stärker als PLA.
2. Klebeflächen entfetten.
3. Leuchte und Blende kopfüber auf eine ebene Fläche legen, dann sind beide oben bündig.
4. Mit neutralvernetzendem Silikon einkleben. Oben darf nichts überstehen, sonst staut sich Wasser.
5. Etwa 24 Stunden aushärten lassen, dann montieren.

### Noch offen

- Den Wasserablauf zeigt bisher nur eine Simulation.
- Schneelast und Haltbarkeit der Klebung sind nicht geprüft. Hängt die Leuchte über einem Durchgang, sollte jemand Fachkundiges die Befestigung ansehen.

## 5. Dateien

| Datei | Zweck |
|---|---|
| [light-shield-v3.3mf](models/light-shield-v3.3mf) | **Endversion**, mit Wänden, Infill und Schichthöhe |
| [light-shield-v3.stl](models/light-shield-v3.stl) | Endversion ohne Einstellungen |
| [light-shield-v2.3mf](models/light-shield-v2.3mf), [light-shield-v2.stl](models/light-shield-v2.stl) | Vorgängerversion mit 1 mm kürzeren Armen, also 3 mm Abstand zur Wand. Nicht gedruckt, empfohlen ist v3 |
| [fit-template-v2.stl](models/fit-template-v2.stl) | Schablone in voller Größe, 1,2 mm dünn, zum Prüfen der Passform. Die Arme sind 1 mm kürzer als bei v3 |

## Lizenz

© 2026 [ma-world](https://github.com/ma-world). Lizenziert unter [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.de), siehe [LICENSE](LICENSE).

Du darfst die Dateien drucken, teilen und anpassen, wenn du mich als Urheber nennst und angepasste Versionen unter derselben Lizenz veröffentlichst. **Gewerbliche Nutzung, zum Beispiel der Verkauf von Drucken, braucht meine Zustimmung.** Anfragen bitte als Issue.

---

Dies ist ein privates Bastelprojekt ohne Verbindung zu LUTEC. Nachbau und Nutzung auf eigene Gefahr.
