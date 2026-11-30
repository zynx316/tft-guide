# Befehl für dein lokales Claude Code

In Claude Code auf deinem PC einfügen (beliebiger Ordner, z. B. dein Projekte-Ordner).

```
Kontext: Ein Freund hat mit Claude (Pro Plan) eine Weinbau-Software gebaut (Weinberg bis Keller).
Ich lasse sie unabhängig prüfen und optimieren, mit Fable 5.2 in einem Master/Worker-Setup:
1 Master (Effort high) plant, verteilt und prüft; 1 Worker arbeitet Paket für Paket nacheinander ab.
Ziel: zuerst Code und Software, zuletzt Design; kompakt und modular, damit spätere kleine Änderungen
mit Claude Pro wenig Usage kosten. Das fertige Prüf-Kit liegt im Repo zynx316/tft-guide auf dem Branch
claude/wine-software-audit-fable5-8usbmm, Ordner wine-audit-kit/ (README.md zuerst lesen).
In einer Cloud-Session ist das Anlegen des Repos an fehlenden GitHub-App-Rechten gescheitert.
Deshalb machst du das jetzt lokal mit meiner gh-CLI. Freigabe für alle folgenden Schritte ist erteilt.

Aufgabe:
1. Prüfe mit `gh auth status`, dass ich als zynx316 angemeldet bin. Falls nicht: `gh auth login`
   starten und auf mich warten.
2. Lege das private Repo an: `gh repo create zynx316/weinbau-software --private`
   (ohne README, .gitignore oder Lizenz). Existiert es schon und ist leer, nutze es.
3. Hol das Kit in einen temporären Ordner:
   git clone --depth 1 -b claude/wine-software-audit-fable5-8usbmm https://github.com/zynx316/tft-guide.git
4. Klone weinbau-software in einen neuen Ordner. Kopiere den INHALT von wine-audit-kit/repo-start/
   in die Repo-Wurzel, sodass dort ANLEITUNG-UPLOAD.md und der Ordner audit/ liegen.
   Commit "Startinhalt: Upload-Anleitung und Audit-Kit" auf Branch main, dann pushen.
5. Lade den GitHub-Account heykes mit Schreibrechten ein:
   gh api -X PUT repos/zynx316/weinbau-software/collaborators/heykes -f permission=push
6. Kontrolle: Zeig mir die Dateiliste des Repos auf GitHub
   (gh api repos/zynx316/weinbau-software/contents) und den Status der Einladung
   (gh api repos/zynx316/weinbau-software/invitations).
7. Lösch den temporären tft-guide-Klon wieder.
8. Gib mir zum Schluss den Codeblock aus audit/07-UPLOAD-PROMPT-FREUND.md unverändert aus.
   Den schicke ich meinem Freund. Sein Claude lädt damit seine komplette Software hoch.

Nichts in zynx316/tft-guide ändern. Keinen Force-Push verwenden.
```
