Per impostazione predefinita, FastComments è dotato di un rilevamento dello spam addestrabile.

Mentre moderi i commenti e li contrassegni come **Spam**, o contrassegni come **Not Spam** i commenti rilevati automaticamente come **Spam**, il sistema di rilevamento dello spam imparerà da queste azioni per determinare con maggiore precisione cosa vuoi considerare spam.

I commenti contrassegnati come **Spam** non verranno approvati automaticamente, quindi non verranno visualizzati finché non saranno esplicitamente contrassegnati come **Not Spam**.

Il rilevamento dello spam può essere disattivato dalla pagina delle impostazioni di moderazione dei commenti.

### Diversi rilevatori di spam

FastComments supporta tre modi di rilevare lo spam:

1. Un classificatore Naïve-Bayes tradizionale, addestrato continuamente, condiviso tra tutti i tenant di FastComments.com.
2. Un classificatore Naïve-Bayes tradizionale, addestrato continuamente, **isolato** per il tuo tenant.
3. Utilizzando un LLM (large language model).

Tutti hanno accesso ai classificatori Naïve-Bayes condivisi e isolati.

L'opzione LLM è selezionabile nella pagina delle impostazioni di moderazione dei commenti se sei su Flex, che fattura in base ai token utilizzati, o su Unlimited, che la include.

### Fattore di fiducia

FastComments regola il filtro antispam per un utente in base a quanto è considerato affidabile per il sito specifico.

Ad esempio, se gli amministratori hanno fissato molti dei suoi commenti, probabilmente è un utente molto affidabile. Oppure, se è membro del sito da molto tempo e ha molti commenti, anche il suo fattore di fiducia potrebbe essere elevato.

### SSO

I commenti pubblicati dagli utenti SSO possono essere considerati spam e verranno verificati come tale. L'eccezione è se l'utente SSO ha la stessa email di un utente del tenant che possiede una o più delle seguenti autorizzazioni:

- Account Owner
- Super Admin
- Comment Moderator Admin

Gli utenti SSO con queste autorizzazioni non avranno i loro commenti verificati per lo spam.

### Messaggi ripetuti

FastComments rileverà e impedirà i messaggi ripetuti. Rileverà anche i messaggi ripetuti molto simili per contribuire a prevenire lo spam. Questa funzione non può essere disattivata poiché impedisce l'uso della nostra piattaforma per abusi. Se hai un fattore di fiducia elevato, questo viene preso in considerazione durante la prevenzione dei messaggi ripetuti.