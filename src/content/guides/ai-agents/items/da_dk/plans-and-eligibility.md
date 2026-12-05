AI Agents er tilgængelige på **Flex**- og **Pro**-abonnementerne. Creator-abonnementet inkluderer dem ikke.

### Abonnementsbaserede grænser

Hvert abonnementsniveau fastsætter:

- **Standard daglige og månedlige budgetgrænser.** Du kan sænke disse pr. agent; en forhøjelse af grænsen pr. konto kræver et abonnement med et højere loft. Se [Budgets Overview](#budgets-overview).

De præcise tal vises på [prissiden](https://fastcomments.com/traffic-pricing) og på din kontos faktureringsside. De vises også direkte i agentens redigeringsformular, så du aldrig behøver at forlade formularen for at finde din grænse.

FastComments Pro inkluderer AI-forbrug for $200/måned. Flex faktureres til en sats på $20 pr. million tokens. Agents bruger den nyeste z.ai GLM- eller DeepSeek-model, alt efter hvilken du vælger, til samme sats.

### Fakturering skal være gyldig

AI Agents kører kun, når tenanten har **gyldig fakturering registreret**. Hvis betalingsmetoden bliver ugyldig, sættes alle agents på pause, og AI Agents-siden viser et banner, der dirigerer den person med rollen **Billing Admin** til at opdatere faktureringen. Agents genoptager automatisk, når faktureringen er genoprettet - ingen genafspilning eller backfill af triggers, der blev udløst under afbrydelsen.

Dette er en hård forudsætning: Token-forbrug faktureres på din konto, så platformen vil ikke sende noget LLM-kald uden en fungerende betalingsmetode.

### Hvem kan administrere agents

Agents administreringssider er beskyttet af dashboard-rollen **Customization Admin**. **Comment Moderator Admins** kan gennemgå og godkende (se [Approval Workflow](#approval-workflow)), men kan ikke oprette eller redigere agents. **Billing Admins** modtager [budgetadvarsels-e-mails](#budget-alerts), uanset om de har agentadgang eller ej.