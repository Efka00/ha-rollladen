# ha-rollladen – Hinweise für Claude

Custom Integration `rollladen` für Home Assistant (Nachfolger der
AppDaemon-App `asc_rollladen.py`), installiert über den Marketplace (HACS).
Steuert alle 13 Rollläden im Haus. Sprache im Code, in der Oberfläche und im
Chat: Deutsch.

## Aufbau

- `custom_components/rollladen/logik.py` – alle Entscheidungen, ohne HA-Import,
  getestet in `tests/test_logik.py`. Neue Logik gehört hierher, mit Test.
- `anlage.py` – Verbindung zu HA: Listener, Cover-Fahrten, Push, Speicher.
- Push-Nachrichten gehen an die Companion-App (`notify.mobile_app_*`); Buttons
  kommen über das Event `mobile_app_notification_action` zurück.
- Kein Helfer, keine Automation, kein YAML in HA – alles steckt in der
  Integration.

## Tests

    python3 -m unittest discover -s tests -v

Für einen Probelauf mit HA-Imports reicht `pip install --break-system-packages homeassistant`.

## Ablauf einer Änderung (geht komplett aus einem Claude-Chat)

1. Code ändern, Tests ergänzen und laufen lassen.
2. Version hochzählen in `custom_components/rollladen/manifest.json`.
3. README: „**Stand:** Version X.Y.Z“ anpassen und unter „Versionen“ oben einen
   Eintrag `- **X.Y.Z** (TT.MM.JJJJ): Was sich geändert hat.` ergänzen. Dieser
   Text wird zum Release-Text.
4. Commit auf `main`, Nachricht `X.Y.Z: Kurzbeschreibung`, mit
   `Co-Authored-By`-Zeile. Erst pushen, wenn Martin zugestimmt hat.
5. Nach dem Push auf `main` legt `.github/workflows/release.yml` Tag und
   Release `vX.Y.Z` selbst an (nur wenn es die Version noch nicht gibt; vorher
   laufen die Tests). Keinen Tag pushen und kein Release per API anlegen: beides
   ist aus Chat-Sitzungen gesperrt (Tag-Push bricht ab, Release-API HTTP 403).
   Reine Doku-/Workflow-Commits ohne neue Version erzeugen kein Release.
6. Prüfen: `gh api repos/Efka00/ha-rollladen/releases --jq '.[0].tag_name'`
   (nur REST, GraphQL ist gesperrt) und die Check-Runs des Commits.
7. Martin installiert das Update im Marketplace und startet HA neu. Vorher macht
   er selbst einen Proxmox-Snapshot – Claude legt keine Backups an und startet
   HA nicht ohne sein OK neu.
