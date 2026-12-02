Il codice viene aggiunto sull'ambiente Dev e distribuito su Test e Live. Ogni ambiente ha il proprio database, quindi il plugin o il modulo deve essere attivato e configurato su ogni ambiente.

#### WordPress

1. Imposta l'ambiente Dev sulla modalità di connessione SFTP, installa il plugin FastComments da `Plugins > Add New` nella dashboard WordPress del sito Dev, e committa la modifica nella Pantheon Site Dashboard.
2. Distribuisci il codice su Test e Live, e attiva il plugin su Live.
3. Esegui la configurazione di FastComments su Live.
4. Facoltativamente, scegli `Every hour` come `Sync Interval` nelle `Advanced Settings` del plugin. Pantheon Cron esegue WP-Cron una volta all'ora.

#### Drupal

1. In un clone locale del repository del sito, esegui `composer require drupal/fcom`, committa `composer.json` e `composer.lock`, e fai push su Dev.
2. Abilita il modulo con `terminus drush <site>.dev -- en fastcomments -y`, e configuralo su `/admin/config/content/fastcomments`.
3. Distribuisci il codice su Test e Live, quindi abilita e configura il modulo su ogni ambiente.

#### Entrambi

Aggiungi il dominio personalizzato del sito e i domini `pantheonsite.io` che utilizzi nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains). Non è necessario modificare alcuna impostazione del Global CDN.