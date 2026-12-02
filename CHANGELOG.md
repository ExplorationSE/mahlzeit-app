# Änderungen

## Unveröffentlicht – 2.12.2026

- Fünfter Reiter **gönns** (Foodtruck gönns Slowfood, Ludwig-Boltzmann-Straße 4 im WISTA-Gelände): Adresse und Öffnungszeiten sowie Knopf zu den Tagesgerichten auf Instagram. Kein automatischer Speiseplan-Abruf.
- Reiter typografisch an fünf Einträge auf schmalen Bildschirmen (360 px) angepasst.
- gönns: Hinweis und Instagram-Knopf zu einem klickbaren Knopf zusammengefasst; Unterzeile „Die Gerichte wechseln täglich.“ wieder entfernt.
- Service-Worker-Cache `mahlzeit-v11`.

## Unveröffentlicht – 20.11.2026

- Name vereinheitlicht: Manifest-Name und Seitentitel jetzt „SE Mahlzeit“.
- Unabhängigkeitshinweis in README und App ergänzt.
- README: „Geplante Adresse“ durch die Live-Adresse ersetzt.
- Service-Worker-Cache `mahlzeit-v8`.

## 0.1 – 22.10.2026

Erste Fassung (nur lokal, noch nicht veröffentlicht).

- Reiter Speisemanufaktur Adlershof (vorausgewählt), Kamee, Esswirtschaft, Mensa HU Oase; passt ohne seitliches Scrollen auf 320–412 px breite Bildschirme.
- Je Lokal: heutige Gerichte, Preise (soweit angegeben), Kennzeichnung vegetarisch/vegan (Mensa zusätzlich glutenfrei und Allergene), Wochenangebote, Öffnungszeiten, Adresse, Bezahlhinweis, Link zur Quelle und Stand der Daten.
- Freundlicher Hinweis an Wochenenden, Berliner Feiertagen oder wenn noch kein Plan vorliegt.
- `scripts/fetch-menus.mjs` holt alle vier Speisepläne (HTML, PDF, schema.org-Daten) und schreibt `site/data/*.json`; bei einem Fehler bleibt der letzte Stand erhalten.
- GitHub-Workflow: Abruf Mo–Fr gegen 09:30 und 10:45 Uhr (Berliner Zeit) und Veröffentlichung über GitHub Pages.
- Installierbar als Web-App (Manifest, Service Worker `mahlzeit-v1`, Daten immer zuerst aus dem Netz), Symbole „SE“ mit Teller und Besteck in Preußischblau.
