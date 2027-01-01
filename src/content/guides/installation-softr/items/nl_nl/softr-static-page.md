Deze stappen gelden voor Softr Classic apps.

1. Open de app in Softr Studio en ga naar de pagina die reacties moet bevatten.
2. Voeg een blok toe en selecteer `Static`, vervolgens `Custom code`.
3. Open de blokinstellingen en plak de volgende code:

[code-example-start config = {}; title = 'FastComments Softr Code'; code-example-end]

Als je bent ingelogd bij FastComments, bevat het bovenstaande fragment je tenant ID. Als de tenant ID in het fragment `demo` is, log dan in en herlaad deze pagina, of vervang `demo` door je tenant ID.

Klik op `Preview` om de pagina te controleren en publiceer vervolgens de app.

De widget identificeert de reactiedraad aan de hand van de pagina-URL, dus dezelfde code kan aan meerdere statische pagina's worden toegevoegd en elke pagina heeft zijn eigen draad. Gebruik voor een pagina die een Item Details blok bevat in plaats daarvan de [item details](#softr-item-details) code.