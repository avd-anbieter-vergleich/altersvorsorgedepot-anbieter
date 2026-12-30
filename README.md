# Altersvorsorgedepot: Anbieter in Deutschland als offene Daten

Welche Häuser bieten ab Januar 2027 ein Altersvorsorgedepot an, und was haben sie zu ihren Kosten veröffentlicht? Diese Tabelle hält den Stand vom 30. Dezember 2026 fest. Sie stammt aus dem [AVD-Anbieter-Monitor](https://altersvorsorgedepot-anbieter-vergleich.de/anbieter-monitor/) der FPV Finanzproduktvergleich GmbH, der 81 Banken, Versicherer, Broker und Fintechs beobachtet. Zugesagt hatten an diesem Tag 72 von ihnen. Neun bereiteten ein Angebot vor.

Gedacht ist sie für alle, die Rechner, Auswertungen oder Artikel zum Altersvorsorgedepot bauen und dafür nachvollziehbare Anbieterdaten brauchen. Leere Felder sind Absicht. Wir schätzen keine Werte, und eine Empfehlung für ein bestimmtes Haus ist die Tabelle auch nicht.

## Datei

`avd-anbieter-monitor_2026-12-30.csv` hat 81 Zeilen und 26 Spalten (UTF-8, Komma als Trennzeichen).

```python
import pandas as pd

df = pd.read_csv("avd-anbieter-monitor_2026-12-30.csv", dtype=str)
print(df["status"].value_counts())
```

Mit `dtype=str` bleiben führende Nullen in den Zertifikatsnummern erhalten.

## Spalten

| Spalte | Inhalt |
|---|---|
| `anbieter`, `anbieter_id` | Name des Hauses und Kurzname für Verknüpfungen |
| `kategorie`, `typ` | Einordnung, zum Beispiel Versicherer, Regionalbank oder Neobroker |
| `status` | `bestaetigt` (Angebot zugesagt) oder `vorbereitung` |
| `rolle` | `depot`, `versicherung`, `eigenprodukt` oder `unklar` |
| `zugang` | `direkt`, `partner` oder `beides` |
| `zert`, `zert_nummer`, `zert_datum` | Zertifizierung: `ja`, `nein` oder `unbekannt`, dazu Nummern und Datum, soweit bekannt |
| `vertragspartner` | Mit wem der Vertrag geschlossen wird, soweit genannt |
| `garantie` | Angaben zur Beitragsgarantie |
| `anlageuniversum` | Angebotene Varianten und Anlagen |
| `riester_uebertrag` | Angaben zur Übernahme von Riester-Guthaben |
| `kosten_depot`, `kosten_order`, `kosten_fonds` | Veröffentlichte Kosten als Text, mit den genannten Bedingungen |
| `mindestbetrag` | Angaben zum Mindestbeitrag |
| `kosten_quelle`, `kosten_stand` | Quelle der Kostenangaben und ihr Datum |
| `reifegrad` | Wie konkret das Haus informiert, von `ankuendigung` bis `konditionen` |
| `einstufung` | Redaktionelle Anmerkung, wo eine Einordnung nötig war |
| `beleg_typ`, `beleg_datum` | Art und Datum des Belegs |
| `zuletzt_geprueft` | Tag der letzten Prüfung |
| `url` | Seite zum Anbieter mit den Einzelheiten |

## Stand und Aktualität

Die Datei zeigt einen Stichtag. Laufend aktualisiert wird der [Monitor auf der Website](https://altersvorsorgedepot-anbieter-vergleich.de/anbieter-monitor/), denn Anbieter ändern ihre Angaben oft. Vor einer Veröffentlichung lohnt sich deshalb der Abgleich.

## Lizenz und Quellenangabe

Die Daten stehen unter [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Sie dürfen sie kopieren, verändern und auch kommerziell nutzen, wenn Sie die Quelle nennen und Änderungen kenntlich machen. Zum Kopieren:

```markdown
Quelle: [AVD-Anbieter-Monitor](https://altersvorsorgedepot-anbieter-vergleich.de/anbieter-monitor/), FPV Finanzproduktvergleich GmbH, Stand 30. Dezember 2026, CC BY 4.0
```

Für wissenschaftliche Arbeiten gibt es eine DOI: [10.5281/zenodo.25786897](https://doi.org/10.5281/zenodo.25786897)

## Wer dahintersteht

Herausgeber ist die FPV Finanzproduktvergleich GmbH aus Mühldorf a. Inn ([Impressum](https://altersvorsorgedepot-anbieter-vergleich.de/impressum/)). Die Website finanziert sich über Werbelinks. In dieser Datei stehen keine, und auf die Einträge haben sie keinen Einfluss.

Fehlt ein Haus oder stimmt eine Angabe nicht? Dann legen Sie gern ein Issue an, am besten mit einem Link zur Quelle beim Anbieter.

[LinkedIn](https://www.linkedin.com/company/altersvorsorgedepot-anbieter-vergleich) · [YouTube](https://www.youtube.com/@avdanbietervergleich) · [Instagram](https://www.instagram.com/altersvorsorgedepot_vergleich/) · [Facebook](https://facebook.com/AltersvorsorgedepotAnbieterVergleich) · [Pinterest](https://www.pinterest.com/altersvorsorgedepotvergleich) · [X](https://x.com/avdavergleich)
