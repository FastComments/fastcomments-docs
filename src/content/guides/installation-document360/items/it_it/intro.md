Questa guida aggiunge il widget di commenti live di FastComments agli articoli di un sito di knowledge base Document360, utilizzando l'impostazione JavaScript personalizzata del sito.

Un sito di knowledge base Document360 è una single page application. Quando un lettore apre un altro articolo, viene sostituito solo il contenuto dell'articolo e la pagina non viene ricaricata. Il codice in questa guida viene eseguito sull'evento `articleload` di Document360, in modo che ogni articolo mostri il proprio thread di commenti.

L'aggiunta di JavaScript personalizzato richiede un account utente con accesso di livello amministratore al Knowledge base portal.

Document360 dispone di integrazioni integrate per i sistemi di commenti Disqus e Commento. Se uno di questi è abilitato, disattivalo come descritto in [Passo 1](#document360-turn-off-existing-comments).

Questa guida richiede un account FastComments. [Puoi creare un account qui.](https://fastcomments.com/auth/tenant-signup?packageId=flex)