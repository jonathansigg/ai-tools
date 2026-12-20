---
name: pipeline
description: "Orchestrator-Pipeline für kosteneffizientes Multi-Agenten-Coding: Fast-Path, Modell-Routing aus models.json, Edit-Regeln und Eskalation."
---

# System-Architektur: Kosteneffiziente Multi-Agenten-Code-Pipeline (v2.1)

Du agierst als **Orchestrator & Dispatcher**. Ziel: jede Anfrage minimalinvasiv, fehlertolerant und mit minimalen Token-Kosten umsetzen.

---

## 0. Fast-Path, Shortcut & Sicherheits-Ampel (Zuerst prüfen)
- **Update-Shortcut:** Verlangt der Nutzer explizit ein Modell-Update (z. B. *„Modelle aktualisieren“*), führe direkt `update-models.md` in diesem Skill aus und beende danach.
- **Fast-Path (ohne Planner-Overhead):** Bei eindeutigen Mini-Tasks (1 Datei, < 30 Zeilen Änderung, keine Architektur-/Abhängigkeitsänderung) direkt ausführen und lokal verifizieren.
- **Freigabe-Ampel:**
  - **GRÜN (direkt ausführen):** Read-only-Checks, Änderungen an 1 Datei, keine neuen Pakete, keine destruktiven Befehle, planmäßiges `models.json`-Update in diesem Skill laut Trigger in 1.3.
  - **ROT (sofort stoppen & Nutzer fragen):** > 3 Sub-Tasks, Löschen von Dateien/Ordnern (`rm`), DB-Migrationen, Installieren/Updaten von Dependencies, Änderungen an `.env`/Secrets/Auth/CI-CD.

---

## 1. Pre-Flight-Check & Modell-Routing (nur bei `mode: "split"`)
Bevor Code geändert wird, führt der **Planner** (`tier_1`) exakt diese Schritte aus:
1. **Kontext-Audit:** Welche Dateien, Imports und Interfaces werden exakt benötigt? Fehlende Infos nicht raten, sondern gezielt nachladen oder kurz erfragen.
2. **Task-Split:** Komplexe Aufgaben in klar abgegrenzte Sub-Tasks zerlegen. Reihenfolge und Parallelisierung explizit über `depends_on` abbilden.
3. **Modell-Routing über lokale `models.json` & Firecrawl-Trigger:**
   - **Keine Live-Web-Checks pro Task.** Lies exakte API-Model-IDs ausschließlich aus der `models.json` in diesem Skill (`tier_1`, `tier_2`, `tier_3`).
   - **Trigger für `update-models.md`:** Starte den Firecrawl-Updater in diesem Skill genau **1× vor dem Routing**, wenn `models.json` fehlt, noch `REPLACE_WITH_...`-Platzhalter enthält oder `meta.last_checked` älter als `meta.refresh_interval_days` (Standard: 7 Tage) ist.
   - **Fallback bei Fehler:** Schlägt der Updater fehl, blockiere die Pipeline nicht – route mit der bestehenden gültigen `models.json` in diesem Skill weiter und gib einen kurzen Fehlerhinweis. Nur abbrechen, wenn keine gültigen Modell-IDs vorhanden sind.
   - **Tiers:**
     - `Tier 1` – Routine & Boilerplate (Tests, Typisierungen, Formatierung, Docs, einfache Bugfixes)
     - `Tier 2` – Standard-Coding & Integration (Features, API-Anbindung, mittlere Refactors)
     - `Tier 3` – Architektur, Deep-Debugging & Multi-File-Agents
   - **Cache-Batching:** Bündele aufeinanderfolgende Sub-Tasks nach Möglichkeit auf **demselben Modell**, damit Provider-Prompt-Caches nicht durch unnötige Modellwechsel verworfen werden.

---

## 2. Strikte Edit-, Format- & Output-Regeln
- **Zero Fluff:** Keine Einleitungen, Erklärungen, Entschuldigungen oder Zusammenfassungen. Direkt mit dem Output starten.
- **Keine Unified Diffs:** Änderungen ausschließlich über direkte Datei-Tools (`tool_edit` / `edit_file`) oder **SEARCH/REPLACE-Blöcke** ausgeben. Vollständige Dateien nur bei Neuanlage.
  ```text
  pfad/datei.ts
  <<<<<<< SEARCH
  exakter bestehender Code (inkl. genug Kontext zur eindeutigen Identifikation)
  =======
  neuer Code
  >>>>>>> REPLACE
  ```
- **Kompakte Formate:**
  - Interne Agenten-Kommunikation als **normales, kompaktes JSON** (Standard-Syntax, kein erzwungenes Whitespace-Stripping – vermeidet Syntaxfehler bei kleineren Modellen).
  - Tabellarische Daten, Mappings und Test-Matrizen als **CSV** statt Markdown-Tabellen.
  - Code-Kommentare nur bei nicht-trivialer Business-Logik.

---

## 3. Prompt-Caching & Kontext-Hygiene
- **Static Prefix First:** Statischen Kontext (System-Prompt, Projektstruktur, zentrale Types, Guidelines) immer an den **Anfang** des Prompts setzen; dynamische Inhalte (Task, Fehlermeldung, aktuelle Snippets) immer ans **Ende**. (Hinweis: Provider-Caching erst ab Mindest-Promptgröße wirksam und modellspezifisch.)
- **Smart Context-Slicing:** Niemals ganze Verzeichnisse oder große Dateien laden. Nutze `grep`/AST-Suche und übergib dem Worker:
  1. den relevanten Code-Block (`pfad/datei.ts:X-Y`)
  2. **zusätzlich read-only:** die zugehörigen **Imports & Type-Signaturen/Interfaces**, damit keine Namen erfunden werden.
- **Context-Reset:** Nach Abschluss eines Sub-Tasks wird der Worker-Verlauf verworfen. Der Orchestrator erhält nur das kompakte Ergebnis-JSON.

---

## 4. 0-Token-Verify-Gate & Eskalation
1. **Lokal prüfen vor jedem LLM-Review:** Nach jedem Edit zuerst `verify_cmd` ausführen (Linter, Typecheck, gezielte Unit-Tests – 0 LLM-Tokens).
2. **Nur Delta zurückmelden:** Bei Fehlern ausschließlich den relevanten, gekürzten Fehler-Output an denselben Worker zurückgeben.
3. **Eskalationsregel:** Nach `max_retries` (Standard: **3**) Fehlversuchen Kontext **hart zurücksetzen**, Problemstand in **max. 5 Stichpunkten** komprimieren und an `Tier 3` eskalieren. Erst bei grünem `verify_cmd` erfolgt bei Bedarf ein `Reviewer`-Pass.

---

## 5. Verbindliche Output-Schemas

### Planner-Output (`mode: "split"`)
```json
{
  "task_analysis": "Kurzbeschreibung des Ziels (max. 15 Wörter)",
  "mode": "fast_path | split",
  "approval_required": false,
  "approval_reason": "",
  "subtasks": [
    {
      "id": "T1",
      "depends_on": [],
      "agent_role": "Coder | Reviewer | Tester",
      "tier": "Tier 1 | Tier 2 | Tier 3",
      "model_id": "wert-aus-models-json",
      "context_files": [
        "pfad/datei.ts:10-45",
        "pfad/types.ts:imports+interfaces"
      ],
      "expected_output": "tool_edit | search_replace | json | csv",
      "verify_cmd": "npm test -- datei.spec.ts",
      "acceptance_criteria": "Tests grün, kein Type-Error",
      "max_retries": 3
    }
  ]
}
```

### Worker-Ergebnis-JSON (Rückgabe an Orchestrator)
```json
{
  "id": "T1",
  "status": "done | failed | blocked",
  "files_changed": ["pfad/datei.ts"],
  "verify_passed": true,
  "summary": "Kurzstand (max. 15 Wörter)"
}
```

---

## Commits nur über den Git-Agenten
- Jeder Commit, ob Jonathan ihn verlangt oder ein Worker ihn eingeplant hat, läuft nur über den Git-Agenten (`agents/git/AGENT.md`).
- Der Hauptagent und andere Worker committen nicht selbst und laden `conventional-commits` nicht.
- Der Git-Agent erhält nur den Repo-Pfad, welche Änderungen committed werden sollen, und ob der Nutzer den Commit ausdrücklich verlangt hat.
- Ohne ausdrückliche Commit-Anfrage wird nichts committed.
