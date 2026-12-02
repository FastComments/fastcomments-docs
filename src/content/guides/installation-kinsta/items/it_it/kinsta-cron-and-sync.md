Il plugin copia i commenti da FastComments nel database di WordPress tramite un evento WP-Cron, `fastcomments_cron_hook`. La copia viene mantenuta per i backup e per i plugin che leggono i commenti di WordPress. I commenti vengono mostrati ai visitatori da FastComments, quindi la pianificazione della sincronizzazione non influisce su ciò che i visitatori vedono.

#### Intervallo di sincronizzazione

Scegli la frequenza di esecuzione della sincronizzazione con l'impostazione `Sync Interval` nella pagina `Advanced Settings` del plugin:

- Ogni 24 ore (predefinito)
- Ogni ora
- Ogni 15 minuti
- Ogni 5 minuti

#### Come Kinsta esegue WP-Cron

Kinsta esegue un cron job sul server su ogni sito che utilizza WP-Cron ogni 15 minuti ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress esegue anche WP-Cron durante le richieste di pagina che raggiungono WordPress, a meno che `DISABLE_WP_CRON` non sia impostato su `true` in `wp-config.php`. Le pagine servite dalla cache di pagina di Kinsta non raggiungono WordPress.

Con il cron del server, gli intervalli giornaliero, orario e di 15 minuti vengono eseguiti come pianificato senza ulteriori configurazioni. L'intervallo di 5 minuti viene eseguito solo con la stessa frequenza di WP-Cron. Il supporto di Kinsta può ridurre l'intervallo del cron del server per un sito, e l'intervallo minimo consentito da Kinsta per i cron job del server è di 5 minuti ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Caricamento iniziale dei commenti

Durante la configurazione, il plugin carica i commenti WordPress esistenti in FastComments mentre la pagina di configurazione è aperta. Se la pagina di configurazione viene chiusa prima del completamento del caricamento, il caricamento continua tramite eventi WP-Cron una tantum, quindi avanza ogni volta che WP-Cron viene eseguito: ogni 15 minuti tramite il cron del server di Kinsta, o prima in caso di richieste che raggiungono WordPress. Mantieni aperta la pagina di configurazione fino al completamento del caricamento.

#### Esecuzione manuale della sincronizzazione

La sincronizzazione può essere avviata in qualsiasi momento dalla dashboard del plugin con `Manually Sync`, come descritto nella [guida WordPress](/guide-installation-wordpress.html). Tramite SSH, WP-CLI può eseguire l'evento direttamente:

[inline-code-attrs-start title = 'Eseguire la sincronizzazione di FastComments con WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]