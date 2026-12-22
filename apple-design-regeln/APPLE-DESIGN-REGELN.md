# Apple-Design-Regeln für Web-Oberflächen

Nachschlagewerk für Design Language 2 (Liquid Glass + Apple Interface Design). Die Optik des Glases steht in `../design-language-1-liquid-glass/DESIGN-LANGUAGE.md`; hier stehen die Regeln der Oberfläche. Quellen abgerufen am 22.12.2026, Inhalte sinngemäss wiedergegeben.

**Kennzeichnung**
- **[Apple]** von Apple ausgesagt (HIG, „Adopting Liquid Glass“, WWDC25).
- **[beobachtet]** an einer Darstellung gesehen. In diesem Dokument nicht verwendet: Alle Aussagen stammen aus Text.
- **[abgeleitet]** eigene Übertragung auf das Web, nicht von Apple.
- **⛔ Web** lässt sich nicht übertragen; danach steht die Alternative.

**Einheiten:** Apple rechnet in pt. Für das Web gilt hier 1 pt = 1 CSS-px **[abgeleitet]**.

**Quellbasis:** `HIG/x` steht für `https://developer.apple.com/design/human-interface-guidelines/x`.

## 1. Designprinzipien

Die HIG nennt acht Prinzipien (laut Änderungsprotokoll am 08.06.2026 wieder eingeführt):

| Prinzip | Regel [Apple] | Prüffrage [abgeleitet] |
|---|---|---|
| Purpose | Baue etwas Sinnvolles. Konzentriere dich auf die wichtigsten Funktionen. | Wozu dient diese Seite? |
| Agency | Lass Menschen auf ihre Art handeln. Geführte Abläufe müssen verlassbar, Fehler umkehrbar sein. | Komme ich ohne Verlust zurück? |
| Responsibility | Handle im Interesse der Nutzer. Sammle nur Nötiges, erkläre es. | Weiss man, was mit den Daten passiert? |
| Familiarity | Baue auf Bekanntem auf. Gleiches sieht gleich aus und verhält sich gleich. | Verhält sich das wie überall? |
| Flexibility | Passe dich Geräten, Eingaben und Fähigkeiten an. Behalte den Kontext beim Umbrechen. | Geht es per Tastatur, Touch, Vorlesen? |
| Simplicity | Sei klar. Jedes Element verdient seinen Platz. Einfachheit ist nicht Minimalismus. | Was kann weg? |
| Craft | Achte auf jedes Detail und halte die Oberfläche aktuell. | Stimmen Bewegung, Wort, Abstand? |
| Delight | Mach es menschlich. Freude ist keine Dekoration und darf die Aufgabe nicht stören. | Hilft der Effekt oder stört er? |

- Gib bei jeder Aktion klare Rückmeldung und zeige, wann etwas verfügbar ist. [Apple]

Quelle: HIG/design-principles

## 2. Layout

### 2.1 Hierarchie und Gruppierung [Apple]
- Setze das Wichtigste nach oben und an die führende Seite (Leserichtung).
- Richte Elemente aus; Einrückung bedeutet Unterordnung.
- Gruppiere mit Weissraum, Formen oder Trennlinien.
- Zeige Details schrittweise (Aufklappen, Menüs, Unteransichten).
- Trenne Bedienelemente sichtbar vom Inhalt: Liquid Glass plus Scroll-Kanteneffekt statt einer deckenden oder halbdeckenden Fläche unter den Controls.
- Führe Vollflächen-Inhalt bis an den Rand, auch unter Leisten und Seitenleiste. Verdeckt die Seitenleiste Wichtiges, spiegle und verwische den Bildrand darunter („background extension“). Text und Controls liegen darüber und werden nicht mitgespiegelt.

### 2.2 Anpassung und Grössenklassen
- Entscheide nach verfügbarem Platz, nicht nach Gerätetyp oder Ausrichtung. [Apple]
- Es gibt je Richtung zwei Grössenklassen: compact und regular. Alle Kombinationen können vorkommen. [Apple]
- Ändere mit der Grösse nie den Funktionsumfang, nur wie viel davon sichtbar ist (z. B. Tab-Leiste wird Seitenleiste, Rest ins Überlaufmenü). [Apple]
- Teste zuerst das grösste und das kleinste Layout; plane längere Texte, Rechts-nach-links und grosse Schrift ein. [Apple]
- Staple bei grosser Schrift nebeneinanderliegende Elemente; lass Zeilen in die Höhe wachsen; reduziere Spalten. [Apple]
- Ändere nie das Seitenverhältnis von Hintergrundbildern, skaliere füllend. [Apple]
- Breakpoints nennt Apple keine. Lege sie nach dem Inhalt fest und nutze Container Queries. [abgeleitet]

### 2.3 Ränder, Safe Areas, Raster
- Halte Safe Areas und System-Ränder ein. [Apple] Web: `viewport-fit=cover` und `env(safe-area-inset-*)`. [abgeleitet]
- Begrenze die Textbreite für Lesbarkeit (System-„readable guides“). [Apple] Eine Zahl nennt die HIG nicht.
- **Die HIG nennt für iOS, iPadOS und macOS keine Randbreiten, kein 8-pt-Raster und keine Spaltenzahl.** Zahlen dafür sind eigene Entscheidungen. [abgeleitet]
- Feste Zahlen gibt es für tvOS (60 pt oben/unten, 80 pt seitlich) und visionOS (Mittelpunkte von Buttons mindestens 60 pt auseinander). [Apple] Für das Web nicht massgeblich.
- macOS: Nichts Wichtiges an den unteren Fensterrand. [Apple]

### 2.4 Konzentrische Formen [Apple]
- Drei Formtypen: **fest** (konstanter Radius), **Kapsel** (Radius = halbe Höhe), **konzentrisch** (Radius = Elternradius − Innenabstand).
- Verschachtelte Ecken teilen denselben Mittelpunkt. Zu spitze oder ausgestellte Innenecken sind ein Fehler.
- Telefon: Kapsel mit zusätzlichem Rand nahe der Bildschirmkante. Tablet/Desktop: konzentrisch zur Fensterkante.
- Komponente mit und ohne Container: konzentrischer Radius mit festem Ersatzwert.
- Zentriere mathematisch, korrigiere optisch, wo es nötig ist.
- Dichte Desktop-Oberflächen: kleine und mittlere Controls als abgerundetes Rechteck, grosse und extragrosse als Kapsel.
- Web: `--r-inner: calc(var(--r-outer) - var(--pad))`. [abgeleitet]

Quellen: HIG/layout · https://developer.apple.com/videos/play/wwdc2025/356/ · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 3. Typografie

### 3.1 Schrift
- Apple-Systemschriften: SF Pro (iOS, iPadOS, macOS, tvOS, visionOS), SF Compact (watchOS), SF Mono, New York (Serif). [Apple]
- ⛔ Web: **SF-Schriftdateien nicht einbetten oder ausliefern.** Die auf developer.apple.com/fonts angezeigte Lizenz erlaubt SF nur für UI-Mockups für Apple-Systeme und verbietet das Einbetten in Software oder Produkte. [Apple] Alternative: System-Stack, der auf Apple-Geräten die dort installierte Schrift nutzt [abgeleitet]:
  `font-family: -apple-system, BlinkMacSystemFont, system-ui, "Segoe UI", Roboto, sans-serif;`
  Serif: `ui-serif, Georgia, serif`; Mono: `ui-monospace, Menlo, Consolas, monospace`.
- Nutze wenige Schriftfamilien. Eigene Markenschrift eher für Überschriften, Systemschrift für Fliesstext und Kleingedrucktes. [Apple]
- Nimm Regular, Medium, Semibold, Bold. Vermeide Ultralight, Thin, Light. [Apple]
- Typografie im neuen Design: in Schlüsselmomenten (Alerts, Onboarding) kräftiger und linksbündig. [Apple]

### 3.2 Grundgrössen [Apple]

| Plattform | Standard | Minimum |
|---|---|---|
| iOS, iPadOS | 17 pt | 11 pt |
| macOS | 13 pt | 10 pt |
| tvOS | 29 pt | 23 pt |
| visionOS | 17 pt | 12 pt |
| watchOS | 16 pt | 12 pt |

### 3.3 Textstile iOS/iPadOS (Stufe „Large“, Standard)

Grösse, Gewicht, Zeilenhöhe, betont: [Apple]. Tracking: Apples SF-Pro-Tabelle für die jeweilige Grösse.

| Stil | Gewicht | pt | Zeilenhöhe | betont | Tracking pt (1/1000 em) |
|---|---|---|---|---|---|
| Large Title | Regular | 34 | 41 | Bold | +0.40 (+12) |
| Title 1 | Regular | 28 | 34 | Bold | +0.38 (+14) |
| Title 2 | Regular | 22 | 28 | Bold | −0.26 (−12) |
| Title 3 | Regular | 20 | 25 | Semibold | −0.45 (−23) |
| Headline | Semibold | 17 | 22 | Semibold | −0.43 (−26) |
| Body | Regular | 17 | 22 | Semibold | −0.43 (−26) |
| Callout | Regular | 16 | 21 | Semibold | −0.31 (−20) |
| Subhead | Regular | 15 | 20 | Semibold | −0.23 (−16) |
| Footnote | Regular | 13 | 18 | Semibold | −0.08 (−6) |
| Caption 1 | Regular | 12 | 16 | Semibold | 0 (0) |
| Caption 2 | Regular | 11 | 13 | Semibold | +0.06 (+6) |

### 3.4 Textstile macOS

| Stil | Gewicht | pt | Zeilenhöhe | betont | Tracking pt |
|---|---|---|---|---|---|
| Large Title | Regular | 26 | 32 | Bold | +0.22 |
| Title 1 | Regular | 22 | 26 | Bold | −0.26 |
| Title 2 | Regular | 17 | 22 | Bold | −0.43 |
| Title 3 | Regular | 15 | 20 | Semibold | −0.23 |
| Headline | **Bold** | 13 | 16 | Heavy | −0.08 |
| Body | Regular | 13 | 16 | Semibold | −0.08 |
| Callout | Regular | 12 | 15 | Semibold | 0 |
| Subheadline | Regular | 11 | 14 | Semibold | +0.06 |
| Footnote | Regular | 10 | 13 | Semibold | +0.12 |
| Caption 1 | Regular | 10 | 13 | Medium | +0.12 |
| Caption 2 | Medium | 10 | 13 | Semibold | +0.12 |

- macOS unterstützt kein Dynamic Type. [Apple]

### 3.5 Dynamic Type (iOS)
Body je Stufe, Grösse/Zeilenhöhe [Apple]:

| xS | S | M | **L** | xL | xxL | xxxL | AX1 | AX2 | AX3 | AX4 | AX5 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 14/19 | 15/20 | 16/21 | **17/22** | 19/24 | 21/26 | 23/29 | 28/34 | 33/40 | 40/48 | 47/56 | 53/62 |

- Large Title läuft von 31 pt (xS) bis 60 pt (AX5); Caption 2 von 11 pt bis 40 pt. [Apple]
- Ermögliche Vergrösserung um mindestens 200 % (watchOS 140 %). [Apple]
- Skaliere auch bedeutungstragende Icons mit. Kürze bei grosser Schrift möglichst nichts; behalte die Reihenfolge der Hierarchie. [Apple]
- Nicht alles muss gleich wachsen (z. B. Tab-Titel weniger als Inhalt). [Apple]
- Enge Zeilenabstände nie bei drei oder mehr Zeilen; weite Abstände bei breiten Spalten und langen Texten. [Apple]
- Web: Grössen in `rem`, Zeilenhöhe einheitenlos, Zoom nie sperren, bei 200 % prüfen. Auf iOS Safari koppelt `font: -apple-system-body` an Dynamic Type (vor Einsatz testen). [abgeleitet]
- Tracking: In laufenden Apps passt die Systemschrift es selbst an; die Tabellen dienen Mockups. [Apple] Web: SF-Werte nie auf Segoe UI oder Roboto übertragen; `letter-spacing` nur nach Sichtprüfung setzen. [abgeleitet]

Quellen: HIG/typography · HIG/accessibility · https://developer.apple.com/fonts/ · https://developer.apple.com/videos/play/wwdc2025/356/

## 4. Farbe

### 4.1 Regeln [Apple]
- Eine Farbe, eine Bedeutung. Die Farbe für „antippbar“ nie auch für reinen Text.
- Information nie nur über Farbe: zusätzlich Text, Form oder Icon.
- Jede eigene Farbe braucht hell, dunkel und je eine Variante für erhöhten Kontrast. Auch Ein-Modus-Apps liefern hell und dunkel, damit Glas sich anpassen kann.
- Nutze semantische Farben nach Zweck (Trennlinienfarbe nie als Text usw.).
- Bei buntem Inhalt: Leisten monochrom halten.
- Kulturelle Bedeutungen prüfen.
- Systemfarben nicht fest verdrahten; die Werte sind Referenz und können sich ändern.
- Web: Ohne System-API als CSS-Tokens ablegen, an einer Stelle pflegbar. [abgeleitet]

### 4.2 Systemfarben (RGB) [Apple]

| Name | hell | dunkel | hell, erh. Kontrast | dunkel, erh. Kontrast |
|---|---|---|---|---|
| Red | 255 56 60 | 255 66 69 | 233 21 45 | 255 97 101 |
| Orange | 255 141 40 | 255 146 48 | 197 83 0 | 255 160 86 |
| Yellow | 255 204 0 | 255 214 0 | 161 106 0 | 254 223 67 |
| Green | 52 199 89 | 48 209 88 | 0 137 50 | 74 217 104 |
| Mint | 0 200 179 | 0 218 195 | 0 133 117 | 84 223 203 |
| Teal | 0 195 208 | 0 210 224 | 0 129 152 | 59 221 236 |
| Cyan | 0 192 232 | 60 211 254 | 0 126 174 | 109 217 255 |
| Blue | 0 136 255 | 0 145 255 | 30 110 244 | 92 184 255 |
| Indigo | 97 85 245 | 109 124 255 | 86 74 222 | 167 170 255 |
| Purple | 203 48 224 | 219 52 242 | 176 47 194 | 234 141 255 |
| Pink | 255 45 85 | 255 55 95 | 231 18 77 | 255 138 196 |
| Brown | 172 127 94 | 183 138 102 | 149 109 81 | 219 166 121 |

### 4.3 Graustufen iOS/iPadOS (RGB) [Apple]

| Name | hell | dunkel | hell, erh. Kontrast | dunkel, erh. Kontrast |
|---|---|---|---|---|
| Gray | 142 142 147 | 142 142 147 | 108 108 112 | 174 174 178 |
| Gray 2 | 174 174 178 | 99 99 102 | 142 142 147 | 124 124 128 |
| Gray 3 | 199 199 204 | 72 72 74 | 174 174 178 | 84 84 86 |
| Gray 4 | 209 209 214 | 58 58 60 | 188 188 192 | 68 68 70 |
| Gray 5 | 229 229 234 | 44 44 46 | 216 216 220 | 54 54 56 |
| Gray 6 | 242 242 247 | 28 28 30 | 235 235 240 | 36 36 38 |

### 4.4 Semantische Rollen [Apple]
- **Hintergründe iOS:** zwei Sätze, `system…` und `systemGrouped…` (für gruppierte Listen), je primary (Ansicht), secondary (Gruppe), tertiary (Gruppe in Gruppe).
- **Vordergrund iOS:** label, secondary, tertiary, quaternary label; placeholder; separator (durchscheinend), opaque separator; link.
- **macOS zusätzlich u. a.:** Akzentfarbe des Systems, Fensterhintergrund, Control-Farben, Auswahl (aktives/inaktives Fenster), Fokusring, Gitter- und Trennfarben.
- macOS: Die vom Nutzer gewählte Akzentfarbe ersetzt die App-Farbe (ausser bei „multicolor“; fest gefärbte Sidebar-Icons bleiben).
- **RGB-Werte für diese semantischen Farben stehen nicht in der HIG.** Web [abgeleitet]: eigene Tokens `--label-1…4`, `--bg-1…3`, `--separator`, `--link` anlegen, Werte selbst wählen und Kontrast messen; `AccentColor`/`CanvasText` sind mögliche System-Anker.

### 4.5 Farbe auf Glas [Apple]
- Glas hat von sich aus keine Farbe. Färbe sparsam: Status und Hauptaktion.
- Hauptaktion: den **Hintergrund** färben, nicht Symbol oder Text. Nicht mehrere Controls einfärben.
- Kleine Elemente (Leisten) wechseln je nach Untergrund zwischen hell und dunkel; Zeichen darauf sind monochrom. Grosse (Seitenleiste) sind deckender.
- Markenfarbe lieber in den Inhalt; er scheint durch das Glas. Im Ruhezustand darf Inhalt die Controls nicht unlesbar machen.

### 4.6 Kontrast
- Apples Accessibility-Tabelle (aus WCAG AA, im Accessibility Inspector): bis 17 pt **4.5:1**; 18 pt **3:1**; fett, jede Grösse, **3:1**. [Apple]
- Dark Mode: mindestens 4.5:1; für eigene Farben, besonders kleine Schrift, **7:1** anstreben. [Apple]
- ⛔ Web: Apples 18-pt- und Fett-Schwellen nicht als 18 px übernehmen. Nutze WCAG: 3:1 erst ab 24 px oder 18.66 px fett, sonst 4.5:1; Bedienelement-Grenzen 3:1. [abgeleitet, WCAG hier nicht geöffnet]
- Erfüllt der Standard das nicht, muss mindestens „erhöhter Kontrast“ es erfüllen: `@media (prefers-contrast: more)`. [Apple / CSS abgeleitet]
- Bilder mit Farbprofil; sRGB als Basis, P3 für Geräte mit weitem Farbraum (`@media (color-gamut: p3)`). [Apple / CSS abgeleitet]

Quellen: HIG/color · HIG/accessibility · HIG/dark-mode

## 5. Materialien und Liquid Glass

- Zwei Materialfamilien: **Liquid Glass** (Funktionsebene: Controls und Navigation) und **Standardmaterialien** (Struktur innerhalb der Inhaltsebene). [Apple]
- **Kein Liquid Glass in der Inhaltsebene.** Ausnahme: kurzlebige Zustände von Schiebereglern und Schaltern während der Bedienung. [Apple]
- Setze Glas sparsam ein, nur für die wichtigsten funktionalen Elemente. [Apple]
- Kein Glas auf Glas. Auf Glas nur Füllungen, Transparenz und Vibrancy. [Apple]
- **Regular:** verwischt und regelt die Helligkeit; für Textreiches (Alerts, Seitenleisten, Popover) und alles mit Lesbarkeitsrisiko. Standard. [Apple]
- **Clear:** nur wenn (1) über medienreichem Inhalt, (2) der Inhalt eine Abdunkelung verträgt, (3) Zeichen darauf kräftig und hell sind. Bei hellem Grund dunkle Schicht mit **35 %** erwägen. [Apple]
- Regular und Clear nicht mischen. Clear passt sich nicht an. [Apple]
- Scroll-Kanteneffekt nur hinter schwebenden Elementen, nie als Dekoration; höchstens einer pro Ansicht (bei Split Views je Spalte, gleiche Höhe). [Apple]
- Bevorzuge den automatischen Stil. „soft“ ist der übliche (v. a. iOS), „hard“ für dichte Leisten, Text ohne Glas und fixierte Tabellenköpfe (v. a. macOS). Stile nicht mischen oder stapeln. [Apple]
- Entferne eigene Hintergründe und Rahmen von Leisten, Sheets, Popovern; Hierarchie entsteht durch Layout und Gruppierung. [Apple]
- Glaselemente nicht drängen oder überlappen. Zusammengehörige in einen gemeinsamen Container (sie teilen die Abtastfläche und können verschmelzen). [Apple]
- Standardmaterialien (iOS): ultra-thin, thin, regular, thick. Dicker = mehr Kontrast, dünner = mehr Kontext. Wähle nach Zweck, nicht nach Farbwirkung. Quaternary-Label nicht auf thin/ultra-thin. [Apple]
- Teste mit reduzierter Transparenz, erhöhtem Kontrast, reduzierter Bewegung und der Glas-Einstellung des Nutzers. [Apple]
- Web: `@media (prefers-reduced-transparency: reduce)` (nicht überall unterstützt, deshalb auch ohne sie lesbar bleiben); ohne `backdrop-filter` deckende Ersatzfläche. [abgeleitet]
- ⛔ Web: Die System-APIs (glassEffect, UIGlassEffect) gibt es nicht; die Nachbildung folgt Design Language 1. [abgeleitet]

Quellen: HIG/materials · HIG/color · HIG/scroll-views · https://developer.apple.com/videos/play/wwdc2025/219/ · https://developer.apple.com/videos/play/wwdc2025/323/ · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 6. Dark Mode

- Folge der Systemeinstellung. **Kein eigener App-Schalter für das Erscheinungsbild.** [Apple] Web: `color-scheme: light dark` und `prefers-color-scheme`. Falls ein Schalter verlangt ist: Voreinstellung „System“. [abgeleitet]
- Auch der automatische Wechsel während der Nutzung muss funktionieren. [Apple]
- Dunkel ist keine Invertierung: dunklere Hintergründe, hellere Vordergründe. [Apple]
- Zwei Hintergrundebenen: **base** (hinten) und **elevated** (heller, für Popover, Sheets, Fenster davor). [Apple]
- Prüfe zusätzlich Dark Mode mit erhöhtem Kontrast und reduzierter Transparenz, einzeln und zusammen. [Apple]
- Weisse Bildhintergründe leicht abdunkeln. Icons und Bilder in beiden Modi prüfen, sonst getrennte Varianten (`<picture>`). [Apple / abgeleitet]
- Nur-dunkel ist in seltenen Fällen richtig (immersive Medien). [Apple]
- macOS „desktop tinting“ (nur bei Akzentfarbe Graphit): ⛔ Web, weglassen. [Apple / abgeleitet]

Quelle: HIG/dark-mode

## 7. Icons, SF Symbols, App-Icons

### 7.1 Oberflächen-Icons [Apple]
- Stark vereinfacht, vertraute Metapher, ein Begriff je Icon.
- Einheitlich in Grösse, Detail, Strichstärke, Perspektive; Gewicht passend zum Text daneben.
- Optisch zentrieren. Vektorformat (SVG/PDF). Textalternative für jedes Icon.
- Text im Icon nur, wenn unverzichtbar. Keine Nachbildungen von Apple-Hardware.
- Standardbedeutungen (Symbolnamen als Vorlage): Suchen Lupe; Teilen Quadrat mit Pfeil hoch; Löschen Papierkorb; Schliessen/Abbrechen ×; Fertig Häkchen; Mehr Ellipse; Hinzufügen +; Bearbeiten/Umbenennen Stift; Verfassen Quadrat mit Stift; Filter drei abnehmende Linien; Konto Person im Kreis.

### 7.2 SF Symbols
- 9 Gewichte, 3 Skalierungen (small, medium, large); Darstellungsarten monochrome, hierarchical, palette, multicolor; Varianten outline, fill, slash, enclosed. [Apple]
- Tab-Leiste: gefüllte Variante; Toolbar und Listen: Umriss. Füllung kann Auswahl anzeigen. [Apple]
- Animationen (Appear, Bounce, Pulse, Replace, Wiggle, Breathe, Rotate, Draw u. a.) sparsam und nur mit Zweck. [Apple]
- Apple verbietet Symbole (auch verwechselbar ähnliche) in App-Icons, Logos und Markennutzung. [Apple]
- ⛔ Web: **SF Symbols nicht in Websites verwenden.** Sie sind für Apple-Plattformen lizenziert (vollständiger Lizenztext hier nicht geöffnet, als Vorsichtsregel behandeln). Alternative: frei lizenzierter SVG-Satz (z. B. Lucide, Phosphor, Material Symbols; Lizenz selbst prüfen) oder eigene Icons, nicht von SF abgepaust. [abgeleitet]

### 7.3 App-Icons (für PWA/Favicon sinngemäss)
- Ebenen: ein Hintergrund, eine oder mehrere Vordergrundebenen; klare Kanten, wenige gefüllte, überlappende Formen. [Apple]
- Quadratisch und unmaskiert liefern; Inhalt zentriert. 1024×1024 px (iOS, iPadOS, macOS). [Apple]
- Keine eingebauten Glanzlichter, Schatten, Unschärfen; die macht das System. [Apple]
- Varianten: default, dark, clear hell/dunkel, getönt hell/dunkel; Kernmotiv bleibt gleich. [Apple]
- Keine Fotos, Screenshots oder UI-Teile; Text nur wenn nötig. [Apple]
- ⛔ Web: Die Systemeffekte gibt es nicht. Statische PNG/SVG, für Manifest-Icons maskable-Sicherheitszone beachten. [abgeleitet]

Quellen: HIG/icons · HIG/sf-symbols · HIG/app-icons · https://developer.apple.com/videos/play/wwdc2025/220/

## 8. Bewegung und Feedback

### 8.1 Bewegung
- Bewege nur mit Zweck; kurz und präzise. [Apple]
- Häufige Interaktionen nicht zusätzlich animieren. [Apple]
- Nie auf das Ende einer Animation warten lassen; Bewegung abbrechbar halten. [Apple]
- Bewegung folgt der Geste und Erwartung (was von oben kommt, geht nach oben). [Apple]
- Information nie nur durch Bewegung. [Apple]
- Glas reagiert auf Touch stärker, auf Trackpad dezenter. [Apple]
- Glas erscheint durch „Materialisieren“; Menüs und Dialoge wachsen aus ihrem Auslöser. [Apple]
- Reduzierte Bewegung: Automatisches und Wiederholtes verringern (Zoom, Skalieren, Peripherie), Federn straffen, Bewegung an die Geste koppeln, keine Tiefenanimation, Verschiebungen durch Überblendung ersetzen, nicht in/aus Unschärfe animieren. [Apple] Web: `prefers-reduced-motion`. [abgeleitet]
- **Dauern, Kurven und Federwerte nennt die HIG nicht.** [abgeleitet: eigene Werte als solche kennzeichnen]

### 8.2 Feedback [Apple]
- Gewicht der Meldung an Bedeutung anpassen: Status passiv nahe am Objekt, Datenverlust unterbrechend.
- Über mehrere Kanäle (Farbe, Text, Ton, Haptik, Screenreader).
- Warne nur bei unerwartetem, unumkehrbarem Verlust.
- Bestätige Erfolg nur bei wichtigen Vorgängen.
- Sage, warum etwas nicht geht.
- Haptik: nach dokumentierter Bedeutung, sparsam, abschaltbar. ⛔ Web: iOS Safari bietet keine verlässliche Haptik; visuell lösen, `navigator.vibrate` nur als Zusatz. [abgeleitet]
- Audio/Video nicht ohne Start/Stopp-Möglichkeit automatisch abspielen; keine zeitgesteuert verschwindenden Bedienelemente. [Apple]

Quellen: HIG/motion · HIG/feedback · HIG/playing-haptics · HIG/accessibility · https://developer.apple.com/videos/play/wwdc2025/219/

## 9. Navigation und Suche

### 9.1 Tab-Leiste
- Nur zum Navigieren zwischen Hauptbereichen, nie für Aktionen (die gehören in die Toolbar). [Apple]
- Sichtbar lassen (ausser unter modalen Ansichten). Tabs nie deaktivieren oder ausblenden; leere Bereiche erklären. [Apple]
- So wenige wie möglich; Überlauf („More“) vermeiden. Bei selbst wählbaren Tabs: Standard höchstens fünf. [Apple]
- Kurze Beschriftung, möglichst ein Wort. Badge nur für Kritisches. [Apple]
- iOS: schwebt unten auf Glas, Icon über Text; darf beim Scrollen schrumpfen; Suche als eigener Tab am hinteren Ende. [Apple]
- iPadOS: oben, kann in eine Seitenleiste wechseln. [Apple]
- Zusatzleiste (z. B. Mini-Player) nur für Dauerhaftes, nie für seitenbezogene Aktionen wie „Zur Kasse“. [Apple]

### 9.2 Seitenleiste [Apple]
- Für viele Bereiche und breite Flächen; bei wenig Platz Tab-Leiste.
- Höchstens zwei Hierarchieebenen; tiefer: zusätzliche Inhaltsspalte.
- Ausblendbar, aber nicht standardmässig verborgen; darf bei schmalem Fenster automatisch einklappen.
- Schwebt als Glas, eingerückt; Inhalt läuft darunter durch oder wird gespiegelt.
- Nichts Kritisches unten.

### 9.3 Toolbar
- Nur das Nötige; Überlauf-/„Mehr“-Menü für den Rest. [Apple]
- Höchstens etwa **drei Gruppen**; nach Funktion und Häufigkeit gruppieren. [Apple]
- Führend: Zurück, Seitenleiste, Titel. Mitte: häufige Controls. Hinten: Wichtiges, Suche, Mehr, Hauptaktion. [Apple]
- **Eine** prominente Hauptaktion (Fertig, Senden), hinten, getrennt und getönt. [Apple]
- Text- und Symbolaktionen nicht in derselben Glasgruppe. [Apple]
- Symbole ohne eigenen Rahmen; Text, wo kein Symbol eindeutig ist (z. B. „Bearbeiten“, „Auswählen“). [Apple]
- Titel unter **15 Zeichen**; nicht der App-Name. Standard-Symbole für Zurück und Schliessen, ohne Wort. [Apple]
- iOS: Large Title, der beim Scrollen klein wird. [Apple]
- macOS: jeder Toolbar-Befehl auch in der Menüleiste. [Apple]

### 9.4 Suche [Apple]
- Ist sie wichtig, bekommt sie einen festen Platz; möglichst **eine** zentrale Suche.
- Platzhalter sagt, was durchsucht wird; Suchfeld mit Lupe und Löschen-Knopf.
- Möglichst schon beim Tippen suchen; Vorschläge und letzte Suchen zeigen; Verlauf löschbar und datenschutzbewusst.
- Beste Treffer zuerst; Scope-Leiste oder Tokens zum Filtern, Start mit breitem Umfang.
- iOS: als Tab, in der Toolbar (möglichst unten) oder inline über der Liste.
- iPad/Mac: hinten in der Toolbar oder oben in der Seitenleiste.
- Auf reinem Tastaturbild (iPad) das Feld nicht automatisch fokussieren, wenn die Tastatur die Ansicht verdeckt.

Quellen: HIG/tab-bars · HIG/sidebars · HIG/toolbars · HIG/search-fields · HIG/searching · https://developer.apple.com/videos/play/wwdc2025/356/

## 10. Präsentation

### 10.1 Modalität [Apple]
- Nur mit klarem Nutzen; kurz und einfach; keine „App in der App“.
- Immer offensichtlich schliessbar, mit Titel zur Aufgabe.
- Vor Datenverlust nachfragen.
- Nur eine modale Ansicht zugleich; nie zwei Alerts.

### 10.2 Sheet
- Für eine abgegrenzte Aufgabe im Kontext; Komplexes in Vollbild oder neues Fenster. [Apple]
- Abbrechen führend oben, Fertig hinten; „Fertig“ nie ohne Abbrechen oder Zurück; nie alle drei zugleich. [Apple]
- iOS-Rasthöhen: medium (etwa halb) und large; Griff zeigen; Wegwischen erlauben, bei ungespeicherten Daten nachfragen. [Apple]
- Halbes Sheet schwebt eingerückt mit grösserem Radius; in voller Höhe deckender und randbündig. Modal mit Abdunkelung, parallel ohne. [Apple]
- Web: `<dialog>` mit `showModal()`, Fokus zurückgeben, Escape unterstützen. [abgeleitet]

### 10.3 Popover [Apple]
- Wenig Inhalt, wenige verwandte Aufgaben; Pfeil auf den Auslöser, ihn nicht verdecken.
- Nur eines; nie Popover aus Popover; nichts darüber ausser Alert.
- Klick ausserhalb schliesst; Arbeit dabei speichern.
- Nie für Warnungen. In schmalen Ansichten Sheet statt Popover.

### 10.4 Alert [Apple]
- Selten; nur Wichtiges mit Handlungsmöglichkeit. Nicht beim Start, nicht zur blossen Info, nicht für häufige widerrufbare Löschungen.
- Titel, optional Text, höchstens **drei Buttons**. Titel konkret (nicht „Fehler“), möglichst nicht über zwei Zeilen.
- Buttons ein bis zwei Wörter, Verben; „OK“ nur bei reiner Info; „Ja/Nein“ vermeiden; Abbrechen heisst „Abbrechen“.
- Wahrscheinlichste Wahl und Standard: hinten (Reihe) bzw. oben (Stapel). Abbrechen führend bzw. unten, nie Standard.
- Destruktiv-Stil nur für nicht bewusst gewählte Zerstörung; dann immer mit Abbrechen.

### 10.5 Action Sheet [Apple]
- Für Wahlmöglichkeiten zu einer selbst ausgelösten Aktion (statt Alert oder Menü).
- Titel möglichst einzeilig; destruktive Wahl oben, Abbrechen unten; Scrollen vermeiden.
- Im neuen Design entspringt es dem auslösenden Element (Anker angeben) und lässt den Rest bedienbar.

### 10.6 Menüs [Apple]
- Befehle als Verben; englisch in Title Case; „…“, wenn weitere Eingabe folgt.
- Wichtiges zuerst; Gruppen mit Trennern.
- Nicht verfügbare Einträge im normalen Menü ausgrauen, im **Kontextmenü ausblenden**.
- Icons sparsam und eindeutig; in einer Gruppe alle oder keine.
- Untermenüs: möglichst eine Ebene; ab etwa fünf Einträgen eigenes Menü erwägen.
- Schalter im Menü: wechselnde Beschriftung („Karte zeigen/ausblenden“) oder Häkchen.
- Kontextmenü: wenige Einträge, etwa drei Gruppen, destruktiv am Ende, keine Tastenkürzel; alles auch sichtbar erreichbar.
- Pull-down (Aktionen): mindestens drei Einträge; nie alle Aktionen darin verstecken. Pop-up (eine Auswahl): flache Liste mit sinnvollem Standard.

Quellen: HIG/modality · HIG/sheets · HIG/popovers · HIG/alerts · HIG/action-sheets · HIG/menus · HIG/context-menus · HIG/pull-down-buttons · HIG/pop-up-buttons · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 11. Bedienelemente

### 11.1 Buttons [Apple]
- Trefferfläche als allgemeine Regel mindestens **44×44 pt** (Grenzwerte in 13.1).
- Eigene Buttons brauchen einen Gedrückt-Zustand.
- Prominent (gefüllt in Akzentfarbe): **ein bis zwei** je Ansicht.
- Vorzug durch Stil, nicht durch Grösse ausdrücken.
- Rollen: normal, primary (reagiert auf Return), cancel, destructive (Rot). Destruktives nie primary.
- Text beginnt mit Verb („In den Warenkorb“; englisch Title Case).
- Dauert es, Spinner im Button, ggf. neuer Text („Wird bezahlt…“).
- Neues Design: Kapselform für gerahmte Buttons (macOS klein/mittel: abgerundetes Rechteck); Stile glass und glass-prominent.

### 11.2 Schalter, Checkbox, Radio [Apple]
- Schalter nur für An/Aus-Zustände. iOS: Switch nur in Listenzeilen; ausserhalb ein umschaltbarer Button.
- Zustand nicht nur über Farbe erkennbar. Grün ist Standard; andere Farbe mit genügend Kontrast.
- macOS: Checkbox für Hierarchien (mit Mischzustand); Radio für 2 bis etwa 5 exklusive Optionen, darüber Pop-up.
- Web: `<input type="checkbox">` (ggf. `role="switch"`), `<input type="radio">`. [abgeleitet]

### 11.3 Segmented Control [Apple]
- Eng verwandte Wahl oder Unteransichten, nicht Hauptbereiche.
- Höchstens etwa 5–7 Segmente breit, etwa 5 auf dem iPhone.
- Gleich breit; nur Text oder nur Bilder; Substantive; Aktionen und Auswahl nicht mischen.

### 11.4 Slider und Stepper [Apple]
- Minimum führend bzw. unten; Füllung bis zum Daumen.
- Bei grossen Bereichen Textfeld (und Stepper) ergänzen.
- iOS: Lautstärke nicht mit eigenem Slider. Daumen wird bei Bedienung zu Glas.
- Stepper zeigt selbst keinen Wert: Wert sichtbar daneben. macOS: Shift-Klick optional in grösseren Schritten.

### 11.5 Picker [Apple]
- Für mittellange bis lange, vorhersagbar sortierte Listen; kurz: Menü; sehr lang: Liste.
- Im Kontext anzeigen, nicht die Ansicht wechseln. Minuten-Intervall muss 60 teilen.
- Datum iOS: compact, inline, wheels. Web: native `<input type="date|time">`, `<select>`. [abgeleitet]

### 11.6 Textfelder und Dateneingabe [Apple]
- Für kurze Eingaben; mehrzeilig: Textbereich.
- Sichtbares Label zusätzlich zum Platzhalter; Fehler direkt am Feld.
- Feldbreite entspricht erwarteter Länge; Felder gleichmässig stapeln; logische Tab-Reihenfolge.
- Sofort bzw. passend validieren (E-Mail beim Verlassen; Benutzername/Passwort davor).
- Passende Tastatur; Löschen-Knopf hinten (iOS); Passwort verdeckt und nie vorausgefüllt.
- Auswahl statt Tippen, vorhandene Daten vorausfüllen, Einfügen und Drag-and-drop erlauben.
- „Weiter“ erst aktivieren, wenn Pflichtangaben da sind.
- Web: `type`, `inputmode`, `autocomplete`, `<label>`; Passwort-Manager nicht blockieren. [abgeleitet]

Quellen: HIG/buttons · HIG/toggles · HIG/segmented-controls · HIG/sliders · HIG/steppers · HIG/pickers · HIG/text-fields · HIG/entering-data

## 12. Listen, Tabellen, Scrollen, Spalten, Fenster

- Listen für Text; stark ungleiche oder bildlastige Inhalte als Raster/Collection. [Apple]
- Zeilentext knapp; ggf. in der Mitte kürzen. Spaltenköpfe als Substantive ohne Schlusspunkt. [Apple]
- Navigationsliste: Auswahl bleibt markiert. Optionsliste: kurz hervorheben, dann Häkchen. [Apple]
- Chevron = tiefer navigieren; Info-Knopf = nur Details. [Apple]
- Neues Design: höhere Zeilen und mehr Innenabstand, grössere Sektionsradien, Sektionstitel in Title Case statt VERSALIEN. Werte nennt Apple nicht. [Apple]
- macOS: Spalten sortier- und skalierbar; Wechselzeilen bei breiten Tabellen; Hierarchien als Outline. [Apple]
- Scrollen: Standardverhalten nicht ersetzen; Weiterscrollbarkeit andeuten; keine gleichgerichteten verschachtelten Scrollbereiche; automatisch nur so weit wie nötig. [Apple]
- Split View: Auswahl in jeder Spalte markiert; nur bei genügend Breite; Mindest-/Höchstbreiten; verborgene Spalten wiederherstellbar. macOS-Trenner 1 pt. [Apple]
- Fenster/Viewport: stufenlos jede Grösse unterstützen; keine nachgebauten Fensterrahmen; neue Fenster nicht als Standard. [Apple] Web: keine gefälschten Ampel-Knöpfe. [abgeleitet]
- Nach dem Neustart den letzten Zustand samt Scrollposition wiederherstellen. [Apple]

Quellen: HIG/lists-and-tables · HIG/scroll-views · HIG/split-views · HIG/windows · HIG/launching · https://developer.apple.com/documentation/technologyoverviews/adopting-liquid-glass

## 13. Eingabe

### 13.1 Grössen und Abstände [Apple]

| Plattform | Standard | Minimum |
|---|---|---|
| iOS, iPadOS | 44×44 pt | 28×28 pt |
| macOS | 28×28 pt | 20×20 pt |
| tvOS | 66×66 pt | 56×56 pt |
| visionOS | 60×60 pt | 28×28 pt |
| watchOS | 44×44 pt | 28×28 pt |

- Abstand ist so wichtig wie Grösse: etwa **12 pt** um umrandete, etwa **24 pt** um randlose Elemente.
- Web: Touch-Ziele 44×44 px; kleiner nur bei reiner Zeigerbedienung (`@media (pointer: fine)`). Bei Touch die Trefferfläche vergrössern, nicht unbedingt das Sichtbare. [abgeleitet, Letzteres für macOS von Apple so gesagt]

### 13.2 Gesten
- Standardgesten behalten ihre Bedeutung (Tippen, Wischen, Ziehen, Halten, Doppeltippen, Zoomen, Drehen). [Apple]
- Jede Geste braucht eine sichtbare Alternative; eigene Gesten nur ergänzend, leicht zu entdecken. [Apple]
- Sofort reagieren und das Ergebnis schon während der Geste zeigen. [Apple]
- Nicht mit System-Gesten kollidieren. Web: Wischen vom Rand (Browser-Zurück) nicht belegen. [Apple / abgeleitet]

### 13.3 Zeiger
- iPadOS-Effekte: **highlight** (Controls in Glasgruppe), **lift** (einzelnes Glas-Control), **hover** (Grosses: Tönung, Skalierung, Schatten). [Apple]
- Skaliere nur, wo nichts gedrängt wird (keine Tabellenzeilen); Schatten nie ohne Skalierung. [Apple]
- Keine rein dekorativen Zeigereffekte, keine Anleitungstexte am Zeiger. [Apple]
- Cursor: Pfeil Standard, I-Balken für Text, Hand (pointing) für Links, Grössenänderungs-Cursor an Kanten. [Apple] Web: Buttons behalten `cursor: default` im Apple-Stil; Web-Gewohnheit erlaubt `pointer`, Entscheidung dokumentieren. [abgeleitet]
- Hover-Effekte hinter `@media (hover: hover)`; nur per Hover Sichtbares braucht einen Touch- und Tastaturweg. [abgeleitet]

### 13.4 Tastatur und Fokus
- Alles muss per Tastatur erreichbar sein (Full Keyboard Access). [Apple]
- iPadOS/macOS: Fokusring für Text- und Suchfelder, Zeilenhervorhebung in Listen (Akzentfarbe, weisser Text; ohne Fokus grau). [Apple]
- Fokus nie ohne Nutzeraktion verschieben. Reihenfolge = Leserichtung; Tab zwischen Gruppen, Pfeile innerhalb. [Apple]
- ⛔ Web: Apples Trennung „Tab erreicht in iPadOS/macOS nur Inhalte, Controls laufen über Full Keyboard Access“ gilt nicht. Im Web muss jedes Control fokussierbar sein, mit sichtbarem `:focus-visible`. [abgeleitet]
- Standardkürzel nicht umdeuten (⌘C/V/X/Z/A/F/S/P/W/Q, ⌘, Einstellungen, Esc abbrechen). Eigene nur für Häufiges; Command als Haupttaste, Control meiden; Reihenfolge Control, Option, Shift, Command. [Apple] Web: Browserkürzel nie überschreiben, ausserhalb von macOS Ctrl statt ⌘. [abgeleitet]

Quellen: HIG/accessibility · HIG/buttons · HIG/gestures · HIG/pointing-devices · HIG/focus-and-selection · HIG/keyboards

## 14. Barrierefreiheit

- [Apple] Kein Sinneskanal allein: Text, Form, Ton, Haptik kombinieren.
- [Apple] Systemfarben nutzen; Kontrast in hell und dunkel prüfen (4.6).
- [Apple] Jedes Element für VoiceOver beschreiben; informative Bilder mit Beschreibung, dekorative verbergen.
- [Apple] Audio/Video: Untertitel, Transkripte, Audiodeskription; Blinkeffekte abschaltbar.
- [Apple] Einfache Gesten, Alternativen, Voice Control und Switch Control unterstützen.
- [Apple] Zeitgesteuert verschwindende Elemente vermeiden; Schliessen durch Handlung.
- [Apple] Bei Charts Werte und Beschreibung zugänglich machen.
- [Apple] Rechts-nach-links: Layout, Navigationspfeile, Fortschritt und Slider spiegeln; Fotos, Logos und Ziffernfolgen einer Zahl nicht.
- [Apple] Sprache: schlicht, ohne Umgangssprache und unnötige Geschlechterbezüge; Humor vorsichtig.
- [abgeleitet] Web: semantisches HTML vor ARIA; `alt`; Landmarken; `lang`; logische CSS-Eigenschaften (`margin-inline-start`); Meldungen über `aria-live`.

Quellen: HIG/accessibility · HIG/voiceover · HIG/right-to-left · HIG/inclusion · HIG/charting-data

## 15. Schreiben (UX-Texte) [Apple]

- Lege eine Stimme fest, passe den Ton an die Lage an; feste Begriffsliste.
- Jedes Wort prüfen; Wichtigstes zuerst.
- Buttons und Links mit Verben; nie „Hier klicken“.
- „Mein/Dein“ sparsam und einheitlich. **„Wir“ in Fehlermeldungen vermeiden** („Inhalt konnte nicht geladen werden“).
- Gerätegerecht: „tippen“ bei Touch, „klicken“ bei Maus.
- Fehler: nahe am Problem, ohne Schuldzuweisung, mit Lösung („Mindestens 8 Zeichen wählen“); kein „Hoppla“.
- Leere Zustände: sagen, was zu tun ist, mit Knopf; keine entscheidende Info nur dort.
- Mehrstufig: Start „Los geht's“, dann gleichbleibend „Weiter“, Ende „Fertig“.
- Einstellungen: praktisch benennen; beschreiben, was bei „an“ passiert; direkt verlinken statt Weg beschreiben.
- Tooltips: höchstens etwa 60–75 Zeichen, mit Verb, Satzschreibung, Controlnamen nicht wiederholen.
- Grossschreibung je Elementtyp einheitlich. Englisch nutzt Apple Title Case für Buttons, Menüs, Alert-Buttons. Deutsch hat keinen Title Case: normale deutsche Rechtschreibung. [abgeleitet]

Quellen: HIG/writing · HIG/alerts · HIG/menus · HIG/offering-help · HIG/inclusion

## 16. Datenschutz, Start, Onboarding, Konten [Apple]

- Nur nötige Daten; Berechtigung erst bei Nutzung der Funktion, nicht beim Start (ausser unverzichtbar).
- Zweck in einem kurzen, aktiven, konkreten Satz mit Punkt.
- Eigener Vorab-Hinweis: **ein** Button („Weiter“), der den Systemdialog öffnet; nicht „Erlauben“ nennen, nicht schliessbar gestalten (gilt für Apples Berechtigungsdialoge). Tracking nie manipulativ anbahnen.
- Web: Standort, Kamera, Benachrichtigungen erst nach Nutzeraktion anfragen. [abgeleitet]
- Start: sofort etwas zeigen; Ladebild fast wie erste Seite, ohne Text und Werbung.
- Onboarding: optional, kurz, interaktiv; lieber kontextbezogene Tipps; Übersprungenes nicht erneut zeigen, aber auffindbar; keine Bewertung/Kaufbitte vor dem Erleben.
- Tipps: ein bis zwei Sätze; mehr als drei Schritte ist zu komplex.
- Konto nur wenn nötig, Anmeldung so spät wie möglich; Passkeys bevorzugen; Methode benennen.
- Wer Konten anbietet, muss auch das Löschen leicht anbieten.

Quellen: HIG/privacy · HIG/onboarding · HIG/launching · HIG/offering-help · HIG/managing-accounts

## 17. Laden, Status, Benachrichtigungen, Einstellungen, Widerrufen

### 17.1 Laden und Fortschritt [Apple]
- Sofort etwas zeigen (Platzhalter), im Hintergrund laden, Bedienung nicht sperren.
- Dauer bekannt: bestimmter Fortschritt; sonst Spinner; sobald bekannt, umschalten. Nicht von Kreis auf Balken wechseln.
- Gleichmässig und ehrlich fortschreiten; Stillstand erklären.
- Fester Ort; keine leeren Wörter wie „Lädt“; Spinner ohne Beschriftung; Abbrechen/Pause anbieten.
- Pull-to-Refresh ersetzt nicht das automatische Aktualisieren.

### 17.2 Benachrichtigungen [Apple]
- Nur mit Zustimmung; kurz, wertvoll, nicht doppelt; keine sensiblen Daten.
- Titel ohne Schlusspunkt, Text in ganzen Sätzen; kein App-Name.
- Stufen: Passive, Active (Standard), Time Sensitive (jetzt oder binnen einer Stunde), Critical (Sondergenehmigung).
- Höchstens vier Aktionen. Marketing nur mit ausdrücklichem Opt-in und abstellbar, nie „Time Sensitive“.
- Badge nur für die Zahl ungelesener Meldungen.
- Fehler als Alert, nicht als Benachrichtigung.

### 17.3 Einstellungen und Undo [Apple]
- Gute Voreinstellungen, wenige Optionen; Aufgabenbezogenes direkt in der Ansicht.
- Keine Doppelungen von Systemeinstellungen. ⌘+Komma öffnet Einstellungen.
- Undo mehrfach möglich, Aktion benennen („Löschen widerrufen“), Ergebnis sichtbar machen. Destruktives widerrufbar statt nachfragen.

Quellen: HIG/loading · HIG/progress-indicators · HIG/notifications · HIG/managing-notifications · HIG/settings · HIG/undo-and-redo · HIG/alerts

## 18. Plattformunterschiede, die fürs Web zählen

| Thema | iOS [Apple] | iPadOS [Apple] | macOS [Apple] | Web-Folge [abgeleitet] |
|---|---|---|---|---|
| Grundschrift / Minimum | 17 / 11 | 17 / 11 | 13 / 10 | Fliesstext 16–17 px; dichte Desktop-Werkzeuge ab 13 px |
| Zielgrösse Standard / Min. | 44 / 28 | 44 / 28 | 28 / 20 | nach `pointer` umschalten |
| Hauptnavigation | Tab-Leiste unten | Tab-Leiste oben / Seitenleiste | Seitenleiste, Menüleiste | schmal unten, breit seitlich |
| Suche | Tab, Toolbar unten, inline | Toolbar hinten / Seitenleiste | wie iPad | ebenso |
| Modal | Sheet (Rasthöhen) | Sheet zentriert, Popover | Sheet am Fenster, Panel, Fenster | Bottom-Sheet ↔ zentrierter Dialog |
| Eingabe | Touch | Touch, Tastatur, Zeiger, Stift | Tastatur, Zeiger (Touch zweitrangig) | alle drei unterstützen |
| Form kleiner Controls | Kapsel | Kapsel | abgerundetes Rechteck (mini–medium) | Dichtestufen |
| Dynamic Type | ja | ja | nein | im Web immer zoombar |

- macOS: weniger Verschachtelung, weniger Modalität, grössere Dichte, anpassbare Fenster und Toolbars. [Apple]
- iOS: wenige Controls, Wichtiges in Mitte/unten erreichbar, Wischen zurück. [Apple]

Quellen: HIG/designing-for-ios · HIG/designing-for-ipados · HIG/designing-for-macos · HIG/typography · HIG/accessibility

## 19. Nicht übertragbar, und was stattdessen

| Apple | Grund | Alternative [abgeleitet] |
|---|---|---|
| SF-Schriften einbetten | Lizenz | System-Stack |
| SF Symbols | Lizenz (Apple-Plattformen) | frei lizenzierter SVG-Satz |
| Apple-Logo, Hardware-Abbilder, Marken | Markenrecht | eigene Marke, neutrale Geräte |
| Native Glas-APIs | nur Apple-Frameworks | Design Language 1 |
| Dynamic-Type-API, Grössenklassen | System-API | `rem`, Zoom, Media/Container Queries |
| Semantische Systemfarben | System-API | CSS-Tokens, Kontrast messen |
| Haptik, Menüleiste, Force Click, Spring Loading | Hardware/OS | visuelles Feedback, sichtbare Menüs |
| App-Icon-Systemeffekte | OS | statische Icons |
| tvOS, watchOS, visionOS-Spezifika | anderes Gerät | weglassen |

## 20. Widersprüche und Lücken in den Quellen

- **44 pt ist kein absolutes Minimum:** HIG/buttons nennt 44×44 als allgemeine Regel, HIG/accessibility 28×28 als iOS-Minimum (44 als Standard). Im Web: 44 für Touch.
- **Kontrast:** Apples Schwellen (18 pt, fett jede Grösse) sind lockerer formuliert als WCAG „grosser Text“; HIG/dark-mode verlangt mehr (7:1 angestrebt).
- **Action Sheet:** HIG/action-sheets spricht noch von Abbrechen „unten“; „Adopting Liquid Glass“ verankert das Sheet am Auslöser.
- **Menü-Icons:** HIG/menus sagt „sparsam“, das neue Design versieht gängige Menüaktionen mit Icons und WWDC356 empfiehlt Symbole, wo sie helfen. Lösung: nur eindeutige, gruppenweise einheitlich.
- **Zeigereffekt und Cursor:** Die Cursor-Empfehlung für Buttons im Web ist nicht von Apple.
- **Fehlende Zahlen:** iOS/macOS-Ränder, Raster, Eckradien von Controls, Zeilen- und Leistenhöhen (iOS), Animationsdauern, Federwerte, Blur-Radien, Schatten, semantische Label-/Hintergrundfarben. Diese in Design Language 2 als eigene Entscheidung kennzeichnen.
- **SF Symbols:** Die Beschränkung auf Apple-Plattformen steht in keinem geöffneten Text; belegt ist nur das Verbot in App-Icons, Logos und Marken. Die SF-Schriftlizenz auf der Fonts-Seite nennt noch „iOS, OS X, tvOS“ (watchOS separat).
- Nur teilweise oder nicht ausgewertet: HIG-Seiten zu Technologien (Apple Pay, Wallet u. a.), Systemerlebnissen (Widgets, Live Activities), Spielen und die Menüleisten-Seite.
- Nicht geprüft: Apple Design Resources (Figma/Sketch-Vorlagen) mit Massen; www.apple.com (gesperrt).

## Die 25 wichtigsten Regeln

1. Inhalt zuerst: Jedes Element verdient seinen Platz. [Apple]
2. Liquid Glass nur für Navigation und Controls, nie für die Inhaltsebene; sparsam. [Apple]
3. Kein Glas auf Glas; Regular und Clear nicht mischen. [Apple]
4. Clear nur über Medien mit hellen, kräftigen Zeichen; über Hellem 35 % Abdunkelung erwägen. [Apple]
5. Keine eigenen Leistenhintergründe; Scroll-Kanteneffekt statt Trennfläche, einer je Ansicht. [Apple]
6. Ecken konzentrisch: innen = aussen − Abstand; Kapsel = halbe Höhe. [Apple]
7. Farbe sparsam: eine getönte Hauptaktion, Fläche statt Zeichen färben. [Apple]
8. Eine Farbe, eine Bedeutung; nie Information nur über Farbe. [Apple]
9. Semantische Farb-Tokens mit hell, dunkel und erhöhtem Kontrast. [Apple]
10. Kontrast mindestens 4.5:1, für kleine eigene Farben 7:1 anstreben. [Apple]
11. Dem Systemmodus folgen, kein eigener Hell/Dunkel-Schalter. [Apple]
12. System-Stack statt eingebetteter SF; keine SF Symbols im Web. [Apple/abgeleitet]
13. Body 17 pt (Mobil) bzw. 13 pt (dicht am Desktop), nie unter 11 bzw. 10 pt; keine dünnen Schnitte. [Apple]
14. Text bis 200 % vergrösserbar; Layout bricht um statt zu kürzen. [Apple]
15. Touch-Ziele 44×44; Abstand etwa 12 (umrandet) bzw. 24 (randlos). [Apple]
16. Nach Platz umbrechen, nicht nach Gerät; Funktionsumfang bleibt gleich. [Apple]
17. Tab-Leiste navigiert, Toolbar handelt; Tabs nie ausblenden. [Apple]
18. Toolbar: höchstens drei Gruppen, eine Hauptaktion hinten, Text und Symbol getrennt. [Apple]
19. Alerts selten, höchstens drei Buttons mit Verben; Destruktives nie als Standard. [Apple]
20. Eine modale Ansicht zugleich, immer mit Ausweg; vor Datenverlust fragen. [Apple]
21. Undo statt Rückfrage bei häufigen Aktionen. [Apple]
22. Bewegung kurz, zweckvoll, abbrechbar; reduzierte Bewegung respektieren. [Apple]
23. Alles per Tastatur und Screenreader bedienbar; jede Geste hat eine sichtbare Alternative. [Apple]
24. Klare Texte: Verb auf dem Button, Fehler am Ort mit Lösung, kein „Wir“. [Apple]
25. Sofort etwas zeigen, ehrlich Fortschritt melden, Berechtigungen erst beim Gebrauch erfragen. [Apple]
