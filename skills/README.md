# Skills

Dieser Ordner sammelt wiederverwendbare Agent-Skills für mehrere Projekte.

Ein Skill liegt als Unterordner mit `SKILL.md` hier.

- `pipeline/SKILL.md` beschreibt die kosteneffiziente Multi-Agenten-Code-Pipeline. `pipeline/models.json` enthält die Modell-IDs. `pipeline/update-models.md` aktualisiert diese Datei. Jeder Commit läuft nur über den Git-Agenten in `agents/git/AGENT.md`.
- `conventional-commits/SKILL.md` beschreibt Conventional Commits für Git-Commit-Nachrichten: wann der Skill greift, Typwahl (`feat`, `fix`, `chore`, `docs` und weitere), Breaking Changes, SemVer-Zuordnung, Validierung und Changelog-Erzeugung. Der Skill hat `disable-model-invocation: true`. Nur der Git-Agent liest ihn.
