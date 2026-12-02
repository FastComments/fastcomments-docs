Il plugin copia nuovi commenti, modifiche ed eliminazioni da FastComments nel database di WordPress tramite un evento WP-Cron, `fastcomments_cron_hook`. L'intervallo viene impostato con `Sync Interval` sotto `Advanced Settings` nella pagina del plugin FastComments: ogni 24 ore (predefinito), ogni ora, ogni 15 minuti o ogni 5 minuti. Un'importazione iniziale di un gran numero di commenti continua inoltre in background tramite eventi WP-Cron una tantum.

#### Come Pagely esegue WP-Cron

Su Pagely, WP-Cron non viene eseguito al caricamento delle pagine. Un cron a livello di server esegue le attività pianificate di WordPress ogni tre minuti per impostazione predefinita sui piani VPS, e l'intervallo può essere modificato ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). La sincronizzazione di FastComments viene eseguita secondo programma, indipendentemente dal fatto che le pagine siano servite dalla cache, con un ritardo massimo di circa tre minuti rispetto all'orario previsto. Non è necessaria alcuna modifica alla configurazione.

La dashboard di WordPress potrebbe mostrare un avviso che indica che `DISABLE_WP_CRON` è impostato su true e che le attività pianificate non sono in esecuzione. Pagely documenta questo avviso come comportamento previsto: le attività pianificate vengono invece eseguite dal cron del server ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Verifica dell'evento di sincronizzazione

Tramite SSH, elenca l'evento di sincronizzazione e la sua prossima esecuzione con WP-CLI, oppure eseguilo immediatamente:

[inline-code-attrs-start title = 'Verifica dell\'evento di sincronizzazione di FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Una sincronizzazione può anche essere avviata dalla pagina del plugin FastComments con `Manually Sync`.