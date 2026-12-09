I commenti vengono moderati nella pagina FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) invece che nella schermata `Comments` dell'amministrazione di WordPress. La pagina del plugin FastComments nell'amministrazione di WordPress contiene un link ad essa. Il riferimento completo è la [guida alla moderazione](/guide-moderation.html).

#### Scegliere quanto viene esaminato

Il numero di commenti che richiedono revisione dipende dalle impostazioni di approvazione nella pagina [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` mostra i commenti non appena vengono pubblicati, a meno che non vengano rilevati come spam. Con questa impostazione disattivata, ogni commento rimane nascosto finché un moderatore non lo approva.
- `Only Auto Approve For Approved Users` richiede l'approvazione solo del primo commento di un commentatore. Dopo che uno dei loro commenti è stato approvato, i commenti successivi vengono mostrati senza revisione.
- `Only Auto Approve Verified Comments` richiede l'approvazione solo per i commenti di commentatori che non hanno verificato il proprio indirizzo email.
- `Automatically Un-Approve Flagged Comments` nasconde un commento dopo che è stato segnalato dal numero di lettori che hai impostato, in modo che i lettori possano rimuovere un commento prima che un moderatore lo veda.

Queste impostazioni sono descritte in [How Approvals Work](/guide-moderation.html#moderation-approvals) e [Flagging](/guide-moderation.html#flagging).

#### Lavorare attraverso la coda

- Le azioni in blocco approvano, eliminano, contrassegnano come spam o contrassegnano come esaminati tutti i commenti selezionati. `Select All` può essere esteso a tutti i commenti che corrispondono al filtro corrente, non solo ai commenti nella pagina corrente. Vedi [Bulk Actions](/guide-moderation.html#bulk-actions).
- Un commentatore può essere bannato da uno qualsiasi dei suoi commenti, per indirizzo email o per indirizzo IP, sia in modo permanente sia con uno shadow ban. Vedi [Banning Users](/guide-moderation.html#banning-users).
- La pagina di moderazione dispone di [scorciatoie da tastiera](/guide-moderation.html#keyboard-shortcuts), [filtri](/guide-moderation.html#filters) e [ricerca](/guide-moderation.html#search).
- Il linguaggio volgare viene mascherato automaticamente utilizzando una lista nera di parole che puoi modificare. Vedi [Masking Profanity](/guide-moderation.html#profanity-mask).

Le azioni di moderazione si applicano immediatamente ai visitatori che hanno la pagina aperta. Non è necessario svuotare la cache di WP Engine, poiché i commenti non fanno parte dell'HTML memorizzato nella cache.

#### Moderare via email

Gli amministratori e i moderatori possono ricevere un'email di riepilogo giornaliera, settimanale o mensile. Il riepilogo elenca i tre commenti più recenti che richiedono revisione. Ognuno di essi contiene link per approvarlo, contrassegnarlo come spam o aprirlo per una risposta, senza dover prima effettuare l'accesso. La frequenza viene impostata nella pagina [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Vedi [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Queste email vengono inviate da FastComments e non utilizzano la configurazione email del sito WordPress.

#### Moderare dall'articolo

Un moderatore che ha effettuato l'accesso può intervenire su un commento dal thread dei commenti nell'articolo stesso: fissare in evidenza, modificare, eliminare, eliminare e bannare il commentatore, approvare o nascondere, e contrassegnare come spam o non spam. `Close Thread` nel menu in alto nell'area dei commenti interrompe i nuovi commenti su quell'articolo. Vedi [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Un articolo con `Allow comments` disattivato nell'editor di WordPress mostra i commenti esistenti in sola lettura.

#### Condividere il lavoro

- I moderatori vengono aggiunti con un nome e un indirizzo email nella pagina [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Non hanno bisogno di un account WordPress sul sito WP Engine. Vedi [Adding Moderators](/guide-moderation.html#moderators-adding).
- Quando l'opzione SSO del plugin è abilitata, gli utenti WordPress accedono al widget dei commenti con il loro account WordPress. Aggiungi i tuoi amministratori WordPress a [Users & Administrators](https://fastcomments.com/auth/my-account/users) e i tuoi moderatori a Comment Moderators con gli stessi indirizzi email.
- La pagina dei moderatori mostra, per ogni moderatore, il numero di commenti approvati, esaminati, eliminati, modificati e contrassegnati come spam, e il numero di utenti bannati. Vedi [Moderator Stats](/guide-moderation.html#moderator-stats).
- I [Moderation Groups](/guide-moderation.html#moderation-groups) limitano quali commenti vede un moderatore.

#### Moderazione automatizzata e gestita

Gli [AI Agents](/guide-ai-agents.html) rispondono a eventi come un nuovo commento o il raggiungimento di una soglia di segnalazioni e possono contrassegnare spam, bannare utenti e scrivere risposte. Ogni agente parte in modalità dry run, in cui registra le azioni che intraprenderebbe senza eseguirle.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) è la moderazione della tua coda da parte di moderatori FastComments secondo le tue linee guida.