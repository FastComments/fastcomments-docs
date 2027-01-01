Su WordPress VIP, i plugin non possono essere installati, aggiornati o eliminati dall'amministrazione di WordPress. Vengono aggiunti effettuando il commit dei loro file nella directory `/plugins` del repository wpcomvip dell'applicazione ([Aggiungere un plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP richiede una pull request separata per ogni plugin.

Ogni ambiente effettua il deploy da un branch del repository. Il branch è mostrato nel VIP Dashboard sotto `Code > Repository Management` per l'ambiente selezionato. Nei comandi seguenti, sostituire `<repository>` con il nome del repository e `<non-production-branch>` con il branch che effettua il deploy su un ambiente non di produzione:

[inline-code-attrs-start title = 'Aggiungere il plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

L'archivio è la release attuale da [wordpress.org](https://wordpress.org/plugins/fastcomments/). Si scompatta in `plugins/fastcomments`, e il file principale del plugin è `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Aprire una pull request da `add/fastcomments` verso il branch non di produzione. Unendola, il codice viene distribuito in quell'ambiente. Dopo il test, aprire una seconda pull request da `add/fastcomments` verso il branch che effettua il deploy in produzione.

Questi passaggi si applicano agli ambienti che utilizzano Default Deployment. Un ambiente che utilizza Custom Deployment effettua il deploy del codice da un altro repository. In tal caso, aggiungere il plugin alla directory `/plugins` di quel repository.

#### Filesystem

I container applicativi su WordPress VIP sono di sola lettura, e i plugin che scrivono file nel filesystem locale non funzionano senza modifiche ([Incompatibilità dei plugin](https://docs.wpvip.com/plugins/incompatibilities/)). Il plugin FastComments non scrive file. Memorizza le sue impostazioni come opzioni di WordPress e il suo stato di sincronizzazione in due tabelle del database, `fastcomments_comment_ids` e `fastcomments_event_ids`, con il prefisso delle tabelle del sito.

#### Richieste in uscita

Tutte le comunicazioni tra il plugin e FastComments sono richieste HTTPS in uscita dal server WordPress verso `fastcomments.com`, o `eu.fastcomments.com` per gli account UE, tramite la WordPress HTTP API. FastComments non apre connessioni in entrata verso il sito.

Il plugin invia queste richieste durante la configurazione, quando viene eseguita la sincronizzazione, quando un amministratore utilizza le impostazioni di sincronizzazione e SSO del plugin e, con SSO abilitato, quando un utente WordPress viene creato o modificato. Non invia richieste a FastComments durante il rendering di un post. Il browser del visitatore carica i commenti.