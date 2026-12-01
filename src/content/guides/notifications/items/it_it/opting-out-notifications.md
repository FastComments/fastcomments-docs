Le notifiche possono essere disattivate in diversi modi. Se il tuo account è gestito da FastComments.com e non tramite SSO, puoi configurare le tue
notifiche tramite la [pagina delle impostazioni delle notifiche](https://fastcomments.com/auth/my-account/edit-notifications).

Qui puoi configurare le notifiche per risposte ai commenti e menzioni, la frequenza delle notifiche (ogni minuto, ogni ora o ogni giorno), la frequenza delle notifiche di iscrizione (ogni minuto, ogni ora o ogni giorno) e qualsiasi notifica in generale. Se sei un amministratore del sito o un
moderatore, avrai anche un'impostazione separata **Frequenza notifiche amministratore** che controlla la frequenza con cui ricevi email sui nuovi commenti sul tuo sito (predefinita: ogni ora), oltre all'opzione di configurare la frequenza dell'email di riepilogo (Digest Email).

Se un'iscrizione a una pagina ti invia molte email, ti invieremo al massimo un'email a settimana chiedendoti se desideri ancora quella frequenza. Il link in quell'email ti porta alla pagina delle impostazioni delle notifiche per modificarla. Per gli utenti gestiti tramite SSO, il link apre una pagina in cui possono modificare la frequenza di ciascuna delle loro iscrizioni alle pagine, o annullare l'iscrizione a una pagina, senza un account FastComments.com.

Inoltre, ogni email contiene un link per disattivare le notifiche. Per le notifiche di risposta ai commenti, l'email contiene un link per **disattivare le notifiche per quel commento**.

Le notifiche avranno anche un link di annullamento dell'iscrizione per disattivarle, oltre alle appropriate intestazioni email.

I link di annullamento dell'iscrizione nelle email possono essere rimossi su richiesta per un determinato tenant. Inoltre, il link può essere personalizzato per dominio nella pagina [I miei domini](https://fastcomments.com/auth/my-account/configure-domains) sotto **Mostra opzioni avanzate**, oppure con `footerUnsubscribeURL` nella [DomainConfig](/guide-api.html#domain-config-structure). Gli utenti SSO vengono indirizzati direttamente a quell'URL. Gli altri utenti, come i commentatori ospiti, vengono prima disiscritti da FastComments e poi reindirizzati a quell'URL, in modo che la conferma possa essere mostrata sul tuo sito.