# Upload Abschlussarbeiten

Formular, mit dem Studierende ihre Bachelor- oder Masterarbeit in die LRZ-Sync+Share-Ordner der AG hochladen.
Es erzeugt ein Übersichts-PDF und eine `metadata.json` und lädt beide mit dem PDF der Arbeit und optional einem ZIP mit
Daten und Skripten hoch.

- Original: `Uebersicht_Abschlussarbeit.html` im lokalen Projektordner der AG.
- Aktualisieren: Original bearbeiten, nach `index.html` kopieren, committen, pushen. GitHub Pages veröffentlicht automatisch.
- Upload-Links: Konstante `TARGETS` im Skriptteil. Bei neuen LRZ-Links auch `LINKS` im Abholskript ändern.
- Abholung aufs NAS: einmal zum Semesterende `werkzeuge\Abschlussarbeiten_abholen.bat` starten (erst Probe, dann
  echter Lauf). Das Skript liest über die Freigabelinks und ändert auf LRZ nichts. Ordner, die der Bericht als
  „auf LRZ löschbar“ führt, danach in der LRZ-Weboberfläche löschen.
