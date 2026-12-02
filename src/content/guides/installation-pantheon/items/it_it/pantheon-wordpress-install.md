Su Pantheon, il codice può essere aggiunto o modificato solo nell'ambiente Dev (e negli ambienti Multidev). Test e Live ricevono il codice tramite deploy, e il loro codice è di sola lettura. L'installazione di un plugin dalla dashboard di WordPress funziona solo su Dev in modalità di connessione SFTP. Se WordPress chiede le credenziali FTP, l'ambiente o la modalità di connessione è errata.

#### Installazione su Dev

1. Nella Site Dashboard di Pantheon, apri la scheda `Dev`, seleziona `Code` e imposta la modalità di connessione su `SFTP`.
2. Clicca su `Site Admin` per aprire la dashboard di WordPress di Dev.
3. Vai su `Plugins > Add New`, cerca `FastComments` e clicca su `Install Now`.
4. Torna alla Site Dashboard, controlla le modifiche in sospeso, inserisci un messaggio di commit e clicca su `Commit`.

Il plugin è disponibile anche su [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). I siti basati sull'upstream `wordpress-composer-managed` di Pantheon aggiungono i plugin con Composer, dal mirror di WordPress.org configurato nel `composer.json` del sito (WPackagist o WP Packages).

#### Deploy su Test e Live

1. Apri la scheda `Test`, seleziona `Deploys` e clicca su `Deploy Code from Development to Test Environment`.
2. Apri la scheda `Live`, seleziona `Deploys` e clicca su `Deploy Code from Test to Live Environment`.

L'attivazione del plugin è memorizzata nel database, e ogni ambiente ha il proprio database. Attiva il plugin su ogni ambiente in cui vuoi FastComments, da `Plugins` nella dashboard di WordPress di quell'ambiente.

Gli stessi passaggi con Terminus:

[inline-code-attrs-start title = 'Installazione e deploy con Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Esecuzione della configurazione su Live

Clicca su `FastComments` nella navigazione a sinistra di WordPress del sito Live e segui i passaggi di configurazione. Il database Live contiene i commenti attuali del sito, quindi esegui la configurazione lì per caricarli su FastComments. La configurazione è descritta nella [guida WordPress](/guide-installation-wordpress.html).

#### Requisiti di rete

Tutte le richieste effettuate dal plugin sono richieste HTTPS in uscita da Pantheon verso `fastcomments.com`, oppure verso `eu.fastcomments.com` per gli account UE. Le route REST del plugin sotto `/wp-json/fastcomments/v1/api/` sono utilizzate dalle pagine di amministrazione del plugin e richiedono un amministratore.