# Erstes Firmware-Release: 0.11.0 (Test)

**Status: Release-Dateien vorbereitet; die Binäranhänge müssen noch über die GitHub-Weboberfläche veröffentlicht werden.**

Öffne [New release](https://github.com/JanikLAC/MQBFirmwareReleases_Controller/releases/new).

| Einstellung | Wert |
|---|---|
| Repository | `JanikLAC/MQBFirmwareReleases_Controller` (public) |
| Tag | `firmware-v0.11.0-test` |
| Target | `main` |
| Titel | `MQB CrowPanel 0.11.0 – GitHub-Firmware-Test` |
| Release-Typ | **Pre-release** |

**Vorbereitete Dateien herunterladen:** `MQBFirmware_0.11.0_GITHUB_RELEASE_UPLOAD.zip`.

Das ZIP lokal entpacken und die **zwei Dateien einzeln** als Assets hochladen:

- `MQBFirmware_update.json`
- `MQB_V0.11.0.mqbupdate`

Danach **Publish release**.

## Prüfsummen

| Release-Asset | SHA-256 |
|---|---|
| `MQBFirmware_update.json` | `7437d4d8dadb451e7e86dd5f27e8dc255899a987bd544e18b4252aaaa135aa23` |
| `MQB_V0.11.0.mqbupdate` | `50ff64a57455e94968cd27471ee4ec65c0e01ab53a0a134e623b4bf734751a09` |

Der Manager 1.6.0 prüft das signierte Manifest, die äußere SHA-256-Prüfsumme und die innere `manifest.json`/`app.bin`-Integrität. **Keine Datei nachträglich umbenennen oder bearbeiten**.

## Test

1. In MQB Control Hub **1.6.0** den Bereich **Firmware Center** öffnen.
2. Auf **Firmware-Updates suchen** klicken. Es sollte `firmware-v0.11.0-test` gefunden werden.
3. Auf **Update herunterladen** klicken. Das Log muss `FIRMWARE_GITHUB_STATUS=verified` zeigen.
4. **Erst falls nötig**, auf dem richtigen CrowPanel das `.mqbupdate` über USB installieren. Zuvor Kompatibilität und Sicherung prüfen.

Das ist ein Test des **GitHub-Download- und Prüfweges**. Es wurde keine neue Firmware 0.11.1 erstellt; die Version `0.11.0` ist identisch zum eingebetteten Paketstand. Ein Flash derselben Version ist im Normalfall nicht erforderlich.

## Fehlerdiagnose

Teile nur die Logzeilen `FIRMWARE_GITHUB_...` und gegebenenfalls Fehlermeldungen. **Keine Tokens, Passwörter oder Signierschlüssel**.

Hardware: ELECROW CrowPanel 2.1 **DHE03921D**, ESP32-S3. Die bisherige Firmware wurde auf echter Hardware noch nicht vollständig bestätigt.
