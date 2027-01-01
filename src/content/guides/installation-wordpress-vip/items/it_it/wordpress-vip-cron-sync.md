Il plugin copia nuovi commenti, modifiche ed eliminazioni da FastComments nel database di WordPress tramite un evento WP-Cron, `fastcomments_cron_hook`. La copia viene mantenuta per backup e per i plugin che leggono i commenti di WordPress. I commenti vengono mostrati ai visitatori da FastComments, quindi la pianificazione della sincronizzazione non influisce su ciò che i visitatori vedono.

#### Come WordPress VIP Esegue Cron

WordPress VIP esegue gli eventi WP-Cron con il plugin Cron Control. Un runner controlla gli eventi in scadenza ogni 30 secondi e li esegue in container separati da quelli che servono le richieste web. Le visualizzazioni di pagina non attivano cron e `wp-cron.php` è disabilitato ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

La sincronizzazione di FastComments utilizza le funzioni WP-Cron standard e non richiede alcuna configurazione di Cron Control. Viene eseguita secondo la pianificazione indipendentemente dal traffico del sito o dalla cache delle pagine.

#### Intervallo di Sincronizzazione

L'intervallo viene impostato con `Sync Interval` sotto `Advanced Settings` nella pagina del plugin FastComments:

- Ogni 24 ore (predefinito)
- Ogni ora
- Ogni 15 minuti
- Ogni 5 minuti

La documentazione di WordPress VIP afferma che gli eventi cron eseguiti più frequentemente di ogni 15 minuti [possono impattare significativamente le prestazioni del sito](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Utilizzare un intervallo di 15 minuti o superiore.

#### Caricamento Iniziale dei Commenti

Se la pagina di configurazione viene chiusa mentre i commenti esistenti sono in fase di caricamento, il caricamento continua tramite eventi una tantum sull'hook `fastcomments_send_comments_continue_hook`. Ogni evento invia commenti per circa 15 secondi e pianifica il successivo, fino a quando tutti i commenti non sono stati caricati.

#### Verifica dell'Evento di Sincronizzazione

Con VIP-CLI, è possibile elencare l'evento di sincronizzazione e la sua prossima esecuzione, oppure eseguirlo immediatamente:

[inline-code-attrs-start title = 'Verifica l\'evento di sincronizzazione di FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Su una rete multisito, aggiungere `--url=<site-url>` per selezionare il sito.

Una sincronizzazione può anche essere avviata dalla pagina del plugin FastComments con `Manually Sync`. L'evento termina senza sincronizzare in un ambiente in cui FastComments è in pausa, come descritto in [Environments and Data Sync](#wordpress-vip-environments).