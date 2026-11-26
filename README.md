# MQB CrowPanel Firmware – öffentliche Releases

**Offizieller Firmware-Updatekanal** für das ELECROW CrowPanel **2.1 DHE03921D** (ESP32-S3) mit MQB-Rundanzeige.

**Powered By Janik Lowis**

Die CrowPanel-Firmware ist bewusst **getrennt** von den Windows-Manager-Updates.

| Komponente | Repository |
|---|---|
| Windows-Manager | [JanikLAC/MQBManager-Releases](https://github.com/JanikLAC/MQBManager-Releases) |
| CrowPanel-Firmware | **JanikLAC/MQBFirmwareReleases_Controller** |
| Entwickler-Quellcode | Privates Repository `JanikLAC/MQBManager` |

## Firmware aus dem Manager aktualisieren

Ab **MQB Control Hub 1.6.0** öffnest du **Firmware Center** und klickst:

**Firmware-Updates suchen → Update herunterladen → Auf Display installieren.**

Die Suche und der Download erfolgen **ohne GitHub-Token**. Das Programm prüft ein Ed25519-signiertes JSON-Manifest, Dateigröße, SHA-256, Firmwareversion, Hardwarekennung `DHE03921D`, ESP32-S3 und die Paketstruktur. Ein Firmware-Flash erfolgt **nie automatisch** und erfordert eine gesonderte Bestätigung.

> **Wichtig:** Ein Firmware-Flash ist nicht dasselbe wie ein Windows-Update. Nur bei stabiler USB-Verbindung, passendem Board, kompatibler Partitionstabelle und vorhandener Sicherung durchführen.

## Erstes Firmware-Testrelease

- **Git-Tag:** `firmware-v0.11.0-test`
- **Titel:** `MQB CrowPanel 0.11.0 – GitHub-Firmware-Test`
- **Release-Typ:** **Pre-release**
- **EXAKTE, unveränderte Release-Assets:**
  - `MQBFirmware_update.json`
  - `MQB_V0.11.0.mqbupdate`

Die beiden Dateien aus dem vorbereiteten Upload-ZIP **entpacken und einzeln hochladen**; nicht das ZIP als einziges Asset verwenden.

[Veröffentlichungsanleitung](docs/FIRMWARE_0.11.0_TEST.md) · [GitHub Releases](https://github.com/JanikLAC/MQBFirmwareReleases_Controller/releases)

**Stand:** Firmware `0.11.0` ist der bereits vorhandene Firmwarestand, **keine neu entwickelte 0.11.1**. Hardwareflash, Touch und OBD-Betrieb sind noch nicht auf diesem Teststand bestätigt; das Release darf nicht als stabil ausgegeben werden.

## Sicherheit

**Niemals** private Ed25519-Signierschlüssel, GitHub-PATs, private Cloudfreigaben oder Passwörter hochladen. Die öffentliche Prüfschlüsselhälfte darf im Manager enthalten sein. Der private Signierschlüssel gehört in ein separates, verschlüsseltes Offline-Backup.

Das `.mqbupdate` enthält nur die Display-App und ist für kompatible Installationen gedacht. `.mqbinstall` ist ein Factory-Installationspaket und kann Einstellungen/Kopplungen löschen; es ist **kein** automatisches Online-Update.
