KI-Agenten sind in den **Flex**-, **Plus**- und **Pro**-Tarifen verfügbar. Die Mini- und Creators-Tarife enthalten sie nicht.

### Tarifabhängige Limits

Jede Tarifstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetgrenzen.** Sie können diese pro Agent senken; eine Erhöhung des Kontolimits erfordert einen Tarif mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agenten-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Plus enthält KI-Nutzung im Wert von 50 $/Monat, und FastComments Pro enthält 200 $/Monat. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agenten verwenden das neueste z.ai GLM- oder DeepSeek-Modell, je nachdem, welche Sie auswählen, zum selben Tarif.

### Die Abrechnung muss gültig sein

KI-Agenten laufen nur, wenn für den Tenant **gültige Abrechnungsdaten hinterlegt sind**. Wenn die Zahlungsmethode ungültig wird, werden alle Agenten pausiert und die KI-Agenten-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnung zu aktualisieren. Agenten werden automatisch fortgesetzt, sobald die Abrechnung wiederhergestellt ist – es gibt keine Wiederholung oder Nachholung von Auslösern, die während der Unterbrechung ausgelöst wurden.

Dies ist eine zwingende Voraussetzung: Token-Verbrauch wird Ihrem Konto in Rechnung gestellt, daher wird die Plattform keinen LLM-Aufruf ohne funktionierende Zahlungsmethode ausführen.

### Wer Agenten verwalten kann

Die Agenten-Verwaltungsseiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Freigaben prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agenten erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Alarm-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agenten haben.