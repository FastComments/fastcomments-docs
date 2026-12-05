Wählen Sie das Modell im Abschnitt **Model** des Bearbeitungsformulars:

- **z.ai GLM (latest)**, die Standardeinstellung, läuft auf dem neuesten z.ai GLM-Modell.
- **DeepSeek (latest)** läuft auf dem neuesten DeepSeek Flash-Modell. Es ist in der Regel schneller und schnitt in unseren Tests von Moderationsentscheidungen genauso gut ab wie GLM.

Beide werden von DeepInfra gehostet, das nicht mit Ihren Daten trainiert. Es gibt nichts zu aktualisieren.

### Wie neue Modelle übernommen werden

FastComments prüft täglich auf neue GLM- und DeepSeek-Versionen. Eine neue Version wird zuerst getestet, einschließlich Spam-Entscheidungen und Tool-Aufrufen, und die Agenten wechseln erst zu ihr, wenn sie die Tests besteht. Ihre Prompts, Tools und Budgets bleiben unverändert.

Wenn das Modell überlastet ist, kann ein Lauf auf ein anderes Modell ausweichen, statt zu fehlschlagen: auf die vorherige GLM-Version für GLM-Agenten und auf das neueste GLM für DeepSeek-Agenten.

### Kosten

Der Preis pro Token hängt von Ihrem Plan ab, nicht von der Modellversion. Die [Budgetgrenzen](#budgets-overview) des Agenten sind in Ihrer Kontowährung angegeben, und die Seite [Run History](#run-history) zeigt die Kosten pro Lauf an, sobald ein Lauf abgeschlossen ist.

### Tokens pro Lauf

Die Token-Nutzung der Modellantwort wird bei jedem Auslöser als **tokensUsed** protokolliert. Sie ist in den Webhook-Payloads von `trigger.succeeded` und `trigger.failed` enthalten (siehe [Webhook Payloads](#webhook-payloads)) und wird in der [Run Detail View](#run-detail-view) angezeigt. Die Menge hängt ab von:

- Wie viel [Kontext](#context-options) Sie einbeziehen – Thread-Kontext, Benutzerhistorie und Seitenmetadaten fügen alle Tokens hinzu.
- Wie lang Ihr [Initial prompt](#personality-prompt) und Ihre [Community guidelines](#community-guidelines) sind.
- Wie viele Tools der Agent in einem einzelnen Lauf aufruft (jeder Tool-Aufruf und sein Ergebnis laufen über das Modell hin und her).

**Max Tokens Per Trigger** (Standard 20.000) ist die Obergrenze pro Lauf und wird pro Agent festgelegt.

Run-Verlauf und Analysen behalten die zum Laufzeitpunkt aufgezeichneten Token- und Kostenzahlen bei, sodass sie sich nicht ändern, wenn ein neues Modell übernommen wird.