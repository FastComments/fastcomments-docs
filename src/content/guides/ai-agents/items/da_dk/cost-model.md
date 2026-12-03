Agentomkostninger er **token-baserede**. Hvert LLM-kald returnerer et antal tokens, platformen konverterer det til USD cents med modellens pris pr. token, og cents faktureres mod agentens og tenantens budgetter.

### Hvad der faktureres

- **Alle LLM-kald**, inklusive det kald, der producerer nul tool-handlinger ("agenten besluttede at gøre ingenting"). Inferens betales, selv når ingen handling følger.
- **Dry-run-kald**. Dry-run er "handl ikke, men kald stadig LLM'en" - LLM-kaldet koster det samme. Se [Dry-Run Mode](#dry-run-mode).
- **Replay-kald**. Replays er dry-run-kørsler mod historiske kommentarer. De koster tokens. Se [Test Runs (Replays)](#test-runs-replays).

### Hvad der ikke faktureres

- **Triggere, der aldrig producerer et LLM-kald.** Cases, der droppes før LLM (over budget, rate limited, scope mismatch, billing invalid, loop prevention), koster nul tokens. Se [Drop Reasons](#drop-reasons).
- **Tool dispatch.** At kalde `pin_comment` eller et hvilket som helst andet tool koster i sig selv ikke tokens - kun LLM-roundtrippet gør.
- **`search_memory`.** Den er read-only og producerer ikke sit eget LLM-roundtrip.

### Omkostning pr. kørsel

En enkelt agent-kørsel kan kalde LLM'en flere gange - resultatet af hvert tool-kald føres tilbage til modellen, så den enten kan kalde et andet tool eller afslutte. Så `tokensUsed` på en kørsel er summen på tværs af alle LLM-roundtrips i den kørsel.

De største bidragydere til token-omkostninger pr. kørsel:

- **[Initiale prompts](#personality-prompt) og [community guidelines](#community-guidelines)** - de sendes med ved hver kørsel.
- **[Context options](#context-options)** - tråd-kontekst, brugerhistorik, side-metadata. Hver tilføjer tokens.
- **Selve kommentarteksten** - lange kommentarer koster mere.
- **Flere tool-kald i én kørsel** - hvert tools resultatbesked sendes tilbage til modellen.
- **Memory-læsninger** - `search_memory` returnerer op til 25 records (begrænset til 8000 tegns samlet indhold). Det meste af det indhold går ind i den næste prompt.

**Max Tokens Per Trigger** (standard 20.000) begrænser **responsens** størrelse pr. LLM-kald. Den begrænser ikke inputstørrelsen.

### Token-til-cents-konvertering

Platformen anvender en enkelt sats pr. tenant-package (`flexLLMCostCents` pr. `flexLLMUnit` tokens). Prisen pr. token er på package-niveau, så den ændrer sig ikke, når agenter flytter til en [nyere model](#choosing-a-model). [Run Detail View](#run-detail-view) viser omkostningen pr. kørsel i din valuta, når en kørsel er fuldført.

### Hvor omkostninger registreres

Hver kørsel registrerer sit rå token-antal og omkostning pr. kørsel. Daglige og månedlige totaler rulles op i [Analytics-siden](#analytics-page).

### Sådan aflæses omkostninger

- **Omkostning pr. kørsel**: [Run Detail View](#run-detail-view) -> feltet `Cost`.
- **Dagligt/månedligt aggregat**: [Analytics-siden](#analytics-page) -> Budget usage- og Daily cost-grafer.
- **Omkostning pr. handling**: også på Run Detail View, nyttig til tuning, når en agents tool-loop er usædvanligt lang.

### Se også

- [Choosing a Model](#choosing-a-model) - hvilken model agenter kører på.
- [Context Options](#context-options) - hvor den ekstra omkostning kommer fra.
- [Budgets Overview](#budgets-overview) - hårde grænser, der forhindrer løbende omkostninger.