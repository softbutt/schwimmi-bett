# Schnittplan-Logik (Bett) – zum Neuberechnen

## Eingaben
- Platte: L = 2500 mm (Länge), B = 2050 mm (Breite), Stärke 19 mm
- Schnittfuge K = 4 mm (Annahme, bei OBI Aurolzmünster nachfragen und hier anpassen)
- Teileliste: [Bett-Schnittliste.csv](./Bett-Schnittliste.csv) (Länge, Breite, Anzahl, Bezeichnung)

## Ziele (in dieser Reihenfolge)
1. So wenige Platten wie möglich
   (Untergrenze = Summe Teilefläche / Plattenfläche, aufrunden; hier 6,60 / 5,13 → 2)
2. Nur einfache, durchgehende Schnitte (Plattensäge im Baumarkt)
3. Wenig Verschnitt, Reste möglichst groß und rechteckig lassen

## Schnittregeln (3-stufiger Guillotine-Schnitt)
1. **Querschnitt** über die ganze Breite bei der Länge der langen Teile (hier 2000 mm)
   → Hauptfeld 2000 × 2050 + Reststreifen (2500 − 2000 − K) = 496 × 2050
2. **Längsschnitte** im Hauptfeld: Streifen in Teilbreite, jeweils 2000 lang
3. **Ablängen** der Streifen auf Teillänge (z. B. 1962 oder 2 × 900)
4. Kurze Teile (z. B. 2.2 mit 362 × 180) kommen in den Reststreifen 496 × 2050:
   Streifen in Teillänge (362) abschneiden, dann quer in Teilbreite (180) teilen
5. Alle Teile mit der Länge in Plattenlänge legen (Maserung einheitlich), außer kurze Kleinteile

## Prüfformeln
- Streifen im Hauptfeld:  Σ Breiten + Anzahl × K ≤ 2050
- Teile in einem Streifen: Σ Längen + Anzahl × K ≤ Streifenlänge
- Reststreifen:            Teillänge + K ≤ 496
- Kleinteile im Reststreifen: n × (Breite + K) ≤ 2050

## Verteilung (First-Fit, breiteste Streifen zuerst)
- Teile auf Länge ~2000 (2000, 1962, 2×900 = 1804) als Streifen sammeln
- Nach Breite absteigend sortieren und der Reihe nach auf Platte 1 bzw. 2 verteilen,
  bis die Prüfformel für 2050 nicht mehr passt
- Kleinteile in den Reststreifen einer Platte legen

## Ergebnis mit K = 4 mm
| Platte | Hauptfeld 2000 × 2050 (Streifen) | Belegt | Rest |
|---|---|---|---|
| 1 | 900 (1.1), 362 (1.2), 362 (1.2) | 1624 + 3×4 = 1636 | 2000 × 414 |
| 1 | Reststreifen: 362 breit → 6 × 180 (2.2) | 6×180 + 6×4 = 1104 | 362 × 946, 130 × 2050 |
| 2 | 400 (1.3), 4×200 (2.1), 150 (3.2 → 1962), 150 (3.1 → 2×900) | 1500 + 7×4 = 1528 | 2000 × 522 |
| 2 | Reststreifen ungenutzt | – | 496 × 2050 |

- Schnitte: ca. 11 pro Platte (bei OBI 0,99 €/Schnitt, sofern verrechnet)
- Ausnutzung ca. 64 %
- Details und Skizzen: [Bett-Schnittplan.md](./Bett-Schnittplan.md), [Bett-Schnittplan.pdf](./Bett-Schnittplan.pdf)

## Anpassen, wenn sich etwas ändert
- **Andere Schnittfuge:** Prüfformeln mit neuem K rechnen. Bis ca. K = 10 mm passt der Plan
  unverändert (genug Rest: 414 / 522 / 946 mm).
- **Anderes Plattenformat (z. B. 2800 × 2070):** Schritt 1 bleibt bei 2000. Der Reststreifen
  wird 796 breit, dort passen dann auch 3.1 / 3.2 oder schmale Längsstreifen quer hinein.
- **Neue oder geänderte Teile:** zuerst nach Länge gruppieren (≈ 2000 oder kurz), dann wie oben verteilen.
- **Besäumen bei OBI:** pro Plattenkante ca. 5–10 mm abziehen, also L und B kleiner ansetzen.

## Prompt zum Neuberechnen
"Erstelle einen Schnittplan für die Teile in Bett-Schnittliste.csv aus Platten
L × B = ___ × ___ mm, Schnittfuge ___ mm. Verwende die Logik aus
Bett-Schnittplan-Logik.md (3-stufiger Guillotine-Schnitt: Querschnitt bei 2000,
Längsstreifen, Ablängen; Kleinteile im Reststreifen). Minimiere die Plattenzahl, prüfe
die Maße mit den Prüfformeln und erstelle pro Platte eine Skizze mit Teilbezeichnung
(z. B. 1.2) und Maßen."
