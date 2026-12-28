# Instructions

Anweisungen für Claude Code, die in jedem Projekt gelten. Jede Anweisung hat einen eigenen Ordner mit `INSTRUCTIONS.md` (Kopf und Text) und `config.json` (Standardwerte und erlaubte Optionen). Beispiele und weiteres Material liegen im selben Ordner.

- `INDEX.md`: alle Anweisungen mit Kurzbeschreibung und Labels
- `CLAUDE.template.md`: die `CLAUDE.md`, die die Anweisungen lädt
- `project-workflow/`: Aufgaben als Issues, ein Thread pro Issue, Subagents mit festem Modell und effort

## Installation per Prompt

Den passenden Prompt in einen neuen Claude-Code-Chat kopieren.

Für alle Projekte auf diesem Rechner:

```text
Installiere die Anweisungen aus https://github.com/jonathansigg/ai-tools (Ordner instructions/) für alle meine Projekte.
Klone das Repository in einen temporären Ordner und kopiere instructions/ nach ~/.claude/instructions/.
Gibt es ~/.claude/CLAUDE.md noch nicht, lege sie aus instructions/CLAUDE.template.md an. Gibt es sie schon, ergänze den Inhalt der Vorlage, ohne Vorhandenes zu ändern.
Überschreibe keine vorhandenen Dateien. Zeig mir Unterschiede und frag mich.
Prüfe danach, dass alle @-Verweise in ~/.claude/CLAUDE.md auf vorhandene Dateien zeigen.
```

Nur für das aktuelle Projekt (auch für Cloud und Team):

```text
Installiere die Anweisungen aus https://github.com/jonathansigg/ai-tools (Ordner instructions/) in dieses Projekt.
Klone das Repository in einen temporären Ordner und kopiere instructions/ nach .claude/instructions/.
Gibt es .claude/CLAUDE.md noch nicht, lege sie aus instructions/CLAUDE.template.md an. Gibt es sie schon, ergänze den Inhalt der Vorlage, ohne Vorhandenes zu ändern.
Überschreibe keine vorhandenen Dateien. Zeig mir Unterschiede und frag mich.
Prüfe danach, dass alle @-Verweise in .claude/CLAUDE.md auf vorhandene Dateien zeigen. Committe erst nach meinem OK.
```

## Für alle Projekte auf diesem Rechner

Im Wurzelordner dieses Repositories ausführen. Vorhandene Dateien werden nicht überschrieben.

```bash
mkdir -p ~/.claude
cp -rn instructions ~/.claude/
cp -n instructions/CLAUDE.template.md ~/.claude/CLAUDE.md
```

Gibt es `~/.claude/CLAUDE.md` schon, den Inhalt von `CLAUDE.template.md` von Hand ergänzen.

## In ein einzelnes Projekt (Cloud, Team)

Im Zielprojekt ausführen, `AI_TOOLS` ist der Pfad zu diesem Repository. Danach `.claude/` committen.

```bash
mkdir -p .claude
cp -rn "$AI_TOOLS/instructions" .claude/
cp -n "$AI_TOOLS/instructions/CLAUDE.template.md" .claude/CLAUDE.md
```

## Pro Projekt anpassen

`.claude/instructions.json` enthält nur die Abweichungen von `config.json`. `.claude/instructions.local.json` gilt nur lokal und wird nicht committet.

```json
{
  "instructions": {
    "project-workflow": { "taskStore": "file" }
  }
}
```

Abschalten: `"active": false`.
