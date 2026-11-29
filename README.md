# iRadio-Community-FW

Von und für die Community: eine kostenlose Community-Firmware für iRadio UV-98 Plus und Radtel RT-880.

## Firmware-Grundlage eingebunden

Das Rust-Projekt [RT880-UV98-Rust-Firmware](https://github.com/YaziAranea/RT880-UV98-Rust-Firmware) ist als Git-Submodul unter `upstream/RT880-UV98-Rust-Firmware` eingebunden.

- Upstream-Stand: R59.2
- Gepinnter Commit: `104f77e89cddeaf88909af37405f9af98e0f4f15`
- Originalprojekt-Lizenz: MIT (Drittanbieterbestandteile behalten ihre jeweiligen Lizenzen)
- Status: experimentelle PRE-ALPHA-Basis; noch keine von uns geprüfte oder freigegebene Firmware.

Repository mit Quellcode auschecken:

```sh
git clone --branch development --recurse-submodules https://github.com/glucosedaten/iRadio-Community-FW.git
```

Details zu Herkunft, Lizenz, Hardwareprüfung und Sicherheitsanforderungen stehen in [UPSTREAM.md](UPSTREAM.md).

**Wichtig:** Noch nicht auf ein Funkgerät flashen. Vorher müssen wir die konkrete Hardware-Revision des UV-98 Plus prüfen und eine verifizierte Sicherung der Originalfirmware, Kalibrierung und des auslesbaren NOR-Speichers besitzen.
