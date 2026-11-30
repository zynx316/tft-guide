# Vorlage: CLAUDE.md für das Projekt (höchstens 60 Zeilen)

Claude Code lädt `CLAUDE.md` in **jeder** Session. Kurz = billig. Nur das rein, was Claude sonst jedes Mal suchen müsste.

```markdown
# <Projektname> – Weinbau-Verwaltung

Zweck: <1 Satz>. Nutzer: <Winzer, Mitarbeiter>. Sprache UI: Deutsch.

## Befehle
- Installieren: `…`
- Starten: `…`
- Tests: `…` (einzeln: `…`)

## Karte – wo liegt was
- `src/domain/`   Fachlogik ohne UI (Einheiten, Lese, Pflanzenschutz, Keller), alles mit Tests
- `src/data/`     Speichern/Laden, Migrationen
- `src/ui/`       Seiten und Komponenten, nur Anzeige und Eingabe
- `src/config/`   Konstanten, Stammdaten (Rebsorten, Mittel), Design-Variablen
- `tests/`        spiegelt `src/domain/`

## Regeln
- Berechnungen nur in `src/domain/`, nie in der UI. Jede neue Berechnung mit Test.
- Einheiten nur über `src/domain/einheiten.*` umrechnen, erst bei der Anzeige runden.
- Stammdaten und Konstanten nur in `src/config/`, nie im Code duplizieren.
- Dateien < 300 Zeilen, sonst aufteilen. Keine neue Abhängigkeit ohne Rückfrage.
- Datenformat geändert → Migration in `src/data/migrationen/`.

## Fachbegriffe
Mostgewicht in °Oe; Mittelwerte mengengewichtet. Jahrgang ≠ Kalenderjahr.
```

## Dazu: `.claude/settings.json`

Verhindert, dass Claude große, irrelevante Ordner liest. Ordner an das Projekt anpassen.

```json
{
  "permissions": {
    "deny": [
      "Read(./node_modules/**)",
      "Read(./dist/**)",
      "Read(./build/**)",
      "Read(./data/**)",
      "Read(./**/*.min.js)",
      "Read(./**/*.lock)"
    ]
  }
}
```
