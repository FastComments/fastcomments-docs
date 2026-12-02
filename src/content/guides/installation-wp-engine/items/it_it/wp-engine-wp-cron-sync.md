Il plugin copia nuovi commenti, modifiche ed eliminazioni da FastComments nel database di WordPress tramite un evento WP-Cron, `fastcomments_cron_hook`. L'intervallo viene impostato con `Sync Interval` sotto `Advanced Settings` nella pagina del plugin FastComments: ogni 24 ore (il valore predefinito), ogni ora, ogni 15 minuti o ogni 5 minuti. Una grande importazione iniziale di commenti continua anche in background tramite eventi WP-Cron una tantum.

#### Comportamento predefinito di WP-Cron

Per impostazione predefinita, WP-Cron controlla gli eventi in scadenza al caricamento di una pagina, quindi gli eventi vengono eseguiti solo quando il sito riceve traffico. WP Engine documenta il basso traffico come la causa più comune per cui un evento perde la sua ora pianificata ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Le visualizzazioni di pagina servite dalla cache delle pagine non vengono elaborate da PHP e non attivano WP-Cron, quindi su un sito in cui la maggior parte del traffico anonimo è in cache, la sincronizzazione di FastComments può avvenire dopo l'intervallo selezionato.

#### Abilitazione di Alternate Cron

Alternate Cron di WP Engine è un servizio sul server che richiede `wp-cron.php` ogni minuto ed esegue gli eventi in scadenza. Abilitalo per ogni ambiente in cui il plugin è attivo:

1. Nel WP Engine User Portal, vai alla pagina `Sites` e seleziona l'ambiente.
2. Fai clic su `Utilities` nel menu a sinistra. Potresti dover espandere il menu a discesa `Advanced`.
3. Attiva l'interruttore `Alternate cron`.

Alternate Cron imposta `define( 'DISABLE_WP_CRON', true );` nel `wp-config.php` dell'ambiente. Aggiungere manualmente quella riga non abilita Alternate Cron.

Alternate Cron funziona con la protezione tramite password di WP Engine. Non funziona su ambienti protetti con altri metodi, come l'autenticazione di base, perché `wp-cron.php` deve rimanere accessibile pubblicamente. WP-Cron inoltre non funziona su siti protetti da autenticazione di base.

#### Verifica dell'evento di sincronizzazione

Tramite SSH, elenca l'evento di sincronizzazione e la sua prossima esecuzione con WP-CLI, oppure eseguilo immediatamente:

[inline-code-attrs-start title = 'Verifica dell\'evento di sincronizzazione di FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Una sincronizzazione può anche essere avviata dalla pagina del plugin FastComments con `Manually Sync`.