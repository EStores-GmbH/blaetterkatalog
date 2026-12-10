# Entscheidungs-Log

**Regel:** Niemals löschen oder ändern — nur neue Einträge anhängen (append-only).
**Format:** `[DATUM] [Name] Entscheidung — Begründung`

Für große Architektur-Entscheidungen: Separate ADR-Datei in `decisions/adr/` anlegen.

---

[2026-07-22] [Armin] Profil **headless-cms-site** — öffentliche Blätterkatalog-Website mit
redaktionellen Inhalten aus einem Headless-CMS; Personendaten nur teilweise (Cookies/Analytics,
keine Accounts). Pflicht-Plugins: estores-core + estores-web.

[2026-07-22] [Armin] **Leitprinzip: HTML-Textfassung ist das Fundament, der Blätterkatalog die
Oberfläche darüber.** — Drei unabhängige Anforderungen (BFSG-Barrierefreiheit, Google-Indexierung,
Bedienbarkeit ohne Maus) verlangen dieselbe Sache: Katalogtext als echtes HTML statt als Pixel.
Der Text fällt in der Pipeline ohnehin für die Volltextsuche an. Ein Artefakt löst drei Probleme.

[2026-07-22] [Armin] **StPageFlip im HTML-Modus (`loadFromHTML`), nicht im Canvas-Modus.** —
Der Canvas-Modus setzt die Bildquelle aller Seiten in einer Schleife auf einmal (150 Seiten ≈ 85 MB
beim Öffnen) und macht Textebene, Screenreader-Unterstützung und SEO strukturell unmöglich.
Der HTML-Modus animiert echte Seitenelemente per CSS-3D und sieht identisch aus.

[2026-07-22] [Armin] **StPageFlip wird einvendort (Fork in `packages/flip-engine/`) statt als
npm-Abhängigkeit genutzt.** — Upstream seit 18.04.2021 ohne Commit, Issue „Mark this project as
abandoned" seit Mai 2024 unbeantwortet. Neun Alternativen geprüft: Was gepflegt wird, kann nicht
blättern; was blättern kann, ist tot, GPL-belastet oder kostet 25–40 k$/Jahr. Vertretbar, weil
~2.000 Zeilen TypeScript, MIT, null Fremdabhängigkeiten. Preis: Wir sind ab dann der Wartende.
Drei Pflicht-Patches: Animationsschleife stoppbar (sonst Leck bei jeder Astro-Navigation),
Bild-Fehlerbehandlung (sonst Endlos-Ladekringel), Tastatur- und ARIA-Ebene (fehlt komplett).

[2026-07-22] [Armin] **Katalogdaten werden zur Build-Zeit gelesen (SSG) + Webhook-Rebuild,
nicht zur Laufzeit im Browser.** — Der öffentliche Storyblok-Token im Quelltext gibt die komplette
Inhaltsstruktur des Space frei, nicht nur den Katalog; dazu Faktor 20 Tempounterschied je nach
Cache-Handling. Der offizielle @storyblok/astro-Guide arbeitet serverseitig. Preis: ein bis zwei
Minuten Verzögerung nach dem Veröffentlichen — das Ziel „kein manueller Schritt" bleibt erfüllt.

[2026-07-22] [Armin] **Suchindex als statische Datei neben dem Astro-Build, nicht in der
Katalog-Story.** — Passt zwar ins 5-MB-Story-Limit, würde aber bei jedem Abruf mitausgeliefert und
Ladezeit, Traffic- und API-Kontingent ohne Nutzen belasten. Wird erst beim Öffnen der Suche geladen.

[2026-07-22] [Armin] **Einzelseiten rendern, nicht Doppelseiten.** — Der Storyblok Image Service
hat einen harten Deckel bei 4.000 × 4.000 px; eine A4-Doppelseite bei 300 dpi misst 4.961 × 3.508 px
und liegt darüber. Einzelseiten sind ohnehin nötig für die mobile Einzelseitenansicht.

[2026-07-22] [Armin] **Seitenbilder und PDF bleiben Storyblok-Assets** (kein eigener Objektspeicher).
— Gilt nur wegen Tarif **Growth Plus**: 10.000 Assets inklusive (≈ 66 Kataloge), danach 5 $/Monat je
weitere 10.000, 1 TB Traffic. Auf Starter/Growth wäre es eine harte Wand nach 13–16 Katalogen ohne
Zukaufmöglichkeit gewesen. **Bei Tarifwechsel nach unten neu bewerten.**

[2026-07-22] [Armin] **Zielnorm WCAG 2.2 AA statt 2.1 AA.** — 2.2 ist abwärtskompatibel und kostet
beim Neubau fast nichts. Ausgerechnet die neuen Kriterien treffen einen Blätterkatalog ins Mark:
2.5.7 (Blättern darf nicht nur per Ziehen gehen), 2.4.11 (Fokus nicht verdeckt), 2.5.8 (Zielgröße
24 px). Die für Oktober 2026 erwartete EN 301 549 V4.1.1 ist damit abgedeckt.

[2026-07-22] [Armin] **BFSG wird als geltend angenommen, bis das Gegenteil belastbar geklärt ist.**
— Der Shop gilt intern als B2B, der Ausschluss steht aber nur in den AGB. Laut Recherche
(Bundesfachstelle Barrierefreiheit, Noerr) trägt das nicht: nötig wären wirksame technische
Vorkehrungen gegen Verbraucherbestellungen. Klärung durch Rechtsberatung offen — siehe
docs/BACKLOG.md. Nachträglich weglassen ist einfacher als nachrüsten.

[2026-07-23] [Armin] **Phase 0 (POC) abgeschlossen und gemergt (PR #3).** Generator,
einvendorte Blätter-Engine, Viewer und HTML-Textfassung sind lokal lauffähig — noch
ohne Storyblok/Astro. 129 Tests, 7-fach-Code-Review durchlaufen, alle Funde behoben.
Übergabe-Dokumentation als `docs/POC-STATUS.md` (Ist-Zustand, Provisorien, Weg zu
Phase 1) plus README je Paket. Bewusst als POC gebaut: dev-server.ts und die
Platte-als-Datenquelle werden in Phase 1 durch Astro + Storyblok ersetzt, der
Generator- und Viewer-Logikcode bleibt.

[2026-12-10] [Armin] **Das Download-PDF bleibt ein Storyblok-Asset, das Risiko beim Datenverkehr ist
festgehalten.** — Die Storyblok-Recherche riet davon ab (Traffic-Engpass). Das bezog sich auf die Tarife
Starter und Growth (0,1 bzw. 0,4 TB). Growth Plus hat 1 TB im Monat, das reicht für rund 10.000 Downloads
à 100 MB. Zusätzliche Infrastruktur lohnt sich dafür nicht. Den Verbrauch beobachten wir im
Space-Dashboard. Ausweg, falls nötig: ein web-optimiertes PDF (Brief, Frage 2) oder ein eigener
Objektspeicher. Als Risiko in `docs/ARCHITECTURE.md` geführt.

[2026-12-10] [Armin] **Branching vereinfacht: Feature-Branch → PR → `main`.** — `develop` und
`staging` gab es im Remote nie. Ohne Deployment-Ziel bringen sie nur Pflegeaufwand. Sie entstehen
mit der Zielplattform in Phase 1; die CI-Workflows hören bereits auf diese Namen.

[2026-12-10] [Armin] **Korrektur zu den Einträgen vom 2026-07-22:** Der StPageFlip-Fork umfasst
rund 4.000 Zeilen, nicht ~2.000 (gezählt: 4.071 inkl. Patches). Die Abwägung ändert sich dadurch
nicht. Das Inhaltsverzeichnis kommt von der gedruckten Inhaltsseite, nicht aus den PDF-Lesezeichen.

[2026-12-10] [Armin] **Zieltermin gestrichen.** — Der Termin „Ende September / Mitte Oktober 2026“
für die erste produktive Fassung ist verstrichen. Ein neuer Termin wird vorerst nicht festgelegt.

[2026-12-10] [Armin] **Repo archiviert, Weiterentwicklung nur noch in `elaboratum/igefa-website`
(Unterordner `blaetterkatalog/`).** — Der Generator ist am 03.10.2026 dorthin umgezogen und wurde dort
produktiv weiterentwickelt, mit geänderter Architektur (geschlossener Ordner auf `media.igefa.de`, kein
Astro, nach Storyblok nur das Kachelbild). Zwei parallele Fassungen würden auseinanderlaufen. Die offenen
Tasks hier (u. a. T-017/T-018 Storyblok-Story, T-019 ff. Astro) sind damit hinfällig.
