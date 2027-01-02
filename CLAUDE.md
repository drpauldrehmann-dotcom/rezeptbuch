# Rezeptbuch-App – Hinweise für Claude

Familien-Rezeptbuch von Paul und Svenja. Läuft als PWA auf dem iPhone (Home-Bildschirm) und im Browser.

## Aufbau
- **Alles in `index.html`**: HTML, CSS und JavaScript in einer Datei, ohne Build-Schritt und ohne Abhängigkeiten. Nur die Schriften liegen in `fonts/` (Newsreader für Überschriften, Figtree für Text; beide OFL).
- **Hosting**: GitHub Pages, Branch `main` → https://drpauldrehmann-dotcom.github.io/rezeptbuch/ (1–2 Minuten nach dem Push live).
- **Daten**: Airtable-Base „Rezepte“ (`appwUJV4qQjeuMXMn`, Tabelle `tblp02TkltkY1cmgD`). Die App spricht Airtable nicht direkt an, sondern über eine n8n-Schnittstelle (Konstante `API` in `index.html`).
- **Zugang**: Die App fragt beim ersten Start nach einem Zugangsschlüssel und speichert ihn nur im Browser (`localStorage`). Der Schlüssel gehört **nie** in den Code oder ins Repo.

## Schnittstelle (n8n, verwaltet von Paul)
`POST API` mit Formularfeld `payload` = JSON `{key, aktion, …}`. Aktionen:
- `liste` → `{ok, rezepte:[{id, name, kategorie, zeit, schwierigkeit, portionen, mealprep, favorit, zuletzt, geplant, geplantPortionen, hauptzutaten[], zutaten[], schritte[], fotos[{id,url,voll}], rezepttext, asana, quelle}]}`
- `speichern` → `{records:[{id?, fields:{…}}]}`; erlaubte Felder: Favorit, Zuletzt gekocht, Geplant, Geplante Portionen, Name, Kategorie, Zubereitungszeit (Min.), Schwierigkeit, Portionen, Mealprep, Zutaten (JSON), Schritte (JSON), Hauptzutaten, Quelle, Asana-Link, Rezept, Foto (Liste von Anhang-IDs). Ohne `id` = neues Rezept (Upsert über Name).
- `foto` → `{id, daten (base64), mime, dateiname}` lädt ein Foto ins Feld Foto.
- `einkauf` → `{artikel:[…]}` schreibt in Pauls Microsoft-To-Do-Liste „Einkaufsliste“.

**Neue Felder oder Aktionen** brauchen eine Änderung am n8n-Workflow „Rezeptbuch – App-Schnittstelle“. Den ändert nur Pauls Claude – in der App dann nicht einfach neue Felder voraussetzen, sondern kurz absprechen.

## Datenformat
- `zutaten`: `[{m: Zahl|null, e: Einheit, z: Zutat, n?: Notiz, g?: Gruppe, v?: 1 (Vorrat)}]`
- `schritte`: `[{t: Text, s?: Timer in Sekunden}]`
- Kategorien und Reihenfolge: `KAT_ORDER` (= Abschnitte im Asana-Projekt „Rezepte“). `quelle` = „The Feel Good Cookbook“ für Rezepte aus den Feel-Good-Büchern.

## Wochenplan
- `geplant` ist ein Wochentag (`TAGE`, Montag bis Sonntag) ohne Datum. „Mealprep Montag“ gibt es nicht mehr, alte Einträge zählen als Montag (`planAngleichen`).
- Startseite: Wischkarten (`wochenKarten`) von gestern bis in fünf Tagen (jeder Wochentag genau einmal), beim Öffnen steht heute in der Mitte. Gestern zeigt das Gekochte, sonst das Geplante als „Noch nicht gekocht“, jeweils mit „Für heute einplanen“ (`aufHeute`), nie einen Vorschlag. Tage ohne Plan zeigen einen Vorschlag (`tagesVorschlag`): nur Hauptmahlzeiten (`istHauptmahlzeit`), fest je Datum, nichts davon wird gespeichert. Die heutige geplante Karte hat den Knopf „Gekocht“; danach zeigt heute das gekochte Rezept statt eines Vorschlags.
- Planseite: Heute steht oben, dann die nächsten sechs Tage. Rezept 400 ms gedrückt halten und auf einen anderen Tag ziehen (speichert nur `Geplant`), Mülleimer nimmt es aus dem Plan. „Gekocht“ (nur am heutigen Tag) setzt `Zuletzt gekocht` und nimmt es aus dem Plan. Portionen stehen dort bewusst nicht, nur im Rezept.

## Entdecken (ersetzt seit 01.01.2027 den Kühlschrank)
- Ansicht `#/swipe` (`vSwipe`): Karten wischen, links = weiter, rechts = `planSheet`. Zutatenfilter über `DA` (Name + Muster auf `hauptzutaten`), gewählt in `S.fridge`.
- Was weggewischt wurde, merkt sich das Gerät nur für den Tag (`S.sw`), nichts davon geht an Airtable.

## Design „Waldgrün“
- Von Svenja ausgewählt (01.01.2027): warmes Weiß und Waldgrün, dunkel fast schwarzes Grün mit Salbei. Kein Türkis.
- Farben nur über die CSS-Variablen in `:root` und `html.dark`. Jede Änderung in hell **und** dunkel prüfen.
- Symbole kommen aus `SYM` über `sym(name, größe)`, Kategorien über `KAT_SYM`. Keine Emojis in der Oberfläche. Neue Kategorie = Eintrag in `KAT_ORDER` und `KAT_SYM`.

## Zeiten und Nährwerte
- Die App zeigt Zeiten mit ca. 15 % Puffer, auf 5 Min. aufgerundet (`zeitText`). In Airtable steht immer die Zeit **ohne** Puffer.
- Kalorien und Makros stehen nicht in Airtable, sondern werden in der App aus `zutaten` und `portionen` geschätzt (`naehrwerte`, Tabelle `NW`). Unbekannte Zutaten dort ergänzen; der erste Treffer zählt.

## Neue Versionen
- Die App vergleicht beim Öffnen, Zurückkehren und über ↻ das Datum der `index.html` auf dem Server (`neueVersion`) und lädt sich selbst neu, aber nie beim Kochen, Bearbeiten, Tippen oder Speichern (`beschaeftigt`).

## Arbeiten am Code
- Vor jeder Änderung `git pull` – Paul und Svenja (bzw. ihre Claudes) arbeiten beide am Repo.
- Kleine, gezielte Änderungen; bestehende Funktionen (Kategorien-Kacheln, Filter, Kochmodus, Wochenplan, Entdecken, Einkaufskorb, Fotos, Bearbeiten, Hell/Dunkel) nicht versehentlich entfernen.
- Vor dem Push testen: Syntax (`node -e` mit `new Function(...)` auf den letzten `<script>`-Block) und im Headless-Browser (Playwright) mit lokalem Server (`python3 -m http.server`). Die Schnittstelle ist aus einer Sandbox oft nicht erreichbar – dann `fetch` auf `API` mocken (z. B. `page.route`) mit Beispieldaten im obigen Format.
- Handy zuerst: Layout auf 390 px Breite prüfen.
- Commit-Nachricht auf Deutsch, kurz, was sich für die Nutzer ändert.
