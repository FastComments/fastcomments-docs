AI Agents er tilgængelige på **Flex**- og **Pro**-abonnementerne samt på **Plus**- og **Business**-abonnementerne for de konti, der har dem. Creators- og Mini-abonnementerne inkluderer dem ikke.

### Abonnementsbaserede grænser

Hvert abonnementsniveau fastsætter:

- **Standardgrænser for daglige og månedlige budgetter.** Du kan sænke disse pr. agent; forhøjelse af grænsen på konto-niveau kræver et abonnement med en højere loftgrænse. Se [Budgets Overview](#budgets-overview).

De præcise tal vises på [prissætningssiden](https://fastcomments.com/traffic-pricing) og på din kontos faktureringsside. De vises også direkte i agentens redigeringsformular, så du aldrig behøver at forlade formularen for at finde din grænse.

FastComments Pro og FastComments Business inkluderer AI-forbrug til en værdi af $200/måned, og FastComments Plus inkluderer $50/måned. Flex faktureres til en sats på $20 pr. million tokens. Agents bruger den nyeste z.ai GLM- eller DeepSeek-model, alt efter hvilken du vælger, til samme sats.

### Fakturering skal være gyldig

AI Agents kører kun, når tenanten har **gyldig fakturering på fil**. Hvis betalingsmetoden bliver ugyldig, sættes alle agents på pause, og AI Agents-siden viser et banner, der dirigerer den person med rollen **Billing Admin** til at opdatere faktureringen. Agents genoptager automatisk, når faktureringen er genoprettet - ingen genafspilning eller backfill af triggers, der blev udløst under afbrydelsen.

Dette er et hårdt krav: Token-forbrug faktureres på din konto, så platformen vil ikke sende noget LLM-kald uden en fungerende betalingsmetode.

### Hvem kan administrere agents

Agents administrationssider er beskyttet af dashboard-rollen **Customization Admin**. **Comment Moderator Admins** kan gennemse og træffe beslutninger om godkendelser (se [Approval Workflow](#approval-workflow)), men kan ikke oprette eller redigere agents. **Billing Admins** modtager [budget-alarm-e-mails](#budget-alerts), uanset om de har agentadgang eller ej.