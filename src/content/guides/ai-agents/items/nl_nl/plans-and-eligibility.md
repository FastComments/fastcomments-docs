AI Agents zijn beschikbaar op de **Flex**- en **Pro**-plannen, en op de **Plus**- en **Business**-plannen voor accounts die deze hebben. De Creators- en Mini-plannen bevatten ze niet.

### Limieten per plan

Elk plan stelt:

- **Standaard dagelijkse en maandelijkse budgetlimieten.** Je kunt deze per agent verlagen; het verhogen van de limiet per account vereist een plan met een hoger plafond. Zie [Budgetten Overzicht](#budgets-overview).

De exacte cijfers worden getoond op de [prijspagina](https://fastcomments.com/traffic-pricing) en op de factureringspagina van je account. Ze worden ook inline getoond op het bewerkingsformulier van de agent, zodat je het formulier nooit hoeft te verlaten om je limiet te vinden.

FastComments Pro en FastComments Business bevatten $200/maand aan AI-gebruik, en FastComments Plus bevat $50/maand. Flex wordt gefactureerd tegen een tarief van $20 per miljoen tokens. Agents gebruiken het nieuwste z.ai GLM- of DeepSeek-model, whichever je kiest, tegen hetzelfde tarief.

### Facturering moet geldig zijn

AI Agents draaien alleen wanneer de tenant **geldige factureringsgegevens op bestand** heeft. Als de betaalmethode ongeldig wordt, worden alle agents gepauzeerd en toont de AI Agents-pagina een banner die degene met de rol **Billing Admin** vraagt de facturering bij te werken. Agents hervatten automatisch zodra de facturering is hersteld - zonder replay of backfill van triggers die tijdens de storing zijn afgevuurd.

Dit is een harde voorwaarde: tokenverbruik wordt op je account gefactureerd, dus het platform zal geen enkele LLM-aanroep versturen zonder werkende betaalmethode.

### Wie agents kan beheren

De agent-beheerpagina's zijn afgeschermd achter de dashboardrol **Customization Admin**. **Comment Moderator Admins** kunnen goedkeuringen beoordelen en beslissen (zie [Goedkeuringsworkflow](#approval-workflow)) maar kunnen geen agents maken of bewerken. **Billing Admins** ontvangen [budgetwaarschuwings-e-mails](#budget-alerts), ongeacht of ze toegang hebben tot agents.