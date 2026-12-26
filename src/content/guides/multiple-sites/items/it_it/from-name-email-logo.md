A volte FastComments deve inviare email ai tuoi utenti, soprattutto se non stai utilizzando Secure SSO.

Esempi di ciò includono la verifica dell'account o dell'attività quando un utente commenta per la prima volta. FastComments
invierà inoltre notifiche per le risposte ai loro commenti.

Quando FastComments invia email ai tuoi utenti, utilizzeremo un Nome Mittente ed Email predefiniti di `FastComments Robot` e `noreply@fastcomments.com`.

Utilizzeremo anche il nostro logo nel piè di pagina di queste email.

Se hai FastComments Flex, Pro o Unlimited, tutto ciò può essere personalizzato su base per-dominio tramite la "Pagina I Miei Domini":

[app-screenshot-start url='/auth/my-account/configure-domains'; selector = '.content form'; alt='Modulo di impostazioni email per dominio con i campi Nome Mittente, Email Mittente e caricamento del logo'; title='Personalizzazione di Nome Mittente, Email e Logo' app-screenshot-end]

Quando personalizzi il logo mostrato nelle email, assicurati che la dimensione che stai caricando sia la stessa dimensione che desideri mostrare nel piè di pagina dell'email.

### Quando Personalizzi il `From Domain`

Se personalizzi il `From Domain`, i fornitori e i client di email devono sapere che FastComments è autorizzato a inviare email per tuo conto. In caso contrario,
definire il `From Domain` senza seguire i passaggi seguenti probabilmente comporterà l'invio delle email nello spam.

#### 1. Configura SPF

Per consentire a FastComments di inviare email in modo sicuro come il tuo dominio, assicurati di aggiungere un record SPF che ce lo permetta.

Assicurati che ci siano record SPF per consentire a `mail.fastcomments.com` e `sib.fastcomments.com` di inviare posta come il tuo dominio.

Altre informazioni su come fare si trovano qui: https://mailtrap.io/blog/multiple-spf-records/

#### 2. Configura DKIM

Oltre a SPF, dovresti configurare DKIM. Una volta che la tua configurazione DNS è pronta, puoi fare clic su "Show Advanced" nella pagina di configurazione dei domini
per mostrare le impostazioni DKIM per dominio.

Puoi anche [invocare l'API](/guide-api.html#domain-config-structure) per impostare la configurazione DKIM.

### Link di Disiscrizione

Quando utilizzi SSO, le funzionalità di disiscrizione utilizzate nelle email e nelle notifiche possono essere personalizzate [tramite l'API DomainConfigs](/guide-api.html#domain-config-structure).

### Offuscamento dei Link nelle Email

Se la reputazione del dominio del tuo sito sta causando l'arrivo delle email di notifica nello spam, puoi instradare i pulsanti "visualizza commento" attraverso `fastcomments.com` invece di collegarti direttamente alla tua pagina. I fornitori di caselle di posta valutano ogni link nel corpo dell'email in base alla reputazione della destinazione, quindi quando il tuo dominio viene segnalato, i link diretti contribuiscono allo spam score indipendentemente da quanto sia pulita la tua configurazione di invio.

Abilita questa opzione sotto "Show Advanced" nella pagina I Miei Domini, nella sezione "Email Link Obfuscation". L'impostazione è per dominio.

Quando è abilitato, i link nelle email di menzione, risposta, nuovo commento, pagina sottoscritta, commento del profilo e digest vengono riscritti in token brevi che reindirizzano alla pagina originale al clic. La destinazione è vincolata al tuo tenant: il reindirizzamento inoltra solo a URL il cui host corrisponde a uno dei tuoi domini configurati, e i token scadono automaticamente dopo 30 giorni.

L'esperienza dopo il clic rimane invariata. I lettori arrivano comunque sulla tua pagina con il commento visualizzato.