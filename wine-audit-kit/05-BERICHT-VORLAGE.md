# Endbericht – Audit Weinbau-Software

Datum · Prüfer: Fable 5.2 (Master/Worker) · Branch `audit/fable5` · Commits `<von>..<bis>`

## 1. Kurzfazit
Fünf Zeilen für Nicht-Entwickler. Danach eine Ampel je Bereich:

| Bereich | Vorher | Nachher | Kurz |
|---|---|---|---|
| Fachlogik / Berechnungen | 🔴🟡🟢 | | |
| Daten & Integrität | | | |
| Sicherheit | | | |
| Code-Größe & Struktur | | | |
| Wartbarkeit mit Claude Pro | | | |
| Design & Bedienung | | | |

## 2. Ausgangslage
Stack, Umfang, Zustand beim Start (startet? Tests?), Entscheidung Refactor oder Neuaufbau und warum.

## 3. Kennzahlen vorher / nachher
| Kennzahl | Vorher | Nachher |
|---|---|---|
| Zeilen Code gesamt | | |
| Anzahl Quelldateien | | |
| Größte Datei (Zeilen) | | |
| Dateien > 400 Zeilen | | |
| Abhängigkeiten | | |
| Tests / Abdeckung Kernlogik | | |
| Bekannte Sicherheitslücken | | |
| Bundle-/Ladegröße | | |
| Dateien für typische Änderung „neues Pflanzenschutzmittel“ | | |

## 4. Befunde und Status
Nach Priorität, je Befund: ID, Kurzbeschreibung, Status (behoben in T0x / offen / vom Winzer zu bestätigen).

## 5. Umgesetzte Änderungen
Pakete mit Commit-Hash und einem Satz Wirkung.

## 6. Offene Punkte und Empfehlungen
Priorisiert, mit geschätztem Aufwand (S/M/L).

## 7. Fachliche Rückfragen an den Entwickler bzw. Winzer
Berechnungen und Regeln, die fachlich oder rechtlich bestätigt werden müssen.

## 8. So arbeitest du künftig sparsam mit Claude Pro
- `CLAUDE.md` aktuell halten: Sie ist die Karte, damit Claude nicht suchen muss.
- Pro Session eine Aufgabe. Danach `/clear` bzw. eine neue Session.
- Die betroffene Datei direkt nennen („in `src/keller/bilanz.js` …“), statt Claude suchen zu lassen.
- Kleine Änderungen mit kleinerem Modell bzw. niedrigem Effort, große Umbauten mit stärkerem Modell.
- Neue Fachlogik immer mit einem kleinen Test anlegen. Dann kann Claude sie gezielt prüfen, ohne alles zu lesen.
- Dateien klein halten (Richtwert < 300 Zeilen). Wird eine Datei größer, aufteilen.

## 9. Anhang
Abdeckung des Prüfkatalogs A–M (geprüft / nicht anwendbar), Screenshots vorher/nachher.
