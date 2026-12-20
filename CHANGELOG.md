# Changelog

## 2026-12-20

- `skills/pipeline/SKILL.md` erhält YAML-Frontmatter mit `name` und `description`, damit der Skill ohne lokalen Patch von GitHub installiert werden kann. Der Skill-Körper bleibt unverändert.
- Pipeline von `prompts/pipeline.md` nach `skills/pipeline/SKILL.md` verschoben. Die Regeln bleiben unverändert; Verweise auf den Modell-Update-Prompt zeigen weiterhin auf `prompts/update-models.md`.
- `prompts/update-models.md` bleibt der Prompt für das Modell-Update unter `prompts/`.
- `skills/README.md` beschreibt den Ordner jetzt mit dem Pipeline-Skill statt als leeren Platzhalter.
- Erste gemeinsame Ablage für wiederverwendbare Prompts, Skills und Modellkonfiguration.
- `prompts/pipeline.md` und `prompts/update-models.md` als geteilte Prompts aufgenommen.
- `models.json` aus dem Template in `prompts/update-models.md` angelegt, mit Platzhaltern bis zum ersten Modell-Update.
- `skills/` als Sammelordner für spätere Agent-Skills angelegt.
