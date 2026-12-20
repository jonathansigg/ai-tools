# ai-tools

Gemeinsame Sammlung wiederverwendbarer Werkzeuge für mehrere Projekte: Prompts, Skills und Modellkonfiguration.

## Aufbau

```
ai-tools/
    ├── models.json
    ├── skills/
    │   ├── README.md
    │   └── pipeline/
    │       └── SKILL.md
    ├── prompts/
    │   └── update-models.md
    ├── CHANGELOG.md
    └── README.md
```

- `models.json` enthält die API-Modell-IDs für die Tiers der Pipeline. Die Datei folgt dem Template in `prompts/update-models.md`.
- `skills/pipeline/SKILL.md` beschreibt die kosteneffiziente Multi-Agenten-Code-Pipeline: Fast-Path, Modell-Routing über `models.json`, Edit-Regeln und Output-Schemas.
- `prompts/update-models.md` bleibt der Prompt, der `models.json` anhand aktueller Rankings von whichmodel.io aktualisiert. Die Anweisung holt die Daten über Firecrawl und lässt Schema, Defaults sowie Tier-Labels unverändert.
- `skills/` ist der Ordner für wiederverwendbare Agent-Skills. `skills/pipeline/SKILL.md` ist der erste Skill.

## Nutzung in einem anderen Projekt

Den Skill, den Prompt und `models.json` entweder in das Zielprojekt kopieren oder von dort auf dieses Repository verweisen. Sinnvoll ist dieselbe relative Ablage:

- `skills/pipeline/SKILL.md`
- `prompts/update-models.md`
- `models.json` im Projektroot

`skills/pipeline/SKILL.md` liest die Modell-IDs aus der lokalen `models.json`. Fehlen gültige IDs oder stehen noch Platzhalter darin, startet die Pipeline zuerst `prompts/update-models.md`. Die Regeln der Pipeline und des Update-Prompts bleiben unverändert; projektspezifisch sind nur Pfade, Verify-Befehle und die Umgebung, in der Firecrawl verfügbar ist.

Die Datei enthält das erforderliche YAML-Frontmatter mit `name` und `description`. Damit lässt sich der Skill mit der Skills CLI direkt von GitHub installieren, ohne lokalen Patch.
