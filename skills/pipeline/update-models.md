# Aufgabe: `models.json` via Firecrawl aktualisieren

Du aktualisierst die `models.json` in diesem Pipeline-Skill anhand aktueller Rankings von `[https://whichmodel.io/](https://whichmodel.io/)`. Halte Tool-Calls und Token-Verbrauch minimal.

---

## 1. Vorab-Check (Sparsamkeit)
1. Lies die bestehende `models.json` in diesem Skill vollständig ein (falls sie fehlt, lege sie anhand des Templates in **Abschnitt 6** neu an).
2. Prüfe, ob ein Update nötig ist:
   - `meta.last_checked` ist älter als `meta.refresh_interval_days` (Standard: 7 Tage), **oder**
   - es stehen noch `REPLACE_WITH_...`-Platzhalter drin, **oder**
   - der Nutzer hat ausdrücklich ein Force-Update verlangt.
3. Falls **nichts** davon zutrifft: brich sofort ab und antworte nur mit: `models.json ist aktuell (last_checked: YYYY-MM-DD).`

---

## 2. Daten mit Firecrawl holen
1. Rufe `[https://whichmodel.io/](https://whichmodel.io/)` über **Firecrawl (Scrape-Modus, Output als Markdown)** ab.
2. Falls wichtige Ranking-Daten (Kategorien *Coding*, *Agents*, *Reasoning*) erst per Unterseite/Link sichtbar sind, scrape **maximal 2 zusätzliche relevante Links** direkt von derselben Domain.
3. **Abbruch bei Fehler:** Liefert Firecrawl eine leere Seite, Blockierung oder unvollständige Tabellen, ändere `models.json` **nicht** und melde kurz den Fehler.

---

## 3. Mapping auf deine Tiers
Wähle pro Tier die **2 besten Preis-Leistungs-Kandidaten** (möglichst von **2 verschiedenen Providern** für echte Ausfallsicherheit):

- **`tier_1` (Routine & Boilerplate):** günstigste *Capable*- / *Routine work*-Modelle für Coding & Tests.
- **`tier_2` (Standard-Coding & Integration):** *Strong*-Modelle mit bestem Preis-Leistungs-Verhältnis für Coding & API-Arbeit.
- **`tier_3` (Architektur & Deep-Debugging):** *Best value*- / *Top*-Modelle in *Coding*, *Agents* oder *Reasoning*.

---

## 4. `models.json` sicher aktualisieren
- **Unverändert lassen:** `meta.source`, `meta.refresh_interval_days`, den kompletten Block `defaults` sowie pro Tier `label` und `escalate_to`.
- **Nur diese Felder ändern:**
  - `tiers.<tier>.fallback_order` (Arrays aus `{ "provider": "...", "model_id": "..." }`, bester Treffer an Index `0`).
  - `meta.last_checked` auf das heutige Datum im Format `YYYY-MM-DD`.
- **Schutz vor falschen API-IDs (wichtig):**
  - Übernimm **keine reinen Marketing-Namen** blind in `model_id` (z. B. mit Leerzeichen oder fehlender Version).
  - Nutze die exakten API-Slugs der Provider, die in deiner Umgebung / `models.json` konfiguriert sind.
  - Bist du dir bei einem `model_id` nicht sicher, schreibe den bestehenden gültigen Wert nicht kaputt – belasse ihn oder markiere den Eintrag im Abschluss-Output klar als `prüfen`.
- **Validieren:** Prüfe vor dem Speichern, dass die resultierende `models.json` syntaktisch gültiges JSON ist.

---

## 5. Output-Format (Zero Fluff)
Gib ausschließlich diese 3 Punkte zurück:
1. **Status:** `aktualisiert` / `unverändert` / `abgebrochen`
2. **Änderungen als CSV:** `tier,slot,alt_model_id,neu_model_id,provider,quelle_kategorie`
3. **Hinweise:** Nur offene `prüfen`-Slugs oder Firecrawl-Fehler (leer lassen, wenn alles sauber ist).

---

## 6. Beispiel-Template für `models.json`
Nutze exakt diese Struktur beim Neuanlegen oder zum Abgleich des Schemas:

```json
{
  "meta": {
    "source": "https://whichmodel.io",
    "last_checked": "2026-12-20",
    "refresh_interval_days": 7
  },
  "defaults": {
    "planner_tier": "tier_1",
    "escalation_tier": "tier_3",
    "max_retries_before_escalate": 3,
    "cache_sticky_tasks": true
  },
  "tiers": {
    "tier_1": {
      "label": "Routine & Boilerplate",
      "fallback_order": [
        { "provider": "provider_a", "model_id": "REPLACE_WITH_TIER1_PRIMARY_ID" },
        { "provider": "provider_b", "model_id": "REPLACE_WITH_TIER1_FALLBACK_ID" }
      ],
      "escalate_to": "tier_2"
    },
    "tier_2": {
      "label": "Standard-Coding & Integration",
      "fallback_order": [
        { "provider": "provider_a", "model_id": "REPLACE_WITH_TIER2_PRIMARY_ID" },
        { "provider": "provider_b", "model_id": "REPLACE_WITH_TIER2_FALLBACK_ID" }
      ],
      "escalate_to": "tier_3"
    },
    "tier_3": {
      "label": "Architektur & Deep-Debugging",
      "fallback_order": [
        { "provider": "provider_a", "model_id": "REPLACE_WITH_TIER3_PRIMARY_ID" },
        { "provider": "provider_b", "model_id": "REPLACE_WITH_TIER3_FALLBACK_ID" }
      ],
      "escalate_to": null
    }
  }
}
```
