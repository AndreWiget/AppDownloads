# AppDownloads

Öffentliches Repository für die Android-Apps von Wiget Informatik. Es enthält
Startseiten und Datenschutzerklärungen der Apps sowie Inhalte, die die Apps ohne App-Update
herunterladen (Levels, Missionen, Kataloge).

Die Apps lesen die Dateien auf zwei Wegen:
- **GitHub Pages**: `https://andrewiget.github.io/AppDownloads/<Ordner>/…` (Startseiten, Datenschutz, Astro-SNR-Katalog)
- **Raw-Dateien**: `https://raw.githubusercontent.com/AndreWiget/AppDownloads/main/<Ordner>/…` (Levels von Cavern Raider, Colony, Fluxlings, Vector Drift)

Alles auf `main` ist sofort live. Dateien, die eine App herunterlädt, nur mit Bedacht umbenennen oder löschen:
installierte Apps erwarten die bisherigen Pfade.

## Ordner

| Ordner | Inhalt |
|---|---|
| `AstroFrame/`, `AstroGuidingAnalyzer/`, `AstroOptics/`, `Grundstueckgewinnsteuer/`, `HijackProtocol/`, `IronBastion/`, `SaltAndSilk/`, `WitzeV2/` | `index.html`, `privacy.html` |
| `SaeureBasen/`, `ZitateV2/` | nur `privacy.html` |
| `AstroSNR/` | Startseite, Datenschutz; `catalog/` = Objektkatalog als CSV (CC BY-SA 4.0, siehe `catalog/README.md`); `catalog-db/schema-<N>/` = signierte Katalog-Pakete für die App (`manifest.json` + `catalog-<Stand>.db.gz`) |
| `CavernRaider/` | Startseite, Datenschutz, Bonus-Missionen (`catalog.json`, `levels/`, Format in `README.md`) |
| `Colony/` | Startseite, Datenschutz, Extra-Missionen (`levels/catalog.json` + 10 Missionen), Kopie der Missionsdokumentation |
| `Fluxlings/` | Startseite, Datenschutz, Community-Levels (`levels/catalog.json`, Levels 21–24) |
| `VectorDrift/` | Startseite, Datenschutz, Missionspakete je Welt (`manifest.json`, `*_server_pack.json`, Ordner je Welt, `checksums.json`) |

Die Originale der Level- und Katalogdateien liegen in den App-Projekten (z. B. Cavern Raider: `level_repository/`;
Astro-SNR: erzeugt mit `tools/publish_catalog.py` im Repository Astro_SNR). Hier nur veröffentlichte Kopien ablegen.

## Automatische Prüfung

`.github/workflows/astro-snr-catalog.yml` startet bei jedem Push auf `AstroSNR/catalog-db/**` das Skript
`.github/scripts/verify_astro_snr_catalog.py`. Es prüft je Schemaversion: genau ein Paket, Grösse und SHA-256 wie im
Manifest, ECDSA-Signatur mit dem öffentlichen Schlüssel der App, Schemaversion und Datenstand in der Datenbank,
und dass der Datenstand nicht kleiner ist als im vorherigen Commit. Lokal: `python .github/scripts/verify_astro_snr_catalog.py`.

Für die Level-Dateien der Spiele gibt es hier keine automatische Prüfung; geprüft wird in den Tests der App-Projekte.
