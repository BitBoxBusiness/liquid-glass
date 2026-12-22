# Design Language 2: Liquid Glass + Apple Interface Design

Vollständige Gestaltungssprache für Apps und Websites im Browser. Sie verbindet das Glasmaterial aus Design Language 1 mit Apples Regeln für Layout, Schrift, Navigation, Bedienung und Text. Wer damit baut, braucht nur diesen Ordner.

**Kennzeichnung**
- **[Apple]** von Apple ausgesagt. Beleg und Link stehen in `../apple-design-regeln/APPLE-DESIGN-REGELN.md`.
- **[abgeleitet]** Übertragung einer Apple-Regel auf das Web.
- **[eigene Entscheidung]**, in Tabellen **[E]**: von Apple nicht vorgegeben, hier festgelegt.

Gilt eine Kennzeichnung für eine ganze Tabelle oder Liste, steht sie darüber. **Zahlen ohne [Apple] sind nie Apple-Werte.** 1 pt = 1 CSS-px [abgeleitet].

| Datei | Aufgabe |
|---|---|
| `liquid-glass.css`, `liquid-glass.js` | Material, unveränderte Kopie aus Design Language 1. Nie hier bearbeiten, nur neu kopieren |
| `apple-interface.css` | diese Sprache: Tokens, Gerüst, Bauteile, alle Anpassungen am Material |
| `beispiel.html` | lauffähige App „Feldbuch“, zeigt Verhalten und Zusammenspiel |
| `grat.jpg`, `wiese.jpg`, `BILDNACHWEIS.md` | Kopfbild, Bildchen der Funde (beide CC0) und Nachweis |

## 0. Schnellstart
```html
<!doctype html><html lang="de"><head>
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<link rel="stylesheet" href="liquid-glass.css">
<link rel="stylesheet" href="apple-interface.css">   <!-- immer danach -->
<style>:root { --accent: #a84600; --accent-fill: #b84c00; --accent-glass: #6e2c00; --accent-glass-dark: #ffcfa8; }</style>
</head><body>
<aside class="ui-sidebar"><div class="lg ui-panel">…</div></aside>      <!-- ab 800 px -->
<header class="ui-toolbar"><div>führend</div><div class="ui-toolbar-title"></div><div>hinten</div></header>
<div class="ui-edge" aria-hidden="true"></div>
<main class="ui-main"><section>
  <div class="ui-bleed" data-lg-bg="busy">Foto, Karte …</div>            <!-- optional, läuft unter allem durch -->
  <div class="ui-column">…</div>
</section></main>
<div class="ui-dock"><div class="ui-tabbar">…</div></div>                <!-- unter 800 px -->
<script src="liquid-glass.js"></script></body></html>
```

**Reihenfolge beim Entwerfen:** (1) Aufgabe der Ansicht in einem Satz. (2) Inhalt ohne jedes Glas anordnen, bis er für sich trägt. (3) Navigation und Aktionen als Glas darüberlegen. (4) Zustände: leer, laden, Fehler, lang, 200 % Schrift. (5) Dunkel, Kontrast, Tastatur. (6) Prüfliste, Kapitel 18.

## 1. Grundsätze
1. **Inhalt ist die Oberfläche.** Glas trägt nur, was man zum Bewegen und Handeln braucht. [Apple]
2. **Jedes Element verdient seinen Platz.** Einfach heisst klar, nicht leer. [Apple]
3. **Gleiches sieht gleich aus und verhält sich gleich.** Bekannte Muster vor eigenen Erfindungen. [Apple]
4. **Hierarchie durch Ort, Grösse und Weissraum**, nicht durch Rahmen, Farbe und Effekte. [abgeleitet]
5. **Der Mensch steuert.** Alles ist verlassbar und möglichst widerrufbar. [Apple]
6. **Platz entscheidet, nicht das Gerät.** Der Funktionsumfang bleibt auf jeder Breite gleich. [Apple]
7. **Eine Farbe, eine Bedeutung.** [Apple]
8. **Sorgfalt ist sichtbar**: Radien teilen Mittelpunkte, Kanten fluchten, Texte sagen etwas. [Apple: Craft; Ausprägung abgeleitet]

## 2. Zwei Ebenen
```
 ┌ Glasebene ────────────── Navigation, Aktionen, Präsentation   .lg
 │  Scroll-Kante ────────── löst Inhalt unter der Toolbar auf    .ui-edge
 └ Inhaltsebene ─────────── alles, weswegen man gekommen ist     .ui-list .ui-card .ui-btn …
```

**Grundregel [Apple]:** Liquid Glass gehört zur Funktionsebene. In der Inhaltsebene hat es nichts verloren, ausser im Daumen von Reglern und Schaltern während der Bedienung.

| Element | Glas? | Variante | Umsetzung |
|---|---|---|---|
| Tab-Leiste, Suchknopf, Suchfeld unten | ja | regular | `.lg.lg-tabs`, `.lg.lg-icon`, `.lg.ui-search` |
| Seitenleiste | ja | regular, deckender | `.lg.ui-panel` |
| Toolbar-Knöpfe und -Gruppen | ja | regular; Hauptaktion getönt | `.lg.ui-group`, `data-lg="tint"` |
| Zusatzleiste (laufende Tour, Wiedergabe), Meldung mit Widerrufen | ja | regular | `.lg.ui-accessory` |
| Menü, Popover, Action Sheet | ja | regular, gross | `.lg.lg-menu` + `data-lg-menu` |
| Sheet, Alert | ja | regular, etwas dichter | `.lg.ui-sheet`, `.lg.ui-alert` |
| Bedienung über laufendem Film oder Vollbildfoto | ja | clear + Abdunkelung | `data-lg="clear" data-lg-dim` |
| Schalter, Regler, Segment | nur beim Ziehen | Linse | `.lg-switch`, `.lg-slider`, `.lg-seg` |
| Listen, Karten, Tabellen, Artikel, Formulargruppen | **nein** | – | `--bg-2` |
| Knöpfe im Inhalt | **nein** | – | `.ui-btn` |
| Seitenhintergrund, Kopfbild, Abzeichen, Statistikfelder | **nein** | – | – |
| Knöpfe **auf** einem Sheet, Menü oder einer Leiste | **nein** | – | flache Fläche `--fill-1` oder `--lg-sel` |

**Zusatzregeln**
- Kein Glas auf Glas. [Apple] Das meint Bauteile auf derselben Fläche. Ein Menü, das aus einem Sheet wächst, ist eine neue Ebene **darüber** und bleibt erlaubt. [abgeleitet]
- Regular und Clear nie in einer Ansicht mischen. [Apple]
- Clear nur, wenn alle drei gelten: Medien darunter, Abdunkelung verträglich, Zeichen hell und kräftig. Über hellem Grund 35 % Schwarz. [Apple]
- Höchstens 6 Glaskörper gleichzeitig (Toolbar 2–3, unten 2–4 bzw. Seitenleiste). Menüs und Dialoge zählen nicht. [eigene Entscheidung]
- Leisten bekommen **keine** durchgehende Hintergrundfläche und keine Trennlinie. [Apple]
- **Unter Glas muss etwas liegen, das es brechen kann.** Kopfbild unter Leiste und Seitenleiste durchlaufen lassen; auf leeren Seiten trägt ein leises Motiv der App den Grund (im Beispiel Höhenlinien, `.relief`), nie ein beliebiger Farbverlauf. [eigene Entscheidung]
- Je grösser die Fläche und je mehr Text, desto deckender. [Apple] Aber so klar wie lesbar möglich: Der Grund bleibt überall erkennbar. **Es ist dasselbe Glas wie in Design Language 1**: gleiche Brechung, gleiche Kante, keine eigene Milch. Nur wo Text liegt, kommt ein gleichmässiger dünner Ton dazu. Werte hell / dunkel [eigene Entscheidung]: Knopf 20 / 16 %, Leiste 24 / 28 %, Zusatzleiste und Seitenleiste 34 / 30–34 %, Menü 38 / 27 % (Blur 1 px, unverändert aus Design Language 1), Sheet und Alert 46 % (Blur 3 px, sonst höchstens 2 px), Gruppen im Sheet 40 % Weiss (dunkel Grau 24 %), getönt 0 % (Farbglas, siehe Design Language 1, Kapitel 3). Über hellem, leerem Grund zeigen Haarlinie, Glanzkante, Innenschatten und Schlagschatten das Glas, nicht eine weisse Fläche. Reicht der Kontrast nicht: erst Ton (`data-lg-bg`), dann Zeichenfarbe und Hof, dann den **Grund** ändern (Kopfbild unter der hellen Seitenleiste nicht abdunkeln), zuletzt Füllung. Graue Schrift auf Glas ist kräftiger als im Inhalt: Seitenleiste in voller Tinte, Sheet und Alert `#424248` / `#c6c6cc`.

## 3. Layout
### 3.1 Abstände [eigene Entscheidung]
Apple nennt weder Raster noch Randbreiten für iOS und macOS. Hier gilt ein 4-px-Schritt:

| Token | px | Wofür |
|---|---|---|
| `--s1` | 4 | Zeichen und Zahl, Innenrand der Tab-Leiste |
| `--s2` | 8 | Karte zu Bild, Glas zu Glas unten |
| `--s3` | 12 | Zeichen zu Text, Toolbar-Gruppen, Überschrift zu Inhalt |
| `--s4` | 16 | Zeilenrand, Sheet-Rand |
| `--s5` | 20 | Kartenabstand, Alert-Rand |
| `--s6` | 24 | um randlose Ziele |
| `--s8` | 32 | zwischen Abschnitten |

Nähe zeigt Zusammengehörigkeit: Der Abstand **zwischen** Gruppen ist mindestens doppelt so gross wie der **in** der Gruppe.

### 3.2 Breiten [eigene Entscheidung]
| Bereich | Navigation | Seitenrand | Inhalt |
|---|---|---|---|
| < 800 px (kompakt) | Tab-Leiste unten, max. 420 px | 16 px | eine Spalte, Karten als Regal mit angeschnittener nächster Karte |
| 800–1099 px | Seitenleiste 228 px breit | 32 px | Raster, 1–2 Spalten |
| ≥ 1100 px | Seitenleiste 252 px breit | 32 px | Raster, Spalte höchstens 1040 px |

- Karten verteilen sich selbst: `repeat(auto-fill, minmax(264px, 1fr))`. Kein Umbruchpunkt pro Bauteil nötig.
- Bauteile in wechselnd breiten Spalten nutzen Container Queries statt weiterer Umbruchpunkte.
- Fliesstext höchstens `65ch`. Formulare und Einstellungen höchstens 640 px.
- Prüfbreiten: 320, 390, 700, 800, 1280, 1920.
- Inhalt endet 150 px vor dem Seitenende, damit die letzte Zeile nie unter der Leiste festhängt.

### 3.3 Vollfläche
- Bilder und Karten laufen bis an alle Ränder, auch **unter** Toolbar und Seitenleiste. [Apple] → `.ui-bleed` ausserhalb von `.ui-column`.
- Text im Kopfbild steht in einer `.ui-column`, also neben der Seitenleiste. Das Wichtige im Bild liegt rechts von ihr (`object-position`).
- Weisser Text auf Foto braucht einen gezeichneten Verlauf im Bild (oben und unten), kein Glas dahinter. Danach messen.
- `min-height` statt `height`, sonst schneidet grosse Schrift ab.
- `env(safe-area-inset-*)` steckt in `--safe-t`, `--safe-b`. `viewport-fit=cover` nicht vergessen.

### 3.4 Radien
**Konzentrisch [Apple], ohne Ausnahme: innerer Radius + Abstand = äusserer Radius.** Der Abstand ist auf allen Seiten der Ecke gleich, Radien stehen als `calc(aussen − Abstand)` im CSS, nie als zweite Zahl. Liegt ein runder Knopf in der Ecke, bestimmt er den Aussenradius (halbe Höhe + Abstand). **Kapsel [Apple]:** halbe Höhe. Die Zahlen sind [eigene Entscheidung]:

| Aussen | Radius | Abstand | Innen | Radius |
|---|---|---|---|---|
| Sheet | 38 | 16 | runder Knopf 44 px, Gruppe im Sheet | 22 |
| Alert | 39 | 16 | Knöpfe 46 px | 23 |
| Seitenleiste | 28 | 12 | Zeile, Suchfeld, Ausblende-Knopf | 16 |
| Menü | 26 | 10 | Zeile | 16 |
| Karte | 24 | 8 | Bild | 16 |
| Gruppe/Liste | 24 | 10 | Vorschaubild 48 px | 14 |
| Tab-Leiste | 31 | 4 | Auswahl | 27 |
| Segment | 22 | 4 | Daumen | 18 |
| Zusatzleiste | 26 | 6 | Knopf 40 px | 20 |
| Suchfeld in der Leiste | 31 | 15 | Löschen-Knopf 32 px | 16 |
| Schalterspur | 14 | 2 | Daumen | 12 |

Wird das Ergebnis kleiner als 6 px, den Innenradius 6 px nehmen oder den Abstand vergrössern. Eine Kapsel ohne Nachbarschaft zu einer Ecke bleibt eine Kapsel. Fokusringe folgen derselben Regel: Ring im Formularfeld 4 px eingerückt, also Radius − 4.

## 4. Schrift
**Schriftfamilie:** SF Pro Display für alle Stile. [Vorgabe für diese Sprache; Apple selbst setzt unter 20 pt SF Pro Text]

```css
--font: "SF Pro Display", -apple-system, BlinkMacSystemFont, "SF Pro Text", Inter, system-ui,
        "Segoe UI Variable Display", "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

| Gerät | Was erscheint |
|---|---|
| Mac, iPhone, iPad | SF Pro: die installierte „SF Pro Display“, sonst die Systemschrift (dieselbe Familie, Display-Schnitt bei grossen Graden automatisch) |
| Windows, Android, Linux ohne SF | Inter, falls installiert (im Mass am nächsten), sonst Segoe UI bzw. Roboto. Das Layout hält das aus: keine festen Textbreiten, Zeilen dürfen umbrechen |
| Windows mit installierter SF Pro | SF Pro Display. Nötig wäre das Paket „SF Pro“ von https://developer.apple.com/fonts, daraus „SF Pro Display“ in Regular, Medium, Semibold und Bold |

**Grenzen der Lizenz [Apple]** (Lizenztext auf derselben Seite): Die Schrift ist nur für Entwürfe von Oberflächen gedacht, die auf Apple-Systemen laufen, und nur für registrierte Entwickler. Ausgeschlossen sind Nutzung für andere Betriebssysteme und für Website-Inhalte, ebenso Einbetten und Bereitstellen über ein Netzwerk. Die Installation unter Windows ist technisch möglich, für eine solche Website aber nicht gedeckt. Deshalb steht hier nur der **Name** der Schrift: kein `@font-face`, keine Datei, kein Download. Wer auf jedem Gerät dasselbe Bild braucht, liefert Inter (SIL Open Font License) mit.

Telefonwerte = Apples iOS-Textstile, Stufe „Large“ [Apple]. Desktopwerte bei Zeigerbedienung ab 800 px [eigene Entscheidung], bewusst zwischen iOS 17 und macOS 13:

| Stil | Token | Telefon px/Zeile | Desktop | Gewicht | Wofür |
|---|---|---|---|---|---|
| Large Title | `--t-large` | 34/41 | 34/41 | 700 | Titel der Ansicht, genau einer |
| Title 1 | `--t-title1` | 28/34 | 28/34 | 700 | Kopfbild |
| Title 2 | `--t-title2` | 22/28 | 22/28 | 700 | Abschnitt |
| Title 3 | `--t-title3` | 20/25 | 20/25 | 600 | Kennzahl, leerer Zustand |
| Headline | `--t-headline` | 17/22 | 15/20 | 600 | Zeilen- und Kartentitel, Toolbar-Titel |
| Body | `--t-body` | 17/22 | 15/20 | 400 | Zeilen, Knöpfe (600), Felder |
| Lesen | `--t-read` | 17/25,5 | gleich | 400 | Absätze ab drei Zeilen [eigene Entscheidung] |
| Callout | `--t-callout` | 16/21 | gleich | 400 | Text im Kopfbild |
| Subhead | `--t-subhead` | 15/20 | gleich | 400 | zweite Zeile, Alert-Text |
| Footnote | `--t-footnote` | 13/18 | gleich | 400 | Hinweis unter Gruppen |
| Caption | `--t-caption` | 12/16 | gleich | 500 | Abschnitt in der Seitenleiste |
| Tab-Titel | im Material | 11/13 | – | 600 | nur Tab-Leiste |

- Titel in den betonten Schnitten (Bold, Semibold) [Apple bietet sie an; Wahl eigene Entscheidung]. Nie Light oder dünner. [Apple]
- Nie unter 11 px. [Apple: iOS-Minimum]
- In einer Ansicht höchstens vier Stile. Mehr wirkt unruhig. [eigene Entscheidung]
- **Keine Laufweite setzen.** Apples Tracking gilt nur für SF und wird bei der Systemschrift automatisch angewandt. Eine von Hand installierte SF Pro Display läuft unter 20 px etwas enger; das bleibt so, weil eine Korrektur alle Ersatzschriften mit verändern würde. [abgeleitet]
- Zahlen in Spalten und laufende Zeiten: `.ui-num` (gleich breite Ziffern).
- Alles in `rem`. Bei 200 % Schrift umbrechen, nicht kürzen; `hyphens: auto` braucht `lang="de"`. [Apple-Ziel 200 %, Umsetzung abgeleitet]
- Eingabefelder mindestens 16 px, sonst vergrössert iOS Safari die Seite. [abgeleitet]
- Eigene Hausschrift höchstens für Large Title bis Title 2, alles andere bleibt Systemschrift. [Apple empfiehlt es sinngemäss]

## 5. Farbe
### 5.1 Tokens
Apple veröffentlicht für Labels und Hintergründe Rollen, aber keine Werte. Werte sind [eigene Entscheidung], ausser wo vermerkt. Kontrast gemessen gegen `--bg-2` / `--bg-1`.

| Token | Rolle | hell | Kontrast | dunkel | Kontrast |
|---|---|---|---|---|---|
| `--bg-1` | Ansicht | `#f2f2f7` (= Gray 6 [Apple]) | | `#000` | |
| `--bg-2` | Gruppe, Karte | `#fff` | | `#1c1c1e` (= Gray 6 [Apple]) | |
| `--bg-3` | Gruppe in Gruppe | `#f2f2f7` | | `#2c2c2e` (= Gray 5 [Apple]) | |
| `--label-1` | Text | `#0b0b0d` | 19 / 17 | `#fff` | 17 / 21 |
| `--label-2` | zweite Zeile, Wert | `#56565c` | 7,3 / 6,5 | `#aeaeb4` | 7,7 / 9,5 |
| `--label-3` | Platzhalter, Leer-Zeichen | `#68686d` | 5,5 / 5,0 | `#98989e` | 5,9 / 7,3 |
| `--fill-1`, `--fill-2` | flache Bedienfläche, gedrückt | Grau 12 / 20 % | | Grau 26 / 40 % | |
| `--separator` | nur Trennlinien, nie Text | 20 % | | 36 % | |
| `--edge` | Kontur eines Bedienelements | 55 % | ≥ 3 | 75 % | ≥ 3 |
| `--accent` | Text und Zeichen, die man antippen kann | `#0a55c4` | 6,8 / 6,1 | `#5cb8ff` | 7,9 / 9,8 |
| `--accent-fill` | Fläche der Hauptaktion | `#175fd6` | Weiss 5,8 | `#175fd6` | Weiss 5,8 |
| `--accent-glass(-dark)` | Auswahl auf Glas | `#003a94` | auf Glas messen | `#a5deff` | auf Glas messen |
| `--danger` | zerstörender Text | `#c4122a` | 6,1 / 5,4 | `#ff7a7d` | 5,5 auf `--bg-3` |
| (`.lg-menu .danger`) | zerstörende Zeile auf Glas, 600 | `#7c0012` auf Weiss 30 % | gemessen ≥ 5,0 | `#ff8f91` | gemessen ≥ 4,7 |
| `--danger-fill` | zerstörender Knopf | `#d4142e` | Weiss 5,3 | gleich | |
| `--success`, `--warning` | Status, immer mit Wort oder Zeichen | `#007a2c`, `#8f5e00` | ≥ 4,9 | `#4ad968`, `#ffd60a` | |

`prefers-contrast: more` hat eigene, stärkere Werte für hell **und** dunkel. [Apple verlangt Varianten]

### 5.2 Regeln
- **Akzent = antippbar oder ausgewählt.** Nie als Schmuck und nie für reinen Text. [Apple]
- Genau **eine** getönte Glasaktion je Ansicht. Gefärbt wird die Fläche, das Zeichen bleibt weiss. [Apple]
- Zusätzlich höchstens eine gefüllte Aktion im Inhalt („Tour starten“). [Apple: ein bis zwei prominente Knöpfe]
- Alles andere auf Glas ist einfarbig. [Apple]
- Farbe nie allein: Status trägt Wort oder Zeichen, Auswahl zusätzlich Fläche und Schriftgewicht. [Apple / abgeleitet]
- Eigener Akzent: vier Werte setzen (`--accent`, `--accent-fill`, `--accent-glass`, `--accent-glass-dark`), dazu Dunkel und Kontrast. Prüfen: Weiss auf `--accent-fill` ≥ 5:1 (das Farbglas multipliziert den Grund mit dieser Farbe und wird nie heller als sie), Text ≥ 4,5:1. Abstand zu Rot halten.
- Grün am Schalter bleibt Grün. [Apple: Standard]

### 5.3 Dunkel
- `color-scheme: light dark`, kein eigener Umschalter. [Apple: dem System folgen]
- Dunkel ist kein Negativ. Vorn heisst heller: `#000` → `#1c1c1e` → `#2c2c2e`. [Apple: Prinzip, Stufen eigene Entscheidung]
- Fotos im Kopf auf etwa 72 % Helligkeit. [eigene Entscheidung] Karten und Illustrationen bekommen eigene dunkle Farben über Tokens.
- Schatten trägt auf Schwarz nichts. Die Glanzkante des Glases übernimmt.
- Wechselt das System während der Nutzung, folgen alle Gläser von selbst, auch grosse. Beim Scrollen kippen grosse nicht.

- Flächen mit eigenem Ton melden: `data-lg-bg="dark busy"` für immer dunkle Bereiche; ein dunkles Kopfbild meldet sich so nur rechts der Seitenleiste und nur, solange die helle Scroll-Kante nicht darüber liegt (`#hero .deep` im Beispiel); nur `"busy"`, wenn der Bereich dem System folgt.

## 6. Zeichen
- **Keine SF Symbols im Web.** Vorsichtsregel, die Lizenz ist auf Apple-Plattformen ausgerichtet. [abgeleitet]
- Ersatz: eigene SVG wie in `beispiel.html` oder ein frei lizenzierter Satz, z. B. Lucide, Phosphor oder Material Symbols. Lizenz selbst prüfen, nur **einen** Satz verwenden, nichts von SF abpausen.
- Bauart [eigene Entscheidung]: Raster 24, Strich 1,8, runde Enden, Anzeige 22 px (Tab-Leiste 24 px), `currentColor`. Klasse `.ui-icon`.
- Tab-Leiste gefüllt oder kräftiger, Seitenleiste, Toolbar und Listen als Umriss. [Apple]
- Bekannte Bedeutungen nicht umdeuten [Apple]: Lupe suchen, + hinzufügen, … mehr, × schliessen, ✓ fertig, Papierkorb löschen, Stift bearbeiten, drei kürzer werdende Linien filtern/sortieren.
- Zeichen ohne Text braucht `aria-label`. Neben Text ist es `aria-hidden` oder ohne eigenen Namen. Ist kein Zeichen eindeutig, das Wort nehmen. [Apple]
- Vor- und Zurück-Pfeile in Rechts-nach-links-Sprachen spiegeln, Häkchen und Lupe nicht. [Apple: Navigation spiegeln; Rest abgeleitet]

## 7. Navigation
### 7.1 Welche?

| Lage | Muster |
|---|---|
| 2–5 gleichwertige Bereiche | Tab-Leiste, ab 800 px dieselben Bereiche in der Seitenleiste |
| mehr Bereiche oder Sammlungen | Seitenleiste mit Abschnitten; auf dem Telefon die 3–4 wichtigsten Tabs, Rest in deren Listen |
| Unteransicht | Zurück in der Toolbar, Tab bleibt markiert |
| Ansichten derselben Daten | Segment im Inhalt |
| Website mit wenigen Seiten | Toolbar mit Textlinks, auf dem Telefon Menü (Rezept 16.3) |

### 7.2 Tab-Leiste (`.ui-dock > .ui-tabbar`)
- Anatomie: Glaskapsel mit Tabs, daneben **getrennt** die Suche als Kreis. Darüber optional eine Zusatzleiste.
- Masse [eigene Entscheidung]: 62 px hoch, 16 px vom unteren Rand (oder Safe Area, falls grösser), 8 px Lücke, höchstens 420 px breit.
- Tabs navigieren nur, lösen nie Aktionen aus und verschwinden nie. Leere Bereiche erklären sich selbst. [Apple]
- Beschriftung ein Wort. [Apple] Richtwert höchstens 9 Buchstaben [eigene Entscheidung].
- Ruhe: graue Fläche unter Akzentfarbe. Ziehen: Glaslinse; Zeichen in ihr tragen die Akzentfarbe und biegen sich nur am Linsenrand. **Die Ansicht wechselt erst beim Loslassen.** [eigene Entscheidung]
- Tippen auf den aktiven Tab führt zur Wurzel; ist man dort, nach oben. [abgeleitet, übliches iOS-Verhalten]
- Die Zusatzleiste zeigt nur, was über alle Ansichten hinweg läuft, nie „Zur Kasse“. [Apple]

### 7.3 Seitenleiste (`.ui-sidebar > .lg.ui-panel`)
- Schwebt mit 12 px Abstand, Inhalt läuft darunter durch. [Apple: schwebend, eingerückt; Zahl E]
- Aufbau von oben: App-Name und Ausblenden, Suchfeld (flach), Hauptbereiche, Abschnitte mit Überschrift.
- Höchstens zwei Ebenen. [Apple] Nichts Dringendes ganz unten. [Apple]
- Ausblendbar, aber anfangs sichtbar [Apple]: `--sidebar: 0px` auf `<html>`, dann erscheint der Einblende-Knopf in der Toolbar. Fokus wandert zum jeweils anderen Knopf.
- Zeile 40 px, Auswahl mit `--lg-sel` und Akzent, `aria-current="page"`.

### 7.4 Toolbar (`.ui-toolbar`)
- Drei Zonen: **führend** Seitenleiste, Zurück · **Mitte** Titel · **hinten** Gruppe, dann abgesetzt die getönte Hauptaktion. [Apple]
- Höchstens drei Gruppen. [Apple] Zeichen und Text nie im selben Glaskörper. [Apple]
- Verwandte Zeichen teilen sich ein Glas (`.lg.ui-group`), jedes Feld 48 × 44 px.
- Hauptaktion: auf dem Telefon Zeichen, auf dem Desktop Text („Neuer Fund“), beides mit gleichem Namen für Vorleser. [eigene Entscheidung]
- Zurück ist ein Kreis ohne Wort. [Apple]

### 7.5 Titel und Scroll-Kante
- Large Title steht im Inhalt und scrollt mit. Sobald er unter die Toolbar gleitet, blendet der kleine Titel ein (160 ms) und die weiche Kante erscheint. [Apple: Verhalten; Umsetzung E]
- Eine Regel steuert beides: Attribut `data-scrolled` auf `<html>`, wenn die Unterkante der `h1` über 62 px liegt.
- Die Kante ist ein Verlauf aus `--bg-1`: hinter dem Titel **deckend** (bis 56 % ihrer 96 px), danach weich auslaufend, ohne Blur. Halb durchscheinende Kanten lassen Knöpfe und Fotos als verschwommene Flecken hinter dem Titel stehen. [eigene Entscheidung]
- Höchstens eine Kante je Ansicht, nie als Schmuck. [Apple] Unten gibt es daher keine; die Tab-Leiste trägt sich selbst.
- Fixierte Tabellenköpfe oder dichte Leisten: harte Kante, d. h. `--bg-1` deckend mit 1 px `--separator`. Nicht mit der weichen mischen. [Apple]
- Titel unter 15 Zeichen, nicht der App-Name. [Apple]

### 7.6 Suche
- Eine zentrale Suche. [Apple] Telefon: eigener Kreis neben den Tabs; antippen ersetzt die Tabs durch das Feld und einen Schliessen-Kreis. Desktop: oben in der Seitenleiste.
- Platzhalter nennt den Umfang („Touren und Funde“). Ergebnisse beim Tippen, gruppiert nach Art, Löschen-Knopf im Feld. [Apple]
- Vor der Eingabe: Vorschlag, was man suchen kann. Ohne Treffer: Begriff wiederholen, Ausweg nennen.
- Die Tastatur darf das Feld nicht verdecken: `visualViewport` setzt `--kb` (siehe Beispiel).

### 7.7 Adresse und Verlauf [abgeleitet]
Jede Ansicht hat eine Adresse. Zurück im Browser funktioniert. Beim Zurückkehren ist die Scrollposition wieder da. `document.title` nennt die Ansicht. Wischen vom Rand gehört dem Browser.

## 8. Präsentation
| Bauteil | Wann | Nicht wenn |
|---|---|---|
| **Menü** | 3 oder mehr Aktionen, oder eine Wahl aus 2–7 | nur eine Aktion: direkt als Knopf |
| **Action Sheet** (Menü mit Satz darüber) | Entscheidung zu einer gerade ausgelösten Aktion | Warnung ohne Auslöser |
| **Popover** | wenig Inhalt mit Bezug zum Auslöser, ab 800 px | Telefon: Sheet nehmen |
| **Sheet** | abgegrenzte Aufgabe, z. B. erfassen | mehrstufig oder lang: eigene Ansicht |
| **Alert** | unerwarteter, endgültiger Verlust oder Blockade | Erfolg, Info, Widerrufbares |
| **Meldung mit Widerrufen** | nach dem Löschen einzelner Dinge | endgültige Vorgänge |

**Immer [Apple]:** nur ein modales Fenster zugleich; offensichtlicher Ausweg; Titel nennt die Aufgabe; vor Datenverlust fragen.

### 8.1 Sheet `dialog.ui-modal > form.lg.ui-sheet`
- Kopf: führend × (Abbrechen, grau), Mitte Titel, hinten ✓ (Fertig, Akzentfläche). Nie Fertig ohne Abbrechen. [Apple] Beide Knöpfe sind flach, weil sie auf Glas liegen.
- Telefon: unten, 8 px eingerückt, Radius 38, Griff, Ziehen am Kopf schliesst ab 110 px. Desktop: mittig, höchstens 520 px breit, ohne Griff. [Apple: Prinzip; Zahlen E]
- Höhe folgt dem Inhalt, höchstens Fenster − 24 px, dann scrollt der Körper.
- Hintergrund 28 % (dunkel 50 %) abdunkeln. Bleibt der Rest bedienbar, nicht abdunkeln und `show()` statt `showModal()`.
- Ungespeichertes: × , Escape, Klick daneben und Wegziehen öffnen das Action Sheet am ×-Knopf („Änderungen verwerfen“, „Weiter bearbeiten“). Ohne Änderung schliesst es sofort.

### 8.2 Menü `data-lg-menu="id"` → `.lg.lg-menu`
- **Der ganze Knopf wird das Menü.** Sein Zeichen blendet aus, sein Glas wächst, und an seiner Stelle liegt eine Ecke des Menüs. Der Knopf ist nie zugleich daneben oder darunter zu sehen. [Apple: Menü liegt über dem Auslöser, an dessen Ecke verankert; Bewegung E] Schliessen läuft zurück, das Zeichen kommt wieder.
- Ecke nach Platz: aus der rechten Bildhälfte nach links, sonst nach rechts; unten ohne Platz nach oben. In einer Glasgruppe verwandelt sich die ganze Gruppe.
- Gilt überall gleich: „…“ in der Toolbar, „…“ in einer Listenzeile (beginnt ohne Glas), × im Sheet als Action Sheet.
- Zeile 44 px (Zeiger 38), mindestens 220, höchstens 300 px breit. Gruppen mit `<hr>`, Zerstörendes zuletzt und rot. [Apple: Reihenfolge; Zahlen E]
- Klares Glas: Formen darunter bleiben erkennbar, die Kante bricht sie (Design Language 1, Kapitel 7.2). Rot hell `#7c0012`, dunkel `#ffa6a8`.
- „…“ nur, wenn noch etwas gefragt wird. [Apple] Zeichen: in einer Gruppe alle oder keine. [Apple]
- Wahl aus mehreren: Häkchen vorn, `role="menuitemradio"` und `aria-checked`.
- Tastatur, Tippen daneben, Fokus und `aria-expanded` erledigt `liquid-glass.js`. Den Inhalt füllt die App im Ereignis `lg-menu`, siehe `fill` in `beispiel.html`.
- Kontextmenüs nur zusätzlich; alles darin ist auch über „…“ erreichbar. [Apple]

### 8.3 Alert `dialog.ui-modal[role=alertdialog] > .lg.ui-alert`
- 320 px, Text linksbündig, Titel kräftig. [Apple: linksbündig und kräftiger im neuen Design; Zahl E]
- Titel fragt konkret („Alle Funde löschen?“), Text nennt die Folge. Zwei gleich grosse Knöpfe: führend Abbrechen, hinten das Verb. Höchstens drei, dann gestapelt mit Abbrechen unten. [Apple]
- Kein Knopf ist Standard, wenn etwas endgültig verloren geht: Der Fokus startet auf dem Titel (`h2 tabindex="-1"`), Return löst nichts aus. Escape bricht ab. [Apple: Abbrechen nie Standard, Return darf fehlen]

### 8.4 Technik
Glas im `<dialog>` materialisiert sich nur, wenn die Reihenfolge stimmt: `showModal()` → zwei Bilder warten → `lg-off` entfernen → erst jetzt Fokus setzen (verborgenes Glas nimmt keinen an). Schliessen: `lg-off` setzen → 320 ms → `close()`. Kein `opacity` auf Dialog oder Vorfahren, sonst bricht das Glas nichts mehr. Ein Menü aus einem Sheet hängt das Script selbst in den Dialog. Im `cancel`-Ereignis zuerst `LiquidGlass.menuOpen` prüfen, damit Escape nur das Menü schliesst. Fertige Funktionen: `openModal`, `closeModal`, `ask` in `beispiel.html`, `LiquidGlass.openMenu` in der Bibliothek.

## 9. Bauteile
Masse sind [eigene Entscheidung], ausser wo vermerkt. „Zeiger“ = `(pointer: fine)` ab 800 px.

### 9.1 Knöpfe
| Art | Klasse | Höhe | Fläche | Wofür |
|---|---|---|---|---|
| Hauptaktion auf Glasebene | `.lg[data-lg=tint]` | 44 | Farbglas: Grund × Akzent | eine je Ansicht |
| Glasknopf | `.lg` / `.lg.lg-icon` | 44 | Glas regular | Toolbar, schwebend |
| Gefüllt | `.ui-btn.primary` | 44, Zeiger 36 | `--accent-fill` | Hauptaktion im Inhalt |
| Grau | `.ui-btn` | 44, Zeiger 36 | `--fill-1` | zweite Wahl |
| Text | `.ui-btn.plain`, `.ui-link` | 44 Trefferhöhe | keine | „Alle Funde“ |
| Auf Foto | `.ui-btn.photo` | 44, Zeiger 36 | Weiss | Kopfbild |
| Zerstörend | `.ui-btn.danger` | 46 | `--danger-fill` | nur im Alert |
| Rund | `.ui-btn.round` | 44 | je nach Art | × und ✓ im Sheet |

Zustände für jeden Knopf: Ruhe · Hover (nur `@media (hover: hover)`) · gedrückt (**wächst** überall: 1.08 bei kleinen bis 1.04 bei breiten Knöpfen, federnd; Glas zusätzlich mit Licht; nie kleiner) · Fokus (3 px Ring) · gesperrt (45 %, `disabled`) · beschäftigt (Spinner statt Zeichen, Text „Wird gesichert…“, Breite bleibt). Wichtigkeit durch Stil, nicht durch Grösse. [Apple] Abstand etwa 12 px um umrandete, 24 px um randlose Ziele. [Apple]

### 9.2 Trefferflächen
Touch 44 × 44 px. [Apple: Standard iOS] Zeiger mindestens 28 × 28 px. [Apple: Standard macOS] Sichtbares darf kleiner sein, die Fläche nicht.

### 9.3 Schalter, Regler, Segment, Schrittknopf
- **Schalter** `.lg-switch`: nur in Listenzeilen, wirkt sofort; beim Ziehen färbt sich die Spur schon mit, der Wert zählt beim Loslassen. Beschriftung über `aria-labelledby`. [Apple: iOS-Regel] Zusätzliche Kontur (`--edge`), damit „aus“ auch auf Weiss 3:1 hat. [eigene Entscheidung]
- **Regler** `.lg-slider`: Wert steht als Zahl daneben, volle Zeilenbreite unter der Beschriftung. Ganz links ist die Spur leer, ganz rechts voll.
- **Segment** `.lg-tabs.lg-seg` (dieselbe Linse wie die Tab-Leiste): 2–5 gleich breite Substantive, filtert oder wechselt die Darstellung, löst nichts aus. [Apple] Auf dem Telefon volle Breite, auf dem Desktop 340 px rechts neben dem Titel.
- **Schrittknopf** `.ui-stepper`: zwei Felder je 48 × 36 in einer Zeile von mindestens 44 px, Wert sichtbar links daneben. [Apple: Wert daneben]

### 9.4 Karte `.ui-card`
Ganze Karte ist ein Link. Bild 16:10 mit 8 px Rand, darunter Headline und eine Zeile Subhead. Kein Schatten, kein Rahmen: Der Helligkeitssprung `--bg-1` → `--bg-2` reicht. Höchstens eine Zusatzinfo, kein Knopf in der Karte. Im Regal (`.ui-shelf`) ragt die nächste Karte sichtbar herein und zeigt, dass es weitergeht. [Apple: Weiterscrollen andeuten]

### 9.5 Zusatzleiste und Meldung `.ui-accessory`
52 px hohe Glaskapsel über den Tabs. Zwei Zeilen Text, beide in voller Tinte (`--lg-ink`, gemessen ≥ 6,9:1), die erste 600; ein grauer Knopf. Eine Meldung mit „Widerrufen“ bleibt, bis man sie schliesst oder widerruft: Bedienelemente verschwinden nicht nach Zeit. [Apple] `role="status"`.

## 10. Listen und Formulare
- **Gruppe** `.ui-list`: weisse Fläche, Radius 24. Titel darüber in Satzschreibung (Subhead 600), nie in VERSALIEN. [Apple] Hinweis darunter als Footnote.
- **Zeile** `.ui-row`: 52 px (Zeiger 44), Rand 16. Trennlinie beginnt am Text, nicht am Bild (`--row-indent`), und fehlt über der ersten Zeile.
- Aufbau: Vorschau 48 · Titel + Unterzeile · Wert (grau, rechts) · Zubehör. Ein Zubehör je Zeile: Pfeil führt tiefer, „…“ öffnet Aktionen, Schalter schaltet. [Apple: Bedeutungen von Pfeil und Info]
- Lange Namen brechen um; die Zeile wächst. Daten kurz: „Heute“, „20. Dez.“.
- Aktionen einer Zeile stehen hinter „…“. Wischen darf es zusätzlich geben, nie nur. [Apple]
- Auf breiten Flächen Listen mit mehr als drei Angaben als Tabelle: Kopf mit Substantiven, Zahlen rechtsbündig, sortierbar.

**Formular**
- Zeile = `label.ui-row.ui-field`: Beschriftung links 6,5 rem, Eingabe rechts; wird es eng, rutscht die Eingabe darunter. Beschriftung bleibt immer sichtbar. [Apple]
- Native Felder nutzen: `date`, `time`, `<select>`, `inputmode`, `autocomplete`. [abgeleitet]
- Vorausfüllen, was man weiss (Datum = heute). [Apple]
- Prüfen beim Verlassen, nicht beim Tippen. Fehler steht direkt unter der Gruppe, in Worten, mit `aria-describedby`. Fertig ist gesperrt, bis das Nötige da ist. [Apple]
- Auf Touch das erste Feld nicht von selbst fokussieren: Die Tastatur würde das Sheet verdecken. Mit Zeiger schon. [abgeleitet]

## 11. Bewegung
Apple nennt keine Zahlen. Alle Werte [eigene Entscheidung], Glaswerte aus Design Language 1.

| Vorgang | Dauer | Kurve | Token |
|---|---|---|---|
| Kleiner Titel, Farbwechsel im Knopf | 160 ms | ease | `--quick` |
| Drücken / loslassen, Glas und Inhalt: grösser und zurück | 460 ms | Feder | `--lg-move`, `--lg-spring` |
| Ansicht wechseln: einblenden + 8 px hoch | 240 ms | ease-out | `--view` |
| Scroll-Kante | 240 ms | ease | `--view` |
| Knopf wird Menü / zurück | ≈ 400 / 300 ms | Feder 230/25, 330/35 | im Script |
| Sheet hoch / runter | 480 / 320 ms | `--lg-settle` / beschleunigend | gleich |
| Alert, Glas erscheint aus 0.9 | 320 ms | ease | `--lg-lift` |
| Linse folgt dem Finger | ≈ 420 ms | Feder 300/26 | im Script |

- Schliessen ist schneller als Öffnen. Was von unten kommt, geht nach unten. [Apple: zweiter Satz]
- Nie auf eine Animation warten lassen: Eingaben gelten sofort. [Apple]
- Häufiges bleibt still. Tab-Wechsel zeigt nur die Linse und das kurze Einblenden. [Apple: Prinzip]
- Keine Bewegung beim Scrollen auftauchender Karten, keine Parallaxe, keine Dauerschleifen.
- `prefers-reduced-motion`: Verschiebung wird zur Überblendung oder entfällt, Federn aus, Sheet erscheint sofort. [Apple: Prinzip]

## 12. Rückmeldung, Laden, Leere
| Lage | Muster |
|---|---|
| < 300 ms | nichts zeigen [E] |
| Aufbau einer Ansicht | Platzhalter in echter Form (`.ui-skeleton`), Navigation sofort bedienbar |
| Dauer unbekannt | `.ui-spinner`, ohne „Lädt“; Vorleser bekommen `role="status"` mit Text |
| Dauer bekannt | `<progress class="ui-progress">` und Zahl oder Restzeit |
| Aktion im Knopf | Spinner im Knopf, Text im Passiv („Wird gesichert…“) |
| Erfolg | Ergebnis zeigt sich selbst (neue Zeile in der Liste); keine Meldung |
| Gelöscht | Zeile weg, Meldung mit „Widerrufen“ |
| Fehler am Feld | unter dem Feld |
| Fehler einer Ansicht | leerer Zustand mit Ursache und „Erneut versuchen“ |
| Nichts da | `.ui-empty`: Zeichen, was fehlt, was man tun kann, ein Knopf |

Von Kreis zu Balken wechseln ist zu vermeiden, Platzhalter und Inhalt haben dieselben Masse. [Apple: erstes; zweites E] Ziehen zum Aktualisieren ersetzt nie das automatische Aktualisieren. [Apple]

## 13. Texte
**Stimme:** ruhig, genau, mit „du“, ohne Ausrufezeichen. [eigene Entscheidung] Kein „wir“ in Fehlern, kein „Hoppla“. [Apple] Deutsche Rechtschreibung statt englischem Title Case. [abgeleitet]

| Ort | So | Nicht |
|---|---|---|
| Knopf | Tour starten | OK, Los! |
| Link | Alle Touren | Hier klicken |
| Menü | Als Tabelle sichern | Export |
| Alert-Titel | Alle Funde löschen? | Achtung! |
| Alert-Text | 5 Funde werden endgültig entfernt. Touren bleiben erhalten. | Bist du sicher? |
| Alert-Knöpfe | Abbrechen · Löschen | Nein · Ja |
| Fehler am Feld | Name eingeben, um den Fund zu speichern. | Ungültige Eingabe |
| Fehler einer Ansicht | Karte konnte nicht geladen werden. Prüfe die Verbindung. | Hoppla, da lief etwas schief |
| Leer | Noch keine Funde. Halte fest, was dir unterwegs begegnet. | Keine Daten |
| Suche leer | Keine Treffer für „xyz“. Schreibweise prüfen oder einen kürzeren Begriff versuchen. | 0 Ergebnisse |
| Schalter | Abends erinnern | Erinnerungsfunktion aktivieren |
| Hinweis | Der Fundort wird nur auf diesem Gerät gespeichert. | Wir schützen deine Privatsphäre |
| Beschäftigt | Wird gesichert… | Bitte warten |
| Berechtigung | Der Standort hält fest, wo du etwas gefunden hast. | Standort wird benötigt |

- Wichtigstes zuerst, ein Gedanke je Satz. Knöpfe: Verb, ein bis zwei Wörter im Alert. [Apple]
- Zahlen deutsch formatieren: `toLocaleString('de')`, „4,2 km“, geschütztes Leerzeichen vor Einheiten.
- Dieselbe Sache heisst überall gleich: „Fund“, nie auch „Eintrag“.

## 14. Zugänglichkeit
- **Kontrast:** Text 4,5:1, ab 24 px oder 18,66 px fett 3:1, Konturen von Bedienelementen 3:1. Auf Glas an der schlechtesten Stelle beim Scrollen messen, nicht im Ruhebild.
- **Tastatur:** Alles erreichbar. Reihenfolge im Dokument = Seitenleiste, Toolbar, Inhalt, Leiste unten. In Menüs Pfeile. Fokusring 3 px in `--accent`, 2–3 px Abstand, nie entfernen. Dialog hält den Fokus und gibt ihn zurück.
- **Semantik:** `nav`, `main`, `header`, eine `h1` je Ansicht, echte `button`/`a`/`input`. `aria-current` in der Navigation, `aria-expanded` an Menüknöpfen, `role="switch"`.
- **Zoom:** nie sperren. Bei 200 % Schrift bleibt alles lesbar und erreichbar; Leisten wachsen nicht mit. [Apple: nicht alles muss gleich wachsen]
- **Transparenz reduzieren:** Glas fast deckend, keine Brechung, Kante wird Fläche. Browser ohne diese Abfrage: Die Oberfläche muss auch mit normalem Glas die Kontrastwerte halten.
- **Mehr Kontrast:** eigene Farbwerte, Konturen an Gruppen, Karten, Knöpfen und Glas.
- **Erzwungene Farben** (Windows): Glas und Gruppen bekommen einen Rahmen.
- **Bilder:** Inhalt beschreiben, Schmuck `alt=""`. Diagramme mit Namen und Kernwert.
- **Links ↔ rechts:** logische Eigenschaften (`inline-start`), Regler und Pfeile spiegeln.

## 15. Tun und Lassen
**Tun**
- Mit Inhalt beginnen; eine Ansicht muss ohne Glas verständlich sein.
- Farbigen oder strukturierten Inhalt unter die Leisten lassen, damit das Glas etwas zu brechen hat.
- Einen Bildmoment pro App setzen (Kopfbild, Karte), den Rest ruhig halten.
- Kanten fluchten lassen: Toolbar-Rand = Seitenrand = Kartenrand.
- Jede sichtbare Bedienung funktionieren lassen, auch im Prototyp.

**Lassen**
- Karten aus Glas, Glas-Kopfzeile über volle Breite, Glas in Glas.
- Farbverläufe als Schmuck, Leuchten, grosse Schatten unter Karten.
- Zwei getönte Knöpfe nebeneinander; Akzentfarbe für Überschriften.
- Nachgebaute Fensterknöpfe, Statusleisten, Geräterahmen, Apple-Logo, SF-Dateien.
- Texte über Kapiteln wie „ENTDECKE“; Abzeichen an allem; Statistikfelder ohne Frage dahinter.
- Alerts für Erfolg, Meldungen mit Zeitablauf, Bestätigung bei Widerrufbarem.

## 16. Drei Rezepte
### 16.1 Medien-App (Musik, Fotos, Podcasts)
```
Telefon                              Desktop
┌ [Zurück]           [Gruppe] [+] ┐  ┌─────────┐ [Zurück]   Titel   [Gruppe] [Neu]
│  Kopfbild randlos, Large Title  │  │ Suche   │ Kopfbild läuft unter die Leiste
│  Abschnitt ▸ Regal mit Karten   │  │ Bereiche│ Raster 3–4 Karten
│  Abschnitt ▸ Liste mit Vorschau │  │ ─ Listen│ Tabelle: Titel, Länge, Datum
│ ( Läuft gerade      ▶  ⏭ )      │  │         │      ( Läuft gerade  ▶ ⏭ )
└ ( Tab Tab Tab Tab )  ( Suche )  ┘  └─────────┘
```
- Läuft gerade: `.ui-accessory` mit Bild 40 px, Titel, zwei Zeichen. Antippen öffnet ein hohes Sheet.
- Vollbild-Wiedergabe: Bild oder Film füllt alles. Dort **nur** Clear mit `data-lg-dim`: drei runde Knöpfe 84 / 120 / 84 px, Schliessen oben führend. Regler liegen flach auf der Abdunkelung.
- Nur-dunkel ist hier erlaubt. [Apple: immersive Medien] Akzent aus der Marke, nicht aus dem Cover, sonst wechselt die Bedeutung.
- Nicht von selbst mit Ton starten. [Apple]

### 16.2 Einstellungen
```
Einstellungen                        Large Title, Spalte max. 640 px
Aufzeichnung                         .ui-list-title
┌ Standort merken            (●) ┐   .ui-row + .lg-switch, wirkt sofort
└ Abends erinnern            (○) ┘
Der Fundort bleibt auf dem Gerät.    .ui-list-note: was bei „an“ passiert
Karten
┌ Einheit         Kilometer  ⌃⌄ ┐    natives select
└ Speicher            2,0 GB     ┘    Regler darunter, volle Breite
┌ Alle Daten löschen…            ┐    eigene Gruppe, roter Text, dann Alert
```
- Kein „Sichern“: Änderungen gelten sofort. Häufiges oben, Endgültiges unten in eigener Gruppe.
- Ab etwa sieben Gruppen in Unteransichten teilen; auf dem Desktop links Liste, rechts Inhalt.
- Kein Schalter für Hell/Dunkel. Aufgabenbezogenes (Sortierung) gehört in die Ansicht, nicht hierher. [Apple]
- Der Akzent erscheint nur in Reglern und Links, Toolbar ohne Hauptaktion.

### 16.3 Landingpage
```
[Name]        Funktionen  Preise  Hilfe        [Laden]    Text-Glas mittig, Hauptaktion getönt und getrennt
┌ .ui-bleed, 80–100svh ──────────────────────────────┐
│ Ein Satz, der den Nutzen nennt   (Title bis 64 px)  │
│ Eine Zeile dazu. [Laden]  Film ansehen              │
└─────────────────────────────────────────────────────┘
Abschnitt: grosses Bild + 2 Sätze, Text max. 65ch        Abstand 96–160 px
Abschnitt: drei Beispiele im Einsatz (keine Icon-Kästchen)
Preise als .ui-list · Fragen als <details> in .ui-list · Fusszeile Footnote
```
- Glas gibt es nur in der Kopfzeile, sonst nirgends. Einzige Ausnahme: der Wiedergabeknopf auf einem Film (Clear, dann Kopfzeile ausblenden).
- Überschrift: `font: 700 clamp(2.125rem, 6vw, 4rem)/1.08`. Das liegt über Apples Textstilen und gilt nur für Marketingseiten. [eigene Entscheidung]
- Telefon: Kopfzeile behält Name, Menükreis und Hauptaktion; keine Tab-Leiste, weil es keine App-Bereiche gibt.
- Die gleiche Hauptaktion höchstens dreimal auf der Seite, immer mit demselben Wort. Jeder Bildschirm hat einen Gedanken.
- Keine Bewegung beim Scrollen nötig; wenn doch, dann ein Bild, das den Ablauf erklärt.

## 17. Entschiedene Widersprüche
| Widerspruch | Entscheidung | Grund |
|---|---|---|
| 44 pt „allgemeine Regel“ gegen 28 pt „Minimum“ (Apple/Apple) | Touch 44, Zeiger mindestens 28 | je Quelle der jeweilige Standard; das Minimum ist kein Ziel |
| Kontrast: Apple lässt 3:1 ab 18 pt und für alles Fette zu, WCAG strenger, Dark-Mode-Seite wünscht 7:1 | WCAG als Boden; `--label-1` überall und `--label-2` im Dunkeln auf `--bg-1`/`--bg-2` ≥ 7:1 | 17 px fett ist im Browser nicht „gross“ |
| Action Sheet: Abbrechen unten (HIG) gegen am Auslöser verankert (neues Design) | verankert, mit ausdrücklicher Gegenwahl als letzter Zeile; Klick daneben zählt als Abbrechen | neuere Quelle, kürzerer Weg |
| Alert nach bewusst gewähltem Löschen: laut Apple ohne roten Stil und mit Return bestätigbar; Knopf-Seite: Zerstörendes nie als Hauptknopf | rot, kein Standardknopf | nur für Endgültiges gibt es hier überhaupt einen Alert; bewusste Abweichung |
| Menü-Zeichen: „sparsam“ gegen neues Design mit Zeichen | alle in der Gruppe oder keine, nur eindeutige | erfüllt beides |
| Glas nie in der Inhaltsebene, aber Schalter und Regler werden Glas | nur während der Berührung; gilt auch fürs Segment | von Apple als Ausnahme genannt, Segment laut WWDC |
| Kein Glas auf Glas, aber Menüs wachsen aus Leisten und Sheets | Verbot gilt je Fläche; eine neue Präsentation darf darüber liegen | sonst wären Menüs unmöglich |
| Nur ein Modal zugleich, aber Rückfrage im Sheet nötig | Rückfrage als Action Sheet am ×, kein zweiter Dialog | bleibt im Kontext |
| Body 17 (iOS) gegen 13 (macOS) | 17 am Telefon, 15 bei Zeiger ab 800 px | Browserfenster stehen weiter weg als ein Telefon, 13 ist im Web zu klein |
| macOS: kleine Controls eckig-rund, iOS: Kapsel | überall Kapsel | eine Formensprache; dichte Profi-Werkzeuge dürfen Radius 8 nehmen |
| iPad: Tab-Leiste oben, Mac: Seitenleiste | ab 800 px Seitenleiste | gleiche Funktion, weniger Varianten |
| Cursor: Apple Pfeil auf Knöpfen, Web Hand | Hand | im Browser gewohnt; das Material setzt sie bereits |
| Tab erreicht bei Apple nur Inhalte, im Web alles | alles fokussierbar | WCAG, Vollzugriff per Tastatur |
| Haptik | entfällt; Licht im Glas und sofortige Zustandsänderung | iOS Safari bietet sie nicht verlässlich |
| Scroll-Kante: eine je Ansicht, aber Leisten oben und unten | nur oben | unten trägt das Glas; gemessen ≥ 4,5:1 |
| Transienter Hinweis (Web-Gewohnheit) gegen „nichts nach Zeit ausblenden“ | Meldung bleibt bis zur Handlung | Apple, dazu Vorleser und Motorik |
| Systemfarbe Blau (0 136 255): Weiss darauf nur 3,5:1 | Fläche `#175fd6` | als Farbglas über Weiss die reine Farbe, also ≥ 5:1 |

## 18. Prüfliste
Je Punkt 0–10. **10** erfüllt und nichts zu verbessern · **7** kleine Abweichung · **4** Regel erkennbar, aber gebrochen · **0** fehlt. **Ziel: Schnitt ≥ 8,5, keiner unter 7.** Prüfen bei 390 × 844 und 1280 × 800, hell und dunkel.

| # | Kriterium | So messen | 10 heisst |
|---|---|---|---|
| 1 | Ebenen | Glas ausschalten (`.lg::before{display:none}`): Inhalt noch vollständig? Glas im Inhalt zählen | 0 Glas im Inhalt, 0 Glas auf Glas |
| 2 | Sparsamkeit | sichtbare Glaskörper und Tönungen zählen | ≤ 6 Körper, ≤ 1 Tönung |
| 3 | Hierarchie | Bild auf 25 % verkleinern | Titel, Hauptinhalt, Hauptaktion in dieser Reihenfolge erkennbar |
| 4 | Ausrichtung | senkrechte Linien am Seitenrand ziehen | Toolbar, Titel, Karten, Listen fluchten auf 1 px |
| 5 | Radien | innen = aussen − Abstand nachrechnen | alle Paare aus 3.4 stimmen |
| 6 | Schrift | Grössen auslesen | nur Tabellenstile, keine < 11 px, eine `h1` |
| 7 | Farbe | alles Akzentfarbene anklicken | alles davon ist bedienbar oder ausgewählt |
| 8 | Kontrast | schlechteste 2 % der Pixel hinter Text, 5 Scrollpositionen | ≥ 4,5:1 bzw. 3:1 überall |
| 9 | Navigation | Tab ↔ Seitenleiste, Zurück, Adresse, Scrollposition | alles gleich erreichbar, Zurück stimmt immer |
| 10 | Präsentation | Sheet, Menü, Alert je öffnen, mit Escape und Klick schliessen | Herkunft sichtbar, Fokus kehrt zurück, nichts geht verloren |
| 11 | Zustände | leer, keine Treffer, Fehler, langer Text, gesperrt | alle gestaltet, nichts überlappt |
| 12 | Breiten | 320, 390, 700, 800, 1280, 1920 | kein waagrechtes Scrollen, keine Lücken |
| 13 | Grosse Schrift | `html{font-size:200%}` | nichts abgeschnitten, alles erreichbar |
| 14 | Tastatur | Maus weglegen, Hauptaufgabe erledigen | geht, Reihenfolge logisch, Ring immer sichtbar |
| 15 | Einstellungen | Bewegung, Transparenz, Kontrast, Systemwechsel im Betrieb | jede wirkt, nichts blinkt oder bleibt hell |
| 16 | Bewegung | Zeiten nach Kapitel 11, schnell doppelt tippen | nichts wartet, nichts springt |
| 17 | Texte | jeden Knopf ohne Umfeld lesen | Verb und Ziel klar, kein Muster aus der „Nicht“-Spalte |
| 18 | Eigenes Gesicht | Name abdecken: Welche App ist das? | ein klarer Bildgedanke, keine Bauteilschau |
| 19 | Sauberkeit | Konsole, Netzwerk | keine Fehler, nichts von aussen geladen, keine Apple-Marken |

Für das Glas selbst gilt zusätzlich die Prüfliste in Design Language 1, Kapitel 12.

## 19. Grenzen
- Volle Lichtbrechung gibt es in Chromium. Safari ab 26.4 bricht Knöpfe und Platten über Flächen mit `data-lg-mirror` sowie offene Menüs und die gezogene Linse; Leisten, Seitenleiste und Sheets zeigen dort Unschärfe, Sättigung und Glanzkante, ebenso alles in Firefox. Übersicht in Design Language 1, Kapitel 11. Auf einem echten iPhone nicht geprüft. Die Regeln hier hängen nicht davon ab.
- Der Ton des Glases kommt aus `data-lg-bg` oder dem Systemthema, nicht aus den Pixeln darunter.
- Bei reiner Schriftvergrösserung (nicht Seitenzoom) bleiben Tab-Titel und Glasknopf-Text in px.
- Das Verhalten (Dialog, Verlauf, Suche) steckt im Script von `beispiel.html`, nicht in einer Bibliothek. In Frameworks die Abläufe aus Kapitel 7 und 8 übernehmen, nach dem Einfügen `LiquidGlass.init(element)` aufrufen und ein `.lg` nie als direktes Kind eines Behälters entfernen, sondern samt Hülle.
- Die Grundlage der Apple-Regeln ist Stand 22.12.2026. Apple ändert Werte ohne Ankündigung.
