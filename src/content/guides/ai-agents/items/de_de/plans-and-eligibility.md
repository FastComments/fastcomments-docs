AI Agents sind in den **Flex**- und **Pro**-Plänen sowie in den **Plus**- und **Business**-Plänen für Konten, die diese haben, verfügbar. Die Creators- und Mini-Pläne enthalten sie nicht.

### Limits auf Planebene

Jede Planstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetgrenzen.** Sie können diese pro Agent senken; das Erhöhen der Kontolimitierung erfordert einen Plan mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agenten-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Pro und FastComments Business beinhalten KI-Nutzung im Wert von 200 $/Monat, FastComments Plus beinhaltet 50 $/Monat. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agents verwenden das neueste z.ai GLM- oder DeepSeek-Modell, je nachdem, welches Sie auswählen, zum selben Tarif.

### Abrechnung muss gültig sein

AI Agents werden nur ausgeführt, wenn für den Tenant **gültige Abrechnungsdaten hinterlegt sind**. Wenn die Zahlungsmethode ungültig wird, werden alle Agents pausiert und die AI Agents-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnung zu aktualisieren. Agents werden automatisch fortgesetzt, sobald die Abrechnung wiederhergestellt ist - ohne Replay oder Backfill von Triggern, die während der Unterbrechung ausgelöst wurden.

Dies ist eine zwingende Voraussetzung: Token-Ausgaben werden Ihrem Konto in Rechnung gestellt, daher versendet die Plattform keinen LLM-Aufruf ohne funktionierende Zahlungsmethode.

### Wer Agents verwalten kann

Die Agent-Admin-Seiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Genehmigungen prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agents erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Warn-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agents haben.