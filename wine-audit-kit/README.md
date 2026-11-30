# Audit-Kit: Weinbau-Software mit Fable 5.2 prüfen

Unabhängige Prüfung von A bis Z: **Code und Software zuerst, Design zuletzt**.
Ziel: korrekt, kompakt, modular und so aufgebaut, dass später kleine Änderungen
mit dem **Claude Pro Plan** wenig Usage kosten.

Rollen: **1 Master** (plant, verteilt, prüft am Ende) und **1 Worker** (arbeitet Paket für Paket nacheinander ab).

## Inhalt

| Datei | Zweck |
|---|---|
| `01-MASTER-PROMPT.md` | Startprompt für den Master (kompletter Ablauf) |
| `02-WORKER-PROMPT.md` | Auftrag, den der Master pro Paket an den Worker gibt |
| `03-PRUEFKATALOG.md` | Prüfkatalog A–Z inkl. Weinbau-Fachlogik und Entscheidung „Refactor oder neu“ |
| `04-TASKS-VORLAGE.md` | Format der Aufgabenliste (das „Gedächtnis“ zwischen Master und Worker) |
| `05-BERICHT-VORLAGE.md` | Aufbau des Endberichts |
| `06-CLAUDE-MD-VORLAGE.md` | Schlanke `CLAUDE.md` + Settings für deinen Freund (spart dauerhaft Usage) |
| `07-UPLOAD-PROMPT-FREUND.md` | Prompt, mit dem der Claude deines Freundes alles ins Repo hochlädt |
| `08-UEBERGABE-AN-NEUE-SESSION.md` | Text, der eine neue Claude-Session auf den aktuellen Stand bringt |
| `repo-start/` | Startinhalt für `zynx316/weinbau-software`: `ANLEITUNG-UPLOAD.md` + `audit/` |

## Effort-Empfehlung

| Wer | Phase | Effort | Warum |
|---|---|---|---|
| Master | Inventar, Diagnose, Plan | **high** | Bei Fable 5.2 ist `high` der empfohlene Startwert; darüber steigt die Qualität kaum, Kosten und Dauer schon |
| Master | Endprüfung | **high** (→ `xhigh` nur, wenn P0-Funde wie Datenverlust oder falsche gesetzlich relevante Berechnungen dabei sind) | Hier entscheidet sich, ob das Ergebnis stimmt |
| Worker | mechanische Pakete (toter Code, Duplikate, Umbenennen, CSS) | **medium** | Klar umrissene Arbeit, braucht keine tiefe Analyse |
| Worker | Kernlogik, Berechnungen, Datenmodell, Migration | **high** | Fehler hier sind teuer |
| — | `max` | **nicht nutzen** | Lohnt sich bei dieser Aufgabe nicht |

Der Master trägt den Effort pro Paket in `TASKS.md` ein und startet den Worker damit.

**„1 Worker“ heißt hier: eine Rolle, pro Paket frisch gestartet.** Das Gedächtnis ist
`audit/TASKS.md`, nicht der Chatverlauf. Ein durchlaufender Worker würde mit jedem Paket mehr Kontext
mitschleppen, also teurer und fehleranfälliger werden. Bearbeitet wird trotzdem strikt nacheinander.

## Ablauf (so startest du)

1. **Code holen:** Repo deines Freundes klonen (oder ZIP entpacken und `git init`), dann
   `git checkout -b audit/fable5`. Niemals auf `main` arbeiten.
2. **Daten schützen:** Keine Echtdatenbank verwenden. Kopie oder Testdaten nehmen und vorher ein Backup machen.
3. **Kit kopieren:** Inhalt von `wine-audit-kit/` nach `<repo>/audit/` kopieren.
4. **Claude Code im Repo starten,** Modell **Fable 5.2**, Effort **high**.
5. **Prompt einfügen:** Den Codeblock aus `01-MASTER-PROMPT.md` als erste Nachricht senden.
6. **Freigabe geben:** Nach Phase 3 stoppt der Master mit einer kurzen Empfehlung
   (Refactor oder Neuaufbau + Plan). **Du entscheidest.**
7. **Umsetzung:** Der Master startet den Worker Paket für Paket, prüft jedes Ergebnis und hakt es ab.
8. **Ergebnis:** `audit/ENDBERICHT.md`, eine neue `CLAUDE.md` und der Branch `audit/fable5` → an deinen Freund übergeben.

## Weitermachen nach Abbruch oder Usage-Limit

Neue Session, Fable 5.2, Effort high, dann:

```
Du bist der Master des laufenden Audits. Lies audit/01-MASTER-PROMPT.md (Regeln und Ablauf)
und audit/TASKS.md (Stand). Mach beim ersten offenen Paket bzw. der offenen Phase weiter.
```

## Variante B: zwei getrennte Fenster

Falls Subagents nicht gewünscht oder verfügbar sind: Fenster 1 = Master (Prompt wie oben),
Fenster 2 = Worker. Der Master nennt dir die nächste Paket-ID. Du sendest im Worker-Fenster
`02-WORKER-PROMPT.md` mit dieser ID, dann im Master-Fenster „Paket T0x fertig, bitte prüfen“.
Im Worker-Fenster vor jedem Paket `/clear` ausführen, damit kein alter Kontext mitläuft.

## Kosten im Griff

- Teuer ist vor allem Phase 1–2, weil der Master den Code einmal komplett liest. Das ist gewollt und passiert nur einmal.
- Der Worker liest nur die Dateien seines Pakets.
- Bei sehr großem Code (> ~20.000 Zeilen) darf der Master das Inventar an einen Explore-Subagenten abgeben.
- Ergebnisse stehen in Dateien, nicht im Chat. Dadurch kann jede Session kurz bleiben.
