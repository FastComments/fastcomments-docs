Un oggetto `DomainConfig` rappresenta la configurazione per un dominio di un tenant.

La struttura dell'oggetto `DomainConfig` è la seguente:

[inline-code-attrs-start title = 'Struttura della Configurazione del Dominio'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfig {
    /** Un dominio, non un URL, come "fastcomments.com" o "www.example.com". Il sottodominio può essere incluso se si desidera limitare a un sottodominio. Massimo 1000 caratteri. **/
    domain: string
    /** Il From-Name utilizzato quando si inviano email. **/
    emailFromName?: string
    /** Il From-Email utilizzato quando si inviano email. Assicurarsi che SPF sia configurato per consentire a mail.fastcomments.com di inviare email come il dominio usato in questo attributo. **/
    emailFromEmail?: string
    /** READONLY. Quando l'oggetto è stato creato. **/
    createdAt: string
    /** Il logo relativo a questo dominio. Utilizzato nelle email. Usare HTTPS. **/
    logoSrc?: string
    /** Un logo più piccolo relativo a questo dominio. Usare HTTPS. **/
    logoSrc100px?: string
    /** L'URL di disiscrizione utilizzato nel piè di pagina di ogni email inviata. Deve essere https, su uno dei domini configurati o su un sottodominio di uno di questi. Supporta una variabile "[userId]". Gli utenti SSO vengono collegati direttamente ad esso. Gli altri utenti vengono prima disiscritti da FastComments, poi reindirizzati ad esso. Vedere "Per la Personalizzazione delle Email" di seguito. **/
    footerUnsubscribeURL?: string
    /** Gli header utilizzati in ogni email inviata. Utile, ad esempio, per impostare header relativi alla disiscrizione per migliorare la consegna. Una voce List-Unsubscribe supporta una variabile "[userId]" e viene utilizzata solo per gli utenti SSO. **/
    emailHeaders?: Record<string, string>
    /** Disabilita tutti i link di disiscrizione. Non consigliato, potrebbe danneggiare i tassi di consegna. **/
    disableUnsubscribeLinks?: boolean
    /** Configurazione DKIM. **/
    dkim?: DomainConfigDKIM
}
[inline-code-end]

[inline-code-attrs-start title = 'Struttura della Configurazione DKIM'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
interface DomainConfigDKIM {
    /** Il nome di dominio nel vostro record DKIM. **/
    domainName: string
    /** Il selettore della chiave DKIM da utilizzare. **/
    keySelector: string
    /** La chiave pubblica, in formato PEM. Restituita nelle risposte GET. **/
    publicKey: string
    /** @deprecated Non più restituita nelle risposte API. Accettata in scrittura per compatibilità con le versioni precedenti. **/
    privateKey?: string
}
[inline-code-end]

### Per l'Autenticazione

La Configurazione del Dominio viene utilizzata per determinare quali siti possono ospitare il widget FastComments per il vostro account. Questa è una forma base
di autenticazione, il che significa che l'aggiunta o la rimozione di qualsiasi Configurazione del Dominio può influire sulla disponibilità della vostra installazione FastComments
in produzione.

Non rimuovere o aggiornare la proprietà `domain` di una `Configurazione del Dominio` per un dominio attualmente in uso, a meno che non si intenda disabilitare quel dominio.

Questo ha lo stesso comportamento della rimozione di un dominio da [/auth/my-account/configure-domains](https://fastcomments.com/auth/my-account/configure-domains).

Si noti inoltre che la rimozione di un dominio dall'interfaccia `My Domains` rimuoverà anche qualsiasi configurazione corrispondente per quel dominio che possa essere stata aggiunta tramite questa interfaccia.

### Per la Personalizzazione delle Email

Il link di disiscrizione nel piè di pagina delle email, e la funzionalità di disiscrizione con un clic offerta da molti client di posta, possono essere configurati tramite questa API definendo rispettivamente `footerUnsubscribeURL` e `emailHeaders`.

`footerUnsubscribeURL` può anche essere impostato senza l'API, nella pagina [My Domains](https://fastcomments.com/auth/my-account/configure-domains) sotto **Show Advanced Options**, nella sezione **Unsubscribe Page** per ciascun dominio.

`footerUnsubscribeURL` deve essere un URL `https://` il cui host è uno dei vostri domini configurati, o un sottodominio di uno di questi. Ad esempio, se `example.com` è configurato, sia `https://example.com/unsubscribed` che `https://www.example.com/unsubscribed` sono consentiti. Altri URL vengono rifiutati con il codice di errore `footer-unsubscribe-url-invalid`.

Il comportamento di `footerUnsubscribeURL` dipende dall'utente che riceve l'email:

- **Gli utenti SSO** vengono collegati direttamente al vostro URL, con `[userId]` sostituito dal loro id utente SSO. Il vostro sito è responsabile della loro disiscrizione, ad esempio impostando `optedInNotifications` a `false` sull'`SSOUser` tramite l'API.
- **Tutti gli altri utenti**, come i commentatori ospiti, vengono prima collegati a FastComments, perché solo FastComments può verificare la richiesta per loro. FastComments li disiscrive da tutte le email di notifica dei commenti e poi li reindirizza al vostro URL, in modo che possiate mostrare la conferma sul vostro sito. Non è necessario effettuare l'accesso. Se il link è scaduto, FastComments mostra la propria pagina di errore invece di reindirizzare.

La disiscrizione con un clic dai client di posta continua a funzionare per ogni utente. Gli utenti che non sono utenti SSO ricevono sempre gli header `List-Unsubscribe` e `List-Unsubscribe-Post` di FastComments, anche se `emailHeaders` ne definisce di propri, poiché il vostro endpoint non ha modo di verificare le loro richieste. I client di posta inviano le richieste con un clic in background, quindi queste non vengono mai reindirizzate.

### Per DKIM

Dopo aver definito i vostri record DNS DKIM, è sufficiente aggiornare il DomainConfig con la vostra configurazione DKIM utilizzando la struttura definita. 