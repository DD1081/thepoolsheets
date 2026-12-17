# THEPOOLsheets

Web-App fürs iPad: Leadsheets (PDF, Word .docx, Bilder) verwalten, Setlists bauen und auf der Bühne im Vollbild durchblättern. Songs und Setlists liegen als gemeinsame Band-Bibliothek im Ordner `data/` dieses Repositorys; jedes Gerät hält eine Offline-Kopie.

## Auf GitHub Pages veröffentlichen

1. Auf github.com ein neues **öffentliches** Repository anlegen, z. B. `leadsheets`.
2. Im Repository auf **Add file → Upload files** gehen und den **Inhalt** dieses Ordners hochladen (nicht den Ordner selbst – `index.html` muss im Hauptverzeichnis liegen). Die versteckte Datei `.nojekyll` ist optional – falls sie beim Hochladen fehlt, ist das kein Problem.
3. **Settings → Pages**: unter „Build and deployment“ als Source **Deploy from a branch** wählen, Branch `main` und Ordner `/ (root)`, dann speichern.
4. Nach ein bis zwei Minuten ist die App unter `https://<dein-github-name>.github.io/leadsheets/` erreichbar.

## Aufs iPad bringen

1. Die Adresse in **Safari** öffnen.
2. **Teilen → Zum Home-Bildschirm**.
3. Die App ab jetzt nur noch über das Icon starten. Danach funktioniert sie komplett offline.

## Band-Bibliothek

- Alle Songs, Dateien und Setlists liegen in `data/` (`songs/<id>.json`, `files/<id>.<ext>`, `setlists/<id>.json`).
- Beim Start, beim Zurückkehren in die App und alle 5 Minuten holt jedes Gerät den neuesten Stand und speichert ihn lokal. Auf der Bühne geht alles ohne Internet.
- Lesen geht ohne Anmeldung. Zum Ändern trägt man unter ⚙︎ den **Band-Schlüssel** ein: ein GitHub-Token (fine-grained), das nur für dieses Repository gilt und nur **Contents: Read and write** darf. Änderungen ohne Schlüssel bleiben auf dem Gerät und werden hochgeladen, sobald ein Schlüssel da ist.
- Jede Änderung ist ein Commit, der ganze Verlauf bleibt erhalten. Gelöschtes landet in `data/_papierkorb/` und kann von dort zurückgeholt werden.
- Gleichzeitige Änderungen an verschiedenen Songs vertragen sich; ändern zwei Leute denselben Song, gilt die zuletzt hochgeladene Fassung.

## Bedienung auf der Bühne

- Rechts tippen oder nach links wischen: weiter (nächste Seite bzw. nächster Song)
- Links tippen oder nach rechts wischen: zurück
- Mitte tippen: Menü mit Liste, Ansicht (ganze Seite / Breite) und Nachtmodus
- Bluetooth-Fußpedale, die Pfeiltasten oder Bild auf/ab senden, funktionieren direkt.
- Solange die Bühnenansicht offen ist, bleibt das Display an.

## Updates

Nach jeder Code-Änderung in `sw.js` die Konstante `VERSION` erhöhen (z. B. `v2`). Dann lädt das iPad beim nächsten Start mit Internet die neue Version und meldet „Neue Version installiert“.
