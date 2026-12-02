Il plugin copia i commenti da FastComments nel database di WordPress tramite un evento WP-Cron, `fastcomments_cron_hook`. La copia viene mantenuta per backup e per i plugin che leggono i commenti di WordPress. I commenti vengono mostrati ai visitatori da FastComments, quindi la pianificazione della sincronizzazione non influisce su ciò che i visitatori vedono.

#### Intervallo di sincronizzazione

Scegli la frequenza di esecuzione della sincronizzazione con l'impostazione `Sync Interval` nella pagina `Advanced Settings` del plugin:

- Ogni 24 ore (predefinito)
- Ogni ora
- Ogni 15 minuti
- Ogni 5 minuti

#### Come Pantheon esegue WP-Cron

L'upstream WordPress di Pantheon disabilita WP-Cron sulle richieste di pagina. Pantheon Cron esegue invece `wp cron event run --due-now` una volta all'ora su ogni ambiente. Non viene eseguito sugli ambienti inattivi che sono stati spenti, e l'esecuzione di un cron può durare al massimo 180 secondi ([Documentazione Pantheon: Cron per WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Gli intervalli `Every 24 hours` e `Every hour` vengono eseguiti come pianificato con Pantheon Cron. Gli intervalli `Every 15 minutes` e `Every 5 minutes` vengono eseguiti al massimo una volta all'ora, a meno che un servizio esterno non chiami il cron del sito. Per eseguire il cron più frequentemente, la documentazione di Pantheon descrive come disabilitare WP-Cron in `wp-config.php` sopra il `require_once` per `wp-config-pantheon.php`, e chiamare `https://example.com/wp-cron.php?doing_wp_cron` da un servizio cron esterno, ad esempio ogni 15 minuti.

Su WordPress Multisite, Pantheon Cron è disabilitato per impostazione predefinita e il WP-Cron standard viene eseguito sulle richieste di pagina.

#### Caricamento iniziale dei commenti

Durante la configurazione, il plugin carica i commenti WordPress esistenti in FastComments mentre la pagina di configurazione è aperta. Se la pagina di configurazione viene chiusa prima del completamento del caricamento, il caricamento continua tramite eventi WP-Cron una tantum, che su Pantheon vengono eseguiti con Pantheon Cron una volta all'ora. Mantieni aperta la pagina di configurazione fino al completamento del caricamento.

#### Esecuzione manuale della sincronizzazione

La sincronizzazione può essere avviata in qualsiasi momento dalla dashboard del plugin con `Manually Sync`, come descritto nella [guida WordPress](/guide-installation-wordpress.html). Con Terminus, esegui gli eventi WP-Cron in scadenza di un ambiente:

[inline-code-attrs-start title = 'Esegui gli eventi cron in scadenza con Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]