Alle agents draaien op het nieuwste z.ai GLM-model, weergegeven als **z.ai GLM (latest)** in de sectie **Model** van het bewerkingsformulier. Er is niets te kiezen of bij te houden.

### Hoe nieuwe modellen worden opgepikt

FastComments controleert elke dag op een nieuwe GLM-release. Een nieuwe versie wordt eerst getest, inclusief op spam-beslissingen en tool-aanroepen, en agents schakelen pas over als deze slaagt. Je prompts, tools en budgets blijven hetzelfde.

Als het nieuwste model overbelast is, kan een run terugvallen op de vorige GLM-versie in plaats van te mislukken.

### Kosten

Het tarief per token hangt af van je plan, niet van de modelversie. De [budgetlimieten](#budgets-overview) van de agent worden uitgedrukt in de valuta van je account, en de pagina [Run History](#run-history) toont de kosten per run zodra een run is voltooid.

### Tokens per run

Het tokenverbruik van de modelrespons wordt bij elke trigger geregistreerd als **tokensUsed**. Het is opgenomen in de `trigger.succeeded`- en `trigger.failed`-webhook-payloads (zie [Webhook Payloads](#webhook-payloads)) en wordt weergegeven in [Run Detail View](#run-detail-view). De hoeveelheid hangt af van:

- Hoeveel [Context](#context-options) je opneemt - threadcontext, gebruikersgeschiedenis en paginametadaten voegen allemaal tokens toe.
- Hoe lang je [Initial prompt](#personality-prompt) en [Community guidelines](#community-guidelines) zijn.
- Hoeveel tools de agent aanroept in een enkele run (elke tool-aanroep en het resultaat gaan via het model heen en weer).

**Max Tokens Per Trigger** (standaard 20.000) is de bovengrens per run, ingesteld per agent.

Run history en analytics bewaren de token- en kostenaantallen zoals geregistreerd tijdens de run, zodat deze niet veranderen wanneer een nieuw model wordt opgepikt.