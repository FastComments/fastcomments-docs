Kies het model in de sectie **Model** van het bewerkingsformulier:

- **z.ai GLM (latest)**, de standaard, draait op het nieuwste z.ai GLM-model.
- **DeepSeek (latest)** draait op het nieuwste DeepSeek Flash-model. Het is meestal sneller, en presteerde in onze tests van moderatiebeslissingen net zo goed als GLM.

Beide worden gehost door DeepInfra, dat niet traint op jouw data. Er is niets dat je actueel hoeft te houden.

### Hoe nieuwe modellen worden opgepakt

FastComments controleert elke dag op nieuwe GLM- en DeepSeek-releases. Een nieuwe versie wordt eerst getest, ook op spam-beslissingen en tool-aanroepen, en agents gaan er pas naartoe als deze slaagt. Je prompts, tools en budgetten blijven hetzelfde.

Als het model overbelast is, kan een run terugvallen op een ander model in plaats van te mislukken: de vorige GLM-versie voor GLM-agents, en het nieuwste GLM voor DeepSeek-agents.

### Kosten

Het tarief per token hangt af van je plan, niet van de modelversie. De [budgetlimieten](#budgets-overview) van de agent worden uitgedrukt in de valuta van je account, en de pagina [Run History](#run-history) toont de kosten per run zodra een run is voltooid.

### Tokens per run

Het tokenverbruik van de modelrespons wordt bij elke trigger gelogd als **tokensUsed**. Het is opgenomen in de `trigger.succeeded`- en `trigger.failed`-webhook-payloads (zie [Webhook Payloads](#webhook-payloads)) en wordt getoond in [Run Detail View](#run-detail-view). De hoeveelheid hangt af van:

- Hoeveel [Context](#context-options) je opneemt - threadcontext, gebruikersgeschiedenis en paginametadata voegen allemaal tokens toe.
- Hoe lang je [Initial prompt](#personality-prompt) en [Community guidelines](#community-guidelines) zijn.
- Hoeveel tools de agent aanroept in een enkele run (elke tool-aanroep en het resultaat gaan heen en weer door het model).

**Max Tokens Per Trigger** (standaard 20.000) is de bovengrens per run, ingesteld per agent.

Run-geschiedenis en analytics bewaren de token- en kostennummers zoals geregistreerd op het moment van de run, dus deze veranderen niet wanneer een nieuw model wordt opgepakt.