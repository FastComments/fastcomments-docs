Wagtail include una funzionalità di commenti nell'editor di pagina. Gli editori la usano per lasciare note sui campi di una pagina e rispondersi a vicenda nell'admin. Questi commenti non vengono mostrati ai visitatori del sito e non sono correlati a FastComments. Entrambi possono essere utilizzati sullo stesso sito.

I commenti dell'admin sono abilitati per impostazione predefinita. Sono controllati da un'impostazione Django:

[inline-code-attrs-start title = 'Disattiva i Commenti dell\'Admin di Wagtail'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
WAGTAILADMIN_COMMENTS_ENABLED = False
[inline-code-end]

Questa impostazione non ha alcun effetto sul widget FastComments. I commenti di FastComments vengono moderati nel tuo [account FastComments](https://fastcomments.com/auth/my-account), non nell'admin di Wagtail.