# Wenn dein Job zu abstrakt ist, um ihn zu automatisieren

Ein Kursdokument für Product Manager, deren wertvollste Arbeit selten, einmalig und kontextspezifisch ist.

---

## Das Problem

In Videos, auf LinkedIn, in Skill-Bibliotheken und auf Twitter — oder auch hier? — wird ein bestimmtes Bild gezeichnet: AI ist nützlich, weil sie wiederkehrende Aufgaben automatisiert. Du baust dir Skills für PRDs, für User-Research-Synthese, für Stakeholder-Updates. Z. B. Dean Peters hat 49 davon kuratiert, RefoundAI 86 aus Lennys Podcast. Pawel Huryn stellt eine riesige Skill-Bibliothek zur Verfügung. Dave Killeen, Chief Field Product Officer bei Pendo, hat mit Dex eine Agentenplattform für PMs und 20 andere Rollen gebaut, mit der man seine Arbeit automatisieren können soll. Kurz: Du installierst, du sparst Zeit.

Für eine bestimmte Sorte Produktarbeit funktioniert das. Wenn du jede Woche fünf PRDs schreibst, drei Sprint-Updates und ein Discovery-Briefing, dann ist die Automatisierung dieser Wiederholung ein realer Gewinn.

Aber es gibt eine Gruppe von Product Managern, für die das Bild nicht passt. Ihre Arbeit ist abstrakter, langfristiger und weniger getaktet. Sie machen vielleicht "zählbar und sichtbar" zweimal im Quartal etwas wirklich Wichtiges — einen Strategie-Workshop vorbereiten, eine Roadmap-Entscheidung tragen, eine schwierige Stakeholder-Lage durchdenken. Dazwischen viel Kommunikation, viel Denken, wenig Output, der einem eindeutigen Template folgt.

Diese Leute schauen in die Skill-Bibliotheken und finden dort nichts, was ihre Arbeit beschreibt. Sie sagen — oft mit einer leichten Verteidigungshaltung — „ich habe nicht so viel zu automatisieren, mein Job ist abstrakt." Was sie meinen, ist: *Das, was ihr mir zeigt, ist nicht mein Problem. Und selbst wenn sie etwas finden, ist die Skill-Bibliothek opinionated und erwartet gleich, dass man im PARA-System arbeitet.*

Das ist nicht falsch. Die Bibliotheken zeigen die einfache Schicht, weil die sich gut schnell begreifen lässt. Sie zeigen nicht die Schicht, die diese PMs eigentlich interessiert. Schlimmer noch: sie suggerieren, dass der Wert von AI in genau dieser trivialen Schicht liegt. Das produziert dann Sätze wie „AI ist nicht für mich gemacht" — was schade ist, weil das Gegenteil stimmt.

## Die Auflösung

Die nützliche AI-Arbeit für diese Gruppe ist tatsächlich automatisiert — aber die Automatisierung sitzt nicht im Output, sie sitzt im **Kontext, der sich über Zeit aufbaut**.

Wenn du eine wichtige, abstrakte Aufgabe bewältigst — sagen wir, du bereitest einen komplizierten Workshop vor — dann brauchst du nicht eine Maschine, die dir das Konzept generiert. Du brauchst einen Partner, der weiß, wer dein Kunde ist, was die letzten drei Workshops ergeben haben, welche Stakeholder du bedienen musst, welche Themen No-Go sind, und der mit dir gemeinsam eine Hypothese durchspielt, simuliert, attackiert und schärft. Müsstest du deinem Partner das alles jedes Mal von vorne erklären, könntest du auf ihn verzichten.

> Es geht nicht um schneller, einmal, fertig. Es geht um tiefer, jedes Mal, kumulativ besser.

Diesen Partner gibt es nicht out-of-the-box. Du baust ihn dir, indem du über Monate Kontext sammelst. Genau das ist die „Automatisierung" für diese Gruppe — nur sieht sie nicht so aus, weil das Wort *Automatisierung* falsche Bilder produziert.

Der Unterschied zum Chat-Fenster ist genau dieser kumulative Effekt. Ein Chat fängt jedes Mal bei null an. Ein System, das mit dir wächst, ist nach sechs Monaten qualitativ anders als am ersten Tag. Nicht weil du Skills gebaut hast — sondern weil dein gesammelter Kontext dich zu Antworten und Fragen führt, die du allein nicht gefunden hättest.

## Vom Ende denken: ein komplizierter Workshop steht an

Statt die Methode abstrakt zu beschreiben, lohnt es sich, an einer echten Aufgabe entlangzugehen.

Du bist Product Manager. In drei Wochen findet ein Workshop statt, in dem die nächste Zwei-Jahres-Roadmap geschärft werden soll. Das Team ist gemischt: Vertrieb, Engineering, ein CFO-Vertreter, deine PM-Peers. Die Themenlage ist diffus — du hast ein Bauchgefühl, was die wirklich wichtigen Punkte sind, aber du bist nicht sicher. Das Risiko: der Workshop wird ein höfliches Gespräch ohne Klärung, aber mit falschem Konsens. Gnadenlose Vorbereitung lässt weniger Lücken, die gefüllt werden, weniger Abschweifen. Das Ziel: am Ende stehen drei Themen, an denen das Team in den nächsten zwölf Monaten ernsthaft arbeitet. Mit einem Vorgehen, klaren Zwischenschritten und Time Boxes. Aber der Workshop selbst ist schon Battle Proven. Das Secret Ingredient: Du hast den Workshop schon einmal simuliert.

Hier ist, wie diese Arbeit mit Claude Code als Probebühne aussieht.

### Schritt 1 — Hypothese gegen den eigenen Bestand jagen

Du hast eine Vermutung, warum der Workshop nötig ist. Schreib sie auf, in zwei Absätzen, präzise. Jetzt jagst du diese Hypothese gegen alles, was du an Material hast: Meeting-Transkripte der letzten Strategiegespräche, Emails, die du in letzter Zeit zu dem Thema bekommen hast, Customer Interviews, Roadmap-Snapshots, Stakeholder-Mails, frühere Workshop-Reports, deinen Firmen-Kontext, OKRs, Zieldiskussionen, usw.

Du fragst Claude nicht: „Schreib mir ein Workshop-Konzept." Du fragst: „Hier ist meine Hypothese. Lies das gesammelte Material. Welche Winkel siehst du, die ich übersehen habe? Welche Hinweise widersprechen meiner Hypothese? Wo wankt sie oder trägt zu wenig? Was könnten andere sehen, was ich nicht sehe?"

Was du herausbekommst, ist nicht ein Ergebnis, sondern ein **schärferes Problem**. Du gehst aus diesem Schritt mit einer neuen Version deiner Hypothese heraus, die robuster ist, oder mit einer ehrlichen Korrektur.

### Schritt 2 — Simulieren und zuschauen

Jetzt schreibst du Ziel und Thema des Workshops in einer Form auf, die du auch dem Team geben würdest. Drei Sätze. Du gibst diese drei Sätze an Claude und sagst: „Spiel diesen Workshop durch. Hier sind die Personas am Tisch. Lass sie debattieren. Ich schau zu." Du kannst das genau so einfach formulieren. (Wenn du es öfter brauchst, kannst du es eben immer weiter verfeinern.)

Die Personas haben unterschiedliche Tiefe. Der CFO-Vertreter denkt in Zahlen und Risiko. Der Vertriebler will Konkretes für seine nächste Pipeline. Der Engineer fragt nach Aufwand und Tech-Schulden. Deine PM-Peers haben eigene Agenden. Du hast einen internen Skeptiker. Das Gute: wahrscheinlich hast du die Personas schon aufgebaut. Wenn welche fehlen, schreibe sie jetzt.

Du musst diese Personas nicht raffiniert gestalten. Drei Sätze pro Persona reichen, um eine erstaunlich realistische Debatte zu bekommen. Was du dabei sehen wirst, ist nicht *das Ergebnis des Workshops* — sondern *die Dynamik, die ihn entstehen oder scheitern lässt*.

Diese Simulation ersetzt den Workshop nicht. Sie ist eine Probebühne, auf der du als Moderator den eigentlichen Workshop bereits einmal gesehen hast, bevor er stattfindet. Du wirst einwenden, dass der Workshop nicht so vorhersehbar ist. Und natürlich kann er ganz anders kommen. Probiere es einmal aus: Du wirst sehen, dass viele Themen vorhersehbarer sind, als du möglicherweise gerade glaubst. Die hast du dann schon einmal gesehen. Und natürlich werden live noch andere dazukommen. Dennoch bist du in deiner Vorbereitung nach einer Simulation überraschend weiter als ohne.

### Schritt 3 — Beobachten, was klappt und was schiefgehen kann

Während die Simulation läuft, machst du dir Notizen. Nicht zu den Inhalten — zu den Mustern. Wann wird die Debatte konkret, wann abstrakt? Wann kippt der CFO? An welcher Stelle hört der Vertriebler zu? Welche deiner eigenen Annahmen werden in der Simulation widerlegt?

Du wirst feststellen: bestimmte Themen brauchen eine andere Reihenfolge. Andere müssen explizit ausgeschlossen werden, weil sie das Gespräch wegziehen. Einige Personas brauchen einen klaren Anker, sonst dominieren sie. Du bekommst eine konkrete Vorstellung davon, **was du als Moderator entscheiden musst, bevor der Workshop anfängt**.

### Schritt 4 — Workshop-Konzept ausarbeiten

Erst jetzt fängst du an, ein Konzept zu schreiben. Aber du schreibst es nicht ins Leere — du schreibst es mit Claude im selben Kontext-Fenster, in dem die Simulation, die Hypothese und das Material liegen. Du sagst: „Auf Basis dessen, was wir gerade gesehen haben — welche Zwischenstationen, welche Leitfragen, welche Themen explizit auslassen?"

Das, was hier herauskommt, ist nicht generiert. Es ist das Produkt einer Stunde Denkarbeit, in der du einen Sparringspartner hattest, der dein Material, deine Hypothese und die Probe-Workshop-Dynamik im Kopf hatte. Du gehst mit einem Workshop-Konzept aus dieser Sitzung, das geprüfter ist als alles, was du allein in der gleichen Zeit hingekriegt hättest.

## Was hier eigentlich passiert ist

Wenn du dich umdrehst und auf die Stunde zurückblickst, wirst du folgendes feststellen:

Du hast nichts automatisiert, im klassischen Sinn. Du hast keinen „Workshop-Konzept-Generator" gebaut. Der Output ist einmalig, der Kontext ist einmalig, die Hypothese ist einmalig.

Was tatsächlich passiert ist, ist etwas anderes als Automatisierung — und etwas anderes als Generieren. Du hast Claude Code keinen Workshop entwerfen lassen. Du hast Claude Code erklärt, welchen Workshop du machen willst, und das Werkzeug als Spiegel, als Research-Maschine und als Denkunterstützung eingesetzt. Der Intent kam von dir. Der Plan kam von dir. Die Entscheidungen kamen von dir.

> Du hast nicht weniger gedacht. Du hast besser gedacht.

Was Claude geleistet hat, ist die Rolle einer sehr, sehr intelligenten abstrakten Makro-Schreibmaschine — eines Werkzeugs, mit dem du schneller und tiefer zu dem Ergebnis kommst, das du sowieso erreichen wolltest. Die Schreibmaschine tippt nicht Buchstaben auf Finger-Input, sondern Absätze und Workshop-Sequenzen auf Gedanken-Input. Weil du einen Resonanzraum hattest, in dem dein Denken sichtbar wurde und sich selbst korrigieren konnte. Du hast ein Tool benutzt, um einfacher zu einer besseren Vorbereitung zu kommen — nicht mehr und nicht weniger.

Und trotzdem hat etwas Wiederverwendbares stattgefunden, und zwar an drei verschiedenen Stellen.

## Die drei Ebenen, die über Zeit ein System bauen

Diese drei Ebenen sind das, was den Unterschied zwischen „ich nutze einen Chat" und „ich habe mir ein System gebaut" ausmacht. Sie bauen sich nicht über Nacht auf. Sie bauen sich über Monate auf. Und sie machen dich mit jedem Monat schneller und tiefer in genau der abstrakten Arbeit, die du eigentlich machst.

### Ebene 1 — Methoden

Methoden sind die kleinen, generischen Denkbewegungen, die du wiederholt einsetzt, ohne sie als „Werkzeug" zu sehen. Im Workshop-Beispiel waren das vier:

- **Hypothese gegen Material jagen** — eine Vermutung explizit machen und gegen den eigenen Datenbestand prüfen
- **Simulieren** — eine Situation mit Personas durchspielen und zuschauen
- **Beobachten** — auf Dynamik achten, nicht auf Inhalt
- **Konzipieren im Kontext** — das eigentliche Artefakt mit dem gesammelten Kontext erarbeiten

Das sind keine PM-Skills im Sinne der Bibliotheken. Das sind Denkbewegungen, die in fast jeder abstrakten Aufgabe vorkommen. Du wirst sie auch in einer schwierigen Personalentscheidung verwenden, in einer Markteinschätzung, in einer Stakeholder-Strategie.

Wenn du eine Methode mehrfach verwendest, ist es irgendwann sinnvoll, sie als kleinen Skill festzuhalten — fünf bis zehn Zeilen, die deine Variante der Methode beschreiben. Nicht als Output-Template. Als Denkverfahren.

### Ebene 2 — Entitäten

Entitäten sind die konkreten, wiederkehrenden Charaktere und Modelle in deiner Welt. Im Workshop-Beispiel: die Personas am Tisch. Aber auch:

- Die wichtigsten internen Stakeholder, jeweils mit ihrem Denkmuster, ihren Sorgen, ihren No-Gos
- Die archetypischen Kunden eures Produkts
- Die Hauptkonkurrenten als Modelle, nicht als Aufzählung
- Die Schlüsselpersonen außerhalb des Unternehmens — Partner, Analysten, Investoren

Diese Entitäten leben in deinem System als kleine, präzise beschriebene Dateien. Drei bis zehn Sätze pro Entität reichen. Du baust sie nicht auf Vorrat. Du baust sie, wenn du sie zum ersten Mal brauchst, und du behältst sie.

Eine gut gepflegte Personas-Datei ist nach einem halben Jahr ein Werkzeug, das in fast jede simulationsbasierte Arbeit eingeht. Das ist Automatisierung — aber nicht des Outputs, sondern der Verfügbarkeit von qualitativ hochwertigem Kontext.

### Ebene 3 — Lebender Kontext

Lebender Kontext ist die langsamste, aber wirkungsvollste Ebene. Das ist das, was deine AI-Arbeit von einer Chat-Session qualitativ trennt:

- **Firma** — wer wir sind, was wir tun, wie wir Geld verdienen, was unsere Wahrheiten sind
- **Kunden** — wer sie sind, was sie wollen, woran sie scheitern
- **Umfeld** — Markt, Wettbewerb, Regulierung, Technologie
- **Lage** — die aktuelle strategische Situation, die letzten sechs Monate, die nächsten sechs Monate
- **Spieler** — die internen Stakeholder, ihre Agenden, ihre Geschichte
- **No-Gos** — was bei uns gerade nicht geht, warum, und unter welchen Umständen sich das ändern würde
- **Historie** — was schon versucht wurde, was funktioniert hat, was nicht

Diese Dateien sind klein. Sie sind nicht erschöpfend. Sie wachsen mit der Arbeit. Jedes Mal, wenn du eine wichtige Aufgabe bewältigst, fällt ein kleines Stück Kontext ab, das du in diese Sammlung integrierst.

Daneben gibt es eine zweite, *dynamische* Variante von lebendem Kontext: über MCP-Verbindungen bindest du externe Systeme direkt an dein Working Directory an — Linear, Jira, Notion, Slack, dein Kalender, Granola-Transkripte, deine Mails. Was dort lebt, kannst du jederzeit live abfragen, ohne es vorher hineinkopiert zu haben. Mit jedem zusätzlich angebundenen System wird dein verfügbarer Kontext breiter und aktueller. Statische Dateien und dynamische MCP-Anbindung ergänzen sich: das eine für das, was verdichtet werden muss; das andere für das, was sich täglich bewegt.

Nach drei Monaten hast du ein System, das dich kennt. Nach sechs Monaten kannst du Aufgaben angehen, die du am ersten Tag nicht hättest angehen können — nicht weil die AI besser geworden ist, sondern weil dein Kontext sie bei dir besser einsetzbar gemacht hat.

## Was du damit gewinnst

Wenn du diesen Aufbau ernst nimmst, gewinnst du etwas, das in den Skill-Bibliotheken nicht vorkommt und auch in den meisten Kursen nicht vorkommt: einen **Probestand für dein Denken**.

Nicht eine Maschine, die dir Arbeit abnimmt. Eine Umgebung, in der du Arbeit tiefer machen kannst, als du sie allein machen würdest. Hypothesen werden geprüft, bevor du sie öffentlich machst. Workshops finden einmal in der Simulation statt, bevor sie in der Realität stattfinden. Stakeholder-Situationen werden durchgespielt, bevor du das Gespräch führst.

Das ist die eigentliche Antwort auf „mein Job ist abstrakt". Nicht *du musst etwas anderes tun*. Sondern: *du kannst genau das, was du sowieso tust, mit einem System unterstützt machen, das mit dir wächst.*

Die Skills, die du dabei nebenher baust, sind ein Nebeneffekt. Der Hauptgewinn sitzt eine Ebene tiefer — im Kontext, der dich nach sechs Monaten zu einem anderen Denker macht.

## Wo dein Hebel liegt

Die drei Ebenen sind kein Muss. Sie sind eine Werkzeugkiste, und wo dein Hebel liegt, hängt davon ab, wie abstrakt deine Arbeit tatsächlich ist.

Eine Junior-PM, die jede Woche User Stories runterbricht, Akzeptanzkriterien schreibt und Sprint-Notes formuliert, holt ihren größten Gewinn aus der Skill-Schicht. Wiederholungen sind häufig, die Outputs ähneln sich, ein gut gebauter Skill spart jede Woche Zeit. Hier liegt klassische Automatisierung — und sie ist real wertvoll.

Eine Senior-PM mit Zwei-Jahres-Horizont — strategisch, repräsentativ, mit wenigen großen Anlässen statt vielen kleinen — holt ihren größten Gewinn aus dem lebenden Kontext. Skills bleiben sparsam und tendieren zu Methoden (Simulation, Pre-Mortem) statt zu Output-Templates. Die Sammlung aus Stakeholder-Profilen, Lage-Notizen und No-Gos wird mit jedem Monat wertvoller.

Dazwischen liegt jede Mischung. *Es gibt keine richtige Verteilung.*

## Rückblick auf den Kurs — und Ausblick

Genau deshalb haben wir in Woche 1 und 2 die Struktur gebaut, die jetzt nutzbar wird. Die drei Bausteine, die dort eingeführt wurden, sind genau die, die hier zusammenkommen:

- **.md-Dateien für Prompts**, damit du sie wiederholt einsetzen und über Zeit verbessern kannst. Wiederholbarkeit ohne Formalisierung — die Vorstufe von Skills.
- **Skills**, wenn etwas wirklich oft genug vorkommt, dass sich die Formalisierung lohnt.
- **Lebender Kontext**, um Wissen gezielt und oft improvisiert in abstraktere Aufgaben hineinzuziehen.

Diese drei Dinge sind **zusammen** ein Fortschritt gegenüber dem einfachen Chat-Fenster. Du kannst sie genau so portionieren, wie du sie brauchst. Dein System wächst, wie deine Arbeit es verlangt — nicht nach einer externen Skala.

Wenn du nach ein paar Monaten *wenige* Skills hast, ist das kein Defizit. Es spiegelt, dass deine Arbeit wenig templatisierbare Wiederholung enthält. Die Verteilung zwischen den drei Ebenen muss nicht ausgeglichen sein. Bei manchen wird sie es nie.

> Wer viele Skills baut und keinen Kontext pflegt, hat ein schnelles Chat-Fenster. Wer keinen einzigen Skill baut, aber sechs Monate lang Kontext sammelt, hat ein System.

In Woche 5 schauen wir uns an, was passiert, wenn dieser Kontext nicht mehr nur dir gehört. Geteilter Kontext — innerhalb eines Teams, einer Abteilung, einer Firma — verändert das Bild noch einmal. Plötzlich ist das, was du aufgebaut hast, nicht mehr nur dein persönlicher Vorsprung. Es wird zu einem gemeinsamen Werkzeug, mit dem ein Team Dinge angehen kann, die einzelne PMs allein nicht angehen könnten. Das ist der nächste Schritt.
