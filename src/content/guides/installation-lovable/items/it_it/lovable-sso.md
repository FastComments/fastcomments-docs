Se i visitatori accedono alla tua app Lovable, Secure SSO consente loro di commentare con il loro account dell'app. L'elemento `CommentWidget` riceve quindi anche una prop `sso` che contiene dati firmati sull'utente. Il formato è descritto nella [documentazione di Secure SSO](/guide-customizations-and-configuration.html#sso-secure).

La firma è un hash HMAC-SHA256 creato con il tuo [segreto API di FastComments](https://fastcomments.com/auth/my-account/api-secret). Deve essere creato in codice lato server:

- Le app Lovable più recenti, che usano TanStack Start, eseguono il codice server come server functions all'interno dell'app.
- Le app React e Vite più vecchie eseguono il codice server come edge functions.

Non inserire il segreto API in un componente, in qualsiasi altro codice eseguito nel browser o in un messaggio nella chat del progetto. Aggiungilo in Lovable sotto `More` → `Secrets`. Non memorizzarlo in una variabile che inizia con `VITE_`, perché Lovable include quei valori nel codice del browser.

Dopo aver aggiunto il segreto con il nome `FASTCOMMENTS_API_SECRET`, descrivi la funzionalità nella chat del progetto:

[inline-code-attrs-start title = 'Prompt per Secure SSO'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Aggiungi FastComments Secure SSO al componente Comments. Segui https://docs.fastcomments.com/guide-customizations-and-configuration.html#sso-secure

Crea i dati SSO in codice lato server, per l'utente che ha effettuato l'accesso sul server. Leggi il segreto API dal segreto del progetto FASTCOMMENTS_API_SECRET. Restituisci al browser solo userDataJSONBase64, verificationHash e timestamp. Non restituire mai il segreto API.

Non accettare un ID utente, un'email o un nome dal browser. Leggili dalla sessione sul server.

Passa i valori restituiti al widget dei commenti nella prop sso. Crea nuovi dati SSO ogni volta che la pagina viene caricata e non memorizzarli.
[inline-code-end]

Rivedi il codice generato prima della pubblicazione. Il segreto API dovrebbe essere letto solo in codice lato server, e l'utente dovrebbe provenire dalla sessione lato server. Una funzione che firma i dettagli dell'utente inviati dal browser consentirebbe a un visitatore di commentare come un altro utente.