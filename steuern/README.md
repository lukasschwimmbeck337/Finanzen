# Steuern – Web-App (Version 5)

Einkommensteuer verstehen, übers Jahr alles eintragen und als PDF für den Steuerberater oder als ELSTER-Vorlage exportieren. Läuft als Web-App (PWA) auf iPhone und Android, gehostet über GitHub Pages unter `/steuern/`. Im Netz liegt nur der App-Code, die Daten bleiben verschlüsselt auf dem Gerät.

## Dateien
- `index.html` (komplette App), `sw.js` (Offline-Cache, nur App-Dateien, eigener Bereich `/steuern/`), `manifest.webmanifest`, Icons.

## Sicherheit
- Gleicher Aufbau wie Vermietung und Finanzplanung (Tresor v3: Wiederherstellungscode, Face ID über Passkey, Geräteschlüssel). Speicher: `st.web.v3` in localStorage, IndexedDB `steuern`.
- Content-Security-Policy: `connect-src 'none'`, keine externen Quellen.
- Sicherung = kompletter Tresor als JSON-Datei über das Teilen-Menü. Erinnerung nach 7 Tagen.

## Import aus der Vermietungs-App
Liest eine Sicherung der Vermietungs-App (Face ID oder Wiederherstellungscode) oder, im selben Browser, direkt deren Tresor. Es wird nur gelesen, nie geschrieben.

## Lohnsteuerbescheinigung per Foto
Texterkennung mit Tesseract.js 7 (Apache 2.0) und deutschen Sprachdaten, alles unter `ocr/` selbst gehostet. Läuft als Worker auf dem Gerät, das Foto wird weder übertragen noch gespeichert. `sw.js` lädt `ocr/` nur einmal (rund 5 MB).

## Ausgaben-Helfer
`HF` = Fragen, `HZ` = Ergebnisse, `HS` = Suchbegriffe „Kann ich das absetzen?“. Jährlich auf Beträge prüfen.

## Steuerjahr importieren
Unter „Daten“: JSON mit `{app:'steuern-import', v:1, jahr, stamm, jahrDaten, belege}`. Importdateien enthalten persönliche Daten und gehören nicht ins Repository.

## Jedes Jahr anpassen
- `JAHRE` im Script: Tarif nach § 32a EStG, Freibeträge, Höchstbeträge, Fristen. 2027 rechnet vorläufig mit den Werten von 2026.
- `einfach()`: schlichte Liste für den Steuerberater (nur Angaben). `anlagen()`: ELSTER-Vorlage, Zeilennummern der Formulare (Stand 2025).
- Bei jeder neuen Version `WEBVER` in `index.html` und `CACHE` in `sw.js` hochzählen.
