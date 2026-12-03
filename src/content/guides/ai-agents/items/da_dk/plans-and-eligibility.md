AI Agents er tilgængelige på **Flex**- og **Pro**-abonnementerne. Creator-abonnementet inkluderer dem ikke.

### Abonnementsbaserede grænser

Hvert abonnementsniveau fastsætter:

- **Standard daglige og månedlige budgetgrænser.** Du kan sænke disse pr. agent; forhøjelse af grænsen pr. konto kræver et abonnement med et højere loft. Se [Budgets Overview](#budgets-overview).

De nøjagtige tal vises på [prissiden](https://fastcomments.com/traffic-pricing) og på din kontos faktureringsside. De vises også direkte i agentens redigeringsformular, så du aldrig behøver at forlade formularen for at finde din grænse.

FastComments Pro inkluderer AI-forbrug for $200/måned. Flex faktureres med en sats på $20 per million tokens. Agents bruger altid den nyeste z.ai GLM-model.

### Fakturering skal være gyldig

AI Agents kører kun, når tenanten har **gyldig fakturering på fil**. Hvis betalingsmetoden bliver ugyldig, sættes alle agents på pause, og AI Agents-siden viser et banner, der leder den person med rollen **Billing Admin** til at opdatere fakturering. Agents genoptager automatisk, når faktureringen er genoprettet - ingen replay eller backfill af triggers, der udløste under afbrydelsen.

Dette er et hårdt krav: token-forbrug faktureres på din konto, så platformen vil ikke sende noget LLM-kald uden en fungerende betalingsmetode.

### Hvem kan administrere agents

Agentens admin-sider er adgangsbegrænsede bag dashboard-rollen **Customization Admin**. **Comment Moderator Admins** kan gennemgå og træffe beslutninger om godkendelser (se [Approval Workflow](#approval-workflow)), men kan ikke oprette eller redigere agents. **Billing Admins** modtager [budgetalarm-e-mails](#budget-alerts), uanset om de har agentadgang.