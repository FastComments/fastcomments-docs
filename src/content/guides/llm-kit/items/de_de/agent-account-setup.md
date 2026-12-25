Ein Coding-Agent wie Claude Code, Cursor oder ein MCP-basierter Assistent kann FastComments für Sie einrichten, ohne dass Sie das Anmeldeformular ausfüllen müssen. Dies ist nützlich, wenn Sie einen Agenten bitten, „Kommentare zu meiner Website hinzuzufügen", und Sie noch kein Konto haben.

### Wie es funktioniert

1. Der Agent erstellt ein neues Konto und erhält einen API-Schlüssel sowie einen Claim-Link. Der API-Schlüssel funktioniert sofort, sodass der Agent das Konto konfigurieren und das Widget auf Ihrer Website installieren kann.
2. Der Agent gibt Ihnen den Claim-Link. Öffnen Sie ihn in Ihrem Browser, melden Sie sich an oder erstellen Sie ein Login und bestätigen Sie die Übernahme. Das Konto gehört dann Ihnen: Sie verwalten es, seine Abrechnung und seine API-Schlüssel über das Dashboard. Die Seite listet den API-Schlüssel auf, den der Agent besitzt, sodass Sie ihn widerrufen können, wenn der Agent – oder wer auch immer ihn betreibt – keinen Zugriff mehr haben soll.
3. Wenn niemand den Claim-Link innerhalb von 72 Stunden öffnet, werden das Konto und sein Schlüssel gelöscht. Bitten Sie den Agenten, ein neues zu erstellen.

Bis es übernommen wurde, unterliegt das Konto denselben Grenzen wie ein normaler kostenloser Testzeitraum, mit Ausnahme der API-Guthaben: Es erhält 5.000 pro Monat.

### Wenn Sie bereits ein Konto haben

Jedes Login besitzt ein Konto. Wenn Sie einen Claim-Link öffnen, während Sie bei einem bestehenden Konto angemeldet sind, bietet Ihnen die Seite folgende Auswahl:

- **An mein Konto anhängen** macht das neue Konto zu einem verwalteten Tenant des Kontos, bei dem Sie angemeldet sind. Dies erfordert einen kostenpflichtigen Plan mit White Labeling, und die Nutzung des neuen Tenants wird Ihrem Konto in Rechnung gestellt.
- **Abmelden und mit anderem Login übernehmen** meldet Sie ab und bringt Sie zurück zur Claim-Seite, damit Sie es mit einem anderen Login übernehmen können.

### Für Agenten-Autoren

Die Agenten-Anweisungen unter [fastcomments.com/agents.md](https://fastcomments.com/agents.md) beschreiben den Aufruf zur Kontoerstellung, die Felder in der Antwort und wie Sie den Claim-Link an die Person übergeben, für die Sie arbeiten. Der Aufruf benötigt keinen API-Schlüssel und ist pro IP-Adresse ratenbegrenzt.