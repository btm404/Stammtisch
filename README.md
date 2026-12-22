# Stammtisch

Zettel, Karten oder Würfel vergessen? Spielzettel zum Drucken oder Ausfüllen, ein
Kartendeck fürs Handy und fünf Holzwürfel – als einzelnes HTML-Dokument, ohne Server,
ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Stammtisch/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Alle Fünfe** | Wertungszettel für ein bis sechs Spieler; am Gerät ausgefüllt rechnet er Bonus und Summen, die Holzwürfel liegen gleich darüber. |
| **Stadt, Land, Fluss** | Bis zu acht Kategorien aus der Liste oder eigene; am Gerät mit Buchstabenzieher, Uhr und Punkten. |
| **Punkteliste** | Für zwei bis acht Spieler, höchste oder niedrigste Summe gewinnt. |
| **Kartendeck** | 32, 52 oder 104 Karten, auf Wunsch mit Jokern. Jeder scannt sein Blatt per QR-Code aufs eigene Handy, ein Gerät geht herum, oder ein Stapel mit wählbarer Kartenzahl liegt in der Mitte und wird offen aufgedeckt. Mit eigenen Bildern, auch zum Ausdrucken. |
| **Holzwürfel** | Ein bis fünf Würfel; antippen lässt einen liegen. |
| **Bingo** | Zahlen 1 bis 75 oder eigene Wörter, jede Karte anders, dazu eine Liste zum Ausrufen. |
| **Für unterwegs** | Käsekästchen, Vier in einer Reihe und Schiffe auf Papier. |
| **Zum Ausschneiden** | „Wer bin ich?“ und 48 Begriffe zum Zeichnen oder Erklären. |
| **Papier** | Kariert, liniert, gepunktet, blanko, Millimeter, Noten, Sechsecke. |
| **Der Deckel** | „Noch eins“ macht einen Strich auf dem Bierdeckel, „Deckel drauf“ heißt genug. |
| **Chef kommt!** | Ein Druck auf den roten Knopf zeigt sofort eine Tabelle; Esc oder „Zurück“ führt wieder an den Tisch. |

---

## Bedienung

Block antippen, einstellen, drucken oder am Gerät ausfüllen. Gedruckt wird immer schwarz
auf weiß im Format A4; wo es passt, zwei oder vier Zettel je Blatt mit Schnittlinien.
„Teilen“ erzeugt einen Link mit der Vorlage und eigenen Wörtern hinter „#“ – ohne Namen
und Punkte; dieser Teil wird nicht an einen Server übertragen.
Kartendeck am eigenen Handy: Der QR-Code enthält nur das Blatt eines Spielers. Es steht
danach hinter „#“ in der Adresse des Handys, das ihn scannt, damit es ein Neuladen übersteht.
Liegt ein Gerät in der Mitte, bleibt der Bildschirm an, wo der Browser das kann.
Alles läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Die Spielregeln bestimmt die Runde am Tisch, das Gerät prüft nichts nach.
- Alle Fünfe: Bonus 35 Punkte ab 63 Augen in den oberen sechs Feldern; feste Werte 25, 30, 40 und 50.
- Die Geräte sind nicht verbunden: Gelegte Karten tippt man zusätzlich am Gerät in der Mitte an, gezogene am eigenen Handy. Angenommen wird in der Mitte nur, was wirklich ausgegeben wurde; ist der Stapel leer, werden die gelegten Karten neu gemischt.
- Zum Scannen braucht jedes Handy kurz Internet, danach nicht mehr.
- Zufallsquelle für Würfel, Karten, Buchstaben und Bingo: `crypto.getRandomValues` mit Verwerfungsverfahren, Mischen nach Fisher–Yates.
- Panorama, Kartenbilder und alle übrigen Grafiken sind selbst gezeichnet; keine Marke, keine Verbindung zu einem Brauhaus.
- Bewusst ohne Bestenliste, Einsatz und Gewinn. Eingaben gelten nur, solange die Seite offen ist.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Zettel und Karten als Inline-SVG in Millimetern; QR-Codes nach ISO/IEC 18004 im Browser erzeugt.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar); abends Lampenlicht statt Neon.
- `index.html` ist minifiziert.

---

## Schriften

Grenze Gotisch – © 2020 The Grenze Gotisch Project Authors, SIL Open Font License 1.1.
Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.
Kalam – © 2014 Indian Type Foundry, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
