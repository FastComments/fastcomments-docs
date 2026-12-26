Gli AI Agent sono disponibili sui piani **Flex**, **Pro** e **Unlimited**, e sui piani **Plus** e **Business** per gli account che li hanno. I piani Creators e Mini non li includono.

### Limiti a livello di piano

Ogni livello di piano definisce:

- **Limiti predefiniti di budget giornaliero e mensile.** Puoi abbassarli per singolo agente; aumentare il limite a livello di account richiede un piano con un tetto più alto. Vedi [Panoramica dei Budget](#budgets-overview).

I numeri esatti sono mostrati nella [pagina dei prezzi](https://fastcomments.com/traffic-pricing) e nella pagina di fatturazione del tuo account. Sono mostrati anche in linea nel modulo di modifica dell'agente, così non devi mai lasciare il modulo per trovare il tuo limite.

FastComments Pro e FastComments Business includono 200 $/mese di utilizzo AI, e FastComments Plus include 50 $/mese. FastComments Unlimited non ha limiti sull'utilizzo AI né sul numero di agenti. Flex è fatturato alla tariffa di 20 $ per milione di token. Gli agenti usano l'ultimo modello z.ai GLM o DeepSeek, a seconda di quello che scegli, alla stessa tariffa.

### La fatturazione deve essere valida

Gli AI Agent vengono eseguiti solo quando il tenant ha **fatturazione valida registrata**. Se il metodo di pagamento diventa non valido, tutti gli agenti vengono messi in pausa e la pagina AI Agents mostra un banner che invita chi ha il ruolo **Billing Admin** ad aggiornare la fatturazione. Gli agenti riprendono da soli una volta ripristinata la fatturazione - nessun replay o backfill dei trigger attivati durante l'interruzione.

Questo è un prerequisito rigoroso: la spesa in token viene fatturata sul tuo account, quindi la piattaforma non invierà alcuna chiamata LLM senza un metodo di pagamento funzionante.

### Chi può gestire gli agenti

Le pagine di amministrazione degli agenti sono protette dal ruolo dashboard **Customization Admin**. I **Comment Moderator Admin** possono esaminare e decidere le approvazioni (vedi [Flusso di Approvazione](#approval-workflow)) ma non possono creare o modificare gli agenti. I **Billing Admin** ricevono le [email di avviso di budget](#budget-alerts) indipendentemente dal fatto che abbiano accesso agli agenti.