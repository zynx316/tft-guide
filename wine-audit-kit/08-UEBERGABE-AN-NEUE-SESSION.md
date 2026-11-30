# Übergabe an eine neue Claude-Code-Session

In die neue Session einfügen, damit sie auf dem aktuellen Stand ist.

```
Stand des Projekts "Audit Weinbau-Software":

- Ein Freund hat mit Claude (Pro Plan) eine Weinbau-Software gebaut. Wir prüfen sie
  unabhängig mit Fable 5.2 von A bis Z: zuerst Code und Software, zuletzt Design.
  Ziel: korrekt, kompakt, modular und so aufgebaut, dass kleine Änderungen später
  wenig Usage kosten. Neu coden nur, wenn es klar besser ist.
- Setup: 1 Master (Fable 5.2, Effort high) und 1 Worker (pro Paket frisch gestartet,
  Effort medium oder high je nach Paket), strikt nacheinander. Gedächtnis ist audit/TASKS.md.
- Das fertige Kit liegt im Repo zynx316/tft-guide, Branch
  claude/wine-software-audit-fable5-8usbmm, Ordner wine-audit-kit/:
  README, 01-MASTER-PROMPT, 02-WORKER-PROMPT, 03-PRUEFKATALOG, 04-TASKS-VORLAGE,
  05-BERICHT-VORLAGE, 06-CLAUDE-MD-VORLAGE, 07-UPLOAD-PROMPT-FREUND, 08 (diese Datei).
- Ziel-Repo für die Software: zynx316/weinbau-software (privat).
  Der Freund lädt den Code mit 07-UPLOAD-PROMPT-FREUND.md hoch.
  Collaborator: GitHub-Account heykes (rolke@northnode.dev).
  Im Repo liegen ANLEITUNG-UPLOAD.md und audit/ (Startinhalt aus wine-audit-kit/repo-start/).

Nächste Schritte:
1. Sobald der Code im Repo ist: Repo klonen, Branch audit/fable5 anlegen,
   wine-audit-kit/ nach audit/ kopieren und committen.
2. Dann den Codeblock aus audit/01-MASTER-PROMPT.md ausführen
   (Modell Fable 5.2, Effort high). Nach Phase 3 auf meine Freigabe warten.

Lies jetzt wine-audit-kit/README.md und sag mir in 3 Zeilen, ob du startklar bist.
```
