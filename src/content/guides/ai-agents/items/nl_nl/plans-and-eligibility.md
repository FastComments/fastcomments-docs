AI Agents zijn beschikbaar op de **Flex**- en **Pro**-plannen. Het Creator-plan bevat ze niet.

### Limieten per plan

Elk plantier-niveau stelt in:

- **Standaard dagelijkse en maandelijkse budgetlimieten.** Je kunt deze per agent verlagen; het verhogen van de limiet per account vereist een plan met een hoger plafond. Zie [Budgetten Overzicht](#budgets-overview).

De exacte cijfers worden getoond op de [prijspagina](https://fastcomments.com/traffic-pricing) en op de factureringspagina van je account. Ze worden ook inline getoond op het bewerkingsformulier van de agent, zodat je het formulier nooit hoeft te verlaten om je limiet te vinden.

FastComments Pro bevat $200/maand aan AI-gebruik. Flex wordt gefactureerd tegen een tarief van $20 per miljoen tokens. Agents gebruiken het nieuwste z.ai GLM- of DeepSeek-model, whichever je kiest, tegen hetzelfde tarief.

### Facturering moet geldig zijn

AI Agents draaien alleen wanneer de tenant **geldige factureringsgegevens op bestand** heeft. Als de betaalmethode ongeldig wordt, worden alle agents gepauzeerd en toont de AI Agents-pagina een banner die de persoon met de rol **Billing Admin** vraagt de facturering bij te werken. Agents hervatten automatisch zodra de facturering is hersteld - er is geen replay of backfill van triggers die tijdens de onderbreking zijn afgevuurd.

Dit is een harde vereiste: tokenverbruik wordt gefactureerd op je account, dus het platform verzendt geen enkele LLM-aanroep zonder werkende betaalmethode.

### Wie agents kan beheren

De agent-beheerpagina's zijn afgeschermd achter de dashboardrol **Customization Admin**. **Comment Moderator Admins** kunnen goedkeuringen beoordelen en beslissen (zie [Goedkeuringsworkflow](#approval-workflow)) maar kunnen geen agents aanmaken of bewerken. **Billing Admins** ontvangen [budgetwaarschuwings-e-mails](#budget-alerts), ongeacht of ze toegang hebben tot agents.