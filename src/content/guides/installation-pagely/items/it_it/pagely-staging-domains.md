Il widget FastComments si carica solo sui domini elencati nella [pagina di configurazione dei domini](https://fastcomments.com/auth/my-account/configure-domains) del tuo account. Aggiungi ogni dominio su cui il sito viene aperto, inclusi i nomi host di produzione, staging e anteprima.

#### URL di anteprima

Un'app senza un dominio principale viene servita su un sottodominio `*.pressdns.com` in modalità anteprima, e tutta la caching è disabilitata sugli URL di anteprima ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Per testare FastComments su un URL di anteprima, aggiungi quel nome host nella pagina di configurazione dei domini.

#### Siti di Staging

Un sito di staging Pagely è un'app separata con il proprio dominio principale, tipicamente un sottodominio come `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Aggiungi il dominio di staging nella pagina di configurazione dei domini.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copia sia i file che il database, quindi un sito di staging clonato dalla produzione mantiene le impostazioni del plugin FastComments. Il sito di staging utilizza quindi lo stesso account FastComments e carica gli stessi thread di commenti della produzione, perché il plugin identifica ogni thread tramite l'ID del post WordPress. I commenti pubblicati in staging appaiono sul sito di produzione. Rimuovi i commenti di test dalla pagina di moderazione di FastComments dopo il test.

Il database copiato contiene anche il token che collega il plugin a FastComments, quindi il sito di staging esegue la propria sincronizzazione dei commenti con lo stesso account. Disattiva il plugin in staging quando non è in fase di test. Disattivandolo, il token viene rimosso dal database di staging e la sincronizzazione viene interrotta lì. Questo non modifica il sito di produzione.

#### Alias di dominio

Se il sito risponde su domini aggiuntivi aggiunti in Atomic nella scheda `Domains` dell'app ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), come `www.example.com`, aggiungi anche ogni alias nella pagina di configurazione dei domini.