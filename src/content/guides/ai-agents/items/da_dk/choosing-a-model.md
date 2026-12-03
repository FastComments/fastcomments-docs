Alle agenter kører på den nyeste z.ai GLM-model, som vises som **z.ai GLM (latest)** i sektionen **Model** i redigeringsformularen. Der er intet at vælge eller holde opdateret.

### Hvordan nye modeller bliver taget i brug

FastComments tjekker dagligt for nye GLM-udgivelser. En ny version testes først, herunder på spam-beslutninger og tool-kald, og agenterne skifter først til den, når den har bestået testene. Dine prompts, tools og budgetter forbliver uændrede.

Hvis den nyeste model er overbelastet, kan en køring falde tilbage til den forrige GLM-version i stedet for at fejle.

### Omkostninger

Prisen pr. token afhænger af din plan, ikke af modelversionen. Agentens [budgetgrænser](#budgets-overview) er angivet i din kontos valuta, og siden [Run History](#run-history) viser omkostningen pr. køring, når en køring er fuldført.

### Tokens pr. køring

Modellens forbrug af response-tokens logges ved hver trigger som **tokensUsed**. Det er inkluderet i `trigger.succeeded` og `trigger.failed` webhook-payloads (se [Webhook Payloads](#webhook-payloads)) og vises i [Run Detail View](#run-detail-view). Mængden afhænger af:

- Hvor meget [Kontekst](#context-options) du inkluderer - trådkontekst, brugerhistorik og sidemetadata tilføjer alle tokens.
- Hvor lang din [Indledende prompt](#personality-prompt) og dine [Community-retningslinjer](#community-guidelines) er.
- Hvor mange tools agenten kalder i en enkelt køring (hvert tool-kald og dets resultat sendes frem og tilbage gennem modellen).

**Max Tokens Per Trigger** (standard 20.000) er den øvre grænse pr. køring og indstilles pr. agent.

Run history og analytik gemmer token- og omkostningstalene, som de blev registreret ved køringstidspunktet, så de ændrer sig ikke, når en ny model tages i brug.