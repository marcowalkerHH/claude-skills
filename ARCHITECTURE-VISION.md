# ARCHITECTURE-VISION.md — Eylo Plattform-Zielarchitektur

**Version:** v1 DRAFT — nicht zu Ende gedacht, zum Weiterdenken!
**Stand:** 2026-03-27
**Status:** Konzeptphase — kein Code, keine Umsetzung

### Governance-Regel

Dieses Dokument ist eine VISION, keine Spezifikation.
Bevor eine Entscheidung aus diesem Dokument in Code oder Konfiguration
umgesetzt wird, MUSS sie vorher konzeptionell hinterfragt werden:

1. **Ist das noch zukunftsfähig?** Technologien, Preise und Best Practices
   ändern sich schnell. Zum Zeitpunkt der Umsetzung prüfen, ob die
   Annahmen von heute noch stimmen.
1. **Brauchen wir das jetzt?** Nur bauen was aktuell Wert liefert.
   Kein Code auf Vorrat für hypothetische Skalierung.
1. **Gibt es inzwischen Besseres?** Vor jeder Technologie-Entscheidung
   (Orchestrator, DB, Queue, UI) den aktuellen Stand recherchieren.
1. **Review mit Marco.** Architektur-Entscheidungen werden in Claude.ai
   besprochen, nicht autonom von Claude Code umgesetzt.

-----

## Offene Fragen (vor v2 klären)

- [ ] Wo genau verläuft die Grenze zwischen Eylo (Control) und Plattform (Execution)?
- [ ] Kann Eylo/OpenClaw technisch als REST-Client agieren, der Workflows auf der Plattform triggert?
- [ ] Orchestrator-Wahl: n8n vs. Temporal vs. Custom Node.js — was passt zu unseren Skills?
- [ ] Web-UI: Eigenbau oder Open-Source-Frontend (z.B. Open WebUI, LibreChat)?
- [ ] Auth-Konzept: Wie bekommen neue User Zugang? Einladung, Self-Service, SSO?
- [ ] Datenisolation: Reicht User-Namespace in einer DB, oder braucht jeder User eine eigene Instanz?
- [ ] Kostenmodell: Fixkosten pro User oder nutzungsbasiert?
- [ ] Wie viele parallele Agenten soll die Plattform maximal gleichzeitig fahren können?
- [ ] Regulatorik: Ab welcher Nutzung greifen DSGVO-Auflagen für die Plattform als Dienst?
- [ ] Monitoring: Wer überwacht die Plattform — Eylo selbst oder ein separates System?

-----

## 1. Leitidee

Eylo ist nicht die Plattform — Eylo ist der Chef der Plattform.

OpenClaw/Eylo bleibt Marcos persönlicher Agent. Darunter entsteht eine
skalierbare Execution-Plattform, die Eylo steuert, parametriert und überwacht.

Andere User greifen direkt auf die Plattform zu (Web-UI).
Marco greift weiterhin über Eylo zu (WhatsApp).
Eylo entscheidet, was er selbst beantwortet und was er delegiert.

-----

## 2. Drei-Schichten-Architektur

```
┌─────────────────────────────────────────────────┐
│            SCHICHT 1: CONTROL PLANE              │
│            Eylo (OpenClaw, Mac Mini)             │
│                                                   │
│  • Marcos persönlicher Agent                      │
│  • Steuert + überwacht Plattform                  │
│  • Budget-Kontrolle, Eskalation, Governance       │
│  • Kennt Marco (Memory, Präferenzen, Kontext)     │
│  • Apple-native Services (Whisper, Things, etc.)  │
│                                                   │
│  TODO v2: Genau definieren welche Entscheidungen  │
│  Eylo autonom trifft vs. an Plattform delegiert   │
└──────────────────┬──────────────────────────────┘
                   │ REST (Tailscale)
                   ▼
┌─────────────────────────────────────────────────┐
│            SCHICHT 2: EXECUTION PLANE            │
│            Plattform (Trooper / Cloud)            │
│                                                   │
│  ┌─────────────┐  ┌─────────────┐                │
│  │ Orchestrator │  │ Model Pool  │                │
│  │ (????)      │  │ Ollama+API  │                │
│  │             │  │ Hot-Swap    │                │
│  └─────────────┘  └─────────────┘                │
│  ┌─────────────┐  ┌─────────────┐                │
│  │ Memory-DB   │  │ Skill-      │                │
│  │ ChromaDB +  │  │ Services    │                │
│  │ PostgreSQL  │  │ (REST)      │                │
│  └─────────────┘  └─────────────┘                │
│  ┌─────────────┐  ┌─────────────┐                │
│  │ Queue       │  │ Cost-Track  │                │
│  │ Redis/NATS  │  │ + Logging   │                │
│  └─────────────┘  └─────────────┘                │
│                                                   │
│  TODO v2: Service-Schnitt definieren.             │
│  Was ist ein eigener Container vs. ein Modul?     │
│  Wie kommunizieren die Services untereinander?    │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│            SCHICHT 3: ACCESS LAYER               │
│                                                   │
│  WhatsApp → Eylo → Plattform  (Marco)            │
│  Web-UI → Plattform direkt    (andere User)      │
│  API → Plattform              (Systeme)          │
│                                                   │
│  TODO v2: Web-UI-Konzept. Build vs. Buy?         │
│  Wie sieht die User-Experience aus?              │
│  Mobile-first? Desktop? Beides?                  │
└─────────────────────────────────────────────────┘
```

-----

## 3. Rollenmodell (Entwurf)

### Eylo = Supervisor / Meta-Agent

- Empfängt Marcos Nachrichten (WhatsApp)
- Entscheidet: selbst beantworten oder an Plattform delegieren
- Parametriert Plattform-Aufträge (welches Modell, welches Budget, welche Agenten)
- Überwacht laufende Aufträge
- Eskaliert bei Problemen an Marco
- Kontrolliert Gesamtkosten

### Plattform = Execution Engine

- Führt Aufträge aus (Recherche, Analyse, Board-Sessions)
- Verwaltet User, Rollen, Memory-Spaces
- Routet zu Modellen (lokal + API)
- Tracked Kosten pro User pro Request
- Bietet Web-UI für Nicht-Marco-User

### TODO v2: Wer macht was genau?

| Aufgabe                     | Eylo? | Plattform? | Unklar?                         |
|-----------------------------|-------|------------|---------------------------------|
| Marcos WhatsApp beantworten | ja    |            |                                 |
| Board-Session orchestrieren |       | ja         |                                 |
| Modell-Auswahl pro Task     | ?     | ?          | wer entscheidet?                |
| Neuen User anlegen          |       | ja         |                                 |
| Budget-Limit setzen         | ja    |            |                                 |
| Skill installieren/updaten  | ?     | ?          | Governance-Frage                |
| Monitoring + Alerting       | ?     | ?          | braucht eigene Schicht?         |
| Morgenbriefing              | ja    |            | Oder delegiert?                 |
| Web-Recherche               | ?     | ?          | heute Eylo, morgen Plattform?   |

-----

## 4. Design-Prinzipien (ab sofort gültig)

Diese 4 Prinzipien gelten schon heute für jeden neuen Skill:

### P1: REST, nicht lokal

Jede Verbindung zwischen Komponenten über HTTP-Endpoints.
Keine Dateipfade, keine Shell-Pipes zwischen Systemen.

### P2: Skill-Registry als Config

`skill-registry.json` definiert Endpoints, Modelle, Kosten.
Kein Hardcoding von Hosts oder Modellnamen im Code.

### P3: Kosten loggen

Jeder API-Call → Log mit user_id, skill, model, tokens, cost, timestamp.

### P4: Tailscale für alles

Services per Hostname erreichbar, nicht per IP oder localhost.
Verschlüsselt, kein Port-Forwarding nötig.

### Noch NICHT umsetzen (erst ab Phase 2):

- P5: User-ID in jedem Request → erst bei Multi-User
- P6: Queue zwischen Eingang und Verarbeitung → erst bei Concurrency-Bedarf
- P7: Auth + Rollen → erst bei Web-UI

-----

## 5. Migrationspfad (grob)

| Phase     | Fokus                            | Eylo's Rolle              | Plattform                         |
|-----------|----------------------------------|---------------------------|-----------------------------------|
| 1 (jetzt) | Power Agent, Skills REST-basiert | Macht alles selbst        | Trooper = reiner Inference-Server |
| 1b        | Experten-Board                   | Delegiert Board-Sessions  | Erster Plattform-Service          |
| 2a        | Orchestrator auf Trooper         | Delegiert + überwacht     | Eigenständige Execution           |
| 2b        | Multi-User, Web-UI               | Supervisor + Marcos Kanal | Vollständige Plattform            |
| 3         | Dynamische Skalierung            | Meta-Agent / CEO          | Auto-Scaling, Self-Healing        |

**TODO v2:** Jede Phase braucht klare Entry/Exit-Kriterien.
Wann ist Phase 1 "fertig genug" für 1b? Was muss stehen?

-----

## 6. Technologie-Entscheidungen (alle offen)

| Komponente        | Kandidaten                          | Entschieden?           |
|-------------------|-------------------------------------|------------------------|
| Orchestrator      | n8n, Temporal, LangGraph, Custom    | nein                   |
| Model Serving     | Ollama, vLLM, TGI                   | nein (Ollama als Start)|
| Memory DB         | ChromaDB, pgvector, Qdrant          | nein (ChromaDB als Start)|
| Queue             | Redis, NATS, RabbitMQ               | nein                   |
| Web-UI            | Open WebUI, LibreChat, Custom React | nein                   |
| Auth              | Keycloak, Auth.js, Custom           | nein                   |
| Monitoring        | Langfuse, Grafana, Custom           | nein (Langfuse vorhanden)|
| Container-Runtime | OrbStack (Mac), Docker (Trooper)    | teilweise              |
| CI/CD             | GitHub Actions, keins               | nein                   |

-----

## 7. Kosten-Szenario (Schätzung, nicht belastbar)

| Phase       | Infrastruktur             | Geschätzte Kosten |
|-------------|---------------------------|-------------------|
| 1 (heute)   | Mac Mini + Anthropic API  | ~15-20 EUR/Mo     |
| 1 + Trooper | + A100 40GB               | ~335-340 EUR/Mo   |
| 2a          | + VPS für Orchestrator    | ~345-360 EUR/Mo   |
| 2b          | + mehr Trooper-Kapazität? | ~500-800 EUR/Mo?  |
| 3           | Auto-Scaling              | ???               |

**TODO v2:** Break-Even-Rechnung — ab wie vielen Usern / Sessions
lohnt sich welche Ausbaustufe?

-----

## 8. Risiken & Spannungsfelder

### Komplexität vs. Nutzen

Drei Schichten = mehr Fehlerquellen. Jede Schnittstelle kann brechen.
Lohnt sich das bei 1-3 Usern?

### OpenClaw als Control Plane

Kann OpenClaw technisch die Supervisor-Rolle übernehmen?
Oder braucht es dafür Anpassungen / Workarounds?
→ Muss getestet werden, bevor Phase 2 geplant wird.

### Vendor Lock-in

Anthropic API für Sonnet/Opus, Trooper für GPU, Tailscale für Netz.
Wie abhängig wollen wir von einzelnen Anbietern sein?

### Sicherheit bei Multi-User

Heute: Eylo hat system-level Shell-Access.
Bei Multi-User: Wie verhindern wir, dass User B auf User As Daten zugreift?
→ Eigenes Sicherheitskonzept nötig.

### Overengineering-Falle

Die Architektur ist für 10+ User designed.
Wenn es bei Marco + 2 bleibt, ist 80% davon unnötig.
→ Strikt inkrementell bauen, nie auf Vorrat.

-----

## 9. Nächste Schritte (für v2 dieses Dokuments)

1. [ ] Offene Fragen (Sektion 0) durchgehen und beantworten
1. [ ] Rollenmodell (Sektion 3) schärfen — wer macht was genau
1. [ ] Technologie-Shortlist pro Komponente erstellen
1. [ ] Kosten realistisch durchrechnen
1. [ ] Security-Konzept für Multi-User skizzieren
1. [ ] Entry/Exit-Kriterien pro Phase definieren
1. [ ] Dieses Dokument mit dem Ausbauplan (eylo-ausbauplan.docx) abgleichen

-----

*Dieses Dokument ist ein lebendes Konzept. Es wird besser durch Nutzung,
nicht durch Planung. Jede Entscheidung, die wir bei der täglichen Arbeit
treffen, fließt hier ein.*
