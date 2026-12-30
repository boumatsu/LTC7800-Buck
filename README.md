# LTC7800-Buck

Abwärtswandler mit LTC7800: 22 bis 26 V Eingang, 12 V / 3 A Ausgang, 320 kHz. Hier liegen die Schaltpläne und Unterlagen für das PCB-Design.

**Stand 30.12.2026:** Die Schaltpläne sind fertig (ERC ohne Fehler und Warnungen). Ein Layout gibt es noch nicht. Gemessen ist noch nichts, alle Werte sind simuliert oder gerechnet.

## Zuerst lesen
[`Dokumente/LTC7800_Buck_PCB_Dokument.pdf`](Dokumente/LTC7800_Buck_PCB_Dokument.pdf) erklärt die Schaltung und das Layout:
- Kapitel 11: Vergleich der sechs Schutzketten
- Kapitel 16: Layout und Testpunkte
- Kapitel 17: offene Punkte

## Die sechs KiCad-Projekte
Filter und Wandler sind überall gleich, nur der Eingangsschutz ist verschieden. **Gebaut wird eine davon, die Wahl ist noch offen.**

| Ordner | Schutzkette | Preis für 3 Platinen |
|---|---|---|
| `LTC7800_Buck_K9neu_LM74703` | K9 neu, LM74703-Q1 | 129,99 € |
| `LTC7800_Buck_K3Pneu_analog` | K3p neu, ohne IC | 131,92 € |
| `LTC7800_Buck_K22_analog` | K22, ohne IC | 133,53 € |
| `LTC7800_Buck_K6b_TPS26602` | K6b, eFuse TPS26602 | 134,98 € |
| `LTC7800_Buck_K21_LM74800` | K21, LM74800-Q1 | 138,46 € |
| `LTC7800_Buck_K6b_TPS26636` | K6b, eFuse TPS26636 | 138,98 € |

In jedem Projekt: `KiCad` (Schaltplan, PDF, Stückliste, ERC-Bericht), `Footprints`, `3D-Modelle` und die Netzliste als CSV.

## So öffnet man ein Projekt
1. KiCad **10** mit den Standard-Bibliotheken und 3D-Modellen installieren.
2. Oben auf **Code**, dann **Download ZIP**, oder das Repository klonen.
3. **`Zusatzdateien_KiCad.zip` in denselben Ordner entpacken** und das Zusammenführen der Ordner bestätigen. Man bekommt die Datei vom Team, siehe unten.
4. Im Ordner `KiCad` die Datei `.kicad_pro` öffnen. Die Ordner nicht verschieben, die Pfade sind relativ.

## Was hier fehlt und warum
Einige Dateien dürfen laut Lizenz nicht öffentlich weitergegeben werden:

| Datei | Inhalt | nötig? |
|---|---|---|
| `Zusatzdateien_KiCad.zip` | Footprint der Buchsen J1 bis J4 (Keystone 575-4), 3D-Modelle von J1 bis J4, Q1, Q2, D7, D8 und U2 (K21) | **ja**, ohne den Footprint fehlen J1 bis J4 im Layout |
| `Zusatzdateien_Datenblaetter.zip` | Datenblätter, die in den Schaltplänen verknüpft sind | praktisch |

Links zu den Bauteilen bei Mouser und DigiKey stehen in `Dokumente/Bauteil_Links_Mouser_DigiKey.csv`, dort findet man auch die Datenblätter. Bitte die Zusatzdateien nicht in dieses Repository hochladen, `.gitignore` verhindert es.

## Vorgaben für die Platine
- höchstens 116,8 x 61 mm, 4 Lagen bevorzugt, 6 möglich
- Kupfer außen 35 µm (1 oz), innen voraussichtlich 17,5 µm (0,5 oz)
- 4 mm Abstand zwischen bedrahteten und SMD-Bauteilen
- R29, R30, C17, R22, D3 und weitere Plätze bleiben unbestückt, siehe Stückliste
- Pin 1 von Q1 und Q2: Es gilt die Markierung auf der Platine. Der Punkt im 3D-Modell sitzt falsch.

## Gemeinsam arbeiten
Eine Platinendatei kann Git nicht sinnvoll zusammenführen. Deshalb arbeitet an einer `.kicad_pcb` immer nur eine Person, vorher absprechen.

## Fremde Inhalte
- Würth Elektronik: Footprints und 3D-Modelle von L1 und L2, Lizenz CC BY-SA 4.0. Geändert sind nur der Pfad zum 3D-Modell und das Dateiformat (KiCad 10).
- KiCad-Bibliothek: übrige Footprints, Lizenz CC BY-SA 4.0 mit Ausnahme für eigene Schaltungen. Geändert ist nur der Pfad zum 3D-Modell.
