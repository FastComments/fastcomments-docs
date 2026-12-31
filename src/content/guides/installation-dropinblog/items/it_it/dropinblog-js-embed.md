Lo Smart Snippet funziona sui siti che aggiungono DropInBlog con il suo embed JS, ovvero `Blog Script` e `Blog Container` da `Code & Layout` in DropInBlog. È il metodo consigliato, perché DropInBlog posiziona la sezione dei commenti direttamente dopo il contenuto del post.

Un sito che utilizza l'embed JS può invece aggiungere il codice FastComments alla propria pagina, accanto al codice DropInBlog. Usalo quando la sezione dei commenti deve essere posizionata al di fuori del contenitore del blog, ad esempio in una parte del layout della pagina che DropInBlog non genera. Non usare entrambi i metodi, altrimenti la sezione dei commenti viene aggiunta due volte.

DropInBlog mostra l'elenco dei post e ogni post sulla stessa pagina, e apre un post aggiungendo `?p=` e lo slug del post all'indirizzo. Il codice seguente carica la sezione dei commenti solo quando l'indirizzo contiene `?p=`, quindi l'elenco dei post e le pagine delle categorie non ne mostrano una. Se il blog utilizza l'SEO Supercharger di DropInBlog per URL dei post puliti, gli indirizzi non contengono `?p=`, quindi usa invece lo Smart Snippet.

Incolla il codice nell'HTML della pagina del blog, direttamente dopo il `Blog Container`:

[inline-code-attrs-start title = 'Embed JS di DropInBlog con FastComments'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="dib-posts"></div>
<div id="fastcomments-widget"></div>
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<script>
    if (new URLSearchParams(window.location.search).has('p')) {
        window.fcConfigs = [{
            target: '#fastcomments-widget',
            tenantId: 'demo'
        }];
    }
</script>
[inline-code-end]

La prima riga è il `Blog Container` già presente nella pagina. Mantieni il `Blog Script` di DropInBlog dove si trova.

Con questo metodo la sezione dei commenti appare sotto tutto ciò che DropInBlog genera per il post, incluso il link `Back to Blog` e i post correlati. Per mostrarla direttamente dopo il contenuto del post, usa lo Smart Snippet.