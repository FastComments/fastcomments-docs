Tutti gli agenti girano sull'ultimo modello z.ai GLM, mostrato come **z.ai GLM (latest)** nella sezione **Modello** del modulo di modifica. Non c'è nulla da scegliere o da tenere aggiornato.

### Come vengono adottati i nuovi modelli

FastComments verifica ogni giorno l'eventuale rilascio di una nuova versione di GLM. Una nuova versione viene prima testata, anche per le decisioni anti-spam e le chiamate agli strumenti, e gli agenti la adottano solo dopo che ha superato i test. I tuoi prompt, strumenti e budget restano invariati.

Se il modello più recente è sovraccarico, un'esecuzione può ripiegare sulla versione precedente di GLM invece di fallire.

### Costo

La tariffa per token dipende dal tuo piano, non dalla versione del modello. I [limiti di budget](#budgets-overview) dell'agente sono denominati nella valuta del tuo account, e la pagina [Cronologia esecuzioni](#run-history) mostra il costo per esecuzione una volta completata.

### Token per esecuzione

L'utilizzo dei token di risposta del modello viene registrato a ogni trigger come **tokensUsed**. È incluso nei payload dei webhook `trigger.succeeded` e `trigger.failed` (vedi [Payload dei webhook](#webhook-payloads)) e mostrato nella [Vista dettaglio esecuzione](#run-detail-view). La quantità dipende da:

- Quanto [Contesto](#context-options) includi - il contesto del thread, la cronologia utente e i metadati della pagina aggiungono tutti token.
- Quanto sono lunghi il tuo [Prompt iniziale](#personality-prompt) e le [Linee guida della community](#community-guidelines).
- Quanti strumenti l'agente chiama in una singola esecuzione (ogni chiamata allo strumento e il suo risultato fanno un round-trip attraverso il modello).

**Max Tokens Per Trigger** (predefinito 20.000) è il limite superiore per esecuzione, impostato per ogni agente.

La cronologia delle esecuzioni e le analisi conservano i valori di token e costo registrati al momento dell'esecuzione, quindi non cambiano quando viene adottato un nuovo modello.