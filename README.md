# 2BReadomized 📖🎲

Deine Bücher-App mit **Pool**, **Archiv** und **Gelesen** – gebaut mit dem neuesten **Material 3 Design System** (Google Material Web Components).

## Funktionen

- **Bücher anlegen** mit Titel, Autor, Coverbild, 5-Sterne-Ranking und Tags
- **Drei Listen:** Pool, Archiv, Gelesen – jederzeit verschiebbar
- **Zufallsauswahl aus dem Pool** (Shuffle-Button oben rechts) – „Was lese ich als Nächstes?"
- **Sortierbare Listen** nach Autor, Titel, Ranking oder Erstellungsdatum, Richtung umschaltbar; Einstellungen werden gemerkt
- **Cover hinzufügen** auf drei Wegen:
  - 📷 **Foto aufnehmen** (Kamera, ideal am Handy)
  - 🖼️ **Aus Galerie wählen**
  - 🔎 **Bildsuche im Web** (Openverse API mit Wikimedia-Commons-Fallback, freie Lizenzen)
- **CSV-Import & Export** mit wählbarer Liste und **Duplikat-Warnung** (Titel + Autor); Duplikate können übersprungen werden
- **Light & Dark Mode** automatisch nach Systemeinstellung
- Alle Daten bleiben **lokal im Browser** (IndexedDB) – kein Server, kein Account

## Nutzung

Einfach `index.html` im Browser öffnen oder die App über GitHub Pages hosten:

1. Repository → *Settings → Pages*
2. Source: *Deploy from a branch* → `main` / `(root)`
3. Die App ist dann unter `https://<nutzer>.github.io/2BReadomized/` erreichbar

Am Handy funktioniert die Kamera-Funktion direkt über die Seiten-Kamera (https erforderlich).

## CSV-Format

Trennzeichen `;` (oder `,`), UTF-8, mit Kopfzeile:

```csv
Titel;Autor;Bewertung;Tags;Liste;ErstelltAm;CoverURL
Der Hobbit;J. R. R. Tolkien;5;Fantasy,Klassiker;Pool;2024-01-15;https://…
```

- Spalten werden per Name erkannt (dt./engl. Bezeichner), fehlt die Kopfzeile, wird die obige Reihenfolge angenommen
- `Liste` pro Zeile optional (Pool/Archiv/Gelesen), sonst gilt die im Import-Dialog gewählte Liste
- Vor dem Import werden mögliche **Duplikate** (gleicher Titel + Autor, bereits vorhanden oder doppelt in der Datei) aufgelistet; per Checkbox lassen sie sich überspringen
- Bewertung akzeptiert `5`, `4,5` oder `4/5` und wird auf 0–5 begrenzt

## Cloud-Sync (privat, optional)

Die App kann deine Bücher automatisch in einem **privaten GitHub-Repo in deinem Konto** sichern – nur du hast mit deinem Token Zugriff:

1. **Privates Repo anlegen:** [github.com/new](https://github.com/new) → Name z. B. `2breadomized-daten`, Sichtbarkeit **Private** (leer, ohne README).
2. **Token erstellen:** [Fine-grained Token](https://github.com/settings/personal-access-tokens/new) → Repository access: *Only select repositories* → dein Daten-Repo → Permissions → **Contents: Read and write** → Generate.
3. **In der App:** Cloud-Icon ☁️ oben rechts → Nutzername, Repo und Token eintragen → **Verbinden**.

Danach wird nach jeder Änderung automatisch hochgeladen (abschaltbar). Auf einem zweiten Gerät einfach dasselbe eintragen – Bücher werden beim Start zusammengeführt (neuere Bearbeitung gewinnt, gelöschte Bücher bleiben gelöscht).

Das Token gilt nur für dieses eine Repo, wird nur im Browser gespeichert und niemals übertragen außer an `api.github.com`. Der App-Link selbst bleibt für jeden offen, enthält aber keinerlei Daten.

## Technik

- Eine einzige `index.html` – kein Build-Schritt, keine Abhängigkeiten außer den Material-Web-CDN-Modulen (`@material/web`) und Google Fonts
- Speicherung in **IndexedDB** (Bücher inkl. Cover als kompakte Data-URLs, max. 800 px, JPEG)
- Bildersuche: [Openverse](https://api.openverse.org/) (CC-lizenzierte Bilder), Fallback [Wikimedia Commons](https://commons.wikimedia.org/)

## Mitwirken

Fehler gefunden oder eine Idee? Öffne ein Issue oder einen Pull Request.
