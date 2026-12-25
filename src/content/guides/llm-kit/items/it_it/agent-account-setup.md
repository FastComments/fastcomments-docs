Un agente di coding come Claude Code, Cursor o un assistente basato su MCP può configurare FastComments per te senza che tu debba compilare il modulo di registrazione. Questo è utile quando chiedi a un agente di "aggiungere commenti al mio sito" e non hai ancora un account.

### Come funziona

1. L'agente crea un nuovo account e riceve una chiave API e un link di rivendicazione. La chiave API funziona subito, quindi l'agente può configurare l'account e installare il widget sul tuo sito.
2. L'agente ti fornisce il link di rivendicazione. Aprilo nel tuo browser, effettua il login o crea un login e conferma la rivendicazione. L'account diventa quindi tuo: lo gestisci tu, insieme alla sua fatturazione e alle sue chiavi API, dalla dashboard. La pagina elenca la chiave API in possesso dell'agente, così puoi revocarla se non vuoi più che l'agente, o chi lo gestisce, abbia accesso.
3. Se nessuno apre il link di rivendicazione entro 72 ore, l'account e la sua chiave vengono eliminati. Chiedi all'agente di crearne uno nuovo.

Finché non viene rivendicato, l'account ha gli stessi limiti di una normale prova gratuita, ad eccezione dei crediti API: ne riceve 5.000 al mese.

### Se hai già un account

Ogni login possiede un account. Se apri un link di rivendicazione mentre sei connesso a un account esistente, la pagina ti permette di scegliere:

- **Collega al mio account** rende il nuovo account un tenant gestito di quello a cui sei connesso. Questo richiede un piano a pagamento con white labeling, e l'utilizzo del nuovo tenant viene fatturato al tuo account.
- **Esci e rivendica con un altro login** ti disconnette e ti riporta alla pagina di rivendicazione, così puoi rivendicarlo con un login diverso.

### Per gli autori di agenti

Le istruzioni per gli agenti su [fastcomments.com/agents.md](https://fastcomments.com/agents.md) descrivono la chiamata di creazione dell'account, i campi della risposta e come consegnare il link di rivendicazione alla persona per cui lavori. La chiamata non richiede una chiave API ed è limitata per indirizzo IP.