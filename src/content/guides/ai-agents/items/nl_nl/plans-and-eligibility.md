AI Agents zijn beschikbaar op de **Flex**-, **Plus**-, **Business**- en **Pro**-abonnementen. De Mini- en Creators-abonnementen bevatten ze niet.

### Limieten per abonnement

Elk abonnementsniveau stelt in:

- **Standaard dagelijkse en maandelijkse budgetlimieten.** Je kunt deze per agent verlagen; het verhogen van de limiet per account vereist een abonnement met een hoger plafond. Zie [Budgetten Overzicht](#budgets-overview).

De exacte cijfers worden getoond op de [prijspagina](https://fastcomments.com/traffic-pricing) en op de factureringspagina van je account. Ze worden ook inline weergegeven op het bewerkingsformulier van de agent, zodat je het formulier nooit hoeft te verlaten om je limiet te vinden.

FastComments Plus bevat $50/maand aan AI-gebruik, en FastComments Business en FastComments Pro bevatten $200/maand. Flex wordt gefactureerd tegen een tarief van $20 per miljoen tokens. Agents gebruiken het nieuwste z.ai GLM- of DeepSeek-model, whichever je kiest, tegen hetzelfde tarief.

### Facturering moet geldig zijn

AI Agents draaien alleen wanneer de tenant **geldige factureringsgegevens op bestand** heeft. Als de betaalmethode ongeldig wordt, worden alle agents gepauzeerd en toont de AI Agents-pagina een banner die degene met de rol **Billing Admin** vraagt de facturering bij te werken. Agents hervatten automatisch zodra de facturering is hersteld - er is geen replay of backfill van triggers die tijdens de storing zijn afgevuurd.

Dit is een harde voorwaarde: tokenverbruik wordt gefactureerd op je account, dus het platform zal geen enkele LLM-aanroep versturen zonder werkende betaalmethode.

### Wie agents kan beheren

De agent-beheerpagina's zijn afgeschermd achter de dashboardrol **Customization Admin**. **Comment Moderator Admins** kunnen goedkeuringen beoordelen en beslissen (zie [Goedkeuringsworkflow](#approval-workflow)) maar kunnen geen agents aanmaken of bewerken. **Billing Admins** ontvangen [budgetwaarschuwings-e-mails](#budget-alerts), ongeacht of ze agent-toegang hebben.