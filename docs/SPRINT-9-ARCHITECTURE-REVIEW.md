# Sprint 9 — Architektur-Review & ChatGPT-Gegenprüfung

**Stand:** 2026-03-31
**Status:** Review-Dokument — Entscheidungsgrundlage für Sprint-Planung
**Bezug:** ChatGPT-Analyse zu Sprint 9 (Raumspezifische Ausgaben & Radiologie)

---

## 1. Zusammenfassung

Dieses Dokument prüft die ChatGPT-Vorschläge zu Sprint 9 gegen den aktuellen Projektstand und ergänzt eigene Bewertungen. Es dient als Entscheidungsgrundlage für die Sprint-Planung.

**Kernfrage:** Wie machen wir aus einer generischen Multi-Agent-Engine ein Produkt mit raumspezifischer Domänenintelligenz?

---

## 2. Aktueller Stand im Repo

| Aspekt | Status |
|---|---|
| Eylo-Plattformarchitektur | DRAFT in `ARCHITECTURE-VISION.md` (Branch `claude/architecture-vision-draft-xkd6a`) |
| Board/Room-Logik (Medizin, Management, Schüler) | Kein Code, keine Specs im Repo |
| Radiologie-Modi | Nicht vorhanden |
| Room-aware Presenter | Nicht vorhanden |
| Kanonisches Output-Schema | Nicht vorhanden |
| Export-Formate (PDF, PPTX, Mermaid, Audio) | Nicht vorhanden |
| Sprint-9-Planung | Nur als externe Konzepttexte, nicht im Repo |

**Fazit:** Nichts aus der ChatGPT-Diskussion ist bisher eingeflossen. Der Sprint startet bei null.

---

## 3. Gemeldete Bugs — Analyse

### 3.1 Doppelte Dokument-Referenzen

**Problem:** Verschiedene Exportformate referenzieren teilweise dieselben Dokumente statt eigenständige, formatspezifische Inhalte zu erzeugen.

**Ursache:** Fehlendes Zwischenmodell. Wenn jedes Exportformat direkt aus der Synthese promptet, gibt es keine Garantie für Unterscheidbarkeit. Der Prompt-Drift führt dazu, dass PDF und Poster nahezu identische Texte produzieren.

**Lösung (ChatGPT-konform, empfohlen):**
```
Analysen → Synthesis → Kanonisches Room-JSON → Format-spezifischer Renderer
```

Jeder Renderer bekommt dasselbe strukturierte Objekt, aber extrahiert daraus formatgerecht unterschiedliche Aspekte.

### 3.2 Generische Ausgaben statt raumspezifische

**Problem:** Ausgaben wirken teilweise wie Einheitsformat. Nur bei Medizin funktionieren sie teilweise, bei Management und Schüler sind sie zu generisch.

**Ursache:** Kein Room-aware Routing. Die Darstellungslogik kennt den Raumkontext nicht und kann daher keine raumspezifische Sprache, Struktur oder Tiefe anwenden.

**Lösung:** Room-aware Presenter mit explizitem Zwei-Schritt-Prozess:
```python
structured = await build_room_presentation_model(session)  # Builder
rendered = await render_room_default_output(structured, session.room)  # Renderer
```

### 3.3 Medizin funktioniert teilweise, andere Räume nicht

**Erklärung:** Medizin hat vermutlich den detailliertesten Prompt-Kontext (Fachrichtungen, klinische Struktur). Management und Schüler fehlt diese Domänen-Tiefe, weshalb die Outputs generisch bleiben.

**Lösung:** Jeder Raum braucht sein eigenes kanonisches Schema (siehe Abschnitt 4).

---

## 4. ChatGPT-Vorschläge — Bewertung

### 4.1 Kanonisches Output-Schema pro Raum

**ChatGPT-Vorschlag:** Vor jedem Export ein strukturiertes JSON-Objekt erzeugen, aus dem alle Formate konsistent abgeleitet werden.

**Bewertung: STARK EMPFOHLEN**

Das ist der wichtigste architektonische Baustein. Ohne Zwischenmodell werden Inkonsistenzen zwischen Formaten unvermeidlich.

**Medizin-Schema (Vorschlag):**
```json
{
  "question": "...",
  "participants": ["Kardiologie", "Radiologie", "Nephrologie"],
  "findings": {
    "diagnoses": [], "labs": [], "medication": [],
    "vitals": [], "imaging": []
  },
  "discussion": [
    {
      "discipline": "Radiologie",
      "position": "...",
      "evidence": [],
      "confidence": "hoch | mittel | niedrig"
    }
  ],
  "consensus": { "recommendation": "...", "evidence_basis": "..." },
  "dissent": [],
  "data_gaps": [],
  "algorithm_steps": [],
  "monitoring": [],
  "literature": []
}
```

**Schüler-Schema (Vorschlag):**
```json
{
  "big_question": "...",
  "characters": [],
  "dialogue_turns": [],
  "facts": [],
  "core_conflict": "...",
  "takeaways": [],
  "common_misconceptions": [],
  "open_question": "..."
}
```

**Eigene Ergänzung — Management-Schema:**
```json
{
  "decision_question": "...",
  "stakeholders": [],
  "options": [
    {
      "option": "...",
      "pros": [], "cons": [],
      "risk_level": "hoch | mittel | niedrig",
      "resource_impact": "..."
    }
  ],
  "recommendation": { "option": "...", "rationale": "..." },
  "dissent": [],
  "next_steps": [],
  "decision_deadline": "...",
  "kpis": []
}
```

### 4.2 Sprint-Teilung (9A / 9B)

**ChatGPT-Vorschlag:** Sprint 9 in zwei Teile teilen — 9A für Kernlogik, 9B für zusätzliche Formate.

**Bewertung: SINNVOLL**

Sprint 9A (Kernwert):
1. Radiologie-Modi
2. Room-aware Presenter Routing
3. Kanonisches Output-Schema pro Raum
4. Medizin Default = Konsil-Brief
5. Schüler Default = Dialog-Protokoll
6. Dynamische Exportliste im Dashboard

Sprint 9B (Erweiterung):
7. Evidenz-Tabelle
8. Therapie-Algorithmus (Mermaid)
9. Schüler-Poster
10. Referat-PPTX

Sprint 9X (Später):
11. Medizin-Poster / Pocket Card
12. SVG-Infografik
13. Audio-Exporte

### 4.3 Audio depriorisieren

**ChatGPT-Vorschlag:** Audio aus dem Kern-Sprint herausnehmen.

**Bewertung: RICHTIG**

Gründe:
- Hoher technischer Aufwand (TTS, Multi-Voice, Caching)
- Viele Failure Points
- Geringer Kernnutzen im Verhältnis zu PDF/Dialog/Poster
- Erst Script-Export als Text, dann später TTS

### 4.4 Deterministische Mermaid-Generierung

**ChatGPT-Vorschlag:** Nicht direkt freies Mermaid prompten, sondern erst strukturierte `algorithm_steps` erzeugen und daraus deterministisch rendern.

**Bewertung: STARK EMPFOHLEN**

LLM-generierter Mermaid-Code ist erfahrungsgemäß fragil (Syntaxfehler, Sonderzeichen, inkonsistente Pfade). Der Umweg über strukturierte Steps ist erheblich robuster.

### 4.5 Evidenzgrade nur wenn belastbar

**ChatGPT-Vorschlag:** Keine frei halluzinierten Evidenzgrade (Ia/Ib/IIa). Stattdessen: Typ der Evidenzbasis angeben.

**Bewertung: KRITISCH WICHTIG**

Frei generierte Evidenzgrade sind medizinisch heikel. Besser:
```json
{
  "evidence_basis": "leitlinie | rct | metaanalyse | review | expertenkonsens | unklar",
  "nnt": null,
  "nnh": null,
  "source_verified": false
}
```

### 4.6 Medizinischer Disclaimer

**ChatGPT-Vorschlag:** Disclaimer schärfen.

**Bewertung: PFLICHT**

Mindestens:
- Keine Diagnose
- Kein Ersatz ärztlicher Behandlung
- Nur auf Basis bereitgestellter Informationen
- Unvollständige klinische Daten können Empfehlung verzerren
- Simulierte Diskussion, keine reale Konsultation

---

## 5. Eigene Ergänzungen (nicht von ChatGPT abgedeckt)

### 5.1 Zwischenstopp-Mechanismus mit Board-Nachfragen

**Problem:** Unklar, wie der "Zwischenstopp" im Workflow funktioniert und wann er sinnvoll eingesetzt wird.

**Vorschlag:** Der Zwischenstopp ist ein Checkpoint zwischen Analyse und Synthese, an dem die Board-Mitglieder **aktiv Rückfragen stellen**, bevor die finale Empfehlung generiert wird.

**Ablauf:**
```
1. Fragestellung → Board analysiert
2. Erste Analysephase (jedes Fach gibt Position ab)
3. >>> ZWISCHENSTOPP <<<
   - Board identifiziert Datenlücken
   - Gezielte Nachfragen an den User:
     "Liegt eine aktuelle Bildgebung vor?" (Radiologie)
     "Welche Medikation aktuell?" (Pharmakologie)
     "Familienanamnese bekannt?" (Genetik)
   - User ergänzt oder bestätigt "weiter ohne"
4. Synthese mit vollständigerer Datenbasis
5. Export in raumspezifisches Format
```

**Warum sinnvoll:**
- Reduziert Halluzinationsrisiko (fehlende Daten werden explizit benannt)
- Erhöht Qualität der Empfehlungen
- User fühlt sich eingebunden statt nur "Ergebnis abzuholen"
- Datenlücken-Sektion (von ChatGPT empfohlen) wird hier aktiv befüllt

**Raumspezifische Zwischenstopp-Fragen:**

| Raum | Typische Nachfragen |
|---|---|
| Medizin | Bildgebung vorhanden? Labordaten aktuell? Vorerkrankungen? Allergien? |
| Management | Budget definiert? Stakeholder identifiziert? Timeline fixiert? Compliance-Anforderungen? |
| Schüler | Welches Vorwissen? Welche Klassenstufe? Prüfungsrelevant? Gruppenarbeit oder Einzelarbeit? |

### 5.2 Export-Qualitätsstufen

Jeder Export sollte einen Status haben:
- `draft` — Erstgenerierung, nicht geprüft
- `reviewed_structure` — Strukturprüfung bestanden
- `ready` — Exportbereit

Im Medizin-Raum besonders relevant, da fehlerhaft strukturierte Outputs Vertrauen zerstören.

### 5.3 Traceability

Bei jedem Export muss nachvollziehbar sein:
- Welche Fachrichtungen beteiligt waren
- Wo Konsens und Dissens entstand
- Welche Quellen genutzt wurden
- Welche Datenlücken bestanden

### 5.4 Radiologie als Fachcluster systematisieren

ChatGPT schlägt 4 Modi vor (diagnostisch, interventionell, neuro, MSK), merkt aber an, dass die Systematik uneinheitlich ist. Vorschlag:

| Typ | Modi | Logik |
|---|---|---|
| Methodisch | Diagnostische Radiologie, Interventionelle Radiologie | Funktionsbezogen |
| Subspezialisiert | Neuroradiologie, MSK-Radiologie | Organbezogen |

Für Sprint 9A reichen 4 Modi, aber die Unterscheidung sollte dokumentiert sein.

Zusätzlich: Radiologie sollte nicht nur "mitreden", sondern aktiv **Bildgebungslücken triggern**:
- `imaging_recommended`: Weitere Bildgebung empfohlen
- `imaging_risks`: Kontrastmittel-Risiken
- `interventional_option`: Intervention als Alternative
- `staging_complete`: Staging vollständig/unvollständig

---

## 6. Empfohlene Sprint-9A-Architektur

```
┌──────────────────────────────────────────────────────┐
│                   USER INPUT                          │
│           Fragestellung + Raumwahl                    │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│              ANALYSE-PHASE                            │
│    Jedes Board-Mitglied gibt Position ab              │
│    (inkl. Radiologie-Modi bei Medizin)                │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│          >>> ZWISCHENSTOPP <<<                        │
│    Board identifiziert Datenlücken                    │
│    Gezielte Rückfragen an User                        │
│    User ergänzt oder sagt "weiter"                    │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│              SYNTHESE                                 │
│    Konsens + Dissens + Empfehlungen                   │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│      KANONISCHES ROOM-JSON                           │
│    Strukturiertes Zwischenmodell pro Raum             │
│    (Medizin-Schema / Schüler-Schema / Mgmt-Schema)   │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│      ROOM-AWARE PRESENTER                            │
│    Routing: Raum → Default-Format                     │
│    Medizin → Konsil-Brief                             │
│    Schüler → Dialog-Protokoll                         │
│    Management → Entscheidungsvorlage                  │
└──────────────────┬───────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────┐
│      EXPORT-MENÜ                                     │
│    Dynamische Format-Liste aus Backend                │
│    [PDF Konsil] [Poster] [Mermaid] [PPTX] ...        │
│    Jedes Format = eigener Renderer auf Room-JSON      │
└──────────────────────────────────────────────────────┘
```

---

## 7. Offene Entscheidungen

| # | Entscheidung | Optionen | Empfehlung |
|---|---|---|---|
| 1 | Sprint-Schnitt 9A vs. 9B | Alles in einem Sprint / Aufteilen | **Aufteilen** |
| 2 | Audio-Priorisierung | Im Kern-Sprint / Später | **Später** |
| 3 | Zwischenstopp-Implementierung | Pflicht / Optional / Konfigurierbar | **Konfigurierbar pro Raum** |
| 4 | Evidenzgrade | Frei generiert / Nur bei Beleg / Gar nicht | **Nur bei belastbarer Basis** |
| 5 | Mermaid-Generierung | Frei prompten / Deterministisch aus Steps | **Deterministisch** |
| 6 | Pocket Card | Sprint 9A / 9B / Später | **Später** (Dosierungs-Sensibilität) |
| 7 | Management-Schema | Analog zu Medizin/Schüler definieren | **Ja, in Sprint 9A** |

---

## 8. Nächste Schritte

1. [ ] Entscheidung: Sprint 9A Scope bestätigen
2. [ ] Kanonische Room-Schemas final definieren (Medizin, Management, Schüler)
3. [ ] Zwischenstopp-Logik spezifizieren (Wann, welche Fragen, wie reagiert System)
4. [ ] Radiologie-Modi in Board-Struktur integrieren
5. [ ] Room-aware Presenter Routing implementieren
6. [ ] Default-Outputs pro Raum implementieren (Konsil-Brief, Dialog, Entscheidungsvorlage)
7. [ ] Dynamische Export-Liste im Dashboard
8. [ ] Bugs fixen: Doppelte Referenzen, generische Ausgaben

---

*Dieses Dokument fasst den ChatGPT-Review zusammen, ergänzt eigene Analysen (Zwischenstopp, Management-Schema, Radiologie-Systematik) und dient als Arbeitsgrundlage für die Sprint-9-Planung.*
