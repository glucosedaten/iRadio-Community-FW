# Project handoff – iRadio UV-98 Plus / Radtel RT-880 Community Firmware

**Stand: 2026-11-29**  
**Arbeitsbranch: `development`**  
**Projektstatus: pausiert – Recherche-/Vorbereitungsphase, keine Hardwarefreigabe**

## 1. Zweck dieses Repositories

Aufbau einer Community-Firmware für iRadio UV-98 Plus und Radtel RT-880 auf Basis nachvollziehbarer, offen dokumentierter Quellen. Ziel ist zunächst eine belastbare technische Bestandsaufnahme und keine kurzfristig flashbare Firmware.

Die aktive Arbeit wurde auf Wunsch des Nutzers vorerst pausiert. Als nächstes wird zunächst das separate JS8Call-Projekt weiterbearbeitet. Dieses Repository bleibt als sauber dokumentierter Projektstand erhalten.

## 2. Nutzergerät – bekannte Daten

Vom Typenschild des Nutzers abgelesen:

- Hersteller/Marke: iRadio
- Modell: UV-98 Plus
- Seriennummer: `25UV98P01717`
- Ausgangsleistung laut Typenschild: 10 W
- Versorgung laut Typenschild: 7,4 V

NicSure beschreibt in seiner nicFW-880-BETA-01-Ankündigung Unterstützung für iRadio UV-98 Plus mit Seriennummern über 300. Die angegebene Seriennummer liegt deutlich darüber. Das ist ein positives Indiz für die neuere Gerätegeneration, ersetzt aber **keine Prüfung der konkreten Platinenrevision und Bauteilbestückung**.

**Installierter Firmwarestand:** NicFW latest laut Nutzerangabe. Exakte Versionsnummer/Build wurde noch nicht erfasst.

**Wichtig:** NicFW auf dem Gerät bleibt unangetastet. Keine Flashversuche, kein Test-Build und keine Schreib-/Löschoperationen am Gerät ohne ausdrückliche Freigabe und vollständige Sicherheitsvorbereitung.

## 3. Eingebundene Upstream-Basis

Das Repository `YaziAranea/RT880-UV98-Rust-Firmware` ist als Git-Submodul eingebunden:

- Upstream: https://github.com/YaziAranea/RT880-UV98-Rust-Firmware
- Lokaler Pfad: `upstream/RT880-UV98-Rust-Firmware`
- Gepinnter Commit: `104f77e89cddeaf88909af37405f9af98e0f4f15`
- Upstream-Stand bei Integration: R59.2
- Originalprojekt-Lizenz: MIT; Drittanbieterbestandteile behalten ihre jeweiligen Lizenzen.

Der Upstream kennzeichnet die Firmware als PRE-ALPHA/experimentell. Das Submodul ist eine nachvollziehbare Quellcode-Basis, **keine** bestätigte Kompatibilitäts- oder Flashfreigabe für das Nutzergerät.

Zum Klonen inklusive Submodul:

```sh
git clone --branch development --recurse-submodules https://github.com/glucosedaten/iRadio-Community-FW.git
```

Bei bereits vorhandenem Clone:

```sh
git submodule update --init --recursive
```

Weitere Angaben stehen in `UPSTREAM.md`.

## 4. Vergleichsquellen und externe Repositories

Diese Quellen sollen bei Wiederaufnahme gezielt geprüft werden. Bisherige Web-Recherche ist eine Quellenliste und noch keine vollständige Code-/Schaltplanprüfung.

1. **NicSure Dokumentation**
   - https://github.com/nicsure/nicFW880_950_Docs
   - Besonders: Firmware-Tab, Modellwahl, Backup-/Restore-Verfahren und Hinweise zum UV-98.
   - Dokumentationshinweis: https://github.com/nicsure/nicFW880_950_Docs/blob/main/RMS880.wiki/Firmware-Tab.md

2. **nicFW880 Manual**
   - https://github.com/rampa069/nicfw880-manual
   - Besonders: Hardware-Unterstützung, Menü-/Funktionserklärungen, Versionshistorie und Hinweise auf Modellunterschiede.
   - Beta-Changelog: https://github.com/rampa069/nicfw880-manual/blob/main/wiki/changelog/beta-releases.md

3. **Multi-UVTools**
   - https://github.com/spm81/Multi-UVTools
   - Als Vergleich für Flash-/Seriell-Kommunikation, Firmware-Auswahl und Codeplug-/Backup-Workflows untersuchen.
   - Nicht ungeprüft übernehmen; Tool-Unterstützung bedeutet nicht automatisch, dass alle Funktionen für jede Hardware-Revision gleich sind.

4. **Rust-Firmware-Upstream**
   - https://github.com/YaziAranea/RT880-UV98-Rust-Firmware
   - Bereits als Submodul auf einen festen Commit gepinnt. Bei späteren Vergleichen den Pin nicht stillschweigend verschieben.

## 5. Bereits bekannte technische Vorsichtspunkte

Aus der bisherigen Sichtung der gepinnten Rust-Basis:

- Das Projekt verwendet eine experimentelle AT32F423-Hardwarebasis.
- `firmware-diagnostic/` ist der relevante Firmware-Einstiegspunkt; das Verzeichnis `firmware/` ist nicht mit der vollständigen Hauptfirmware gleichzusetzen.
- RF-, Board-, LCD- und Pin-Treiber sind in Teilen experimentell bzw. unvollständig.
- Insbesondere RF-Initialisierung, PLL-/Sendeablauf, Timing, TX-Gating, Display-/Panel-Versorgung und konkrete Board-Pinbelegung müssen auf der tatsächlichen Hardware verifiziert werden.
- Ein passender Modellname oder eine hohe Seriennummer allein beweist keine vollständige Hardwarekompatibilität.
- Die vorhandene NicFW-Installation ist ein Referenzzustand und darf nicht überschrieben werden.

## 6. Sicherheits- und Lizenzregeln

Vor jeder späteren Hardwareerprobung müssen mindestens folgende Punkte geklärt und dokumentiert sein:

- Exakte PCB-/Board-Revision und Bauteilbestückung.
- Verifizierte Original-Firmware-Sicherung.
- Sicherung der Kalibrierungsdaten und aller auslesbaren relevanten Speicherbereiche.
- Bootloader-/Recovery-Verfahren und dessen Verlässlichkeit.
- RF-Sendeweg und sichere TX-Sperre/Interlock; keine unkontrollierten Sendetests.
- Display, Tastaturmatrix, Anschlüsse und Pinbelegung.
- Lizenzinventar und alle Copyright-/Drittanbieterhinweise für jede Weitergabe.

Keine Annahme, dass ein NOR-Backup automatisch MCU-Firmware, Bootloader oder sämtliche Kalibrierungsdaten enthält. Keine Flash- oder Schreiboperation auf Grundlage bloßer Vermutungen.

## 7. Nächste Schritte bei Wiederaufnahme

1. Repository- und Submodulstand auf `development` prüfen; Upstream-Pin unverändert lassen.
2. nicFW-Dokumentation und Manual strukturiert auswerten: Modell-/Hardwarehinweise, Backup-/Restore, Kommunikationsprotokolle und Bootloader.
3. Multi-UVTools-Quellcode untersuchen: Welche Protokollschritte sind belegt, welche Firmwarevarianten werden tatsächlich unterschieden, welche Backup-Daten werden gelesen/geschrieben?
4. Mit der Rust-Basis vergleichen: MCU, RF-Frontend, Display, GPIO/Pinbelegung, Speicherlayout und Start-/Recovery-Ablauf.
5. Eine Quellen-/Kompatibilitätsmatrix mit Beleg, Fundstelle, Status (bestätigt/offen/widersprüchlich) und Risiko erstellen.
6. Erst danach entscheiden, ob und wie eine nicht-destruktive Hardwarediagnose möglich ist.

## 8. Arbeitsregeln für dieses Repository

- Änderungen ausschließlich auf `development`.
- `main` bleibt unangetastet, solange der Nutzer nicht ausdrücklich „Please Main überschreiben“ sagt.
- Keine Firmware flashen und keine Änderungen an der NicFW-Installation ohne ausdrückliche Zustimmung.
- Keine Upstream-Dateien stillschweigend kopieren oder verändern; Submodul und Lizenzhinweise erhalten.
- Jede technische Aussage zur Hardware mit Quelle und Evidenzstatus dokumentieren.
- Keine Funktion als „unterstützt“ bezeichnen, solange sie nicht für die konkrete Hardware belegt ist.

## 9. Relevante Dateien

- `README.md` – Projektüberblick und Clone-Anleitung.
- `UPSTREAM.md` – Herkunft, Pin und Lizenzhinweise der Rust-Basis.
- `PROJECT_HANDOFF.md` – dieser Übergabestand.
- `.gitmodules` – Submoduldefinition.

---
**Kurzstatus:** iRadio UV-98 Plus, S/N 25UV98P01717, NicFW latest installiert. Rust-Upstream R59.2 ist als Submodul gepinnt. Hardware-Kompatibilität noch nicht nachgewiesen. Projekt bewusst pausiert; zunächst wird JS8Call weiterbearbeitet.
