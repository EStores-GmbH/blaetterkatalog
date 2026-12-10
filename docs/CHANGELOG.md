# Changelog

Alle wesentlichen Änderungen werden hier dokumentiert.
Format: [Keep a Changelog](https://keepachangelog.com/de/1.0.0/)
Versioning: [Semantic Versioning](https://semver.org/lang/de/)

## Versionen erklärt

- **MAJOR** (1.0.0 → 2.0.0): Breaking Change — bestehende Dinge funktionieren anders
- **MINOR** (1.0.0 → 1.1.0): Neues Feature — rückwärtskompatibel
- **PATCH** (1.0.0 → 1.0.1): Bugfix — rückwärtskompatibel

---

## [Unreleased]

### Added

- Phase 0 (POC): Generator (PDF → Seitenbilder, Text, Inhaltsverzeichnis, Suchindex, `katalog.json`),
  einvendorte Blätter-Engine StPageFlip 2.0.7 mit PATCH 0–2, Viewer mit Tastaturbedienung und
  HTML-Textfassung (#3)
- Übergabedokumentation `docs/POC-STATUS.md`, READMEs der Pakete, Recherchen unter `docs/research/` (#4)

### Changed

- Dokumentation bereinigt: Roadmap-Status, Testwerkzeug, Größe des Forks, Quelle des
  Inhaltsverzeichnisses, Zielnorm WCAG 2.2 AA in DoD/PR-Vorlage, Branching-Regel

### Fixed

- Download-Link im Viewer zeigt nicht mehr ins Leere (`href="#"`): versteckt, bis die Adresse
  aus `katalog.json` gesetzt ist (#12)

### Security

- Alle GitHub Actions auf Commit-SHA festgelegt, Dependabot mit 7 Tagen Wartezeit (#12)
- Claude-Review läuft mit dem Workflow-Token statt der Claude-GitHub-App (#12)

### Removed

-

---

<!-- Neue Versionen werden hier automatisch vom /release Command eingetragen -->
