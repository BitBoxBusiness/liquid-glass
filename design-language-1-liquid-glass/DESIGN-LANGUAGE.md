# Design Language 1: Liquid Glass (nur das Material)

Spezifikation für Web-Oberflächen. Gegenstand ist ausschliesslich das Glas. Schrift, Layout, Navigation und die übrigen HIG-Regeln stehen im zweiten Dokument.

**Kennzeichnung der Aussagen**
- **[G]** gesehen: aus den Referenzbildern in `../referenzen/` abgeleitet. Die Bilder sind komprimierte Standbilder, alle Masse daraus sind Schätzungen (±20 %).
- **[A]** dokumentiert: von Apple belegt, Quellen am Ende.
- **[E]** eigene Entscheidung für das Web, nicht von Apple vorgegeben.

Umsetzung: `liquid-glass.css`, `liquid-glass.js`. Probe: `probe.html`, Bild davon: `probe.png` (alle Linsen darin gedrückt, das Menü offen). Foto darin: CC0, Nachweis in `../test-website/BILDNACHWEIS.md`.

---

## 1. Das Wesen

Liquid Glass ist eine klare, dicke Scheibe mit rund geschliffener Kante. Sie streut den Hintergrund nicht nur, sie **biegt** ihn: Apple nennt das „Lensing“ und stellt es ausdrücklich gegen frühere Materialien, die Licht streuten **[A1]**. Die Form erkennt man an der Kante, nicht an der Füllung. Die Mitte bleibt ruhig, damit Zeichen lesbar sind.

Vier Sätze, an denen man jede Umsetzung misst:
1. **Am Rand passiert alles, in der Mitte fast nichts** (`01`, `10`, `94`).
2. **Man sieht hindurch.** Das Glas hat kaum eigene Farbe, es übernimmt die des Hintergrunds, heller und satter (`02`, `86`). Lesbarkeit kommt aus Ton und Hof der Zeichen, nicht aus einer milchigen Fläche.
3. **In Ruhe still, bei Berührung lebendig**: Die Linse entsteht erst beim Anfassen (`30`, `31`) **[A1, A2]**. Was man drückt, wird grösser, nie kleiner.
4. **Ein Körper bleibt ein Körper.** Daumen wird Linse, Knopf wird Menü: dieselbe Form verwandelt sich, nichts wird ausgeblendet und durch etwas anderes ersetzt.

Blur + weisse Fläche + Rahmen ist Glassmorphism, nicht Liquid Glass.

---

## 2. Die optischen Schichten

Von hinten nach vorn. `H` = halbe kurze Seite des Elements in px.

| # | Schicht | Regular hell | Regular dunkel | Clear | Getönt | Linse (Ziehen) |
|---|---|---|---|---|---|---|
| 1 | Schatten aussen | `0 8px 24px` 12 % + `0 1px 3px` 7 % | 30 % | wie Regular | wie Regular | `0 5px 14px` 14 % + `0 1px 3px` 12 % |
| 2 | Blur | 0,6 px (Leiste 2 px, Menü und andere grosse Flächen 1 px) | gleich | 0,5 px (`soft`: 0,35, 35 % abgedunkelt: 1,5 px) | 0,6 px | 0 |
| 3 | Brechung | §2.1 | gleich | gleich, mit Hauch Farbsaum | gleich | gleich, Farbsaum kräftig |
| 4 | Sättigung / Helligkeit | 1.6 / 1.02 (Leiste 1.7, über Buntem 1.45 / 1.25, Menü 0.95 / 1) | 1.6 / 0.88 (Leiste 1.7 / 0.62, Menü 1.15 / 0.67) | 1.4 / 1 (`soft`: 1.7 / 0.91) | Filter multipliziert mit der Farbe (§3); Rückfall 1.4 / 0.5, über Dunklem 0.9 | 1.05 / 1 |
| 5 | Füllung | `rgb(250 250 253 / .2)`, Leiste 24 % (über Buntem 34 %), Menü Weiss 38 % | `rgb(28 28 33 / .16)`, Leiste 28 %, Menü `rgb(16 16 22 / .27)` | Weiss 10 % (`soft`: Schwarz 15 %) | keine; Rückfall Farbe 66 %, gedrückt 80 % | Weiss 6 %; Tableiste und Segment im Körper Weiss 58 % (dunkel `rgb(70 73 84)` 50 %), scharf begrenzt an der gebrochenen Leistenkante; darüber und darunter ganz klar |
| 6 | Innenlicht oben und unten, dazu Dicke: weicher Innenschatten an der Kante, unten stärker (`--lg-depth`) | Weiss 10 %, Dicke `rgb(38 50 86 / .17)` | 5 %, Dicke Weiss 5 % | 8 %, keine Dicke (abgedunkelt 6 %) | aufgehellte Farbe am Rand | dunkler Hauch oben und unten, 8 % (dunkel 20 %) |
| 7 | Glanzkante: Bogen / Gegenbogen / Flanken | 18 / 12 / 0 % | 26 / 18 / 4 % | 36 / 28 / 6 % (35 % abgedunkelt: 45 / 36) | 42 / 30 / 5 % | oben 40, unten 60 %, Seiten 0 (dunkel 12 / 20) |
| 8 | Haarlinie aussen 0,5 px | Blaugrau 16 % | Schwarz 28 % | 12 % | 16 % | Schwarz 14 % (dunkel 60 %) |
| 9 | Hof um Schrift und Zeichen, 2 + 6 px weich (Menü ohne) | Weiss 55 % | Schwarz 50 % | – | – | – |

Die Zahlen sind **[E]**, abgestimmt auf die folgenden Beobachtungen.

### 2.1 Brechung

**Gesehen [G]**
- `01`: Eine Rasterlinie, die auf die Kapselkante zuläuft, bleibt bis etwa 75–80 % des Wegs gerade, biegt dann hart ab und läuft der Kante entlang. Band ≈ 20–25 % von `H`. Direkt an der Kante sieht man, was fast in der Mitte liegt: Versatz ≈ 0,9 `H`.
- `02`: Beim grossen runden Knopf liegt zwischen Kante und Blüte ein Streifen Himmel, obwohl die Blüte dort bis an die Kante reicht. Das Blütenstück selbst sitzt innen fast an seinem wahren Ort; der steile Teil der Kante ist also schmal (≈ 20–35 % von `H`), der Versatz darin aber sehr gross.
- `10`: Schrift unter der Leiste wird an der Kante sauber abgeschnitten und erscheint innen verschoben, weich und blass.
- `94` (links; laut Autor nativ) und `11`: Im gezogenen Daumen ist die Spur **kleiner** als draussen (≈ 0,75–0,85-fach), ihr Ende sitzt konzentrisch in der Kapsel, oben und unten erscheint ein Schlitz Hintergrund.
- `j01` (echte iOS-App, wichtigste Vorlage der Leistenlinse): Zeichen und Schrift biegen sich am Linsenrand und tragen dort Regenbogensäume; der Buchstabe, den der Rand schneidet, geht aussen gerade und weiss weiter. Innen ist alles in Auswahlfarbe, auf das Pixel genau. Oben und unten steht ein gestauchtes Band Hintergrund mit kräftigem Farbsaum. Die Mitte ist klar und unverzerrt, die Kante eine feine **dunkle** Linie ohne weissen Rand.

**Modell [E]**: Jedes Glas ist dieselbe Linse, nur verschieden breit. Eine einzige glatte Kurve; zwei Kurven mit Knick dazwischen ergeben Zacken.

```
B    = Tiefe der Wölbung in px, innerhalb davon ist das Glas plan
u    = 1 − Tiefe / B                                      (0 Mitte … 1 Kante)
S    = max(0, (u − 1 + fold) / fold)²                     weicher Übergang in den Rand
g(u) = u / (zoom⁵ + (u/.96)⁵)^(1/5) · (1 − S) + edge · S   wohin geschaut wird; bei zoom 1 einfach u statt des Bruchs
d    = B · (u − g)                                        positiv = nach INNEN abtasten
```
Davor wird der Grund zur Kante hin gestaucht (negativ), ganz aussen läuft der Blick rund zurück nach innen: Das Motiv schliesst sich vor der Kante und spiegelt sich in ihr. Die **Leistenlinse** lässt die Mitte 1:1 und staucht erst ab u = .48 (`swell`: g = u + swell · weiche Stufe). Ihre Flanken haben eigene Werte, nach nx² gemischt: seitlich biegen sich Zeichen, oben und unten läuft die Leistenkante gerade durch.

| Variante | B | zoom | fold | edge | Farbsaum |
|---|---|---|---|---|---|
| regular, tint | min(`H`, 24 + .22 `H`); ab `H` 90 fest 34 px | .7 | .36 | .3 | 0 |
| clear | `H` | .76 | .25 | .4 | 10 % |
| Schalter (`H` < 26) | `H` | .7 | .3 | .3 | 50 % |
| Regler | `H` | 1 | .3 | .68 | 50 % |
| Leiste, Segment oben und unten | `H` | 1, `swell` .14 | .14 | .02 | 85 % |
| Leiste, Segment seitlich | `H` | 1, `swell` .03 | .28 | .36 | 85 % |

Versatz in px zur Kontrolle (Tiefe als Anteil von B; negativ = nach aussen):

| Beispiel | B | 0 | 10 % | 25 % | 50 % | 75 % | 100 % |
|---|---|---|---|---|---|---|---|
| Knopf 44 px, regular | 22 | 15 | 6.7 | −1.6 | −4.1 | −2.3 | 0 |
| Leiste 62 px, regular | 31 | 22 | 9.3 | −2.2 | −5.7 | −3.3 | 0 |
| Platte 200 px, regular | 34 | 24 | 10 | −2.5 | −6.3 | −3.6 | 0 |
| Knopf 128 px, clear | 64 | 38 | 11 | −6.2 | −8.9 | −5 | 0 |
| Schalterlinse 38 px | 19 | 13 | 4.8 | −2.1 | −3.5 | −2 | 0 |
| Leistenlinse 76 px, oben | 38 | .8 | −2.2 | −4.4 | −.1 | 0 | 0 |
| Leistenlinse 76 px, seitlich | 38 | 14 | 3.4 | −1 | 0 | 0 | 0 |

`--lg-strength` (0 bis 2, Standard 1) stellt die Brechung insgesamt. Rand, Licht und Schatten bleiben dabei gleich: **Mehr Wirkung kommt aus der Brechung, nie aus einem helleren Rand.**

Regeln:
- Am stärksten bricht die Kante. Gleichmässige Verzerrung über die ganze Fläche ist falsch.
- Kleine Gläser sind ganz Linse, grosse nur am Rand: In der Platte bleibt der Text über planem Glas.
- **Linse: Rand faltet, Mitte ist scharf.** Im Regler läuft die Spur in gleicher Dicke gerade durch und weitet sich erst an der Kante weich auf (`a07`, `31`). Die Schalterspur ist innen ≈ 0,72-fach so hoch, darüber und darunter steht je ein helles Band Hintergrund mit runden Enden (`a03`, `a05`).
- Linsen tasten nie über ihren eigenen Rand hinaus, auch Blau nicht (weiche Grenze). Sonst entstehen Löcher oder farbige Streifen an der Kante.
- **Die Linse bricht auch die Zeichen von Leiste und Segment** (`j01`). Sie trägt eine Kopie davon in Auswahlfarbe; das Original ist unter ihr ausgeschnitten und steht ausserhalb unverändert. So wechselt die Farbe mitten im Buchstaben, genau an der Kante. In Ruhe liegt nichts verzerrt.
- Regular wird **zuerst** weichgezeichnet und dann gebrochen, nie danach: Die gebogenen Konturen bleiben scharf.
- Rechteckige Platten brauchen in den Ecken eine weich drehende Normale, sonst erscheint eine Naht auf der Diagonalen.

### 2.2 Glanzkante
- **[G]** Etwa 1 px stark, heller als alles darunter. Sie ist **ungleich** hell: stark an zwei gegenüberliegenden Bögen, schwach dazwischen. `02`: hell unten rechts, bei kleinen Knöpfen auch oben. `11`: Linse unten und rechts am hellsten. `62`: Platte rundum fein, oben links am stärksten. `05`: an dicken Glasziffern innen und aussen je eine Lichtkante.
- **[A1]** Highlights folgen der Geometrie und wandern bei Interaktion.
- **[E]** Lichtachse fast senkrecht (158°): oben, leicht links ↔ unten, leicht rechts. Die Seiten bleiben deutlich dunkler. Technik: ein Verlauf (Bogen, Flanke, Gegenbogen) auf `::after`, per Maske bis auf 1 px ausgestanzt. Ohne JS. Das Licht bleibt so dünn, dass die Farbe des Grunds überwiegt: Über Buntem ist die Kante eine hellere Stufe **derselben** Farbe, nie eine weisse Linie. Die Linse nimmt stattdessen eine feine dunkle Haarlinie rundum und nur einen Hauch Licht oben und unten. Ein gleichmässig heller Ring ist falsch. `mix-blend-mode` hilft hier nicht: Es schaltet in Chromium das ganze Glas ab.
- **Messen:** Helligkeit der Kante minus hellerer Nachbar (0–255), Mittel über den Umfang. Vorlagen: `02` 13–22, `a14`/`a18` um 52. Hier, Suchknopf über Bunt: 0,7 bei 1×, 2,8 bei 2×, 0,9 bei 3×. Über Weiss ist die Kante dunkler als der Grund. Ab etwa 35 liest man sie auf bunten Flächen als weissen Rahmen.

### 2.3 Farbe und Helligkeit
- **[G]** Clear hellt auf wie ≈ 15 % Weiss: `02` Himmel (91,152,197) → (119,174,218); `23` Wasser (30,126,130) → (44,151,154).
- **[G]** Regular hell zieht stark zu Weiss: `23` Himmel (89,148,185) → (180,212,233). `40`: selbst Pink wird pastellig.
- **[G]** Dunkles Regular schwankt: `11` hebt Schwarz auf ≈ (96,92,96), `57` bleibt bei (24,21,30). Wir liegen bewusst nahe `57`, der Rand trägt die Form.
- **[G]** `86`, Einstellung Clear: Grund wird heller **und** satter. Darum Sättigung > 1.

### 2.4 Schatten
- **[A1]** Über Text kräftiger, über hellem Vollton schwächer; grössere Flächen werfen tiefere Schatten.
- **[E]** Über hellem, leerem Grund gibt es nichts zu brechen. Dort zeigen Haarlinie, Glanzkante, Innenschatten (Dicke) und Schlagschatten das Glas, nicht eine weisse Fläche.
- **[E]** Drei Stufen: `plain` 7 %, Standard 12 %, `busy` 22 %. Weich und nach unten versetzt, nie farbig oder als hartes Band.

### 2.5 Farbsaum (Dispersion)
- **[G]** In der gezogenen Leistenlinse kräftig: `j01` zeigt oben und unten ein Band in Blau, Rot und Gelb und Säume an gebogenen Buchstaben. Am Schalter fein (`a03`, `a05`), sonst kaum sichtbar (`01`, `94`).
- **[E]** Farbe entsteht nur, wo stark gebrochen wird und der Grund Kontrast hat: Rot wird schwächer, Blau stärker versetzt. Leiste und Segment 85 %, Schalter und Regler 50 %, Clear 10 %, Regular und Getönt keinen. Auf 1×-Bildschirmen nur 40 % davon, an kleinen Zeichen gar keiner: Dort zerfiele er in farbige Punkte. Die Mitte bleibt farbfrei. Ein aufgemalter Regenbogenrand ist falsch.

### 2.6 Auflösung der Spiegelung **[E]**
Chromium verschiebt mit 8 Bit je Achse und ohne Zwischenwerte: Eine einzelne Karte zeigt Treppen, Weichzeichnen dagegen nimmt der Spiegelung die Schärfe. Darum:
- Karten in Geräteauflösung (1× bis 3×, höchstens 420 000 Pixel je Karte).
- **Vier Karten je Form**, jede um einen Bruchteil eines Pixels versetzt gerechnet (gedrehtes Raster); das Bild ist ihr Mittel. Das ist echte 4-fach-Kantenglättung und ersetzt jeden Nachweichzeichner.
- Bei starkem Farbsaum sechs Abtastungen in Chromium, vier in WebKit, dazu 0,55 px Glättung nur im äussersten Band. Weniger zerfällt in einzelne Farbstreifen.
- Die ruhige Mitte ist in allen vier Karten neutral, also pixelgenau.
- Karten werden nach Grösse, Radius, Optik und Pixeldichte gemerkt (48 Formen) und bei Zoom oder Bildschirmwechsel neu gerechnet.

---

## 3. Varianten

| | Regular (Standard) | Clear | Getönt |
|---|---|---|---|
| Wann | überall, besonders mit Text, Listen, Menüs | nur über Foto/Video | genau eine Hauptaktion |
| Verhalten | passt Helligkeit, Schatten und Zeichenfarbe an | **nicht** adaptiv **[A1]** | wie Regular, Farbe je nach Grund verschoben **[A1]** |
| Zeichen | automatisch dunkel oder hell | weiss, fett, gross | weiss |
| Bild | `10`, `21`, `23` | `02`, `04`, `22` | `23` (Gelb, Blau, Violett) |

**Clear nur, wenn alle drei gelten [A1]:** (1) über medienreichem Inhalt, (2) Inhalt verträgt eine Abdunkelung, (3) Zeichen darauf sind kräftig und hell. Über hellem Grund empfiehlt Apple eine Abdunkelung von **35 %** **[A3]**: `data-lg-dim`. `04` zeigt sie über Film. Für einzelne grosse Zeichen über mittelhellem Grund (Himmel) reicht `data-lg-dim="soft"` (15 % und kräftigere Sättigung, damit der Grund farbig statt grau wird) **[E]**; `02` dunkelt gar nicht ab, erreicht dort aber keine 3:1.

**Regular und Clear nicht mischen [A1]**, also nicht im selben Element-Verbund. (Die Probe zeigt sie nur zum Vergleich nebeneinander.)

**Tönung [A1]** nur für wichtigste Aktion; Farbe sonst in den Inhalt. **[E]** Farbglas deckt nicht zu, es **multipliziert**: Ergebnis = Farbe × (0,55 + 0,45 × Grund). Über Weiss steht die reine Farbe, alles Dunklere bleibt darin erkennbar, und heller als die Farbe wird es nie. Weiss auf der Farbe muss also ≥ 4,5:1 haben, dann hält es überall. An der dünnen Kante ist die Farbe heller. Ohne Brechung (§11) gilt der Rückfall: Farbe 66 % über auf 0.5 abgedunkeltem Grund (über Dunklem 0.9).

---

## 4. Form

- **Kapsel** (`radius = H`) ist die Grundform für Knöpfe, Leisten, Suchfelder; Kreis für einzelne Zeichen (`10`, `15`, `50`). **[A2]** Kapselradius = halbe Höhe.
- **Konzentrisch [A2], ohne Ausnahme: innerer Radius + Abstand = äusserer Radius.** Der Abstand ist oben, unten und seitlich gleich. Im CSS steht nie eine zweite Zahl, sondern `calc(aussen − Abstand)`:

| Aussen | Abstand | Innen |
|---|---|---|
| Tableiste 31 (`--lg-h` 62 / 2) | 4 (`--lg-gap`) | Auswahl, Feld 27 |
| Segment 22 (44 / 2) | 4 | Daumen 18 |
| Linse 38 bzw. 31 | 7 bzw. 9 (`--lg-over`) | Leiste 31 bzw. Segment 22: Die Linse ragt an den Enden so weit hinaus wie oben und unten |
| Schalterspur 14 (28 / 2) | 2 | Daumen 12 |
| Menü 26 (`--lg-rad`) | 10 | Zeile 16 |
| Platte 30 | 18 | Titelbild 12 |
| Farbfläche 42 | 20 | Knopf 22; das Menü daraus hat denselben Radius 22 |

  Fokusring ebenso: Er liegt genau im Abstand (Leiste, Segment), folgt dem Reglerdaumen oder der Schalterspur, und sein Radius ist deren Radius + Abstand.
- **Platten** (Menü, Sheet) sind abgerundete Rechtecke: 26–36 px **[E]**, gestützt auf `40`, `41`, `62`.
- Getrennte Gruppen haben Luft dazwischen: Leiste und Suchknopf (`10`, `14`) ≈ 8–12 px.
- Keine scharfen Ecken, keine Teilflächen, kein Glas bis zum Bildschirmrand gezogen.

---

## 5. Grösse verändert das Material

**[A1]** Wächst Glas, etwa von Knopf zu Menü, wirkt es dicker: tieferer Schatten, deutlichere Brechung, weichere Streuung. Kleine Elemente kippen zwischen hell und dunkel, grosse nicht, weil das ablenken würde. Wechselt das Systemthema, folgen alle.

| Stufe | `H` | Beispiele | Blur | Schatten | Kippt? |
|---|---|---|---|---|---|
| s | < 40 px | Knopf (Leiste) | 0,6 px (2 px) | normal | ja |
| m | 40–89 px | Kontrollplatte | 0,6 px | normal | ja |
| l | ≥ 90 px | Menü, Sheet, Seitenleiste | 1 px (über Text bis 3 px) | `0 18px 50px`, 1,5-fach | nein; ein Menü übernimmt den Ton seines Knopfs |

Die Grenzen sind **[E]**. Das Script setzt `data-lg-size` selbst. Die Wölbung wächst absolut, sinkt aber relativ (100 % → 34 % von `H` bei 200 px), passend zu `62` und `82`: grosse Platten zeigen nur einen schmalen Linsenrand.

---

## 6. Hell, dunkel, adaptiv

- Massgeblich ist der **Inhalt darunter**, nicht das Systemthema. Zeichen kippen mit dem Glas **[A1]**.
- Im Web kann kein Script den Hintergrund auslesen. Deshalb deklariert die Seite ihre Flächen: `data-lg-bg="dark busy"` **[E]**. Das Script wechselt beim Scrollen den Ton, Übergang 280 ms. Ohne Angabe gilt `prefers-color-scheme`.
- Dunkles Glas ist dunkler Rauch mit feiner Kante, nie reines Schwarz (`57`, `60`). Leuchtende Farben darunter dürfen durchscheinen (`11`, grünes Licht).
- Über Weiss braucht Glas etwas Grau, Haarlinie und Schatten, sonst verschwindet es. `10` zeigt (232,232,230) über Weiss.

**Lesbarkeit auf klarem Glas [E].** Reihenfolge der Mittel, die Füllung kommt zuletzt:
1. **Ton richtig melden.** `data-lg-bg` je Fläche, auch für Teile eines Bilds (dunkler Steg im hellen Foto). Das ist der stärkste Hebel.
2. **Hof** in Gegenfarbe um Schrift und Zeichen (`--lg-halo`). Nicht im Menü: Der Hof verschmiert auf klarem Glas. Dort tragen Ton, Schriftgewicht 600 und ein gleichmässiger dünner Ton in der Fläche.
3. Schrift halbfett, mindestens 11 px, nie dünn. Kräftigere Auswahl- und Warnfarben als im Inhalt.
4. Grund aufhellen oder abdunkeln (`--lg-bright`): So macht es die Leiste über Buntem (hell 1.25, dunkel 0.62). Dann erst mehr Füllung, und nur dort.

Gerechnet aus Füllung, Helligkeit und Grund, ohne Hof und Sättigung:

| Kombination | über Schwarz / Mittelgrau / Hellgrau 200 / Weiss |
|---|---|
| Schwarz auf Knopf hell | 1,5 / 7,0 / 13 / 19 : 1 → über Dunklem muss der Ton kippen |
| Weiss auf Knopf dunkel | 20 / 6,0 / 2,9 / 1,8 : 1 → über Hellem muss der Ton kippen |
| Schwarz auf Leiste hell | 1,8 / 7,4 / 14 / 19 : 1; über Buntem (`busy`) 2,6 / 11 / 19 / 19 |
| Weiss auf Leiste dunkel | 20 / 10 / 6,2 / 4,3 : 1 |
| Schwarz auf Menü hell | 3,4 / 9,7 / 15 / 21 : 1 → über schwarzer grosser Schrift mehr Füllung (Design Language 2: 56 %, 6,5 : 1) |
| Weiss auf Menü dunkel | 20 / 9,9 / 5,7 / 3,9 : 1 → nicht über weissen Seiten |
| Weiss auf Clear `soft` | 21 / 6,0 / 2,8 / 1,7 : 1 → nur grosse Zeichen, nicht über Wolken |
| Weiss auf Clear + 35 % | 21 / 7,7 / 3,8 / 2,4 : 1 → nur grosse Zeichen |

**Gemessen** auf der Testseite beim Scrollen (Pixel direkt hinter der Schrift, ohne den Hof, 10. Perzentil, 390 bis 1920 px): Menüzeilen ≥ 5,2, Tabs ≥ 5,9, übrige Texte ≥ 7, Zeichen der Leisten ≥ 4,2, Medienzeichen ≥ 3,4 (Grenze 3). Ein Knopf über einer hellen Stelle in dunkler Umgebung braucht seine eigene Fläche: `data-lg-bg="light busy"` direkt um den Knopf (Testseite, „Optionen“ über dem gelben Kreis).

**Auswahlfarbe:** `--lg-active` hell `#003a94`, dunkel `#a5deff`. Die Auswahlfläche deckt 50 % (hell `rgb(232 234 240)`, dunkel `rgb(104 104 114)`, in dunklen Leisten `rgb(74 74 86)` 58 %). Beim Ziehen ist genau das gefärbt, was in der Linse liegt. Eigene Akzentfarben ebenso als Paar festlegen und messen.

---

## 7. Zustände und Bewegung

Bewegt wird das Material, nicht die Deckkraft. Dauer und Kurven sind **[E]**; Apple nennt keine Zahlen.

| Zustand | Was passiert | Dauer | Kurve |
|---|---|---|---|
| Ruhe | still, kein Schimmern, keine Schleife | – | – |
| Drücken | **wächst**, nie kleiner: 1.08 bei kleinen bis 1.04 bei breiten Knöpfen (`--lg-grow` = 1 + 7 px / längste Seite), auch bei kurzem Tipp mindestens 110 ms; Licht breitet sich vom Finger aus (Radius 110 px, Weiss 55 %, dunkel 28 %, clear 22 %, `soft` 5 %, getönt 6 %), **unter** Schrift und Zeichen. Liegt der Knopf in einer Glasgruppe, wächst die Gruppe | 460 ms | `--lg-spring` |
| Loslassen | federt mit einem kleinen Überschwinger zurück | 460 ms | `--lg-spring` |
| Daumen wird Linse und zurück | **ein Körper**, ein Wert `--lg-live` 0 → 1: Grösse 0.66 → 1, Füllung fällt mit 1 − live² (erst wachsen, dann aufklaren), Rand, Schatten und Brechungsstärke laufen mit. Die Grösse rastet auf ganze Pixel, sonst zeichnet Chromium den gebrochenen Grund neben den Rand. In jedem Bild ist ein Daumen da | ≈ 200 ms bis voll | Feder 300 / 25 |
| Linse wandert | folgt dem Finger. Leiste: bis 12 % länger; Regler: schnell gezogen bis 16 % länger und 12 % flacher (`a07`) | ≈ 420 ms | Feder 300 / 26 |
| Knopf wird Menü | §7.1 | ≈ 400 ms | Feder 230 / 25 |
| Menü schliesst | derselbe Weg zurück, Zeilen gehen zuerst | ≈ 300 ms | Feder 330 / 35 |
| Verschmelzen, Teilen | Hals zwischen beiden Körpern, reisst zuletzt | 480 ms | `--lg-settle` |
| Ton wechseln | Füllung und Zeichen überblenden | 280 ms | ease |
| Erscheinen | aus Skalierung .9, Glas und Inhalt gemeinsam | 320 ms | ease |

### 7.1 Knopf wird Menü
Der **ganze Glaskörper des Knopfs wird zum Menü** (`a28`, `a31`). Es gibt kein zweites Fenster neben oder unter dem Knopf.
- Startform = Rechteck, Radius, Füllung, Blur und Brechung des Knopfs. Endform = Menü. Dazwischen wächst eine einzige Fläche, der Eckradius wird nie verzerrt.
- **Eine Ecke des Menüs liegt genau auf der Knopfecke** und bleibt stehen. Welche, entscheidet der Platz: aus der rechten Bildhälfte wächst es nach links, unten ohne Platz nach oben.
- Zeichen des Knopfs blenden in den ersten 30 % aus, Menüzeilen ab 88 % ein, sonst stehen sie über den Rand des noch wachsenden Glases. Rückwärts genauso; am Ende steht der Knopf mit seinem Zeichen wieder da.
- Liegt der Auslöser in einer Glasgruppe („…“ neben anderen Zeichen), verwandelt sich die ganze Gruppe.
- Auslöser ohne Glas (Zeichen in einer Liste) beginnen mit ihrer eigenen Fläche und werden unterwegs zu Glas.
- Tippen daneben schliesst nur und löst nichts aus. Umkehren mitten in der Bewegung ist jederzeit möglich.

### 7.2 Klares Menü **[E]**
Das Menü ist klares Glas derselben Familie wie Medienknöpfe und Platte: Formen darunter bleiben scharf erkennbar und biegen sich an der Kante. Drei Fehler lassen es falsch aussehen: starker Blur (ab etwa 4 px: Milchglas), übersättigte Farben heller als ihre Umgebung (Bonbon) und ein weisser Hof um die Schrift. Über Buntem ist das **dunkle** Menü das ruhigere: `data-lg-tone="dark"` am Menü, auch wenn der Knopf hell ist; der Ton geht beim Öffnen über.

### 7.3 Hinweise
- **[A1]** Glas reagiert sofort, biegt sich gelartig, leuchtet von der Berührungsstelle aus und „materialisiert“ sich, statt nur einzublenden.
- **Linse [G]** `11`: ragt oben und unten heraus; Zeichen in der Mitte unverzerrt, am Rand gebogen (`j01`). **Leiste und Segment teilen sich dieselbe Linse** [E]: ruhiger neutraler Körper, darüber und darunter je ein scharfes helles Band Hintergrund, weicher Schatten, gleiche Federn. Kein Leuchten, kein Verlauf im Körper. Die Körperfüllung endet genau dort, wo die gebrochene Leistenkante erscheint (`--lg-band`, vom Script gerechnet). In Ruhe ist die Auswahl nur eine graue Fläche (`10`, `12`), dieselbe, die beim Anfassen zur Linse wird.
- **Verschmelzen [G]** `01`, `21`, `25`: Der Hals ist rund und breit, die Kante läuft ohne Naht durch. Rechnung: glattes Minimum zweier Abstandsfelder, `k` ≈ 0,5–1 × Höhe. Nur Elemente derselben Gruppe verschmelzen.

---

## 8. Bauteile

| Bauteil | Glas | Masse **[E]** | Material-Regel | Referenz |
|---|---|---|---|---|
| Tableiste | regular | 62 px hoch, Rand innen 4 px | Ruhe: graue Auswahl; Ziehen: Linse + 7 px Überstand, bricht Zeichen und Grund | `j01`, `10`, `11`, `12` |
| Knopf | regular | ≥ 44 px, Kapsel | eine Aktion getönt | `15`, `23` |
| Rundknopf | regular, über Medien clear | 44–62 px | nur Zeichen, kein Text | `22`, `50` |
| Schalter | Spur ist **kein** Glas | Spur 64×28, Daumen 38×24 → Linse 58×38 (≈ 1,5-fach, `a01`–`a03`) | Daumen weiss, Linse nur beim Drücken; Daumen lässt sich ziehen, die Spur färbt sich schon beim Ziehen nach der Seite des Daumens (`data-side`); Wert und `change` erst beim Loslassen, nur wenn er sich ändert | `a03`, `a05` |
| Regler | Spur ist **kein** Glas | Spur 6 px, Daumen wie Schalter | Daumen bündig mit den Spurenden. Füllung = Wert × ganze Spurlänge: bei 0 nichts, bei 1 alles, auch in der Linse; sie endet immer unter dem Daumen, in der Mitte bei halbem Wert. Der unsichtbare Systemdaumen ist gleich breit, Zeiger und Daumen decken sich | `a06`–`a08` |
| Segment | flache graue Spur | 44 px, Linse + 9 px | in Ruhe weisser Daumen (dunkel hellgrau), beim Ziehen dieselbe Linse wie die Leiste, Schrift bricht mit und bleibt neutral | `a10`, `a11` |
| Menü | regular, Stufe l | Radius 26, Rand 10, Zeile 44 | **ist** der verwandelte Auslöser, §7.1, und klar, §7.2; Zeilen ohne eigenes Glas | `a28`, `a30`, `40` |
| Sheet | regular, Stufe l | Radius 38 (Knopf 22 + 16), Abstand zum Rand 8 px | je höher gezogen, desto deckender **[A2, A4]** | `43`, `80` |
| Suche | regular | wie Knopf bzw. Leiste | eigene Glasgruppe neben der Leiste | `10`, `13`, `14` |
| Mediensteuerung | clear, Mitte grösser | 76 / 128 / 76 px | nur Zeichen, weiss, gefüllt; über mittelhellem Motiv | `02`, `04` |
| Medienplatte | regular dunkel | Radius 30, Rand 18 | Spuren und Zeichen flach auf dem Glas | `62`, `70` |

Schalter und Regler sind die Ausnahme, bei der Glas im Inhaltsbereich erlaubt ist, und nur während der Bedienung **[A3]**.

---

## 9. Tun und Lassen

**Tun**
- Glas nur für Bedienelemente, die **über** Inhalt schweben **[A3]**. Sparsam: 1–3 Glasgruppen pro Ansicht **[E]**.
- Unter jedes Glas etwas legen, das man brechen sehen kann. Ohne Inhalt darunter ist die Wirkung weg.
- Auf Glas nur Flächen, Transparenz und Zeichen, kein zweites Glas **[A1]**.
- Inhalt an der Scrollkante leicht auflösen, bevor er unter eine Leiste läuft **[A1]**.

**Lassen**
- Knöpfe beim Drücken schrumpfen lassen. Ein Menü als eigenes Fenster unter den Knopf hängen. Daumen und Linse als zwei Teile überblenden.
- Fehlende Lesbarkeit mit mehr Füllung erschlagen, bevor der Ton stimmt.
- Karten, Listen, Artikel oder den Seitenhintergrund aus Glas bauen **[A3]**.
- Blur über 3 px, der die Brechung tötet; Milchglas in der Mitte bei Clear.
- Gleichmässiger weisser Rahmen, Neon-Leuchten, Regenbogenrand, dekorative Glanzstreifen.
- Verzerrter Text **auf** ruhendem Glas. Zeichen brechen nur in der gezogenen Linse und nur an deren Rand.
- Dauernde Bewegung in Ruhe.

---

## 10. Bedienungshilfen

**[A1]** Apple verändert dieselben Schichten; hier genauso:

| Einstellung | Verhalten |
|---|---|
| `prefers-reduced-transparency` | Brechung aus, Zeichen liegen unverzerrt über der Linse, Blur 24 px, Füllung 94 % (Clear, auch abgedunkelt: dunkel 86 %) |
| `prefers-contrast: more` | fast weiss oder fast schwarz (getöntes Glas behält seine Farbe, 20 % dunkler), feste Kontur 1,5 px in Zeichenfarbe |
| `prefers-reduced-motion` | keine Feder, keine Skalierung; Auswahl springt, Menü steht sofort |

Tastaturfokus: 3 px Akzentring ausserhalb der Kante. Trefferfläche ≥ 44 px. Kopien in Linse und Glas sind `aria-hidden` und `inert`, Screenreader lesen jede Beschriftung einmal. Zustand nie nur über Glas zeigen (Farbe **und** Fläche der Auswahl, `aria-current`).

---

## 11. Umsetzung

```html
<link rel="stylesheet" href="liquid-glass.css">
<script src="liquid-glass.js" defer></script>

<section data-lg-bg="dark busy" data-lg-mirror> … Inhalt … </section>   <!-- was darunter liegt; mirror: auch in Safari brechen -->

<button class="lg">Regular</button>
<button class="lg" data-lg="tint" style="--lg-tint:#b02bd0">Hauptaktion</button>
<button class="lg lg-icon" data-lg="clear" data-lg-dim aria-label="Pause">…</button>
<div class="lg" style="border-radius:30px;padding:20px">Platte</div>

<nav class="lg lg-tabs"><button aria-current="true">…</button><button>…</button></nav>   <!-- + lg-seg = Segment -->
<label class="lg-slider"><input type="range" aria-label="…"></label>
<label class="lg-switch"><input type="checkbox" aria-label="…"></label>

<button class="lg lg-icon" data-lg-menu="mehr" aria-label="Mehr">…</button>              <!-- wird selbst zum Menü -->
<div class="lg lg-menu" id="mehr" role="menu"><button>Teilen</button><button>Umbenennen</button></div>
```

| Schnittstelle | Zweck |
|---|---|
| `data-lg` | `regular` (Standard), `clear`, `tint`, `lens` |
| `data-lg-tone` | `light` / `dark` erzwingen; sonst automatisch. Am Menü: eigener Ton statt des Tons seines Knopfs |
| `data-lg-bg` (Fläche) | `light` / `dark`, dazu `busy` (Text, Muster) oder `plain` |
| `data-lg-mirror` (Fläche) | Safari ab 26.4: Glas über dieser Fläche bricht sie echt (siehe unten). `<html data-lg-mirrors="off">` schaltet es ab, `on` erzwingt es |
| `data-lg-dim` | Clear abdunkeln: ohne Wert 35 %, `soft` 15 % |
| `--lg-strength` | Stärke der Brechung, 0 bis 2, Standard 1. Auf `:root` geändert folgt alles sofort; auf einem einzelnen Element danach `LiquidGlass.refresh(el)` |
| `data-lg-optics` | JSON, überschreibt `bevel` (px), `zoom` (< 1 verkleinert), `fold`, `edge`, `swell`, `side`, `disp` |
| `<html data-lg-warps="off">` | in WebKit keine Zeichen in der Linse brechen, sie liegen dann über ihr |
| `--lg-active` | Farbe der Auswahl, je Ton überschreibbar |
| `data-lg-blob` + `data-lg-k` | verschmolzene Form: `[[x,y,w,h,r],…]` in px, Element braucht feste Grösse |
| `lg-off` | verborgener Zustand (Sheet, Dialog); Klasse entfernen lässt das Glas erscheinen |
| `data-lg-menu="id"` | macht einen Knopf zum Auslöser von `.lg-menu#id`. Script übernimmt Verwandlung, Eckenwahl, Pfeiltasten, Pos1/Ende, Escape, Tab, Tippen daneben, Fokus zurück, `aria-expanded`, `aria-haspopup`. Ein Menü darf mehreren Auslösern dienen |
| `lg-menu` (Ereignis am Auslöser) | kurz vor dem Öffnen, `detail` = Menü: Inhalt jetzt füllen. Zeilen: `<button role="menuitem">` oder `menuitemradio` |
| `LiquidGlass.openMenu(knopf, menü)`, `closeMenu()`, `menuOpen` | dasselbe aus eigenem Code |
| `--lg-font`, `--lg-rad` | Schrift der Glasteile; Eckradius des Menüs |
| `--lg-h`, `--lg-gap`, `--lg-over` | Leiste, Segment: Höhe, Innenabstand, Überstand der Linse. Alle Radien folgen daraus. `--lg-gap` gilt auch für Menü und Schalter |
| `--lg-focus` | Farbe des Fokusrings, dunkel automatisch heller |
| `lg-change` (Ereignis) | Auswahl in `.lg-tabs`, `detail` = Index; `nav.lgSelect(i)` setzt sie |
| `LiquidGlass.init(el)` | nachträglich eingefügtes Glas anmelden |
| `LiquidGlass.refresh(el)` | nach geändertem Attribut oder Blob neu rechnen; ohne Angabe alle, samt Abbildern |

Grösse und Radius werden beobachtet; die Karte entsteht neu und wird erst getauscht, wenn sie dekodiert ist.

**Regeln, an denen Glas im Browser sonst scheitert**
1. Nie `opacity`, `filter`, `mask`, `clip-path`, `mix-blend-mode` oder `will-change` dafür auf `.lg` oder einen Vorfahren setzen: Das Glas sieht dann die Seite dahinter nicht mehr. Zum Einblenden `lg-off` verwenden.
2. `.lg` ist `position: relative`. Für feste Leisten einen Umschlag mit `position: fixed` nehmen (oder die Position per Inline-Stil/spezifischerer Regel setzen).
3. Kein `overflow: hidden` auf `.lg-tabs`, die Linse ragt hinaus.
4. Rund 10 gleichzeitig sichtbare Gläser als Obergrenze **[E]**, Flächen über 600 px Breite meiden: Jede Brechung kostet vier Durchläufe, die gezogene Leistenlinse sechs.
5. Geschlossene Menüs sind `display: none` und zählen nie zum Layout, egal wo sie im Dokument stehen.
6. Menüs mit festem Inhalt sind beim Laden vorbereitet; neu gefüllte rechnen ihre Karte beim ersten Öffnen (einige Hundertstelsekunden).

### Welcher Browser zeigt was **[E]**

| | Knöpfe, Platten | Leisten, Suche, Menü | gezogene Linse |
|---|---|---|---|
| Chrome, Edge (Desktop, Android) | echte Brechung | echte Brechung | Zeichen und Grund gebrochen |
| Safari ab 26.4 und alle iOS-Browser ab dann | echte Brechung am Abbild, wenn die Fläche `data-lg-mirror` trägt | Menü: echte Brechung am Abbild, sobald es steht; Leisten und Suche Rückfall | Zeichen und Spur gebrochen; Band oben und unten nur über `data-lg-mirror` |
| Älteres Safari | Rückfall | Rückfall | Zeichen und Spur gebrochen, wenn der Browsertest gelingt; sonst Zeichen über der Linse |
| Firefox | Rückfall | Rückfall | Zeichen über der Linse |

Rückfall (`html[data-lg-refracts=false]`) = Blur, Sättigung, Glanzkante, Schatten. Das sieht gut aus, ist aber **kein** Lensing. So benennen, nicht verschweigen.

WebKit kennt kein `url()` in `backdrop-filter`, wohl aber im gewöhnlichen `filter` auf eigenem Inhalt. Darum bricht das Script dort Kopien:
- **Linse:** Kopie der Zeichen oder der Spur in der Linse, Original ausgeschnitten (in Chromium genauso). Ob der Filter wirkt, prüft das Script einmal an einem Probebild. Der überstehende Rand zeigt dazu ein Abbild der Seite.
- **Abbild:** Kopie der markierten Fläche im Glas, deckungsgleich, durch dieselbe Karte. Gilt für Knöpfe und Platten, die ganz auf der Fläche liegen und mit ihr scrollen. Das offene Menü bekommt sein Abbild erst am Ende der Bewegung, sonst stockt sie; aus einer festen Leiste nur, solange die Seite oben steht (danach liegt die Scrollkante dazwischen), aus einem Dialog nie. Nicht für feste Leisten (die Kopie liefe beim Scrollen sichtbar hinterher), verschmolzene Formen, Glas in Glas und Glas über 100 000 px².
- Die Kopie steckt im Shadow DOM: keine doppelten Texte oder ids. Anderes Glas, Eingabefelder, Video und Canvas bleiben darin leer. Text, Bild, Klasse, Stil und Grösse der Fläche werden beobachtet, Animationen und innere Scrollstände nicht. Höchstens 400 Elemente je Fläche.
- **Erkennung** des Abbilds: WebKit mit `display: grid-lanes`. Ab 26.4 schliesst Safari Lücken in `feDisplacementMap` **[W1]**. Filter ausserhalb des Bildschirms können dort schwarze Kästchen hinterlassen **[W2]**, darum hängt das Script sie nur an sichtbares Glas.
- **Kosten:** Ziehen der Leistenlinse braucht mit Software-Rendering rund die anderthalbfache Zeit je Bild gegenüber einer Linse ohne gebrochene Zeichen.
- **Geprüft** in WebKitGTK 2.52 bei Pixeldichte 3 und in Chromium. Auf einem echten iPhone **nicht** geprüft: Aussehen, Flüssigkeit und die Erkennung in den einzelnen Safari-Versionen. Bild: `../vergleich/brechung-gegen-referenz.jpg`.

---

## 12. Prüfliste „Sieht es echt aus?“

Je Kriterium 0–10. 10 = von der Referenz nicht zu unterscheiden, 7 = kleine Abweichung, 4 = erkennbar Nachbau, 0 = fehlt. Prüfen bei 2× in Chrome, Ausschnitt ≥ 3× vergrössert. **Ziel: Schnitt ≥ 8, keines unter 7.**

| # | Kriterium | So messen | Referenz |
|---|---|---|---|
| 1 | Kante biegt den Grund | Linie oder Schrift, die unter die Kante läuft, knickt sichtbar ab | `01`, `10` |
| 2 | Bandbreite stimmt | kleine Gläser ganz Linse, grosse nur im äusseren Band (§2.1), an der Kante am stärksten | `01`, `02` |
| 3 | Mitte ruhig | Leistenlinse und Platte: gerade Linie weicht in der Mitte ≤ 1 px ab | `01` |
| 4 | Glanzkante | ≈ 1 px, zwei gegenüberliegende Bögen heller, dazwischen schwach, im Mittel höchstens 35 heller als der Nachbar und in der Farbe des Grunds | `02`, `11`, `62` |
| 5 | Durchsicht und Farbe | Motiv unter Knopf, Leiste und Menü benennbar, heller und satter; Füllung nach §2 | `02`, `86` |
| 6 | Klarheit | gebogene Konturen am Rand scharf und ohne Treppen bei 1×, 2×, 3× | `23`, `86` |
| 7 | Lesbarkeit | Text ≥ 4,5:1, grosse Zeichen ≥ 3:1 an der ungünstigsten Stelle | `10`, `41` |
| 8 | Schatten und Tiefe | schwebt, Schatten weich; über Text stärker als über Vollton | `10`, `14` |
| 9 | Daumen und Linse | Bilder alle 16 ms: immer genau ein Körper, kein Sprung, keine Lücke; Linse klar, ragt über, Zeichen biegen sich am Rand, dunkle Haarlinie | `j01`, `a03`, `a07` |
| 10 | Ruhe, Druck, Menü | Daumen weiss, keine Dauerbewegung; Gedrücktes wächst; beim Menü ist der Knopf weg und eine Ecke liegt auf seiner Stelle | `30`, `a28` |
| 11 | Dunkel und adaptiv | Ton passt zum Inhalt, Zeichen kippen mit, Kante bleibt fein | `11`, `57`, `60` |
| 12 | Form | Kapseln, getrennte Gruppen; überall innen + Abstand = aussen, nachgemessen | `10`, `51` |
| 13 | Sauberkeit | keine Nähte, Treppen, Farbränder ausserhalb der Linsen, kein Flackern bei Grössenwechsel | – |
| 14 | Mass gehalten | Glas nur auf schwebender Bedienung, höchstens eine Tönung je Gruppe | `10`, `16` |

**Bekannte Grenzen dieser Umsetzung** (nicht als Fehler der Seite werten): Auf 1×-Bildschirmen bleiben Bögen in der Linse einen Pixel grob. Ecken sind Kreisbögen, Apples Ecken laufen weicher aus. Das Glas bricht nur, was innerhalb seiner Fläche liegt; Umgebungslicht von aussen und bewegtes Licht nach Gerätelage fehlen. Den Ton kennt es nur aus `data-lg-bg`: Klares Glas auf falsch gemeldetem Grund ist nicht lesbar.

---

## Quellen

- **[A1]** Apple, WWDC25 Session 219 „Meet Liquid Glass“: https://developer.apple.com/videos/play/wwdc2025/219/
- **[A2]** Apple, WWDC25 Session 356 „Get to know the new design system“ (Formen, Sheets): https://developer.apple.com/videos/play/wwdc2025/356/ und Session 323 „Build a SwiftUI app with the new design“ (Regler, Schalter und Segmente werden bei Bedienung zu Glas): https://developer.apple.com/videos/play/wwdc2025/323/
- **[W1]** Safari 26.4 Release Notes: https://developer.apple.com/documentation/safari-release-notes/safari-26_4-release-notes
- **[W2]** WebKit, Fehler 314999: https://bugs.webkit.org/show_bug.cgi?id=314999
- **[A3]** Apple, Human Interface Guidelines, Materials: https://developer.apple.com/design/human-interface-guidelines/materials
- **[A4]** Session 323: Sheet wird bei voller Höhe deckend (Link wie oben).
- Referenzbilder und ihre Herkunft: `../referenzen/INDEX.md`; Messungen an den Apple-Originalen `a01`–`a39`: `../vergleich/original-beobachtungen.md`. `90`–`93` und `32` sind Nachbauten, `13`, `14`, `94` nicht gesichert; sie stützen nur Einzelheiten.
