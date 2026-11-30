# Prüfkatalog A–Z

Priorität: **P0** Datenverlust, Sicherheit, falsche Berechnung · **P1** Bug · **P2** Wartbarkeit/Größe · **P3** Design/Komfort

## A – Lauffähigkeit und Build
- Lässt sich das Projekt nach README frisch installieren und starten? Fehlende Schritte notieren.
- Gibt es Build-Warnungen, Konsolenfehler oder fehlende Umgebungsvariablen?
- Sind die Versionen fixiert (Lockfile, Runtime-Version)?

## B – Architektur und Struktur
- Sind UI, Fachlogik und Datenzugriff getrennt? Fachberechnungen gehören nicht in UI-Komponenten.
- Dateien über ~300–400 Zeilen, „God-Files“, zirkuläre Abhängigkeiten.
- Gibt es für jedes Thema genau eine Quelle der Wahrheit (Rebsorten, Mittel, Einheiten, Konstanten)?
- Verständliche Ordner- und Modulnamen, sodass man ohne Suche weiß, wo etwas liegt?

## C – Fachlogik Weinbau (höchste Sorgfalt)
Jede Berechnung finden, nachrechnen und mit Beispielwerten prüfen. Rechtliche Vorgaben **nicht behaupten**, sondern „vom Winzer zu bestätigen“.
- **Einheiten:** °Oechsle, KMW, °Brix, g/l, hl/ha, kg/ha, l/ha, m²/a/ha. Alle Umrechnungen an einer zentralen Stelle? Gerundet wird erst bei der Anzeige.
- **Mittelwerte:** Mostgewicht und Säure über mehrere Lesepartien **mengengewichtet**, nicht einfach gemittelt (häufiger Fehler).
- **Pflanzenschutz:** Aufwandmenge × Fläche, Wartezeit bis zur Lese (Datum + Tage), maximale Anwendungen je Saison, Ablauf der Zulassung, vollständige Aufzeichnung (Mittel, Menge, Fläche, Datum, Anwender).
- **Ertrag:** Hektarhöchstertrag je Fläche und Jahrgang, Warnung bei Überschreitung.
- **Keller:** Volumenbilanz (Zugang − Abgang − Schwund = Bestand), Verschnittanteile ergeben 100 %, Gebindekapazität, SO2-Berechnung, Alkohol aus Mostgewicht nur als gekennzeichnete Näherung.
- **Kellerbuch/Rückverfolgbarkeit:** Lässt sich jede Bewegung lückenlos und unveränderbar nachvollziehen (Weinberg → Partie → Tank → Flasche)?
- **Datum:** Jahrgang ≠ Kalenderjahr, Saisonwechsel, Zeitzone und Sommerzeit, Datumsformat de-DE.
- **Validierung:** negative Mengen, Fläche 0, Division durch 0, leere Pflichtfelder, unplausible Werte (z. B. 300 °Oe).

## D – Daten und Integrität
- Schema bzw. Datenmodell nachvollziehbar? Gibt es Referenzen, Eindeutigkeit, Pflichtfelder?
- Migrationen versioniert? Kann der Bestand alter Daten weiter gelesen werden?
- Mehrteilige Schreibvorgänge in Transaktionen? Was passiert bei einem Abbruch mittendrin?
- Löschen: weich oder hart? Kaskaden? Gehen Verknüpfungen verloren?
- Gibt es Backup, Export und Import? Wurde ein Restore getestet?
- Speicherung nur im Browser (localStorage/IndexedDB)? Dann besteht Verlustrisiko → P0-Kandidat.

## E – Sicherheit und Datenschutz
- Secrets, API-Keys oder Passwörter im Code oder in der Git-Historie.
- Login, Rollen, Sessions; Rechteprüfung auf dem Server, nicht nur in der UI.
- Injection (SQL, Befehle), XSS (`innerHTML`, ungefiltertes HTML), Datei-Uploads.
- Abhängigkeiten mit bekannten Lücken (`npm audit`, `pip-audit` o. ä.).
- Personenbezogene Daten (Mitarbeiter, Kunden): Wofür werden sie gespeichert, kann man sie löschen (DSGVO)?

## F – Fehlerbehandlung und Robustheit
- Verschluckte Fehler (leere catch-Blöcke), unverständliche Meldungen, fehlende Ladezustände.
- Verhalten offline bzw. bei schlechtem Netz (Weinberg!).
- Doppelklick und doppelte Speicherung.

## G – Code-Qualität und Größe („KI-Aufblähung“)
- Duplizierter Code und Copy-Paste-Varianten derselben Funktion.
- Toter Code, auskommentierte Blöcke, ungenutzte Exporte, Dateien und Variablen.
- Überabstraktion: Wrapper, Factories und Klassen ohne zweiten Anwendungsfall.
- Übermäßig defensive Prüfungen und Kommentare, die nur den Code nacherzählen oder veraltet sind.
- Magic Numbers statt benannter Konstanten; uneinheitliche Benennung (de/en gemischt).
- Metrik: geschätzter Anteil an entfernbarem Code.

## H – Abhängigkeiten
- Ungenutzte Pakete, schwere Pakete für Kleinigkeiten (z. B. eine ganze Bibliothek für ein Datumsformat).
- Veraltete oder nicht mehr gepflegte Pakete; mehrere Pakete für denselben Zweck.

## I – Tests
- Gibt es Tests? Laufen sie? Sind Kernberechnungen (C) und der Datenzugriff (D) abgedeckt?
- Ein Minimum für das Sicherheitsnetz vor dem Umbau festlegen.

## J – Performance
- Unnötige Datenmengen beim Start, N+1-Abfragen, Schleifen über alle Datensätze bei jeder Eingabe.
- Große Bilder und Bundle-Größe, unnötiges Neu-Rendern.

## K – KI-Wartbarkeit und Usage (wichtig für Claude Pro)
- Dateien über 400 Zeilen, die bei jeder kleinen Änderung komplett gelesen werden müssen.
- Fehlt eine Projektkarte (CLAUDE.md), sodass Claude jedes Mal suchen muss?
- Große generierte Dateien, Daten oder Builds im Repo, die mitgelesen werden → deny-Liste.
- Ist eine typische Änderung (z. B. „neues Pflanzenschutzmittel“ oder „neues Feld bei der Lese“) in 1–2 Dateien machbar? Das konkret durchspielen und notieren.

## L – Design, Layout, Bedienung (tertiär)
- Einheitliches Design: Farben, Abstände und Schrift als zentrale Variablen statt verstreut.
- Mobil im Weinberg: große Touch-Ziele, hoher Kontrast bei Sonne, kurze Formulare, Offline-Hinweis.
- Navigation: Sind die häufigsten Aufgaben in höchstens 2 Klicks erreichbar? Ist die Struktur logisch (Weinberg / Lese / Keller / Auswertung)?
- Barrierefreiheit-Basics: Beschriftungen, Fokus, Kontrast.
- Konsistente Tabellen, Formulare und Fehlermeldungen.

## M – Doku und Betrieb
- README: Installation, Start, Backup und Update in wenigen Schritten?
- Versionierung und Changelog? Wie wird die Software beim Nutzer aktualisiert?

## Z – Entscheidung: Refactor, Teil-Neuaufbau oder Neuaufbau

**Standard ist der schrittweise Refactor.** Ein Neuaufbau lohnt sich nur, wenn mindestens 3 Punkte zutreffen:
1. Fachlogik ist in den meisten Dateien untrennbar mit der UI verwoben.
2. Mehr als ~30 % des Codes sind doppelt oder tot.
3. Eine typische kleine Änderung berührt heute regelmäßig mehr als 5 Dateien.
4. Es gibt kein verlässliches Datenmodell.
5. Der Stack ist ungeeignet oder wird nicht mehr gepflegt.
6. Die Codebasis ist klein genug für einen Neuaufbau in wenigen Sessions (grob unter 5.000–8.000 Zeilen).

**Teil-Neuaufbau:** Nur ein Modul (z. B. Keller) wird neu gebaut, der Rest wird refactored.

Pflicht bei (Teil-)Neuaufbau, **bevor** umgeschaltet wird:
- Feature-Paritätsliste (jede bestehende Funktion abgehakt)
- Datenmigration mit Test auf einer Kopie der Echtdaten
- Tests für die Kernberechnungen aus C
- Alter Stand bleibt lauffähig, bis die neue Version abgenommen ist
