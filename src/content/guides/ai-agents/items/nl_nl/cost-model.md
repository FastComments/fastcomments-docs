Agentkosten zijn **token-gebaseerd**. Elke LLM-aanroep retourneert een tokenaantal, het platform converteert dat naar USD cents met behulp van het per-token tarief van het model, en de cents worden gefactureerd tegen de budgetten van de agent en de tenant.

### Wat wordt gefactureerd

- **Alle LLM-aanroepen**, inclusief de aanroep die nul tool-acties oplevert ("de agent besloot niets te doen"). Inferentie wordt betaald, zelfs als er geen actie volgt.
- **Dry-run aanroepen**. Dry-run is "niet handelen, maar wel de LLM aanroepen" - de LLM-aanroep kost hetzelfde. Zie [Dry-Run Mode](#dry-run-mode).
- **Replay aanroepen**. Replays zijn dry-run uitvoeringen tegen historische reacties. Ze kosten tokens. Zie [Test Runs (Replays)](#test-runs-replays).

### Wat niet wordt gefactureerd

- **Triggers die nooit een LLM-aanroep produceren.** Gevallen die vóór de LLM worden afgebroken (over budget, rate limited, scope mismatch, billing invalid, loop prevention) kosten nul tokens. Zie [Drop Reasons](#drop-reasons).
- **Tool dispatch.** Het aanroepen van `pin_comment` of een andere tool kost op zichzelf geen tokens - alleen de LLM round-trip kost tokens.
- **`search_memory`.** Het is read-only en produceert geen eigen LLM round-trip.

### Kosten per run

Een enkele agent-run kan de LLM meerdere keren aanroepen - het resultaat van elke tool-aanroep wordt terug naar het model gevoerd zodat het ofwel een andere tool kan aanroepen of kan afronden. Dus `tokensUsed` op een run is de som van alle LLM round-trips in die run.

De grootste bijdragers aan de tokenkosten per run:

- **Lange [initial prompts](#personality-prompt) en [community guidelines](#community-guidelines)** - ze gaan bij elke run mee.
- **[Context options](#context-options)** - thread context, gebruikersgeschiedenis, pagina-metadata. Elk voegt tokens toe.
- **De commentaartekst zelf** - lange reacties kosten meer.
- **Meerdere tool-aanroepen in één run** - het resultaatbericht van elke tool wordt terug naar het model gestuurd.
- **Memory reads** - `search_memory` retourneert maximaal 25 records (gecappeald op 8000 tekens totale inhoud). De meeste van die bytes gaan in de volgende prompt.

**Max Tokens Per Trigger** (standaard 20.000) cappeert de grootte van de **response** per LLM-aanroep. Het cappeert niet de invoergrootte.

### Token-naar-cents conversie

Het platform past één tarief per tenant-package toe (`flexLLMCostCents` per `flexLLMUnit` tokens). Kosten-per-token is op package-niveau, dus het verandert niet wanneer agents naar een [nieuwere model](#choosing-a-model) gaan. De [Run Detail View](#run-detail-view) toont de kosten per run in jouw valuta zodra een run is voltooid.

### Waar kosten worden geregistreerd

Elke run registreert zijn ruwe tokenaantal en kosten per run. Dagelijkse en maandelijkse totalen worden opgeteld in de [Analytics page](#analytics-page).

### Hoe kosten te lezen

- **Kosten per run**: [Run Detail View](#run-detail-view) -> veld `Cost`.
- **Dagelijkse / maandelijkse aggregatie**: [Analytics page](#analytics-page) -> Budget usage en Daily cost grafieken.
- **Kosten per actie**: ook op Run Detail View, nuttig voor het afstellen wanneer de tool-loop van een agent ongewoon lang is.

### Zie ook

- [Choosing a Model](#choosing-a-model) - op welke model agents draaien.
- [Context Options](#context-options) - waar de toegevoegde kosten vandaan komen.
- [Budgets Overview](#budgets-overview) - harde caps die runaway kosten voorkomen.