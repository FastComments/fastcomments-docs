AI Agents er tilgængelige på **Flex**-, **Plus**- og **Pro**-abonnementerne. Mini- og Creators-abonnementerne inkluderer dem ikke.

### Abonnementsbaserede grænser

Hvert abonnementsniveau fastsætter:

- **Standard daglige og månedlige budgetgrænser.** Du kan sænke disse pr. agent; forhøjelse af grænsen på konto-niveau kræver et abonnement med et højere loft. Se [Budgets Overview](#budgets-overview).

De præcise tal vises på [prissætningssiden](https://fastcomments.com/traffic-pricing) og på din kontos faktureringsside. De vises også direkte i agentens redigeringsformular, så du aldrig behøver at forlade formularen for at finde din grænse.

FastComments Plus inkluderer AI-forbrug for $50/måned, og FastComments Pro inkluderer $200/måned. Flex faktureres til en pris af $20 per million tokens. Agents bruger den nyeste z.ai GLM- eller DeepSeek-model, alt efter hvilken du vælger, til samme pris.

### Fakturering skal være gyldig

AI Agents kører kun, når tenanten har **gyldig fakturering på fil**. Hvis betalingsmetoden bliver ugyldig, sættes alle agents på pause, og AI Agents-siden viser et banner, der dirigerer den person med rollen **Billing Admin** til at opdatere faktureringen. Agents genoptager automatisk, når faktureringen er genoprettet - ingen genafspilning eller backfill af triggers, der blev udløst under afbrydelsen.

Dette er en hård forudsætning: Token-forbrug faktureres på din konto, så platformen vil ikke sende noget LLM-kald uden en fungerende betalingsmetode.

### Hvem kan administrere agents

Agentens admin-sider er adgangsbegrænsede bag dashboard-rollen **Customization Admin**. **Comment Moderator Admins** kan gennemgå og træffe godkendelsesbeslutninger (se [Approval Workflow](#approval-workflow)), men kan ikke oprette eller redigere agents. **Billing Admins** modtager [budget alarm-e-mails](#budget-alerts), uanset om de har agentadgang eller ej.