# Schnittplan Bett – v5 (1 Platte + Glattkantbretter, Maße ab Matratze)

Teileliste: [Bett-Schnittliste_v5.csv](./Bett-Schnittliste_v5.csv) · Skizzen: [Bett-Schnittplan_v5.pdf](./Bett-Schnittplan_v5.pdf) · Schnittfuge angenommen 4 mm

Änderungen gegenüber v4:
- 1.1 und 1.3 liegen untereinander und bekommen **einen gemeinsamen Querschnitt** bei 1980 mm. Die beiden 1.2 bekommen einen gemeinsamen Querschnitt bei 2000 mm.
- 2.2 und 3.1 kommen aus den Abschnitten, die dabei am Streifenende übrig bleiben.
- 3.2 hat jetzt **10 mm Toleranz**.
- Die Fachteiler 2.2 sind **165** statt 171 tief und sitzen 6 mm hinter der Vorderkante von 2.1. Das ergibt eine Schattenfuge.

## Maßkette (fix: Matratze 1600 x 2000)
| Maß | Rechnung | Wert |
|---|---|---|
| Bettbreite = 1.1, 1.3 | 1600 + 2 × 190 (Brett 2.1) | **1980** |
| Länge 1.2, 2.1 | Matratzenlänge | **2000** |
| Höhe Seitenregal / 1.3 | gewählt (erlaubt 380–420) | **400** |
| Höhe 1.2, 2.2 | 400 − 2 × 26 | **348** |
| Tiefe 2.2 | 190 − 19 − 6 Schattenfuge | **165** |
| Länge 3.2 | 1980 − 2 × 19 | **1942** |
| Tiefe 3.1, 3.2 | gewählt | **144** |

## Platte 2500 x 2050 x 19 (Skizze: Bett-Platte_v5.png)
| Schritt | Schnitt | Ergebnis |
|---|---|---|
| 1 | Querschnitt bei 2338 | Hauptfeld 2338x2050 + Endstreifen 158x2050 |
| 2 | Endstreifen längs bei 144, quer bei 1942 | **3.2** 1942x144 (10 mm Toleranz) |
| 3 | Hauptfeld längs bei 1304 (= 900 + 4 + 400) | Block A (1.1 + 1.3) 2338x1304, Block B (1.2) 2338x742 |
| 4 | Block A **ein Querschnitt bei 1980** | 1980x1304 + Abschnitt 354x1304 |
| 5 | 1980x1304 längs bei 900 | **1.1** 1980x900 + **1.3** 1980x400 |
| 6 | Abschnitt 354x1304 längs bei 900 | 354x900 + 354x400 |
| 7 | 354x900: 144, 144 | **2x 3.1** 900x144 |
| 8 | 354x400: längs auf 348, dann 165, 165 | **2x 2.2** 348x165 |
| 9 | Block B **ein Querschnitt bei 2000** | 2000x742 + Abschnitt 334x742 |
| 10 | 2000x742 längs 348, 348 | **2x 1.2** 2000x348 (Rest ~42) |
| 11 | Abschnitt 334x742 längs 348, 348, dann je 165, 165 | **4x 2.2** 348x165 |

**1.1 und 1.3 liegen direkt untereinander.** Dadurch reicht ein gemeinsamer Querschnitt bei 1980 mm, und die beiden werden danach mit einem Längsschnitt getrennt. Die beiden 1.2 bekommen ebenso einen gemeinsamen Querschnitt bei 2000 mm.

Das sind ca. 19 Schnitte. Die Platte ist zu ca. 95 % genutzt.
**Maserung:** Bei 1.1, 1.2 und 1.3 läuft sie längs. Bei 2.2 und 3.1 läuft sie waagrecht, bei 3.2 quer zur Ablage.

## Bretter (Skizze: Bett-Bretter_v5.png)
| Material | Schnitt | Ergebnis |
|---|---|---|
| 4x Glattkantbrett 26x190x2100 | je quer bei 2000 | **4x 2.1** 2000x190 |
| 1x KVH 40x60x2500 | quer bei 1998 | Mittelbalken |
