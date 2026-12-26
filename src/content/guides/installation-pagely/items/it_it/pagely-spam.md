Una volta completata la configurazione di FastComments, i commenti non vengono più inviati a WordPress. Il widget invia ogni commento dal browser del visitatore a FastComments, dove viene verificato per lo spam prima di essere visualizzato.

#### Endpoint nativi dei commenti di WordPress

Il plugin blocca i due metodi nativi di invio di un commento a WordPress. Le richieste a `wp-comments-post.php` e la creazione di commenti tramite la REST API di WordPress vengono rifiutate con una risposta `403`. I bot che pubblicano direttamente su questi endpoint non aggiungono più righe alla tabella `wp_comments`.

I plugin anti-spam che filtrano il modulo nativo dei commenti di WordPress, come Akismet, non verificano i commenti pubblicati tramite FastComments. Il filtraggio dello spam viene effettuato da FastComments.

#### Commenti importati da WordPress

L'importazione durante la configurazione mantiene lo stato che ogni commento aveva in WordPress:

- I commenti contrassegnati come spam in WordPress vengono importati come spam e restano nascosti.
- I commenti in attesa di moderazione vengono importati come non approvati e restano nascosti.
- I commenti nel cestino non vengono importati.

#### Rilevamento dello spam

Il rilevamento dello spam è abilitato per impostazione predefinita e viene eseguito quando un commento viene pubblicato. Un commento rilevato come spam viene nascosto finché un moderatore non lo contrassegna come `Not Spam`. I commenti degli amministratori e dei moderatori non vengono verificati.

Il rilevatore apprende dalla moderazione. Contrassegnare un commento come `Spam`, o contrassegnare come `Not Spam` un commento rilevato come spam, lo addestra. L'impostazione `Spam Filter` seleziona quale rilevatore viene utilizzato:

- `Naïve Bayes (Shared)`: un classificatore addestrato da tutti gli account FastComments.
- `Naïve Bayes (Isolated)`: un classificatore addestrato solo dalle azioni di moderazione nel tuo account.
- `LLM`: un modello linguistico di grandi dimensioni. Questa opzione è disponibile su Flex, dove viene fatturata in base ai token utilizzati, e su Unlimited, dove è inclusa.

FastComments mantiene anche un fattore di affidabilità per ogni commentatore del sito, basato su fattori come da quanto tempo commenta, quanti commenti ha pubblicato e se i suoi commenti sono stati fissati in evidenza. Il filtro anti-spam è meno severo per i commentatori con un fattore di affidabilità elevato.

I rilevatori e il fattore di affidabilità sono descritti in [Spam Detection](/guide-moderation.html#spam-detection).

#### Impostazioni per un volume elevato di spam

Le seguenti impostazioni si trovano nella pagina [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Block Spam` rifiuta un commento che sembra spam e chiede al commentatore di modificarlo. Il commento non viene salvato e non entra nella coda di moderazione.
- `How to Handle Repeat Comments` consente i commenti ripetuti, li blocca oppure li contrassegna come spam e li trattiene per la moderazione.
- `Only Auto Approve Verified Comments` nasconde i commenti dei commentatori che non hanno verificato il proprio indirizzo email finché un moderatore non li approva.
- `Automatically Remove Unverified Comments` elimina i commenti che restano non verificati dopo un periodo a tua scelta. I commenti non verificati approvati da un moderatore vengono conservati.
- `Automatically Send Profane Comments to Spam` nasconde i commenti che corrispondono alla lista nera di parole e li contrassegna come spam, invece di mascherare le parole corrispondenti.

#### Spam e cache della pagina

I commenti vengono caricati dal widget nel browser e non fanno parte dell'HTML che Pagely memorizza nella cache. Un commento contrassegnato come spam o rimosso scompare dalla pagina senza necessità di svuotare la cache.