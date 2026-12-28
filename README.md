# ai-tools

Gemeinsame Sammlung wiederverwendbarer Werkzeuge für mehrere Projekte: Prompts, Skills und Modellkonfiguration.

## Aufbau

```
ai-tools/
    ├── agents/
    │   └── git/
    │       └── AGENT.md
    ├── instructions/
    │   ├── README.md
    │   ├── INDEX.md
    │   ├── CLAUDE.template.md
    │   └── <name>/
    │       ├── INSTRUCTIONS.md
    │       └── config.json
    ├── skills/
    │   ├── README.md
    │   ├── conventional-commits/
    │   │   └── SKILL.md
    │   └── pipeline/
    │       ├── SKILL.md
    │       ├── models.json
    │       └── update-models.md
    ├── CHANGELOG.md
    └── README.md
```

- `instructions/` sammelt Anweisungen, die in jedem Projekt gelten, mit Konfiguration pro Projekt. Sie werden erst bei Bedarf gelesen. Installation per Prompt oder Befehlen in `instructions/README.md`.
- `skills/pipeline/models.json` enthält die API-Modell-IDs für die Tiers der Pipeline. Die Datei folgt dem Template in `skills/pipeline/update-models.md`.
- `skills/pipeline/SKILL.md` beschreibt die kosteneffiziente Multi-Agenten-Code-Pipeline: Fast-Path, Modell-Routing über `skills/pipeline/models.json`, Edit-Regeln und Output-Schemas.
- `skills/conventional-commits/SKILL.md` beschreibt Conventional Commits 1.0.0 für Git-Commit-Nachrichten: Typwahl (`feat`, `fix`, `chore`, `docs` und weitere), Breaking Changes, SemVer-Zuordnung, Validierung und Changelog-Erzeugung. Der Skill hat `disable-model-invocation: true` und ist nur für den Git-Agenten bestimmt.
- `agents/git/AGENT.md` ist der Git-Agent. Er liest `git status`, `git diff` und `git log`, schreibt die Commit-Nachricht mit `conventional-commits`, committet und gibt nur Hash und fertige Nachricht zurück.
- `skills/pipeline/update-models.md` aktualisiert `skills/pipeline/models.json` anhand aktueller Rankings von whichmodel.io. Die Anweisung holt die Daten über Firecrawl und lässt Schema, Defaults sowie Tier-Labels unverändert.
- `skills/` ist der Ordner für wiederverwendbare Agent-Skills. Dazu gehören `skills/pipeline/` und `skills/conventional-commits/SKILL.md`.

## Nutzung in einem anderen Projekt

Den Pipeline-Skill mit `SKILL.md`, `models.json` und `update-models.md` entweder in das Zielprojekt kopieren oder von dort auf dieses Repository verweisen. Sinnvoll ist dieselbe relative Ablage:

- `skills/pipeline/SKILL.md`
- `skills/pipeline/models.json`
- `skills/pipeline/update-models.md`
- `skills/conventional-commits/SKILL.md` nur für den Git-Agenten
- `agents/git/AGENT.md`

`skills/pipeline/SKILL.md` liest die Modell-IDs aus `skills/pipeline/models.json`. Fehlen gültige IDs oder stehen noch Platzhalter darin, startet die Pipeline zuerst `skills/pipeline/update-models.md`. Die Regeln der Pipeline und des Update-Skripts bleiben unverändert; projektspezifisch sind nur Pfade, Verify-Befehle und die Umgebung, in der Firecrawl verfügbar ist.

`skills/conventional-commits/SKILL.md` gilt nur für den Git-Agenten in `agents/git/AGENT.md`. Der Hauptchat lädt diesen Skill nicht. Jeder Commit läuft über den Git-Agenten. Der Skill schreibt Commit-Nachrichten nach Conventional Commits, wählt den Typ, kennzeichnet Breaking Changes und liefert die Grundlage für Changelog und SemVer.

Jeder Skill enthält das erforderliche YAML-Frontmatter mit `name` und `description`. Damit lässt sich der Skill mit der Skills CLI direkt von GitHub installieren, ohne lokalen Patch. `pipeline` ist für den Hauptagenten. `conventional-commits` wird nur für den Git-Agenten installiert.
