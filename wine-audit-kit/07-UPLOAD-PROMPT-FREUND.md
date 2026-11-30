# Upload-Prompt für den Claude deines Freundes

Dein Freund öffnet Claude Code **in seinem Projektordner** und sendet den Codeblock.
Vorher: Er ist als Collaborator im Repo `zynx316/weinbau-software` eingetragen und hat die Einladung angenommen.

```
Lade dieses komplette Projekt in das private GitHub-Repo
https://github.com/zynx316/weinbau-software hoch. Es wird dort unabhängig geprüft.
Es soll wirklich ALLES drin sein, damit die Prüfer die Software ohne Rückfragen starten können.

1. Bestand: Zeig mir zuerst eine Liste aller Ordner und Dateien mit Größe.
   Denk dabei auch an Dateien außerhalb dieses Ordners, die zur Software gehören
   (zweites Projekt, Backend, Skripte, Datenbank-Datei, Bilder, Doku). Frag mich danach.

2. Hochladen MIT:
   - gesamter Quellcode (Frontend, Backend, Skripte), alle Konfigurationsdateien
   - package.json/requirements o. ä. inklusive Lockfiles
   - Datenbank-Schema, Migrationen, Seed- und Beispieldaten
   - Bilder, Icons, Schriften, Vorlagen, Doku, Notizen, TODO-Listen
   - bestehende CLAUDE.md, .claude/-Ordner, Prompts und Konzepte
   - die komplette Git-Historie, falls schon ein Git-Repo existiert:
     git remote add audit https://github.com/zynx316/weinbau-software.git
     git push audit --all && git push audit --tags
     Falls es noch kein Git-Repo gibt: git init, alles committen, nach main pushen.

3. Hochladen OHNE (nur das, nichts sonst):
   - node_modules, venv, dist/build-Ordner und Caches (sind wiederherstellbar)
   - echte Passwörter, API-Keys, Tokens, Zertifikate (.env, *.pem, Zugangsdaten):
     Ersetze sie durch eine .env.example mit allen Variablennamen und Platzhalterwerten.
   - echte Kunden- oder Mitarbeiterdaten: Frag mich, ob du eine anonymisierte Kopie
     der Datenbank erstellen sollst.
   Prüfe vor dem Push mit einer Suche nach "key", "token", "password" und "secret",
   dass nichts Geheimes im Commit oder in der Historie steckt. Bei einem Treffer in der
   Historie: stoppen und mich fragen.

4. Lege im Repo eine Datei UEBERGABE.md an:
   - was die Software kann (Funktionsliste)
   - Installation und Start Schritt für Schritt
   - welche Umgebungsvariablen und externen Dienste nötig sind
   - wo die Daten gespeichert werden
   - bekannte Probleme und offene Baustellen
   - womit gebaut (Sprachen, Frameworks, Claude-Modell, ungefähre Entstehungszeit)

5. Prüfe am Ende auf GitHub, dass alles angekommen ist (Dateianzahl lokal vs. Repo),
   und gib mir eine kurze Liste: hochgeladen / bewusst ausgelassen und warum.
```
