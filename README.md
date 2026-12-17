# warum (`warum.nexus-genesis-it.workers.dev`)

Eigenständiger Raum und Cloudflare Worker für die **„Warum“-Frage**: *Warum wurde ein Konzept, ein Bauteil oder eine Architektur so entwickelt, wie sie heute funktioniert – und wie greifen die Zusammenhänge ineinander?*

Das Repository ist bewusst von `linux-raum-l4x9k1` getrennt, damit beide Stränge eigenständig wachsen können, ohne Verzeichnisse oder Zuständigkeiten zu vermischen.

## Ziel & Prinzip

* **Ursachen vor Schlagworten:** Statt isolierter Faktenlisten steht im Vordergrund, welches Problem oder welcher Zusammenhang eine Lösung notwendig gemacht hat.
* **Niedrigschwelliger Einstieg bis Tiefe (*Low to High*):** Verständliche Zugänge für Neugierige und Alltagsanwender ebenso wie präzise technische Modelle und Grenzen.
* **Ruhige Auslieferung:** Schlanke, nachvollziehbare Web-Auslieferung ohne unnötigen Ballast, Cookies oder Tracking.

## Einordnung im Gesamtbild

* **`linux-raum-l4x9k1`:** Einstieg und Orientierung rund um Linux, Hardware-Überblick, Startkette, Kernel, Dateisystem und Distributionen.
* **`warum` (dieses Repository):** Querschnittsraum für Begründungen, Zusammenhänge und Systemlogik – erreichbar unter `warum.nexus-genesis-it.workers.dev`.

## Struktur (Beispiel)

```text
.
├── src/            # Worker-Logik / Routing
├── build/          # Statische Inhalte / Seiten
├── wrangler.jsonc  # Cloudflare-Worker-Konfiguration
└── README.md