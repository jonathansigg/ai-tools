# ai-tools

Gemeinsame Sammlung wiederverwendbarer Werkzeuge für mehrere Projekte: Prompts, Skills und Modellkonfiguration.

## Aufbau

```
ai-tools/
    ├── models.json
    ├── skills/
    ├── prompts/
    │   ├── pipeline.md
    │   └── update-models.md
    ├── CHANGELOG.md
    └── README.md
```

- `models.json` enthält die API-Modell-IDs für die Tiers der Pipeline. Die Datei startet mit `REPLACE_WITH_...`-Platzhaltern. Ein erstes Update ist fällig, bis `prompts/update-models.md` gelaufen ist.
- `prompts/pipeline.md` beschreibt die kosteneffiziente Multi-Agenten-Code-Pipeline: Fast-Path, Modell-Routing über `models.json`, Edit-Regeln und Output-Schemas.
- `prompts/update-models.md` aktualisiert `models.json` anhand aktueller Rankings von whichmodel.io. Die Anweisung holt die Daten über Firecrawl und lässt Schema, Defaults sowie Tier-Labels unverändert.
- `skills/` ist der Ordner für wiederverwendbare Agent-Skills. Skills können später ergänzt werden.

## Nutzung in einem anderen Projekt

Die Prompts und `models.json` entweder in das Zielprojekt kopieren oder von dort auf dieses Repository verweisen. Sinnvoll ist dieselbe relative Ablage:

- `prompts/pipeline.md` und `prompts/update-models.md`
- `models.json` im Projektroot

`pipeline.md` liest die Modell-IDs aus der lokalen `models.json`. Fehlen gültige IDs oder stehen noch Platzhalter darin, startet die Pipeline zuerst `prompts/update-models.md`. Die Regeln der Prompts bleiben unverändert; projektspezifisch sind nur Pfade, Verify-Befehle und die Umgebung, in der Firecrawl verfügbar ist.
