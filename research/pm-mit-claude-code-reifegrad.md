# Wie PMs mit Claude Code arbeiten — Strukturierung & Reifegrad

**Stand:** 2026-06-05 · Deep-Research-Report (108 Agenten, 25 Quellen, 23 verifizierte Findings, 2 widerlegt)

---

## Kernaussage

Der Einwand „mein Job ist abstrakt, ich habe nichts zu automatisieren" beruht fast immer auf einem zu engen Bild von Claude Code als Coding-Tool. **Anthropic selbst positioniert Claude Code und Skills explizit für den vollen PM-Workflow** — inklusive Strategie, Stakeholder-Kommunikation und Research-Synthese. Es gibt ein offizielles **Product-Management-Plugin** mit Slash-Commands genau für die abstrakten Tätigkeiten: `/write-spec`, `/roadmap-update`, `/stakeholder-update`, `/synthesize-research`, `/competitive-brief`, `/metrics-review`. Damit ist der Slop-Verdacht intern entwaffnet — die Legitimation steht auf der Herstellerseite.

Der von dir gegebene Rat („erstmal im Chat-Mode unterstützen lassen, bei Wiederholung Skill bauen") ist nicht nur richtig — er ist exakt das, was Anthropic in seinem eigenen Skill-Guide empfiehlt: *„the most effective skill creators iterate on a single challenging task until Claude succeeds, then extract the winning approach into a skill."*

---

## Strukturierungs-Modell für den Kurs (drei Achsen)

Aus der Recherche kristallisieren sich **drei orthogonale Achsen** heraus, die zusammen ein vollständiges Reifegradmodell ergeben:

### Achse 1 — Surface (Wo arbeite ich?)

| Surface | Wofür | PM-Beispiele |
|---|---|---|
| **Claude.ai Chat** | Thought Partner, Strategie-Sparring | Strategie diskutieren, Argumente schärfen, Hypothesen prüfen |
| **Cowork** | Admin, persistente Tools | Inbox, Slides, Slack-Suche, MCP-Integrationen |
| **Claude Code** | Strukturierte/wiederholbare Arbeit, Artefakte, Skills, lokale Dateien | PRDs, Research-Synthese, Feedback-Analyse, eigene Skills |

(Pawel Huryn, Cat Wu/Anthropic, Lenny-Podcast)

### Achse 2 — Skill-Reifegrad (Wie strukturiert ist meine Arbeit?)

Dean Peters' PM-Skills-Repo (49 Skills, drei Tiers) liefert ein direkt nutzbares Stufenmodell:

```
Stufe 0  — Ad-hoc Chat
            "Hilf mir mit X." Kein Artefakt, keine Wiederholung.

Stufe 1  — Component Skills (Templates)
            21 Skills · Single-Shot · PRD-Template, User Story, Persona
            → erzeugen wiederverwendbare Artefakte nach Standard

Stufe 2  — Interactive Skills (Geführte Discovery)
            22 Skills · 3–5 adaptive Fragen · prioritization-advisor,
            discovery-process, difficult-conversations-helper
            → strukturieren ein Gespräch, nicht nur ein Dokument

Stufe 3  — Workflow Skills (Mehrwöchige Prozesse)
            6 Skills · 2–4 Wochen · roadmap-planning, strategy-session
            → orchestrieren Stufe 1 + 2 zu einem End-to-End-Prozess
```

Quelle: https://github.com/deanpeters/Product-Manager-Skills

### Achse 3 — Inhaltstyp (Was tue ich?)

Anthropics offizielle Skill-Typologie:

1. **Document & Asset Creation** — PRDs, Reports, Updates, Decks
2. **Workflow Automation** — wiederkehrende mehrstufige Prozesse
3. **MCP Enhancement** — Linear/Jira/Notion/Slack/PostHog-Anbindung

---

## Konkrete Einstiegspunkte für „Mein Job ist abstrakt"-Teilnehmer

Diese funktionieren **ohne** dass jemals etwas zu „automatisieren" sein muss:

### Sofort (Stufe 0, Chat-Mode)

- **Plan Mode für Codebase-Verständnis** — `Shift+Tab` oder `--permission-mode plan`. Lesend, sicher. „Erklär mir, wie der Checkout-Flow funktioniert" → kein Modifikationsrisiko.
- **CSV-Analyse** — Bug-Listen, Funnel-Daten, Feedback-Exports. Ersetzt stundenlange Pivot-Table-Arbeit.
- **Stakeholder-Updates aus Sprint-Daten** — laut Alan Wright von 45 Min auf 2 Min reduziert (MCP-Linear + PostHog).
- **Feedback-Analyse à la Cat Wu** (Head of Product Claude Code, Anthropic): Streamlit-App über große User-Feedback-Mengen, *„hundreds of hours of prompting … but not a single line of code written by hand."*

### Wiederholungs-Trigger (Brücke zu Stufe 1)

Daumenregel aus der Community: **~3× pro Monat die gleiche Anfrage** → Skill-Kandidat. Nicht früher.

### Zwei sofort einsetzbare Skill-Bibliotheken zum Zeigen im Kurs

| Repo | Umfang | Themen |
|---|---|---|
| **Dean Peters / Product-Manager-Skills** | 49 Skills | RICE/ICE/Kano, Discovery, PRD, Hypothesentests, Roadmap |
| **RefoundAI / lenny-skills** | 86 Skills aus Lennys Podcast | Hiring, User Research, Strategy, Shipping, Leadership, Growth, Sales, Career, AI |

Skills heißen z. B. `building-a-promotion-case`, `brand-storytelling`, `coaching-pms`, `defining-product-vision`, `analyzing-user-feedback`. Das ist exakt die abstrakte Arbeit, die Teilnehmer für „nicht automatisierbar" halten.

---

## Slop-Verdacht: drei Argumentationslinien

Aus den Quellen ableitbar:

1. **Hersteller-Legitimation:** Anthropic positioniert das Tool offiziell für den PM-Workflow (Plugin-Seite, Skills-Guide, Engineering-Blog). „Power users, Teams" sind explizit genannte Zielgruppen.
2. **Skill-as-Onboarding-Guide-Framing:** Anthropic rahmt Skill-Building als *„putting together an onboarding guide for a new hire."* Ein Skill ist **kodifiziertes prozedurales Wissen**, nicht „AI-Output". Diese Umdeutung wirkt direkt gegen den Slop-Vorwurf.
3. **Drei-Surface-Trennung:** Chat = Denken, Code = strukturierte Arbeit. Der Output ist eigene, geprüfte Arbeit — Claude ist Werkzeug, nicht Autor.

**Lücke in den Quellen:** Keine systematische Behandlung von Compliance/Datenschutz für PMs in DACH-Konzernen. Das ist eine offene Frage für den Kurs.

---

## Stimmen & Quellen (für Material und Verweise)

**Anthropic (primary):**
- Plugin-Seite Product Management — https://claude.com/plugins/product-management
- Skills Engineering Blog — https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills
- Complete Guide to Building Skills (PDF) — https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf
- Skills Overview Docs — https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- Skills Repo — https://github.com/anthropics/skills
- Cat Wu / PM on the AI Exponential — https://claude.com/blog/product-management-on-the-ai-exponential

**Community-Skill-Bibliotheken (primary):**
- Dean Peters PM Skills — https://github.com/deanpeters/Product-Manager-Skills
- RefoundAI Lenny Skills — https://github.com/RefoundAI/lenny-skills

**Praxis-Artikel (blogs):**
- Builder.io — Claude Code for PMs — https://www.builder.io/blog/claude-code-for-product-managers
- Sachin Rekhi — Claude Code for PMs — https://www.sachinrekhi.com/p/claude-code-for-product-managers
- Lenny's Newsletter — Claude Code for PMs — https://www.lennysnewsletter.com/p/claude-code-for-product-managers
- Lenny's Newsletter — How I AI mit Cat Wu — https://www.lennysnewsletter.com/p/this-week-on-how-i-ai-claude-code
- Every.to — Claude Code for PMs — https://every.to/source-code/claude-code-for-product-managers
- Haverin — Claude Cowork for PMs — https://haverin.substack.com/p/claude-cowork-for-product-managers
- TheHelloPM — Ultimate Guide to AI-Native Product — https://thehellopm.substack.com/p/the-ultimate-guide-to-ai-native-product
- TrueFoundry — Claude Code Enterprise Governance — https://www.truefoundry.com/blog/claude-code-governance-building-an-enterprise-usage-policy-from-scratch

---

## Widerlegt (NICHT als Argumente nutzen)

Die Verifikation hat zwei populäre Behauptungen gekippt:

1. **„PMs verlagern sich von documentation-first zu prototype-first und ersetzen Standups durch Demos."** Anekdotisch, nicht breit belegt. (1-2 Refute)
2. **„PMs konvertieren PRDs in 20 Min in Prototypen (Dennis Yang/Chime)."** Einzelfall ohne robuste Quelle. (1-2 Refute)

---

## Vorschlag für den Kurs (Strukturierung des Themas)

**Wenn ein Teilnehmer sagt „mein Job ist abstrakt":**

1. **Reframe** — Claude Code ist nicht primär ein Coding-Tool. Hersteller-Beleg: Product-Management-Plugin zeigen.
2. **Drei-Surface-Modell** vorstellen — Chat für Denken, Cowork für Admin, Code für strukturierte Arbeit.
3. **Konkreter Einstieg in Stufe 0** — „Bring eine reale Aufgabe von heute mit, lass dich im Chat-Mode begleiten, sieh wie weit es geht." Genau dein bisheriger Rat.
4. **Reifegrad-Bewusstsein** — Drei-Tier-Modell als optionalen Pfad zeigen, nicht als Pflicht. „Du wirst irgendwann merken, dass du dich wiederholst. Dann — und nicht früher — wird Stufe 1 interessant."
5. **Skill-Bibliotheken als Inspiration** — Dean Peters und RefoundAI im Kurs öffnen. Teilnehmer scrollen durch die Themen. „Was wäre für dich heute schon ein Stufe-1-Kandidat?"
6. **Slop-Verdacht adressieren** — Skill als Onboarding-Guide-Analogie. Output ist eigene, geprüfte Arbeit.

**Kernbotschaft:** „Klein ist nicht schlimm. Stufe 0 dauerhaft ist ein vollständig legitimer Endzustand. Wer nie Stufe 1 erreicht, hat trotzdem gewonnen."

---

## Offene Fragen für Folgesessions

- Compliance/Datenschutz-Patterns für DACH-Konzern-PMs
- Belastbare Outcome-Daten (3/6/12 Monate)
- Reifegrad-Unterschiede strategischer vs. delivery-orientierter PMs
