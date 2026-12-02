I siti Kinsta utilizzano il programma di installazione standard dei plugin di WordPress. MyKinsta può aggiornare, attivare e disattivare i plugin già installati, ma i nuovi plugin vengono installati da WordPress.

#### Installazione da WordPress

1. Accedi alla dashboard di WordPress del sito.
2. Vai a `Plugins > Add New` e cerca `FastComments`.
3. Fai clic su `Install Now`, quindi su `Activate`.

Il plugin può anche essere scaricato da [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) e caricato tramite `Plugins > Add New > Upload Plugin`.

FastComments non è presente nell'[elenco dei plugin vietati e incompatibili di Kinsta](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), quindi Kinsta non blocca l'installazione.

#### Esecuzione della configurazione

Fai clic su `FastComments` nella navigazione a sinistra di WordPress e segui i passaggi di configurazione. La configurazione crea o collega il tuo account FastComments, chiede se l'account è ospitato nell'UE e può caricare i commenti WordPress esistenti. I passaggi sono descritti nella [guida di WordPress](/guide-installation-wordpress.html).

Esegui la configurazione nell'ambiente live, che contiene i commenti attuali del sito. Consulta `Staging Environments and Domains` prima di effettuare test su un ambiente di staging Kinsta.

#### Requisiti di rete

Tutte le richieste effettuate dal plugin sono richieste HTTPS in uscita dal server Kinsta verso `fastcomments.com`, oppure verso `eu.fastcomments.com` per gli account UE. Le route REST del plugin sotto `/wp-json/fastcomments/v1/api/` sono utilizzate dalle pagine di amministrazione del plugin e richiedono un amministratore. Non sono necessarie regole firewall in entrata o modifiche alla configurazione di Kinsta.