# Server-Einstellungen: dariofriseurapi

Zugangsdaten stehen nicht im Repository. Der Server bekommt sie zur Laufzeit, entweder als
**Umgebungsvariable** oder über eine Datei **`appsettings.Production.json`** im Programmordner auf dem Server
(neben der DLL). Umgebungsvariablen haben Vorrang. Als Vorlage dient `appsettings.example.json`.

| Einstellung | Umgebungsvariable | Pflicht | Bedeutung |
|---|---|---|---|
| `ConnectionStrings:DefaultConnection` | `ConnectionStrings__DefaultConnection` | ja | Datenbank-Verbindung |
| `Email:SmtpUsername` | `Email__SmtpUsername` | nein | Benutzername beim Mailanbieter |
| `Email:SmtpPassword` | `Email__SmtpPassword` | nein | SMTP-Schlüssel des Mailanbieters |

- **Pflicht = ja:** Fehlt der Wert, startet die Anwendung nicht. Der Grund steht im Log, ohne den Wert selbst.
- **Pflicht = nein:** Die Anwendung startet und meldet die fehlende Einstellung als Fehler im Log.
- Der Platzhalter `BITTE_SETZEN` zählt als nicht gesetzt.
- In `Development` wird nicht geprüft.

## Reihenfolge

1. **Vor dem Mergen** die `appsettings.Production.json` vom Server sichern. Ein `git pull` löscht die lokale Kopie, weil Git
   die Datei nicht mehr verfolgt.
2. Datenbank-Passwort und SMTP-Schlüssel neu vergeben und auf dem Server eintragen.
3. Neue Version veröffentlichen, dann eine Testbuchung und den Mailversand prüfen.

## Hinweise

- `bin/`, `obj/` und die `publish`-Ordner gehören nicht mehr zum Repository. `dotnet publish -c Release` erzeugt sie neu.
- Alte `publish`-Ordner auf dem Rechner und auf dem Server können frühere Zugangsdaten enthalten. Bitte löschen.
- Lokal wird LocalDB genutzt, keine entfernte Datenbank.
- Vergib alle Zugangsdaten neu und übernimm keine früher verwendeten Werte.
- Trag echte Werte nie in eine Datei ein, die Git verfolgt. `appsettings.Production.json` ist in `.gitignore` eingetragen.
