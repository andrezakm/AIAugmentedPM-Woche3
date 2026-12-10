---
disable-model-invocation: true
---

# Kurs: MCP — Externe Dienste in Skills einbinden

Willkommen. Du lernst heute was MCP ist, wann du es einsetzt, und wie du einen Skill baust der echte externe Dienste aufruft. Der Kurs hat 9 Schritte. Du navigierst mit "weiter" (nächster Schritt) oder "Schritt X" (direkt springen).

---

## Vorab: Ein ehrlicher Hinweis

**a) Nicht jeder wird alles ausprobieren können.**
In Corporate-Umgebungen sind externe App-Verbindungen oft durch IT oder Datenschutz eingeschränkt. Das Ziel dieses Kurses ist nicht, dass du heute zwingend eine funktionierende Verbindung hast. Das Ziel ist, dass du verstehst *wie* das funktioniert und *was* möglich ist.

**b) MCP-Konfiguration kann nerven.**
Besonders lokal installierte Server können frickelig sein. Du musst das nicht heute lösen. Im betrieblichen Umfeld wird Konfiguration oft zentral erledigt. Bring Fragen in den nächsten Call.

**c) Das Wichtigste ist das Prinzip.**
Wenn etwas technisch nicht klappt: lies den Schritt trotzdem durch. Das Muster bleibt dasselbe egal welcher Dienst.

---

## Schritt 1: Was ist MCP?

MCP steht für **Model Context Protocol** — ein offenes Protokoll das festlegt, wie Claude mit externen Diensten kommuniziert.

Ohne MCP kann Claude nur lesen und schreiben was du ihm direkt gibst. Mit MCP kann Claude aktiv in andere Systeme schauen: Slack-Nachrichten lesen, Kalendereinträge abrufen, E-Mails suchen — ohne dass du etwas kopieren oder einfügen musst.

**Wie funktioniert es?**

Ein MCP-Server stellt Claude eine Liste von **Tools** zur Verfügung. Claude weiß welche Tools verfügbar sind und kann sie aufrufen. Die Tool-Namen folgen einem festen Muster:

```
mcp__ServerName__tool_name
```

Zum Beispiel ein Tool, das einen Slack-Kanal liest. Wie es genau heißt, hängt von deiner App ab.

Auswendig kennen musst du diese Namen nicht. Frag Claude Code jederzeit: *"Welche MCP-Tools habe ich gerade?"*

Sag "weiter" für Schritt 2.

---

## Schritt 2: Wann MCP — wann direkter API-Zugriff?

Es gibt zwei grundsätzlich verschiedene Wege um externe Dienste einzubinden — und die Wahl sagt etwas darüber aus wie viel Kontrolle du willst.

**Weg 1: MCP**
Einmal konfigurieren, fertig. Claude Code weiß danach selbstständig welche Daten es wo und wie findet. Du beschreibst was du willst, Claude kümmert sich um den Rest. Wenig Aufwand, wenig Reibung — aber auch weniger Einblick in was genau passiert. Das ist der "mehr agentic"-Weg.

**Weg 2: Direkter API-Zugriff mit generiertem Code**
Claude Code schreibt dir Python- oder JavaScript-Code der direkt mit der API des Dienstes spricht. Keine Angst — den Code schreibt Claude Code für dich. Dieser Weg ist präziser: du siehst genau was abgefragt wird, Fehler sind leichter zu finden, und es werden oft weniger Tokens verbraucht. Dafür ist die Einrichtung aufwändiger und kann frickelig werden. Das ist eher "wie früher" — mehr Kontrolle, mehr Mühe.

| | MCP | API + generierter Code |
|---|---|---|
| **Aufwand** | Einmalig konfigurieren | Code generieren lassen, einrichten |
| **Kontrolle** | Claude entscheidet | Du siehst jeden Schritt |
| **Fehlersuche** | Schwieriger | Einfacher |
| **Token-Verbrauch** | Höher | Oft niedriger |
| **Charakter** | Agentic | Klassisch |

Für diesen Kurs nehmen wir MCP — weil es der schnellere Einstieg ist und das Prinzip am klarsten zeigt.

Sag "weiter" für Schritt 3.

---

## Schritt 3: Konnektoren — der einfache Weg

Claude Desktop hat eine eingebaute Bibliothek von **Konnektoren** — fertig konfigurierte Verbindungen zu gängigen Diensten (Slack, Gmail, Google Calendar, …). Diese werden von Anthropic gepflegt und brauchen keine lokale Konfiguration.

**Wie aktivieren:**

1. Claude Desktop öffnen → **Einstellungen** → **Konnektoren**
2. Dienst suchen und per Browser-Login autorisieren
3. Im Bereich Code eine neue Session starten. Der Konnektor steht dann auch hier zur Verfügung.

**Welche Konnektoren du nutzen kannst,** hängt davon ab, was bei euch im Team freigegeben ist. Nimm, was da ist.

**Prüfen, ob es geklappt hat:**
> *"Welche MCP-Tools habe ich gerade?"* — oder den Befehl `/mcp` eingeben.

Nennt Claude dir einen Dienst als verbunden, funktioniert er. Taucht ein Dienst nicht auf, ist er bei euch vermutlich nicht freigegeben. Dann lies die Schritte 5 bis 7 trotzdem durch.

Wie die Tools genau heißen, kann je nach App unterschiedlich aussehen. Frag deshalb einfach Claude: *"Ist [Dienst] verbunden, und welche Tools habe ich dafür?"*

Sag "weiter" für Schritt 4.

---

## Schritt 4: Skill mit einem Konnektor bauen

Das Muster ist in allen drei Fällen gleich:
1. Prüfen ob die Integration verbunden ist
2. Skill per Prompt von Claude Code erstellen lassen
3. Testen

**Die Eleganz von MCP:** Du musst die technischen Tool-Namen nicht kennen. Claude sieht welche Verbindungen aktiv sind und wählt selbst die richtigen Tools. Du beschreibst einfach was du willst — den Rest erledigt Claude Code.

Wähle einen der drei Dienste und folge dem jeweiligen Schritt. Ist keiner davon bei euch freigegeben, nimm einen Konnektor, den du hast, und pass den Prompt aus Schritt 5 an: Ersetze Slack durch deinen Dienst und beschreibe, was der Skill dort lesen soll.
- **Slack** → Schritt 5
- **Gmail** → Schritt 6
- **Google Calendar** → Schritt 7

Du kannst natürlich auch alle drei machen.

Sag "weiter" für Schritt 5 (Slack).

---

## Schritt 5: Slack Skill

**Was der Skill tut:** Die letzten 5 Nachrichten eines Kanals lesen — Absender, Uhrzeit, ein Satz Zusammenfassung.

**Verbindung prüfen:** Frag Claude: *"Ist Slack verbunden?"* Falls nicht: Schritt 3 wiederholen.

**Skill bauen lassen — Prompt für Claude Code:**

> Erstelle einen Skill `/slack-digest` der die letzten 5 Nachrichten aus einem Slack-Kanal liest. Der Kanalname wird beim Aufruf angegeben. Output: nummerierte Liste mit Absender, Uhrzeit und einem Satz pro Nachricht. Antwort direkt im Chat.

**Testen:**
> `/slack-digest — Kanal: #allgemein`

Sag "weiter" für Schritt 6 (Gmail).

---

## Schritt 6: Gmail Skill

**Was der Skill tut:** Die letzten 5 E-Mails im Posteingang — ausschließlich Betreffzeilen, Absender, Datum.

**Verbindung prüfen:** Frag Claude: *"Ist Gmail verbunden?"*

**Skill bauen lassen — Prompt für Claude Code:**

> Erstelle einen Skill `/gmail-digest` der die letzten 5 E-Mails im Posteingang abruft. Output: nummerierte Liste mit Betreffzeile, Absender und Datum. Antwort direkt im Chat.

**Testen:**
> `/gmail-digest`

Sag "weiter" für Schritt 7 (Google Calendar).

---

## Schritt 7: Google Calendar Skill

**Was der Skill tut:** Die nächsten 5 Termine — Titel, Datum, Uhrzeit, Dauer.

**Verbindung prüfen:** Frag Claude: *"Ist Google Calendar verbunden?"*

**Skill bauen lassen — Prompt für Claude Code:**

> Erstelle einen Skill `/calendar-digest` der die nächsten 5 Kalendereinträge abruft. Output: nummerierte Liste mit Titel, Datum, Uhrzeit und Dauer. Falls Teilnehmer vorhanden sind, zeige die Anzahl. Antwort direkt im Chat.

**Testen:**
> `/calendar-digest`

Sag "weiter" für Schritt 8.

---

## Schritt 8: MCP-Server direkt einrichten (Hintergrund)

Dieser Schritt ist Hintergrund: gut zu wissen, was es gibt, wenn es einmal keinen Konnektor gibt.

Wenn ein Dienst gar nicht in der Bibliothek ist, gibt es oft trotzdem einen MCP-Server, den der Hersteller oder die Community anbietet. Den richtet man direkt in Claude Code ein, am einfachsten, indem man Claude darum bittet:

> *"Richte mir den MCP-Server für [Dienst] ein."*

Meist braucht es dafür einen Zugangsschlüssel des Dienstes und in Firmen eine Freigabe der IT. Einen Zugangsschlüssel schreibst du nie in den Chat.

**Alternative: `/plugin install`**
Für Dienste bei denen ein fertiges Plugin-Bundle existiert (MCP-Server + Skills + Hooks zusammen):

```
/plugin install github
```

Plugins kommen aus einem Marketplace und sind vorgebaut — weniger Konfiguration, aber weniger Kontrolle.

**Der Unterschied zum Konnektor:**
- Lokal konfiguriert → nur auf diesem Rechner verfügbar
- Kein Anthropic-Account nötig
- Mehr Konfigurationsaufwand
- Volle Kontrolle über Version und Verhalten

**Weiterführend:** [code.claude.com/docs/de/mcp](https://code.claude.com/docs/de/mcp)

---

**Die größere Welt — eine Auswahl:**

| Kategorie | Dienst | Was möglich wird |
|---|---|---|
| Kommunikation | Slack | Kanäle lesen, Nachrichten senden |
| Kommunikation | Gmail | E-Mails lesen, suchen, Entwürfe erstellen |
| Planung | Google Calendar | Termine lesen, erstellen, freie Zeiten finden |
| Planung | Google Workspace | Docs, Sheets, Drive |
| Meetings | Granola | Meeting-Transkripte und Notizen abrufen |
| Projektmanagement | Airtable | Datenbanken lesen und schreiben |
| Projektmanagement | Jira | Issues, Sprints, Backlogs |
| Design | Figma | Designs lesen, Kommentare abrufen |
| Kollaboration | Miro | Boards lesen und schreiben |
| Entwicklung | GitHub | Repos, Issues, Pull Requests |
| Entwicklung | Linear | Issue-Tracking |
| Web | Brave Search | Websuche direkt aus Claude |
| Lokal | Filesystem | Dateien auf deinem Rechner lesen/schreiben |

Das ist kein vollständiges Bild — die Community wächst schnell. Jeder dieser Dienste folgt demselben Muster das du heute gelernt hast.

Sag "weiter" für Schritt 9 (Reflexion).

---

## Schritt 9: Reflexion

Du hast heute:
- Verstanden was MCP ist und wie Tool-Namen aufgebaut sind
- Den Unterschied zwischen Konnektoren und lokalen Servern gelernt
- Einen Skill gebaut oder durchgespielt, der einen externen Dienst aufruft
- Die Breite des MCP-Ökosystems gesehen

**Drei Fragen für deinen Kontext:**

1. **Welchen Dienst** würdest du als erstes dauerhaft einbinden — und was würdest du damit täglich tun?

2. **Lesen ist risikoarm. Schreiben ist eine andere Frage.** Was wäre dein Komfortlevel mit einem Skill der auch sendet — `/slack-send`, `/gmail-reply`, `/calendar-create`?

3. **Im betrieblichen Umfeld** wird Konfiguration oft zentral erledigt. Was würdest du deiner IT vorschlagen wenn du MCP-Zugriff für dein Team möchtest?

Offene Fragen und Setup-Probleme: bring sie in den nächsten Call.

---

**Kurs MCP abgeschlossen.**
