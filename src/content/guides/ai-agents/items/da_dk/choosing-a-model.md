Vælg modellen i sektionen **Model** i redigeringsformularen:

- **z.ai GLM (latest)**, standarden, kører på den nyeste z.ai GLM-model.
- **DeepSeek (latest)** kører på den nyeste DeepSeek Flash-model. Den er normalt hurtigere, og den klarede sig lige så godt som GLM i vores tests af moderationsbeslutninger.

Begge hostes af DeepInfra, som ikke træner på dine data. Der er intet at holde opdateret.

### Sådan hentes nye modeller

FastComments tjekker dagligt for nye GLM- og DeepSeek-udgivelser. En ny version testes først, herunder på spam-beslutninger og tool-kald, og agenter skifter først til den, når den består testen. Dine prompts, tools og budgetter forbliver de samme.

Hvis modellen er overbelastet, kan en køre falde tilbage til en anden i stedet for at fejle: den forrige GLM-version for GLM-agenter og den nyeste GLM for DeepSeek-agenter.

### Omkostninger

Prisen pr. token afhænger af din plan, ikke af modelversionen. Agentens [budgetgrænser](#budgets-overview) er angivet i din kontos valuta, og siden [Run History](#run-history) viser omkostningen pr. kørsel, når en kørsel er fuldført.

### Tokens pr. kørsel

Modellens forbrug af svar-tokens logges ved hver trigger som **tokensUsed**. Det er inkluderet i `trigger.succeeded` og `trigger.failed` webhook-payloads (se [Webhook Payloads](#webhook-payloads)) og vises i [Run Detail View](#run-detail-view). Mængden afhænger af:

- Hvor meget [Kontekst](#context-options) du inkluderer - trådkontekst, brugerhistorik og sidemetadata tilføjer alle tokens.
- Hvor lang din [Indledende prompt](#personality-prompt) og dine [Community-retningslinjer](#community-guidelines) er.
- Hvor mange tools agenten kalder i en enkelt kørsel (hvert tool-kald og dets resultat sendes frem og tilbage gennem modellen).

**Max Tokens Per Trigger** (standard 20.000) er den øvre grænse pr. kørsel, angivet pr. agent.

Run history og analytics bevarer token- og omkostningstal, som de blev registreret ved kørselstidspunktet, så de ikke ændres, når en ny model tages i brug.