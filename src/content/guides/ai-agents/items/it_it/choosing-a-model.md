Scegli il modello nella sezione **Model** del modulo di modifica:

- **z.ai GLM (latest)**, il predefinito, si basa sull'ultimo modello z.ai GLM.
- **DeepSeek (latest)** si basa sull'ultimo modello DeepSeek Flash. Di solito è più veloce e ha ottenuto risultati pari a GLM nei nostri test sulle decisioni di moderazione.

Entrambi sono ospitati da DeepInfra, che non effettua addestramento sui tuoi dati. Non c'è nulla da tenere aggiornato.

### Come vengono adottati i nuovi modelli

FastComments verifica quotidianamente le nuove versioni di GLM e DeepSeek. Una nuova versione viene testata prima, anche per le decisioni sullo spam e le chiamate agli strumenti, e gli agenti la adottano solo dopo che ha superato i test. I tuoi prompt, strumenti e budget restano invariati.

Se il modello è sovraccarico, un'esecuzione può passare a un altro modello invece di fallire: la versione GLM precedente per gli agenti GLM, e l'ultimo GLM per gli agenti DeepSeek.

### Costo

La tariffa per token dipende dal tuo piano, non dalla versione del modello. I [limiti di budget](#budgets-overview) dell'agente sono denominati nella valuta del tuo account, e la pagina [Run History](#run-history) mostra il costo per esecuzione una volta completata.

### Token per esecuzione

L'utilizzo dei token di risposta del modello viene registrato a ogni trigger come **tokensUsed**. È incluso nei payload dei webhook `trigger.succeeded` e `trigger.failed` (vedi [Webhook Payloads](#webhook-payloads)) e mostrato nella [Run Detail View](#run-detail-view). La quantità dipende da:

- Quanto [contesto](#context-options) includi - il contesto del thread, la cronologia utente e i metadati della pagina aggiungono tutti token.
- Quanto sono lunghi il tuo [prompt iniziale](#personality-prompt) e le [linee guida della community](#community-guidelines).
- Quanti strumenti l'agente chiama in una singola esecuzione (ogni chiamata allo strumento e il suo risultato fanno un round-trip attraverso il modello).

**Max Tokens Per Trigger** (predefinito 20.000) è il limite superiore per esecuzione, impostato per agente.

La cronologia delle esecuzioni e le analisi mantengono i numeri di token e costo registrati al momento dell'esecuzione, quindi non cambiano quando viene adottato un nuovo modello.