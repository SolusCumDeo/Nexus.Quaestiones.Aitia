# Nexus.Quaestiones.Aitia (`warum.nexus-genesis-it.workers.dev`)

Eigenständiger Raum und Cloudflare Worker für die **„Warum“-Frage** (*Aitia* = Grund, Ursache, Anlass): *Warum wurde ein Konzept, ein Bauteil oder eine Architektur so entwickelt, wie sie heute funktioniert – und wie greifen die Zusammenhänge ineinander?*

Das Repository (vormals `warum`) ist bewusst von `linux-raum-l4x9k1` getrennt, damit beide Stränge eigenständig wachsen können, ohne Verzeichnisse oder Zuständigkeiten zu vermischen.

## Ziel & Prinzip

* **Ursachen vor Schlagworten:** Statt isolierter Faktenlisten steht im Vordergrund, welches Problem oder welcher Zusammenhang eine Lösung notwendig gemacht hat.
* **Die Frage als Gegenstand:** Auf der Startseite (`/`) wird das Fragen selbst betrachtet, bevor es in konkrete Spuren (z. B. `/computer/`) geht.
* **Niedrigschwelliger Einstieg bis Tiefe (*Low to High*):** Verständliche Zugänge für Neugierige und Alltagsanwender ebenso wie präzise technische Modelle und Grenzen (`[KIDS]` · `[USER]` · `[NERD]`).
* **Ruhige Auslieferung:** Schlanke, nachvollziehbare Web-Auslieferung ohne JavaScript, ohne Cookies und ohne Tracking.

## Einordnung im Gesamtbild

* **`Nexus.Quaestiones.Aitia` (dieses Repository):** Vertikale Achse / Querschnittsraum für Begründungen, Ursachen und Systemlogik – erreichbar unter `warum.nexus-genesis-it.workers.dev`.
* **`Nexus.Mnemion.Logos`:** Zentraler Metadaten- und Wissenskatalog (YAML-Sidecars pro `file_id`, horizontale Verortung über *Was, Wer, Wann, Wo, Wie*).
* **`linux-raum-l4x9k1`:** Einstieg und Orientierung rund um Linux, Hardware-Überblick, Startkette, Kernel, Dateisystem und Distributionen.

## Struktur

```text
.
├── src/            # Worker-Logik / Routing (inkl. /health)
├── build/          # Statische Inhalte / Seiten
│   ├── index.html      # Vorhalle (Startseite)
│   ├── 404.html        # Fehlerseite
│   ├── referenz/       # Referenzliste aller aktiven Seiten
│   └── computer/       # Spur 01: Warum gibt es überhaupt einen Computer?
├── wrangler.jsonc  # Cloudflare-Worker-Konfiguration ("name": "warum")
└── README.md
