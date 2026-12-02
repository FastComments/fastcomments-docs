#### Domini della Piattaforma

Ogni ambiente Pantheon è servito su un dominio della piattaforma:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi il dominio personalizzato del sito Live e ogni dominio della piattaforma su cui visualizzi il sito con FastComments abilitato.

#### Codice e Contenuti tra gli Ambienti

Il codice passa da Dev a Test a Live tramite deploy. I contenuti si spostano in giù: ogni ambiente ha il proprio database e i propri file, e Test e Dev possono essere aggiornati con una copia del database di Live. Il plugin o modulo FastComments deve quindi essere attivato o abilitato su ogni ambiente, e le sue impostazioni sono memorizzate per ogni ambiente.

Quando Test o Dev riceve una copia del database di Live, la copia include le impostazioni di FastComments salvate su Live.

#### Thread di Commenti su Dev e Test

Il thread di commenti di una pagina è identificato dall'ID del contenuto, non dal dominio. Il plugin WordPress utilizza l'ID del post, e il modulo Drupal utilizza `drupal-<entity type>-<entity ID>` a meno che il campo non imposti un identificatore personalizzato. Quando Dev o Test ha una copia del database di Live e utilizza lo stesso account FastComments, un post su Dev o Test mostra lo stesso thread di commenti di Live, e i commenti pubblicati lì appaiono su Live. Elimina i commenti di test nella dashboard di moderazione di FastComments.

Su WordPress, il database copiato contiene anche il token che collega il plugin a FastComments, quindi il sito Dev o Test esegue la propria sincronizzazione dei commenti con lo stesso account. Disattiva il plugin su Dev e Test quando non è in fase di test. La disattivazione rimuove il token dal database di quell'ambiente e interrompe la sincronizzazione lì. Non modifica Live.

#### Ambienti in Sospensione

Pantheon Cron non viene eseguito sugli ambienti inattivi che sono stati arrestati. Su WordPress, la sincronizzazione del plugin non viene eseguita su un ambiente mentre è arrestato. Il widget non dipende da cron.