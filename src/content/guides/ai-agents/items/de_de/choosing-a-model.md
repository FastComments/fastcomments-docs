Alle Agents laufen auf dem neuesten z.ai GLM-Modell, das im **Model**-Bereich des Bearbeitungsformulars als **z.ai GLM (latest)** angezeigt wird. Es gibt nichts auszuwählen oder aktuell zu halten.

### Wie neue Modelle übernommen werden

FastComments prüft täglich auf eine neue GLM-Version. Eine neue Version wird zuerst getestet, einschließlich Spam-Entscheidungen und Tool-Aufrufen, und die Agents wechseln erst dann zu ihr, wenn sie die Tests besteht. Ihre Prompts, Tools und Budgets bleiben unverändert.

Wenn das neueste Modell überlastet ist, kann ein Lauf auf die vorherige GLM-Version zurückfallen, anstatt zu fehlschlagen.

### Kosten

Der Preis pro Token hängt von Ihrem Plan ab, nicht von der Modellversion. Die [Budgetgrenzen](#budgets-overview) des Agents sind in Ihrer Kontowährung angegeben, und die Seite [Run History](#run-history) zeigt die Kosten pro Lauf an, sobald ein Lauf abgeschlossen ist.

### Tokens pro Lauf

Die Token-Nutzung der Modellantwort wird bei jedem Trigger als **tokensUsed** protokolliert. Sie ist in den Webhook-Payloads von `trigger.succeeded` und `trigger.failed` enthalten (siehe [Webhook Payloads](#webhook-payloads)) und wird in der [Run Detail View](#run-detail-view) angezeigt. Die Menge hängt ab von:

- Wie viel [Kontext](#context-options) Sie einbeziehen – Thread-Kontext, Benutzerhistorie und Seitenmetadaten fügen alle Tokens hinzu.
- Wie lang Ihr [Initial prompt](#personality-prompt) und Ihre [Community guidelines](#community-guidelines) sind.
- Wie viele Tools der Agent in einem einzigen Lauf aufruft (jeder Tool-Aufruf und sein Ergebnis laufen über das Modell hin und zurück).

**Max Tokens Per Trigger** (Standard 20.000) ist die Obergrenze pro Lauf und wird pro Agent festgelegt.

Run-Verlauf und Analysen behalten die zum Laufzeitpunkt erfassten Token- und Kostenzahlen, sodass sie sich nicht ändern, wenn ein neues Modell übernommen wird.