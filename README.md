# Pinchflat-NGX for Home Assistant

Inoffizieller HAOS-App-Wrapper für das [Originalprojekt Pinchflat-NGX](https://github.com/TheBadFella/Pinchflat-NGX). Verwendet direkt das veröffentlichte SQLite-Containerimage (amd64/arm64). Kein eigener Docker-Build, kein HACS und keine SSH-Update-Automation erforderlich.

## Repository einrichten

1. Auf GitHub ein öffentliches Repository `ha-pinchflat-ngx` erstellen (Standardbranch `main`). Den Inhalt dieses Archivs einschließlich `.github/` in dessen Wurzel committen. Falls du einen anderen Repository-Namen oder Account verwendest, `url` und `maintainer` in `repository.yaml` anpassen.
2. GitHub Actions aktivieren, falls deaktiviert. Der Workflow benötigt Schreibrechte für den Repository-Inhalt (`contents: write` ist bereits im Workflow gesetzt); die Branch-Regeln müssen dem Workflow direkte Commits erlauben.
3. Unter **Actions → Sync Pinchflat version → Run workflow** den ersten Lauf manuell starten. Der Workflow prüft danach alle sechs Stunden auf neuere stabile Releases. Eine neue Versionsnummer wird nur übernommen, wenn das zugehörige Image für Linux amd64 und arm64 verfügbar ist. Es wird kein eigenes Image veröffentlicht. GitHub kann Zeitpläne öffentlicher Repositorys nach 60 Tagen ohne Repository-Aktivität deaktivieren; dann den Workflow wieder aktivieren.
4. In HAOS: **Einstellungen → Apps → App-Store → ⋮ → Repositorys**. URL `https://github.com/SirShrimp/ha-pinchflat-ngx` eintragen (bei abweichendem Namen entsprechend ändern).
5. Pinchflat-NGX aus diesem Repository installieren und starten. Bei vorhandener lokaler Installation zuerst die Migration unten beachten.

## Betrieb

- Weboberfläche: `http://homeassistant:8945` (Hostname ggf. anpassen).
- Persistente App-Konfiguration im app-spezifischen Verzeichnis (`/app_configs/<App-ID>/`, im Container `/config`).
- Medien: `/media/pinchflat/` (im Container `/downloads/pinchflat`).
- RSS-Endpunkte sind aktiviert. Keine Router-Portfreigabe einrichten; die Weboberfläche ist standardmäßig ohne zusätzliche Authentifizierung erreichbar. Nur in einem vertrauenswürdigen LAN betreiben.
- Updates erscheinen über den Supervisor unter **Einstellungen → Updates**. Automatische Installation ist optional und von der Versionsprüfung auf GitHub unabhängig.
- Die iframe-Einbettung wird nicht konfiguriert; die vorherige Einstellung hat im vorhandenen Setup nicht funktioniert. Ingress ist ebenfalls nicht eingerichtet.

## Migration von `local_pinchflat`

Die GitHub-App erhält eine andere App-ID; ihre öffentliche Konfiguration wird nicht automatisch aus der lokalen App übernommen. Medienpfad und Containerpfade bleiben identisch.

1. Bestehende Pinchflat-App stoppen und den Autostart/Watchdog deaktivieren. Ein Backup der App und der Medien erstellen; Medien sind nicht zwingend Bestandteil des App-Backups. Alte App noch nicht deinstallieren. SQLite-Datenbank nur bei gestoppter App kopieren.
2. Neue App aus dem GitHub-Repository installieren, aber noch nicht starten. Im Terminal & SSH mit `ha apps list` und `ls -la /app_configs` die tatsächliche neue App-ID und die Verzeichnisse kontrollieren. Falls `/app_configs` nicht gemountet ist, auf die jeweiligen App-Konfigurationsfreigaben via Samba zurückgreifen oder den passenden Terminal-Zugriff einrichten.
3. Den **gesamten Inhalt** von `/app_configs/local_pinchflat/` in das Konfigurationsverzeichnis der neuen App kopieren, inklusive versteckter Dateien wie `.secret_key_base`. Zielverzeichnis und Eigentümer/Berechtigungen prüfen. Beispiel im Terminal (Platzhalter durch echte App-ID ersetzen):

   ```sh
   cp -a /app_configs/local_pinchflat/. /app_configs/NEUE_APP_ID/
   ```

   Keine Medien verschieben. Nicht gleichzeitig beide Apps starten (Portkonflikt und gemeinsamer Medienpfad).
4. Neue App starten. Weboberfläche, Playlist, Einstellungen, vorhandene Dateien und RSS-Link prüfen. Falls sich der RSS-Link geändert hat, Podcast Addict anpassen. Bis die Migration verifiziert ist, alte App und deren Konfiguration behalten.
5. Erst danach die alte lokale App entfernen und den bisherigen Template-Update-Helfer, die Pinchflat-Shell-Commands, das Update-Skript sowie den ausschließlich hierfür erzeugten SSH-Key entfernen. SSH-Port nur deaktivieren, falls er nicht anderweitig gebraucht wird. Die GitHub-Integration kann für andere Repositorys bestehen bleiben.

## Referenzen

- [HA-App-Konfiguration](https://contributors.home-assistant.io/apps/reference/configuration/)
- [HA-App-Repository](https://contributors.home-assistant.io/apps/guides/repository/)
- [Pinchflat-NGX Releases](https://github.com/TheBadFella/Pinchflat-NGX/releases)
- [Pinchflat-NGX Umgebungsvariablen](https://github.com/TheBadFella/Pinchflat-NGX/wiki/Environment-Variables)

Stand: 2026-12-04. Ausgangsversion 2026.11.3. Die Definition basiert auf der bereits lokal funktionierenden Konfiguration; der GitHub-Workflow und die Migration wurden nicht auf einem echten HAOS-System ausgeführt.
