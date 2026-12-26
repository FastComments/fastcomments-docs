AI Agents er tilgængelige på **Flex**-, **Pro**- og **Unlimited**-abonnementerne samt på **Plus**- og **Business**-abonnementerne for de konti, der har dem. Creators- og Mini-abonnementerne inkluderer dem ikke.

### Abonnementsbaserede grænser

Hvert abonnementsniveau fastsætter:

- **Standard daglige og månedlige budgetgrænser.** Du kan sænke disse pr. agent; forhøjelse af grænsen på konto-niveau kræver et abonnement med et højere loft. Se [Budgets Overview](#budgets-overview).

De præcise tal vises på [prissiden](https://fastcomments.com/traffic-pricing) og på din kontos faktureringsside. De vises også direkte i agentens redigeringsformular, så du aldrig behøver at forlade formularen for at finde din grænse.

FastComments Pro og FastComments Business inkluderer AI-forbrug for $200/md, og FastComments Plus inkluderer $50/md. FastComments Unlimited har ingen grænse for AI-forbrug eller for antallet af agenter. Flex faktureres til en sats på $20 pr. million tokens. Agenter bruger den nyeste z.ai GLM- eller DeepSeek-model, alt efter hvilken du vælger, til samme sats.

### Fakturering skal være gyldig

AI Agents kører kun, når tenant har **gyldig fakturering på fil**. Hvis betalingsmetoden bliver ugyldig, sættes alle agenter på pause, og AI Agents-siden viser et banner, der dirigerer den person med rollen **Billing Admin** til at opdatere faktureringen. Agenter genoptager automatisk, når faktureringen er genoprettet - ingen replay eller backfill af triggers, der blev udløst under afbrydelsen.

Dette er en hård forudsætning: Token-forbrug faktureres på din konto, så platformen vil ikke sende noget LLM-kald uden en fungerende betalingsmetode.

### Hvem kan administrere agenter

Agentens admin-sider er beskyttet af dashboard-rollen **Customization Admin**. **Comment Moderator Admins** kan gennemgå og træffe godkendelsesbeslutninger (se [Approval Workflow](#approval-workflow)), men kan ikke oprette eller redigere agenter. **Billing Admins** modtager [budget-advarsels-e-mails](#budget-alerts), uanset om de har agentadgang eller ej.