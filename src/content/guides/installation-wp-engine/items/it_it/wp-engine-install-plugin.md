Nell'amministrazione di WordPress, vai su `Plugins > Add Plugin`, cerca `FastComments`, clicca `Install Now` e poi `Activate`. Il plugin può anche essere scaricato da [wordpress.org](https://wordpress.org/plugins/fastcomments/) e caricato con `Plugins > Add Plugin > Upload Plugin`.

Dopo l'attivazione, clicca `FastComments` nel menu di amministrazione. La configurazione chiede se il tuo account si trova nell'UE, collega il sito a un account FastComments e può caricare i commenti WordPress esistenti del sito. Mantieni aperta la pagina di configurazione fino al termine del caricamento. Ogni passaggio della configurazione, così come la moderazione, le notifiche e l'SSO, è descritto nella [guida di WordPress](/guide-installation-wordpress.html).

#### Politiche sui plugin di WP Engine

FastComments non è presente nell'[elenco dei plugin non consentiti](https://wpengine.com/support/disallowed-plugins/) di WP Engine. WP Engine dichiara che questo elenco è l'unica fonte autorevole per i plugin non consentiti.

#### Requisiti di rete

Tutte le comunicazioni tra il plugin e FastComments sono in HTTPS in uscita dal server WordPress verso `fastcomments.com`, oppure `eu.fastcomments.com` per gli account UE. I commenti vengono sincronizzati nuovamente su WordPress tramite il polling di FastComments da parte del server WordPress, quindi FastComments non apre connessioni in entrata verso il sito.

La pagina di configurazione del plugin chiama route REST API riservate agli amministratori sul sito sotto `/wp-json/fastcomments/v1/api/`, richieste come `/index.php?rest_route=/fastcomments/v1/api/...`. Queste route accettano solo richieste da amministratori connessi.