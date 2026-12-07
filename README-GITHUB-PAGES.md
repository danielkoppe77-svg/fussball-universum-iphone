# Fußball-Universum iPhone-PWA – GitHub Pages

1. Lade **alle Dateien und den Ordner `icons`** in das Hauptverzeichnis deines GitHub-Repositorys hoch. `index.html` muss direkt im Hauptverzeichnis liegen.
2. GitHub → Settings → Pages → Deploy from a branch → `main` / `/(root)` → Save.
3. Pages-Link auf dem iPhone in Safari öffnen. Teilen → „Zum Home-Bildschirm“ → Hinzufügen.

Die große App-Datei wurde in kleinere Teile aufgeteilt, damit jeder Upload unter 25 MB bleibt. Alle `app-part-*.bin` Dateien müssen zusammen mit `index.html` hochgeladen werden. Der erste Aufruf benötigt eine Internetverbindung; danach werden die Teile durch den Service Worker für Offline-Starts zwischengespeichert. Spielstände werden lokal im Browser des iPhones gespeichert.
