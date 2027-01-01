#### Aggiornamento

Il plugin viene aggiornato sostituendo la sua directory nel repository. In un nuovo branch:

[inline-code-attrs-start title = 'Aggiornare il plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Esegui il push del branch e apri pull request come per la prima installazione. Il plugin rileva la nuova versione alla prima richiesta WordPress dopo il deployment e aggiorna le sue tabelle del database se necessario. La connessione a FastComments e le impostazioni del plugin vengono conservate.

Il pannello `Plugins` della VIP Dashboard elenca gli aggiornamenti disponibili per i plugin deployati ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Rimozione

La disattivazione del plugin rimuove il token di connessione dal database WordPress e rimuove dalla pianificazione l'evento di sincronizzazione. Questo codice viene eseguito solo quando il plugin viene disattivato dalla schermata `Plugins`. La rimozione della riga da `plugin-loader.php` non lo esegue, e il token e l'evento pianificato rimangono nel database.

Per rimuovere un plugin che è stato attivato nel codice:

1. Rimuovi la riga `wpcom_vip_load_plugin()` da `/client-mu-plugins/plugin-loader.php` ed esegui il deploy. Mantieni la directory `plugins/fastcomments`.
2. Nella schermata `Plugins`, clicca `Activate` sotto FastComments se il plugin è inattivo, poi clicca `Deactivate`.
3. Elimina la directory `plugins/fastcomments` dal repository ed esegui il deploy.

I commenti sincronizzati in WordPress rimangono nel database WordPress, e la sezione commenti del tema viene mostrata di nuovo. I commenti nel tuo account FastComments non vengono eliminati. Per copiare prima i commenti recenti in WordPress, esegui `Manually Sync` prima di rimuovere il plugin.