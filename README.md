# Woche 3: Das Handwerk rund um Claude Code

Diese Woche geht es um das Handwerk rund um Claude Code: wie Claude an deine Mails, Kalender, Tickets und Dokumente kommt (Konnektoren, MCP), wie du eine Session von unterwegs steuerst, welche eingebauten Befehle den Alltag ausmachen, was regelmäßig von allein laufen kann und wie alles nach deiner Firma aussieht. Die Lektionen dazu stehen auf der Lernplattform. In diesem Ordner liegen die Kurse zum Mitmachen — ein Ordner für die ganze Woche.

Wer tief will, kann tief gehen: Am Ende der Woche gibt es zwei optionale Teile. Beide sind auf der Lernplattform im Titel mit „Optional" markiert.

## Voraussetzungen

- Claude Code — egal ob im Terminal, in Cursor oder in der Claude-Desktop-App mit Code-Reiter. Alle drei sind dasselbe Werkzeug, nur mit anderer Oberfläche.
- Anmeldung mit deinem Claude-Konto.
- Woche 1 und Woche 2 sind hilfreich, aber nicht zwingend.

## Installation

1. ZIP herunterladen: grüner **Code**-Button auf dieser Seite → **Download ZIP**.
2. Entpacken:
   - **Windows:** Rechtsklick auf die Datei → **"Alle extrahieren"**.
   - **Mac:** Doppelklick genügt.
3. Den entpackten Ordner öffnen — den, in dem direkt die Datei `CLAUDE.md` liegt, nicht eine Ebene darüber.
4. Claude Code in diesem Ordner starten — im Terminal mit dem Befehl `claude`, in Cursor über das eingebaute Terminal genauso, oder in der Claude-Desktop-App über den Code-Reiter.

## Was in diesem Ordner liegt — in der Reihenfolge der Woche

### 1. MCP-Kurs: externe Dienste einbinden

Gehört zur Lektion „Claude verbinden, Context sammeln: Konnektoren, MCPs, Python-Skripte".

```
starte den MCP-Kurs
```

Was MCP ist, wann MCP und wann direkter API-Zugriff, Konnektoren in der Desktop-App, ein eigener Skill, der auf Slack, Gmail oder deinen Kalender zugreift, und wie man einen MCP-Server direkt konfiguriert. In Firmenumgebungen ist oft nicht alles freigegeben — dann lies die Schritte trotzdem durch, das Muster bleibt dasselbe.

Die übrigen Themen der Woche (Fernbedienung, Kommandos und Modi, Routinen, Claude Design) brauchen keinen Kurs — dafür gibt es Lektion und Video.

### 2. Optional: Agent und Regie — Mikas Leiter ab Schritt 5

In Woche 2 bist du mit Mika die ersten Stufen gegangen: **Prompt** (einmal im Chat fragen), **Skript** (die Bitte als Datei speichern), **Skill** (`/ausbauvarianten` und `/stories` von Hand verketten) und dein **eigener Skill**. Hier geht es mit den letzten beiden Stufen weiter:

- **Schritt 5 — Agent:** Der `varianten-agent` verkettet `/ausbauvarianten` und `/stories` selbst und wählt dabei selbst eine Variante. Du bekommst nur die fertigen Stories — welche Variante gewählt wurde, siehst du nicht.
- **Schritt 6 — Regie:** Dieselben zwei Skills, aber du siehst die Varianten, wählst selbst und schreibst diesen Ablauf am Ende als eigenen Skill auf.
- **Schritt 7 — Wo stehst du?** Drei Fragen zu deiner echten Arbeit.

```
Starte den Kurs ab Schritt 5
```

Wer die ganze Leiter noch einmal von vorn gehen will: „starte den Kurs".

**Zugabe:** Dieselben fünf Stufen aus einer anderen Rolle — Lena aus dem Marketing macht aus einem Briefing Kernbotschaften und daraus Kanaltexte.

```
starte den Marketing-Kurs
```

### 3. Optional: Exkurs — ein kleines Produkt-System

Liegt nicht in diesem Ordner, sondern in einem älteren Stand dieses Repositories: [Branch `v1-drei-schichten`](https://github.com/andrezakm/AIAugmentedPM-Woche3/tree/v1-drei-schichten). Drei Skills machen aus rohem Kundenfeedback eine Produktentscheidung (Feedback-Cluster → Opportunity-Scorecard → Decision Brief), ein Agent orchestriert sie. Eigener Download (der Ordner heißt dann `AIAugmentedPM-Woche3-1-drei-schichten`), eigener Kurs mit „starte den Kurs". In Woche 5 begegnen dir diese Bausteine im großen System wieder.

## Während eines Kurses

- **weiter** sagen, um zum nächsten Schritt zu gehen
- **überspringen** sagen, um einen Schritt zu überspringen
- **stop** sagen, um den Kurs zu unterbrechen

Wieder einsteigen, an einer bestimmten Stelle:
```
Starte den Kurs ab Schritt 4
```

## Dateistruktur

| Pfad | Rolle |
|---|---|
| `CLAUDE.md` | Projekt-Prinzipien, immer aktiv |
| `README.md` | Diese Datei |
| `.claude/skills/kurs/` | Mikas Leiter (`/kurs`) — optional, Einstieg ab Schritt 5 |
| `.claude/skills/kurs-marketing/` | Lenas Leiter (`/kurs-marketing`) — Zugabe |
| `.claude/skills/ausbauvarianten/` | Skill: aus einer Anforderung drei Umsetzungswege ableiten |
| `.claude/skills/stories/` | Skill: aus einer Umsetzungsvariante User Stories ableiten |
| `.claude/skills/botschaften/` | Skill: aus einem Briefing Kernbotschaften ableiten |
| `.claude/skills/kanaltexte/` | Skill: aus einer Kernbotschaft Kanaltexte schreiben |
| `.claude/agents/varianten-agent.md` | Agent: Anforderung → fertige Stories, wählt die Variante selbst |
| `.claude/agents/kampagnen-agent.md` | Agent: Briefing → drei fertige Kanaltexte, wählt die Kernbotschaft selbst |
| `.claude/skills/kurs-mcp/` | MCP-Kurs — externe Dienste einbinden, gehört zur Konnektoren-Lektion (sag "starte den MCP-Kurs") |
| `context/` | Wer NeoEmployee ist und welche Strategie dahintersteht |
| `input/` | Beispiel-Inputs (`anforderung_status_update.md`, `briefing_marketing.md`) und `raw_feedback/` |
| `scripts/` | Hier landen deine eigenen Skripte |
| `output/` | Platz für eigene Ergebnisse — die Kurs-Skills antworten im Chat und legen hier nichts ab |

## Modell

Nimm ein starkes Modell — Sonnet oder Opus. Beide Agenten führen jeweils zwei Skills nacheinander aus; mit einem schwächeren Modell wird diese Kette leicht unscharf.

## Probleme?

- **Falscher Ordner geöffnet:** Achte darauf, dass direkt in deinem geöffneten Ordner die Datei `CLAUDE.md` liegt — nicht eine Ebene darüber oder darunter.
- **Skill wird nicht gefunden:** Der Ordnername unter `.claude/skills/` ist gleichzeitig der Befehl. `/kurs` startet nur, wenn der Ordner `.claude/skills/kurs/` heißt.
- **Der Agent zeigt nur das Endergebnis, keine Zwischenschritte:** Das ist Absicht, siehe Schritt 5 im Kurs.
- Bei allem anderen: Nachricht an Markus.
