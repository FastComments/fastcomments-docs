#### Domini Kinsta

FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi ogni dominio da cui il sito viene servito:

- Il dominio personalizzato del sito, ad esempio `example.com`.
- Il dominio temporaneo, `sitename.kinsta.cloud`, se visitatori o tester lo utilizzano. È elencato in MyKinsta nella pagina `Domains` del sito.
- I domini degli ambienti di staging, se testi FastComments in staging. Gli ambienti di staging standard utilizzano `stg-sitename-environmentname.kinsta.cloud` e gli ambienti di staging premium utilizzano `env-sitename-environmentname.kinsta.cloud`. Gli ambienti di staging più vecchi potrebbero utilizzare `staging-sitename.kinsta.cloud`.

#### Ambienti di Staging

Un ambiente di staging Kinsta è una copia del sito live. La cache full-page di Kinsta è disabilitata in staging per impostazione predefinita, e i cron job del server dell'ambiente live non sono attivi in staging ([Documentazione Kinsta: Ambienti di Staging](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Quando un ambiente di staging viene creato da un sito live che esegue già FastComments, il database copiato include le impostazioni del plugin e il token che lo collega al tuo account FastComments.

Il plugin identifica il thread dei commenti di un post tramite il suo ID post, non tramite dominio. Un post su una copia di staging del sito mostra lo stesso thread di commenti del post sul sito live, e i commenti pubblicati in staging appaiono sul sito live. Elimina i commenti di test nella dashboard di moderazione di FastComments.

Il token copiato consente al sito di staging di eseguire la propria sincronizzazione dei commenti con lo stesso account. Disattiva il plugin in staging quando non è in fase di test. Disattivandolo, il token viene rimosso dal database di staging e la sincronizzazione viene interrotta lì. Ciò non modifica il sito live.

#### Push dello Staging sul Live

Kinsta può effettuare il push dei file, del database o di entrambi dallo staging al live. Effettuare il push del database sostituisce il database live, e i commenti e le altre modifiche apportate sul sito live dopo la creazione dell'ambiente di staging vanno perdute.

Per spostare il plugin FastComments dallo staging al live, effettua il push solo di `Files`, quindi attiva il plugin ed esegui la configurazione di FastComments sul sito live. Eseguendo la configurazione sul live, i commenti attuali del sito live vengono caricati.