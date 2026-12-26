AI Agents sind in den **Flex**-, **Pro**- und **Unlimited**-Tarifen verfügbar sowie in den **Plus**- und **Business**-Tarifen für Konten, die diese besitzen. Die Creators- und Mini-Tarife enthalten sie nicht.

### Limiten auf Tarif-Ebene

Jede Tarifstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetgrenzen.** Diese können Sie pro Agent senken; eine Erhöhung des Kontolimits erfordert einen Tarif mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agenten-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Pro und FastComments Business enthalten KI-Nutzung im Wert von 200 $/Monat, FastComments Plus 50 $/Monat. FastComments Unlimited hat kein Limit bei der KI-Nutzung oder bei der Anzahl der Agenten. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agenten verwenden das neueste z.ai GLM- oder DeepSeek-Modell, je nachdem, welche Sie auswählen, zum selben Tarif.

### Abrechnung muss gültig sein

AI Agents werden nur ausgeführt, wenn für den Tenant **gültige Abrechnungsdaten hinterlegt sind**. Wird die Zahlungsmethode ungültig, werden alle Agenten pausiert und die AI Agents-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnung zu aktualisieren. Agenten werden automatisch fortgesetzt, sobald die Abrechnung wiederhergestellt ist – ohne erneutes Auslösen oder Nachholen von Triggern, die während der Unterbrechung feuerten.

Dies ist eine zwingende Voraussetzung: Die Token-Kosten werden Ihrem Konto in Rechnung gestellt, daher führt die Plattform keinen LLM-Aufruf ohne funktionierende Zahlungsmethode aus.

### Wer Agenten verwalten kann

Die Agenten-Admin-Seiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Freigaben prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agenten erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Warn-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agenten haben.