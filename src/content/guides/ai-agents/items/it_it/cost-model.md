Il costo dell'agente è **basato sui token**. Ogni chiamata LLM restituisce un conteggio di token, la piattaforma lo converte in centesimi di USD utilizzando la tariffa per token del modello, e i centesimi vengono addebitati sui budget dell'agente e del tenant.

### Cosa viene fatturato

- **Tutte le chiamate LLM**, inclusa la chiamata che produce zero azioni tool ("l'agente ha deciso di non fare nulla"). L'inferenza viene pagata anche quando non ne risulta alcuna azione.
- **Chiamate in dry-run**. Il dry-run è "non agire, ma chiamare comunque l'LLM" - la chiamata LLM costa lo stesso. Vedi [Modalità Dry-Run](#dry-run-mode).
- **Chiamate di replay**. I replay sono esecuzioni in dry-run su commenti storici. Costano token. Vedi [Esecuzioni di Test (Replay)](#test-runs-replays).

### Cosa non viene fatturato

- **Trigger che non producono mai una chiamata LLM.** I casi scartati prima dell'LLM (budget superato, rate limit, mismatch di scope, fatturazione non valida, prevenzione dei loop) costano zero token. Vedi [Motivi di Scarto](#drop-reasons).
- **Dispatch dei tool.** Chiamare `pin_comment` o qualsiasi altro tool non costa di per sé token - solo il round-trip LLM li costa.
- **`search_memory`.** È di sola lettura e non produce un proprio round-trip LLM.

### Costo per esecuzione

Una singola esecuzione dell'agente può chiamare l'LLM più volte - il risultato di ogni chiamata tool viene reinserito nel modello affinché possa chiamare un altro tool o terminare. Quindi `tokensUsed` su un'esecuzione è la somma di tutti i round-trip LLM in quell'esecuzione.

I maggiori contributori al costo in token per esecuzione:

- **[Prompt iniziali](#personality-prompt) lunghi e [linee guida della community](#community-guidelines)** - vengono inclusi in ogni esecuzione.
- **[Opzioni di contesto](#context-options)** - contesto del thread, cronologia utente, metadati della pagina. Ognuno aggiunge token.
- **Il testo del commento stesso** - i commenti lunghi costano di più.
- **Più chiamate tool in una sola esecuzione** - il messaggio di risultato di ogni tool viene rispedito al modello.
- **Lettura della memoria** - `search_memory` restituisce fino a 25 record (limitati a 8000 caratteri di contenuto totale). La maggior parte di quei byte finisce nel prompt successivo.

**Max Tokens Per Trigger** (predefinito 20.000) limita la dimensione della **risposta** per ogni chiamata LLM. Non limita la dimensione dell'input.

### Conversione token-in-centesimi

La piattaforma applica un'unica tariffa per pacchetto tenant (`flexLLMCostCents` per `flexLLMUnit` token). Il costo per token è a livello di pacchetto, quindi non cambia quando gli agenti passano a un [modello più recente](#choosing-a-model). La [Vista Dettaglio Esecuzione](#run-detail-view) mostra il costo per esecuzione nella tua valuta una volta completata l'esecuzione.

### Dove viene registrato il costo

Ogni esecuzione registra il proprio conteggio di token grezzo e il costo per esecuzione. I totali giornalieri e mensili si aggregano nella [pagina Analytics](#analytics-page).

### Come leggere il costo

- **Costo per esecuzione**: [Vista Dettaglio Esecuzione](#run-detail-view) -> campo `Cost`.
- **Aggregato giornaliero / mensile**: [pagina Analytics](#analytics-page) -> grafici Utilizzo Budget e Costo Giornaliero.
- **Costo per azione**: anch'esso nella Vista Dettaglio Esecuzione, utile per fare tuning quando il loop di tool di un agente è insolitamente lungo.

### Vedi anche

- [Scelta di un Modello](#choosing-a-model) - su quale modello girano gli agenti.
- [Opzioni di Contesto](#context-options) - da dove proviene il costo aggiuntivo.
- [Panoramica dei Budget](#budgets-overview) - limiti rigidi che prevengono costi fuori controllo.