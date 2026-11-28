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

Die App kann deine Bücher in einer **Firestore-Datenbank in deinem eigenen Firebase-Projekt** (Google, kostenloser Spark-Plan, keine Kreditkarte nötig) sichern. Zugriff hat ausschließlich dein Google-Konto – erzwungen durch Firestore Security Rules, nicht durch einen Token.

Einrichtung (einmalig, 5 Schritte – dieselbe Anleitung zeigt die App im Cloud-Dialog ☁️ oben rechts):

1. **Firebase-Projekt anlegen:** [console.firebase.google.com](https://console.firebase.google.com) → „Projekt hinzufügen“ (z. B. `2breadomized`).
2. **Google-Anmeldung:** Build → Authentication → „Get started“ → Anbieter **Google** aktivieren; danach unter Settings → „Authorized domains“ die Pages-Domain (`<nutzer>.github.io`) hinzufügen.
3. **Datenbank:** Build → Firestore Database → „Datenbank erstellen“ (Produktionsmodus, Standort z. B. `europe-west3`).
4. **Regeln setzen** (Firestore → Regeln → ersetzen → Veröffentlichen) – damit darf *nur dein Konto* lesen/schreiben:

   ```txt
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{uid}/{document=**} {
         allow read, write: if request.auth != null
           && request.auth.uid == uid;
       }
     }
   }
   ```

5. **Verbinden:** Projekteinstellungen → Ihre Apps → Web-App hinzufügen → Block `firebaseConfig` kopieren → in der App im Cloud-Dialog einfügen → „Mit Google anmelden“.

Danach synchronisiert die App automatisch nach jeder Änderung (abschaltbar); beim Start wird abgeglichen – neuere Bearbeitungen gewinnen, gelöschte Bücher bleiben gelöscht (Tombstone-Merge). Sehr große Cover (> ~900 KB) bleiben der Einfachheit halber lokal im jeweiligen Browser.

## Technik

- Eine einzige `index.html` – kein Build-Schritt, keine Abhängigkeiten außer den Material-Web-CDN-Modulen (`@material/web`) und Google Fonts
- Speicherung in **IndexedDB** (Bücher inkl. Cover als kompakte Data-URLs, max. 800 px, JPEG)
- Bildersuche: [Openverse](https://api.openverse.org/) (CC-lizenzierte Bilder), Fallback [Wikimedia Commons](https://commons.wikimedia.org/)

## Mitwirken

Fehler gefunden oder eine Idee? Öffne ein Issue oder einen Pull Request.
