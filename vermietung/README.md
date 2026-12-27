# Vermietung – Web-App (Version 3)

Läuft als Web-App (PWA) auf iPhone und Android, gehostet über GitHub Pages unter `/vermietung/`. Im Netz liegt nur der App-Code, die Daten bleiben verschlüsselt auf dem Gerät.

## Dateien
- `index.html` (komplette App), `sw.js` (Offline-Cache, nur App-Dateien, eigener Bereich `/vermietung/`), `manifest.webmanifest`, Icons.

## Sicherheit (wie Finanzplanung)
- Daten: AES-256-GCM mit zufälligem Datenschlüssel (DEK), gespeichert in localStorage (`vm.web.v3`).
- Der DEK liegt nur eingepackt im Tresor, mit mehreren Schlössern:
  - `rec`: Wiederherstellungscode (24 Zeichen, PBKDF2-SHA256 150.000 Runden). Immer vorhanden.
  - `prf`: Face ID / Fingerabdruck über Passkey mit WebAuthn-PRF (HKDF-SHA256).
  - `gate` + `dev`: Falls kein PRF: Passkey als Sperre plus nicht exportierbarer Geräteschlüssel in IndexedDB (`vermietung`).
  - nur `dev`: ohne Passkey, öffnet direkt.
- Content-Security-Policy: `connect-src 'none'`, keine externen Quellen.
- Sicherung = kompletter Tresor als JSON-Datei über das Teilen-Menü. Erinnerung nach 7 Tagen.
- Sperre nach mehr als 1 Minute im Hintergrund (bei Face ID).
- Import: `Vermietung-Daten.json` (aus der Excel) oder Backups der Scriptable-Version (`VMB1.…` mit Backup-Passwort).

## Mieteingang (Version 2)
- Auf der Übersicht: aufklappbare Abhak-Liste je Monat (zugeklappt mit Monat, Anzahl bezahlt und offenem Betrag) (Pfeile für Vor-/Folgemonat). Ein Tipp auf den Kreis markiert die Warmmiete als eingegangen (Datum = heute).
- In der Wohnung unter „Zahlungen“: die letzten 12 Monate, mit Betrag (für Teilzahlungen) und Eingangsdatum.
- Ab dem 4. des Monats gilt eine nicht abgehakte Miete als offen. Rückstände aus Vormonaten stehen rot oben auf der Übersicht (gezählt ab dem ersten Monat mit Erfassung, `zahlStart`).
- Daten je Einheit in `zahlungen` (`{"2026-12": {ok, betrag, datum}}`). Automatischer Abgleich mit dem Konto ist bewusst nicht eingebaut (keine Internetverbindung der App).
