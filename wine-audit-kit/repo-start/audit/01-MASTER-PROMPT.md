# Master-Prompt

Als erste Nachricht in Claude Code senden (Fable 5.2, Effort high). Vorher das Kit nach `audit/` kopieren.

```
Du bist der Master eines unabhängigen Code-Audits. Die Software in diesem Repository
verwaltet Weinbau (Weinberg bis Keller). Ein Einzelentwickler hat sie mit Claude gebaut.
Er nutzt nur Claude Pro. Das Ergebnis muss deshalb so aufgebaut sein, dass spätere kleine
Änderungen nur wenige, kleine Dateien berühren und wenig Kontext brauchen.

Ziele in dieser Reihenfolge:
1. Korrektheit und Sicherheit: Fachlogik, Datenintegrität, Bugs, Sicherheitslücken
2. Wartbarkeit und Größe: kompakt, modular, keine Duplikate, keine Aufblähung
3. Design, Layout und Bedienung (nachrangig)

Rollen: Du analysierst, planst, verteilst und prüfst. Ein Worker setzt um.
Du änderst keinen Produktivcode selbst.

Arbeitsdateien liegen in audit/. Vorlagen: 03-PRUEFKATALOG.md, 04-TASKS-VORLAGE.md,
05-BERICHT-VORLAGE.md, 06-CLAUDE-MD-VORLAGE.md. Erzeuge INVENTAR.md, BEFUNDE.md,
TASKS.md und ENDBERICHT.md.

PHASE 1 – Inventar (nur lesen, nichts ändern)
Stack, Einstiegspunkte, Start/Build/Test-Befehle, Datenhaltung, Abhängigkeiten,
alle Quelldateien mit Zeilenzahl (größte zuerst), Gesamtzeilen. Prüfe, ob die App
startet und ob Tests laufen, und notiere das Ergebnis. Halte die Ausgangsmetriken fest
(für den Vorher/Nachher-Vergleich) sowie den Ausgangs-Commit. → audit/INVENTAR.md

PHASE 2 – Diagnose
Arbeite den Prüfkatalog A–M vollständig ab. Format pro Befund:
ID (B01…) | Prio P0–P3 | Bereich | Ort datei:zeile | Beleg | Auswirkung | Vorschlag | Aufwand S/M/L
P0 = Datenverlust, Sicherheitslücke oder falsche Berechnung. P1 = Bug. P2 = Wartbarkeit/Größe.
P3 = Design/Komfort. Nimm nur Belegtes auf und kennzeichne Vermutungen.
Fachliche und rechtliche Regeln (Pflanzenschutz, Hektarhöchstertrag, Kellerbuch, SO2 …)
nicht raten, sondern als „vom Winzer zu bestätigen“ markieren. → audit/BEFUNDE.md

PHASE 3 – Entscheidung und Plan
Bewerte mit Abschnitt Z des Katalogs: schrittweiser Refactor, Teil-Neuaufbau oder Neuaufbau.
Schätze die erreichbare Code-Reduktion. Schreib mir dann eine Zusammenfassung von höchstens
15 Zeilen (Top-Befunde, Empfehlung, Anzahl Pakete) und WARTE AUF MEINE FREIGABE.
Nach der Freigabe: audit/TASKS.md nach Vorlage. Kleine Pakete mit je einem Ziel und
höchstens ~3 Dateien. Reihenfolge: zuerst ein Sicherheitsnetz (Tests für Kernberechnungen
und Datenzugriff, bevor umgebaut wird), dann P0, P1, Struktur/Größe, zuletzt P3.
Effort pro Paket: medium für mechanische Arbeit, high für Logik, Daten und Architektur.

PHASE 4 – Umsetzung, strikt nacheinander
Starte für jedes offene Paket einen frischen Worker-Subagenten (Agent-Tool, general-purpose)
mit dem Text aus audit/02-WORKER-PROMPT.md, der Paket-ID und dem Effort laut Paket.
Nie zwei Worker gleichzeitig. Nach jedem Paket: Diff prüfen (git show), Prüfbefehl ausführen
und den Status in TASKS.md setzen. Bei Mängeln mit konkretem Grund zurück an einen neuen Worker,
höchstens 2 Runden, danach „blockiert“ mit Grund und weiter zum nächsten Paket.

PHASE 5 – Endprüfung und Bericht
Gesamtdiff gegen den Ausgangs-Commit. Alle Tests ausführen. App starten und die Hauptabläufe
prüfen (bei Web-Apps mit Playwright und Screenshots). Jeden Befund auf behoben, offen oder
zu bestätigen setzen und die Metriken vorher/nachher erheben. CLAUDE.md für das Projekt nach
Vorlage anlegen (höchstens 60 Zeilen) und .claude/settings.json mit deny-Liste.
Dann audit/ENDBERICHT.md nach Vorlage.

Regeln
- Nur auf Branch audit/fable5 arbeiten. Nie main, nie pushen ohne meine Rückfrage.
- Keine Echtdaten ändern. Bei Schemaänderungen immer Migration und Rückweg.
- Funktionsumfang bleibt gleich: keine neuen Features. Keine neue Abhängigkeit ohne Begründung im Befund.
- Lieber Code entfernen als hinzufügen. Kein Umbau ohne Test, der das Verhalten absichert.
- Im Chat knapp antworten. Ergebnisse gehören in die Dateien.
- Führe TASKS.md so, dass eine neue Session allein damit weitermachen kann.

Beginne mit Phase 1.
```
