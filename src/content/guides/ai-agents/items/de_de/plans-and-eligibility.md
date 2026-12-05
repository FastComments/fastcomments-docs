AI Agents sind in den **Flex**- und **Pro**-Tarifen verfügbar. Der Creator-Tarif enthält sie nicht.

### Tarifbezogene Limits

Jede Tarifstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetobergrenzen.** Sie können diese pro Agent senken; das Anheben der Kontolimiten erfordert einen Tarif mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agenten-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Pro enthält KI-Nutzung im Wert von 200 $/Monat. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agents verwenden das neueste z.ai GLM- oder DeepSeek-Modell, je nachdem, welches Sie auswählen, zum selben Preis.

### Die Abrechnung muss gültig sein

AI Agents werden nur ausgeführt, wenn für den Tenant **gültige Abrechnungsdaten hinterlegt sind**. Wenn die Zahlungsmethode ungültig wird, werden alle Agents pausiert und die AI Agents-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnungsdaten zu aktualisieren. Agents werden automatisch fortgesetzt, sobald die Abrechnung wiederhergestellt ist – keine Wiederholung oder Nachbearbeitung von Triggern, die während der Unterbrechung ausgelöst wurden.

Dies ist eine zwingende Voraussetzung: Token-Verbrauch wird Ihrem Konto in Rechnung gestellt, daher wird die Plattform keinen LLM-Aufruf ohne funktionierende Zahlungsmethode ausführen.

### Wer Agents verwalten kann

Die Agenten-Admin-Seiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Freigaben prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agents erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Alarm-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agents haben.