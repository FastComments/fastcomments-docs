AI Agents sind in den **Flex**- und **Pro**-Tarifen verfügbar. Der Creator-Tarif enthält sie nicht.

### Tarifabhängige Limits

Jede Tarifstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetgrenzen.** Diese können Sie pro Agent senken; eine Erhöhung des Kontolimits erfordert einen Tarif mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agent-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Pro enthält KI-Nutzung im Wert von 200 $/Monat. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agents verwenden immer das neueste z.ai GLM-Modell.

### Gültige Abrechnung erforderlich

AI Agents laufen nur, wenn für den Tenant **gültige Abrechnungsdaten hinterlegt sind**. Wird die Zahlungsmethode ungültig, werden alle Agents pausiert und die AI-Agents-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnungsdaten zu aktualisieren. Agents werden automatisch fortgesetzt, sobald die Abrechnung wiederhergestellt ist – ohne Replay oder Backfill von Triggern, die während der Unterbrechung ausgelöst wurden.

Dies ist eine zwingende Voraussetzung: Token-Verbrauch wird über Ihr Konto abgerechnet, daher führt die Plattform keinen LLM-Aufruf aus, ohne dass eine funktionierende Zahlungsmethode vorhanden ist.

### Wer Agents verwalten kann

Die Agent-Verwaltungsseiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Freigaben prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agents erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Warn-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agents haben.