Il widget invia le sue richieste ai server FastComments, quindi l'attività dei commenti non compare nelle statistiche di traffico o nei log di accesso del sito WP Engine. Viene riportata nel tuo account FastComments.

#### Misurare l'attività dei commenti

La [pagina Analytics](https://fastcomments.com/auth/my-account/analytics) riporta quanto segue per l'account:

- `Users Online`: il numero di visitatori che stanno attualmente visualizzando pagine che contengono il widget. Questo valore è in tempo reale.
- `Top Pages`: le pagine con più commenti. `Sort by users online` ordina invece l'elenco per visitatori attuali.
- `Page Loads`: il numero di volte in cui una pagina contenente il widget è stata aperta, per giorno.
- `Comments Left`: tutti i commenti pubblicati, per giorno, inclusi i commenti non approvati e lo spam.
- `Votes Left`: i voti sui commenti, per giorno.
- `Accounts Created`: i commentatori che hanno commentato sul sito per la prima volta, e i nuovi utenti SSO, per giorno.

Le metriche giornaliere hanno un ritardo fino a un minuto. Vedi [Site Analytics](/guide-analytics.html#analytics-site).

Confrontare `Comments Left` con `Page Loads` fornisce la quota di visualizzazioni degli articoli che generano un commento.

L'email di digest inviata ad amministratori e moderatori include anche il numero di nuovi commenti, commenti approvati, commenti spam e nuovi utenti per il periodo.

#### Mostrare l'attività sul sito

Il plugin sostituisce il conteggio dei commenti di WordPress mostrato accanto a ogni articolo negli elenchi di articoli con un conteggio proveniente da FastComments. I conteggi vengono caricati con una richiesta per pagina dopo il caricamento della pagina, quindi una pagina di archivio in cache mostra i conteggi attuali.

Tre widget elencano l'attività dell'intero sito. Ognuno è disponibile come shortcode e come widget in `Appearance > Widgets`:

- `[fastcomments_recent_comments]` elenca i commenti più recenti. Vedi [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` elenca gli articoli con l'attività di commenti più recente. Vedi [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` elenca gli articoli più commentati. Vedi [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Questi widget caricano il loro contenuto nel browser, quindi mostrano dati aggiornati sulle pagine servite dalla cache di pagine di WP Engine.

#### Riportare i commentatori

FastComments notifica i commentatori via email quando qualcuno risponde al loro commento o li menziona. I commentatori possono anche iscriversi a un articolo e ricevere i nuovi commenti immediatamente, in un digest orario o in un digest giornaliero. I commentatori autenticati vedono le notifiche sotto l'icona a forma di campanella nel widget. Vedi [Notifications](/guide-notifications.html).

Le email di notifica sono inviate da FastComments e non utilizzano la configurazione email del sito WordPress.

Nuovi commenti, voti e risposte appaiono in tempo reale per i visitatori che hanno l'articolo aperto, senza ricaricare la pagina.

#### Ridurre i passaggi per commentare

Quando l'opzione SSO del plugin è abilitata, i visitatori autenticati su WordPress possono commentare con il loro account WordPress senza creare un account separato. L'SSO è abilitato in `SSO Settings` nella pagina del plugin FastComments. Vedi [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) e le note sugli utenti autenticati nella sezione Page Cache di questa guida.

#### Sondaggi

Con `Enable Polls` attivato nelle impostazioni di personalizzazione del widget, un pulsante per i sondaggi viene aggiunto alla barra degli strumenti dei commenti. I risultati si aggiornano in tempo reale per chiunque stia visualizzando l'articolo. Vedi la [documentazione sui Sondaggi](/guide-polls.html).