# OpenPencil — unabhängige technische Bewertung

> Unabhängige Dokumentation und technische Einschätzung. Dies ist weder das offizielle Projekt noch ein Fork oder eine Empfehlung der ursprünglichen Maintainer.

**Stand der Prüfung:** 21. Dezember 2026  
**Upstream-Repository:** [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil)  
**Offizielle Website:** [openpencil.dev](https://openpencil.dev)  
**Letzte stabile Version zum Prüfzeitpunkt:** `v0.18.0` (6. Dezember 2026)  
**Neuere Vorabversion:** `v0.19.0-beta.2` (20. Dezember 2026)

- [English overview](README.md)
- [Ausführlicher technischer Bericht auf Persisch](technical-audit-fa.md)

## Kurzbeschreibung

OpenPencil ist ein quelloffener, KI-nativer Vektordesign-Editor. Das Projekt verbindet eine visuelle Designoberfläche mit programmierbaren Werkzeugen: CLI, MCP-Server, Figma-kompatible Plugin-API, eigener OpenPencil-API und Vue SDK. Es ist mehr als ein Prompt-zu-Design-Generator: Dokumente können untersucht, analysiert, konvertiert und automatisiert bearbeitet werden.

## Dokumentierte Funktionen

- Liest und schreibt native Figma-Dateien im Format `.fig`; unterstützte `.pen`- und `.sketch`-Dateien können geöffnet werden.
- Integrierter KI-Assistent mit mehr als 100 Werkzeugen und BYOK-Integrationen.
- Headless-CLI für Dokumentinspektion, XPath-Abfragen, Analyse, Linting, Konvertierung und Export.
- MCP-Server und programmierbare APIs für KI-Agenten und Automatisierung.
- Komponenten, Varianten, Designvariablen, Auto Layout und CSS Grid.
- Exportformate wie PNG, JPG, WEBP, SVG, PDF, PPTX, HTML, JSX und Storybook.
- Import von HTML/CSS und Webseiten.
- Echtzeit-Kollaboration über WebRTC-Räume und optionale Cloud-Dokumente.
- Desktop-App mit Tauri v2 sowie Web/PWA-Version.

Die Unterstützung eines Dateiformats bedeutet nicht automatisch vollständige Funktionsgleichheit mit Figma. Umfang und Qualität unterscheiden sich je nach Format, Funktion und Umgebung.

## Architekturüberblick

| Bereich | Technologie |
|---|---|
| Benutzeroberfläche | Vue 3 |
| Desktop | Tauri v2 und Rust |
| Rendering | Skia / CanvasKit WASM |
| Layout | Taffy WASM |
| Automatisierung | CLI, MCP und Plugin-/OpenPencil-API |
| Erweiterbarkeit | Vue SDK |

## Risiken und Prüfpunkte

1. **Persisch, Arabisch und RTL:** Issue [#2242](https://github.com/open-pencil/open-pencil/issues/2242) meldete Probleme mit automatischer RTL-Erkennung und dem Einfügen von arabischem Text in Figma. Der Fehlerbericht war zum Prüfzeitpunkt offen und bezog sich auf Version 0.16.0. Ältere RTL- und PDF/SVG-Berichte wurden geschlossen; das beweist jedoch nicht, dass alle aktuellen Abläufe fehlerfrei sind.
2. **CJK-Font-Fallback:** Issue [#1956](https://github.com/open-pencil/open-pencil/issues/1956) zur Textmessung im Headless-Modus wurde geschlossen. Regressionstests bleiben sinnvoll.
3. **Figma-Kompatibilität:** Auto Layout, Komponenten, Varianten, Overrides, Schriften, Text, Copy/Paste sowie Speichern und erneutes Öffnen mit repräsentativen Dateien testen.
4. **Große Dokumente:** Speicherverbrauch, Undo/Redo, Speichern, Wiederherstellung und Export unter realistischen Lasten prüfen.
5. **Plattformübergreifende Automatisierung:** CLI, MCP und Dateiöffnung unter Windows, macOS und Linux testen.
6. **Datenschutz und Telemetrie:** Laut Upstream-README sendet die offizielle Anwendung täglich einen anonymen Ping; Nutzungsstatistiken werden nur mit Zustimmung geteilt. Vor organisatorischem Einsatz die [Datenschutzhinweise](https://openpencil.dev/overview/privacy) und Einstellungen der konkreten Version prüfen.
7. **Lizenzierung:** Das Repository führt auf oberster Ebene MIT; `packages/cloud/LICENSE` enthält Apache-2.0-Bedingungen. Vor Weiterverbreitung müssen die konkrete Komponente, Assets und Abhängigkeiten geprüft werden.

## Namensähnliches Projekt

Es existiert ein separates Repository mit einem ähnlichen Namen: [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil). Die beiden Projekte dürfen nicht als dasselbe Repository, Team oder Produkt behandelt werden. Diese Bewertung bezieht sich ausschließlich auf [open-pencil/open-pencil](https://github.com/open-pencil/open-pencil).

## Fazit

OpenPencil ist eine ernstzunehmende Option für KI-gestütztes Design, Prototyping und programmierbare Design-Workflows. Als vollständiger Ersatz für einen produktiven Figma-Prozess sollte es jedoch erst nach Tests mit realen Dateien, Schriftarten, RTL-Texten, Exporten, Zusammenarbeit und Wiederherstellung eingesetzt werden.

Für persischsprachige Projekte sollten Originaldateien gesichert und die gesamte Textkette – Canvas, Font-Fallback, Copy/Paste, PDF und SVG – vor der produktiven Nutzung geprüft werden.

## Primärquellen

- [Offizielles Repository](https://github.com/open-pencil/open-pencil)
- [Offizielle Dokumentation](https://openpencil.dev)
- [Releases](https://github.com/open-pencil/open-pencil/releases)
- [Roadmap](https://openpencil.dev/development/roadmap)
- [Issue #2242 — RTL/Arabisch](https://github.com/open-pencil/open-pencil/issues/2242)
- [Issue #365 — Persisch/Arabisch](https://github.com/open-pencil/open-pencil/issues/365)
- [Issue #1862 — Arabischer PDF/SVG-Export](https://github.com/open-pencil/open-pencil/issues/1862)
- [Issue #1956 — CJK-Textmessung](https://github.com/open-pencil/open-pencil/issues/1956)

---

*Methodik: Abgleich des Upstream-README und der Lizenzdateien, GitHub-Metadaten und Release-Daten, Status der verlinkten Issues sowie ausgewählter sichtbarer Quellcodebereiche. Dies ist weder ein vollständiges Code-Audit noch ein praktischer Test auf allen Betriebssystemen und mit allen Figma-Dateien. Der Status kann sich nach dem Prüfdatum ändern; am Upstream-Quellcode wurden keine Änderungen vorgenommen.*
