SSO, o single-sign-on, è un insieme di convenzioni utilizzate per consentire a te o ai tuoi utenti di usare FastComments senza dover creare un altro account.

Supponendo che tu non consenta i commenti anonimi, è richiesto un account per commentare con FastComments. Rendiamo questo processo di registrazione molto semplice: l'utente deve solo lasciare la propria email quando commenta.
Tuttavia, comprendiamo che anche questo è un attrito extra che alcuni siti vogliono evitare.

Possiamo ridurre tale attrito avendo un unico flusso di login per l'intero sito.

### Come si ottiene?
Tutti i tipi di account attualmente hanno accesso a SSO. Tuttavia, il numero massimo di utenti SSO varia a seconda del tuo pacchetto. Come per le altre funzionalità, i piani Plus, Business e Pro e superiori offrono supporto diretto per lo sviluppo.

Confrontiamo le opzioni e poi entriamo nei dettagli di ciascuna.

### Migrazione di Utenti e Commenti

Quando si esegue la migrazione da una piattaforma con SSO come Disqus, avrai già gli utenti e i loro commenti.

I commenti vengono importati come parte della migrazione, tramite l'API, la nostra UI di importazione o l'assistenza clienti. La UI di importazione è preferita se supporta la piattaforma da cui
stai migrando, poiché incorpora la gestione degli errori, l'estrazione e il caricamento di avatar e media, e un sistema di monitoraggio dei job batch.

Gli utenti stessi vengono aggiunti automaticamente alla prima visualizzazione dei thread di commenti. In alternativa, possono essere pre-aggiunti tramite l'API, ma questo lavoro non offre
molti vantaggi.

Se i commenti vengono importati e gli utenti SSO non vengono aggiunti manualmente tramite l'API, i commenti verranno automaticamente migrati all'account dell'utente la prima
volta che questo viene creato quando visualizza qualsiasi thread di commenti. Potranno quindi gestire, modificare ed eliminare i commenti che hanno originariamente scritto.

La migrazione automatica avviene tramite email o nome utente. Alcune piattaforme non forniscono le email nell'export, come Disqus, quindi in questo caso facciamo ricorso al nome utente.
- Finché passi un nome utente corrispondente e un'email nel payload SSO, aggiungeremo l'email ai singoli oggetti commento in modo che le notifiche e le menzioni funzionino.

Se si desidera importare commenti e utenti in una sola volta, collabora con l'assistenza per migrare i commenti agli account degli utenti rispettivi dopo che gli utenti sono stati importati
tramite l'API.

Quindi, per riassumere, il percorso più semplice per la migrazione è:

1. Importa i commenti.
   1. Gli avatar e gli altri media vengono migrati automaticamente se si utilizza la UI di importazione in `Manage Data -> Imports`.
2. Configura SSO Sicuro o SSO Semplice.
3. Lascia che la migrazione avvenga per utente automaticamente al primo login.
   1. Questo di solito aggiunge meno di un secondo al tempo di caricamento della pagina se l'utente ha meno di 50k commenti.

### Utenti WordPress
Se stai utilizzando il nostro <a href="https://wordpress.org/plugins/fastcomments/" target="_blank">plugin WordPress</a> allora non c'è codice da scrivere! Vai semplicemente alla pagina Admin del plugin, clicca su SSO Settings, e poi su Enable.

Questo ti porterà a una procedura guidata con un solo pulsante che creerà la tua chiave API, la invierà alla tua installazione WordPress e attiverà SSO. Abbiamo consolidato tutto in un solo clic per te.

Nota che se stai installando il plugin per la prima volta dovrai completare il processo di configurazione prima di vedere la pagina admin con il pulsante SSO Settings.

#### SSO WordPress - Moderatori

Nota che attualmente, affinché il badge "Moderator" appaia accanto ai tuoi moderatori quando commentano con il plugin FastComments per WordPress,
devono essere aggiunti anche come Moderatore nella dashboard di FastComments e avere la loro email verificata.

### Integrazioni Personalizzate

Per le integrazioni personalizzate, ci sono due opzioni.

### Opzione Uno - SSO Sicuro

Con l'SSO Sicuro, FastComments sa che l'utente che commenta, vota e legge i commenti è un utente reale sul tuo sito.

Finché crei un payload valido, l'utente avrà sempre un'esperienza di commento senza interruzioni.

Con l'SSO Sicuro, il payload SSO viene creato **lato server** utilizzando l'autenticazione HMAC e poi passato al widget sul **client**.

Con l'SSO Sicuro, l'account dell'utente è **completamente separato** dal resto della base utenti di FastComments. Questo significa che se abbiamo due partner,
la Società A e la Società B, ciascuna può avere un utente SSO con il nome utente "Bob".

#### Requisiti
- Una conoscenza di base dello sviluppo backend.
- Una conoscenza di base della gestione delle chiavi API segrete.
- Una conoscenza di base dello sviluppo di API o del rendering lato server.

#### Vantaggi
- Sicuro.
- Esperienza di commento senza interruzioni.

#### Svantaggi
- Richiede sviluppo backend.

#### Aggiornamento dei Dati Utente

Con l'SSO Sicuro, ogni volta che passi il payload dell'utente SSO, aggiorneremo il suo utente con le informazioni più recenti. Ad esempio, se
l'utente ha un nome utente `X`, e passi `Y` nel payload SSO, il suo nome utente diventerà `Y`.

Se desideri rimuovere valori utilizzando questo approccio, impostali su `null` (non `undefined`).

#### API SSO Sicuro

Forniamo anche un'API per interagire con gli utenti SSO. Vedi [la documentazione](/guide-api.html#sso-user-structure).

Nota che quando si utilizza l'SSO Sicuro, gli utenti vengono creati automaticamente dietro le quinte al caricamento della pagina. Non devi importare in blocco i tuoi utenti.

### Opzione Due - SSO Semplice

L'alternativa all'SSO Sicuro è semplicemente passare le informazioni dell'utente al widget dei commenti.

Fornire un'email con l'SSO Semplice non è richiesto, tuttavia senza di essa i loro commenti verranno mostrati come "Unverified".

<sup>Nota!</sup> A partire dall'inizio del 2022, i nomi utente con l'SSO Semplice non devono più essere unici su tutta FastComments.com.

Idealmente, l'SSO Semplice dovrebbe essere scelto solo quando si sviluppa su una piattaforma che non fornisce accesso al backend.

#### Requisiti
- Una conoscenza di base dello sviluppo client-side.
- Conoscere almeno l'email dell'utente.

#### Vantaggi
- Semplice.
- Tutta l'attività viene comunque verificata.
- L'utente non inserisce mai il proprio nome utente o email.

#### Svantaggi
- Meno sicuro dell'SSO Sicuro poiché il payload lato client potrebbe essere manipolato per diventare qualsiasi utente.

#### API SSO Semplice

Gli utenti creati automaticamente tramite il flusso SSO Semplice vengono memorizzati come oggetti `SSOUser`. Possono essere consultati e gestiti tramite l'API `SSOUser`. Vedi [la documentazione](/guide-api.html#sso-user-structure).