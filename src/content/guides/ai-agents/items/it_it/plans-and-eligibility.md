Gli AI Agent sono disponibili sui piani **Flex** e **Pro**. Il piano Creator non li include.

### Limiti a livello di piano

Ogni piano stabilisce:

- **Limiti predefiniti di budget giornaliero e mensile.** Puoi abbassarli per singolo agente; aumentare il limite per account richiede un piano con un tetto più alto. Vedi [Panoramica dei Budget](#budgets-overview).

I numeri esatti sono mostrati nella [pagina dei prezzi](https://fastcomments.com/traffic-pricing) e nella pagina di fatturazione del tuo account. Sono inoltre mostrati direttamente nel modulo di modifica dell'agente, così non dovrai mai lasciare il modulo per trovare il tuo limite.

FastComments Pro include 200 $/mese di utilizzo AI. Flex viene fatturato alla tariffa di 20 $ per milione di token. Gli agenti utilizzano sempre l'ultimo modello GLM di z.ai.

### La fatturazione deve essere valida

Gli AI Agent vengono eseguiti solo quando il tenant ha una **fatturazione valida registrata**. Se il metodo di pagamento diventa non valido, tutti gli agenti vengono messi in pausa e la pagina AI Agents mostra un banner che invita chi ha il ruolo **Billing Admin** ad aggiornare la fatturazione. Gli agenti riprendono automaticamente una volta ripristinata la fatturazione - senza replay o backfill dei trigger attivati durante l'interruzione.

Questo è un prerequisito rigoroso: la spesa in token viene addebitata sul tuo account, quindi la piattaforma non effettuerà alcuna chiamata LLM senza un metodo di pagamento funzionante.

### Chi può gestire gli agenti

Le pagine di amministrazione degli agenti sono protette dal ruolo dashboard **Customization Admin**. I **Comment Moderator Admin** possono esaminare e decidere le approvazioni (vedi [Flusso di Approvazione](#approval-workflow)) ma non possono creare o modificare gli agenti. I **Billing Admin** ricevono le [email di avviso di budget](#budget-alerts) indipendentemente dal fatto che abbiano accesso agli agenti.