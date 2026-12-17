# Add On: Ein kleines Produkt-System

Add On zu Woche 3 von AI Augmented PM — für alle, die tiefer gehen wollen.

Drei Skills machen aus rohem Kundenfeedback eine begründete Produktentscheidung, ein Agent orchestriert sie. Du siehst hier an einem Stück, was die Lektionen dieser Woche in Stufen zerlegen: einen echten Agenten, der mehrere Skills verkettet — mit allem, was dabei zu entscheiden ist und schiefgehen kann. In Woche 5 begegnen dir diese Bausteine im großen System wieder.

Dieser Stand liegt im Branch `v1-drei-schichten` des Repositorys `AIAugmentedPM-Woche3`. Es ist eine frühere, größere Fassung von Woche 3. Den Hauptteil der Woche (MCP-Kurs, Agent und Regie mit Mika) findest du im Branch `main`.

## Der Fall

NeoEmployee, dieselbe erfundene Beratung wie in Woche 2: baut maßgeschneiderte KI-Agenten, arbeitet auf Zeit- und Materialbasis, bootstrapped. In `input/raw_feedback/` liegen knapp 500 Zeilen rohes Kundenfeedback aus vier Quellen — Kundeninterviews, E-Mails, interne Dokumente, Slack. Nichts davon ist sortiert, einiges widerspricht sich. Die Frage am Ende: Was bauen wir als Nächstes, und warum das und nicht das andere?

## Voraussetzungen

- Die Claude-Desktop-App mit dem Bereich Code. Ein Terminal brauchst du nicht.
- Anmeldung mit deinem Claude-Konto.
- Hilfreich: Woche 2 („Die Kette 2: Vom Prompt zum Skill") und die optionalen Lektionen zu Agent und Regie aus Woche 3. Zwingend ist nichts davon.

## Installation

1. Auf GitHub sicherstellen, dass oben links der Branch **`v1-drei-schichten`** ausgewählt ist (nicht `main`).
2. Grüner **Code**-Button → **Download ZIP**, entpacken.
3. Der Ordner heißt `AIAugmentedPM-Woche3-1-drei-schichten`. Öffne den, in dem direkt die Datei `CLAUDE.md` liegt.
4. In der Claude-Desktop-App im Bereich Code eine neue Session starten und diesen Ordner wählen.

## Kurs starten

```
starte den Kurs
```

Oder `/kurs`. Sieben Schritte: Architektur verstehen, Dateien erkunden, den Agenten laufen lassen, den Output beurteilen, den Decision Brief um eine eigene Sektion erweitern, einen eigenen Skill bauen (Slack-Importer oder Advocatus Diaboli), Reflexion. Mit „weiter" geht es zum nächsten Schritt, mit „Schritt X" springst du direkt.

Außerdem liegt hier der MCP-Kurs aus der Konnektoren-Lektion: „starte den MCP-Kurs".

## Was drin ist

| Pfad | Was es ist |
|---|---|
| `CLAUDE.md` | Prinzipien und Qualitätsstandards, immer aktiv |
| `.claude/skills/feedback-synthesizer/` | Skill: rohes Feedback → drei bis sechs Cluster, jeder mit Belegen und Quelle |
| `.claude/skills/opportunity-scorer/` | Skill: Cluster → Scorecard (Fit mit Vision, Wiederholbarkeit, Baubarkeit, je 1–5, jede Zahl begründet) |
| `.claude/skills/decision-brief/` | Skill: Scorecard → Einseiter mit Empfehlung BUILD, SKIP oder MEHR DATEN |
| `.claude/agents/pattern-decision.md` | **Der Agent für den Kurs:** führt die drei Skills nacheinander aus und schreibt ein Debug-Log |
| `.claude/agents/pattern-minimal.md` | Derselbe Agent in sechs Zeilen — kam im Test ohne Umweg zum selben Ergebnis |
| `.claude/agents/pattern-agent.md` | Die erste Fassung, mit zwei technischen Fehlern, die `fixes.md` erklärt. Liegt zum Vergleich bei, der Kurs startet `pattern-decision`. |
| `fixes.md` | Sechs Fixes aus dem Bauen: was schiefging und warum die Reparatur funktioniert |
| `output/comparison_20260602_1909.md` | Vergleichsbericht: ausführlich instruierter Agent gegen den sechszeiligen |
| `.claude/skills/kurs/` | Der Kurs (`/kurs`) |
| `.claude/skills/kurs-mcp/` | Der MCP-Kurs (`/kurs-mcp`) |
| `context/` | Wer NeoEmployee ist und welche Strategie dahintersteht |
| `input/raw_feedback/` | Das Kundenfeedback, vier Dateien |
| `output/` | Hier landen die Ergebnisse jedes Laufs, mit Zeitstempel im Dateinamen |
| `material/` | Lesestoff: „Wenn dein Job zu abstrakt ist, um ihn zu automatisieren" (Markdown und HTML) und eine Workshop-Skizze dazu |
| `research/` | Deep-Research-Report: Wie PMs mit Claude Code arbeiten — Strukturierung und Reifegrad |

## Modell

Nimm Sonnet oder Opus. Der Agent führt drei Skills nacheinander aus und liest dabei das ganze Feedback und den Kontext — mit einem schwächeren Modell werden Cluster unscharf und Scores undifferenziert.

## Token-Hinweis

Ein Lauf liest alle vier Feedback-Dateien und den Kontext und kostet spürbar Kontingent. Die Datenmenge ist für den Kurs bewusst begrenzt. Wer sparen will, liest zuerst den Vergleichsbericht in `output/` und lässt den Agenten einmal laufen statt mehrmals.

## Probleme?

- **Falscher Ordner geöffnet:** Direkt in deinem geöffneten Ordner muss die Datei `CLAUDE.md` liegen — nicht eine Ebene darüber.
- **Falscher Branch geladen:** Wenn du einen Ordner mit Mika und `/ausbauvarianten` siehst, hast du `main` geladen. Zurück auf GitHub, Branch `v1-drei-schichten` wählen, neu laden.
- **Der Agent bleibt nach dem ersten Skill stehen:** Sag „Mach weiter mit den beiden anderen Skills." Oder starte `pattern-minimal`.
- Bei allem anderen: Nachricht an Markus.
