# Changelog

## 2026-12-28

- `project-workflow`: Task-PRs werden ohne Rückfrage gemergt; pro Projekt mit `autoMerge: false` abschaltbar.
- `instructions/` neu: Anweisung `project-workflow` mit `config.json`, Index, `CLAUDE.template.md` und Installationsanleitung.
- 14 weitere Anweisungen. Aktiv: `git`, `doc`, `task`, `project-manager`, `changelog`. Inaktiv: `rust`, `sqlite`, `ascii`, `bash`, `create-agent`, `cli-ux`, `delegator`, `opentui`, `typescript`.
- `CLAUDE.template.md` lädt nur noch den Index; Anweisungstexte werden bei Bedarf gelesen, auch `project-workflow`.
- `project-workflow`: Threads für Large und Critical laufen mit `sonnet, high`; auf `opus` oder stärkeren Modellen nur auf Wunsch (Nachricht oder Projektkonfiguration). Issues nennen die nötigen Anweisungen, der Thread liest sie und gibt den Subagenten die Pfade; fehlt der Abschnitt, wählt er sie aus dem Index. Der planende Thread erstellt nur Tasks und zeigt die Übersicht; Threads und Subagenten starten erst nach ausdrücklichem Go.

## 2026-12-20

- `models.json` nach `skills/pipeline/models.json` verschoben. `prompts/update-models.md` nach `skills/pipeline/update-models.md` verschoben. Der leere Ordner `prompts/` ist entfernt. Die Pipeline liest Modell-IDs und das Update-Skript aus dem Pipeline-Skill.
- Commits laufen nur über den Git-Agenten in `agents/git/AGENT.md`. `skills/conventional-commits/SKILL.md` hat `disable-model-invocation: true` und ist nur für diesen Agenten bestimmt. `skills/pipeline/SKILL.md` erhält die Regel, dass der Hauptagent und andere Worker nicht selbst committen und `conventional-commits` nicht laden.
- `skills/conventional-commits/SKILL.md` als wiederverwendbaren Skill aufgenommen. Er beschreibt Conventional Commits 1.0.0 für Commit-Nachrichten, Typwahl, Breaking Changes, SemVer, Validierung und Changelog-Erzeugung.
- `README.md` und `skills/README.md` nennen den neuen Skill.
- `skills/pipeline/SKILL.md` erhält YAML-Frontmatter mit `name` und `description`, damit der Skill ohne lokalen Patch von GitHub installiert werden kann. Der Skill-Körper bleibt unverändert.
- Pipeline von `prompts/pipeline.md` nach `skills/pipeline/SKILL.md` verschoben. Die Regeln bleiben unverändert; Verweise auf den Modell-Update-Prompt zeigen weiterhin auf `prompts/update-models.md`.
- `prompts/update-models.md` bleibt der Prompt für das Modell-Update unter `prompts/`.
- `skills/README.md` beschreibt den Ordner jetzt mit dem Pipeline-Skill statt als leeren Platzhalter.
- Erste gemeinsame Ablage für wiederverwendbare Prompts, Skills und Modellkonfiguration.
- `prompts/pipeline.md` und `prompts/update-models.md` als geteilte Prompts aufgenommen.
- `models.json` aus dem Template in `prompts/update-models.md` angelegt, mit Platzhaltern bis zum ersten Modell-Update.
- `skills/` als Sammelordner für spätere Agent-Skills angelegt.
