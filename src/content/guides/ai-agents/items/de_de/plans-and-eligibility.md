KI-Agenten sind in den Tarifen **Flex**, **Plus**, **Business** und **Pro** verfügbar. Die Tarife Mini und Creators enthalten sie nicht.

### Limiten auf Tarif-Ebene

Jede Tarifstufe legt fest:

- **Standardmäßige tägliche und monatliche Budgetgrenzen.** Diese können Sie pro Agent senken; eine Erhöhung des Kontolimits erfordert einen Tarif mit höherer Obergrenze. Siehe [Budgets Overview](#budgets-overview).

Die genauen Zahlen werden auf der [Preisseite](https://fastcomments.com/traffic-pricing) und auf der Abrechnungsseite Ihres Kontos angezeigt. Sie werden auch direkt im Agenten-Bearbeitungsformular eingeblendet, sodass Sie das Formular nie verlassen müssen, um Ihr Limit zu finden.

FastComments Plus enthält KI-Nutzung im Wert von 50 $/Monat, und FastComments Business sowie FastComments Pro enthalten 200 $/Monat. Flex wird mit 20 $ pro Million Tokens abgerechnet. Agenten verwenden das neueste z.ai GLM- oder DeepSeek-Modell, je nachdem, welches Sie auswählen, zum selben Tarif.

### Die Abrechnung muss gültig sein

KI-Agenten laufen nur, wenn für den Mandanten **gültige Abrechnungsdaten hinterlegt sind**. Wird die Zahlungsmethode ungültig, werden alle Agenten pausiert und die KI-Agenten-Seite zeigt ein Banner an, das die Person mit der Rolle **Billing Admin** auffordert, die Abrechnung zu aktualisieren. Agenten nehmen automatisch den Betrieb wieder auf, sobald die Abrechnung wiederhergestellt ist – ohne Replay oder Backfill von Triggern, die während der Unterbrechung ausgelöst wurden.

Dies ist eine zwingende Voraussetzung: Token-Verbrauch wird Ihrem Konto in Rechnung gestellt, daher wird die Plattform keinen LLM-Aufruf ohne funktionierende Zahlungsmethode ausführen.

### Wer Agenten verwalten kann

Die Agenten-Verwaltungsseiten sind hinter der Dashboard-Rolle **Customization Admin** geschützt. **Comment Moderator Admins** können Freigaben prüfen und entscheiden (siehe [Approval Workflow](#approval-workflow)), aber keine Agenten erstellen oder bearbeiten. **Billing Admins** erhalten [Budget-Warn-E-Mails](#budget-alerts), unabhängig davon, ob sie Zugriff auf Agenten haben.