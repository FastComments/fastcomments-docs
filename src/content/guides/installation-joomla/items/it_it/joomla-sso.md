Con SSO, o single sign-on, gli utenti che hanno effettuato l'accesso al tuo sito Joomla commentano con il loro account Joomla. Non ci sono account separati da creare né sincronizzazioni utenti da eseguire. Le impostazioni si trovano nella scheda **Single Sign-On** del plugin.

<div class="screenshot white-bg">
    <div class="title">Impostazioni Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Impostazioni Single Sign-On" />
</div>

## Modalità SSO

### None

L'impostazione predefinita. I visitatori commentano come ospiti o con un account FastComments.

### Secure

Firma l'identità di ogni utente con il tuo API Secret utilizzando [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), così FastComments può verificarla. Questa è l'unica modalità che impedisce a un visitatore di pubblicare commenti come un altro utente, ed è la modalità consigliata una volta impostato l'API Secret. Finché non viene inserito un API Secret, Secure funziona come None, quindi il widget non chiede mai agli utenti connessi di effettuare di nuovo l'accesso.

### Simple

Passa a FastComments il nome, l'email e l'avatar dell'utente senza firma. Non è necessario alcun API Secret.

## Altre impostazioni

| Impostazione | Descrizione |
|---|---|
| **Commenter Name** | Mostra il **Nome** o lo **Username** di Joomla sui commenti. |
| **Gravatar Avatars** | Usa il Gravatar di ogni utente come avatar. L'URL del Gravatar contiene un hash dell'indirizzo email dell'utente. |

I Super User di Joomla vengono passati a FastComments come amministratori, così possono moderare direttamente dal widget dei commenti. I link di accesso e disconnessione del widget portano alla pagina di login di Joomla e all'attività di logout, e riportano l'utente all'articolo.

<sup>(Opzionale)</sup> Aggiungi i tuoi amministratori a [Users & Administrators](https://fastcomments.com/auth/my-account/users) e i moderatori a [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) per abilitare il tracciamento delle statistiche per loro.

## Modifica dei dati utente

Prima che i dati utente vengano firmati, il plugin lancia l'evento `onFastCommentsUserData`. Un plugin può modificare i dati, ad esempio per aggiungere un `displayLabel` o impostare `isModerator` per un gruppo di utenti. Gli argomenti dell'evento sono `subject` (l'utente Joomla), `userData` e `mode` (`secure` o `simple`). Il [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) contiene un esempio di plugin.

Per informazioni su come funziona in generale l'SSO, consulta la [sezione SSO](/guide-customizations-and-configuration.html#sso) della documentazione sulle personalizzazioni.