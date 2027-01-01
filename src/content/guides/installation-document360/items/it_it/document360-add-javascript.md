1. Nel portale della Knowledge base, vai su `Settings` > `Knowledge base site`.
2. Nel pannello di navigazione a sinistra, apri `Site customization` e clicca su `Custom CSS & JavaScript`.
3. Seleziona la scheda `JavaScript`.
4. Incolla il codice seguente. Se l'editor contiene già codice, incollalo dopo il codice esistente.

[inline-code-attrs-start title = 'JavaScript FastComments per Document360'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Il codice lingua della lingua predefinita della tua knowledge base.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Restituisce false per nascondere i commenti su un articolo.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Solo le pagine degli articoli contengono un elemento d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Sostituisci `demo` con il tuo tenant ID, mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Se la lingua predefinita della tua knowledge base non è l'inglese, sostituisci `en` con il relativo codice lingua.
7. Clicca su `Save`.

La scheda `JavaScript` accetta solo JavaScript. Non aggiungere tag `<script>` attorno al codice.

Se il tuo account FastComments si trova nella regione UE, carica lo script da `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto passato a `window.FastCommentsUI`.

Il codice si comporta come segue:

- Lo script FastComments viene caricato una sola volta. Document360 genera l'evento `articleload` ogni volta che il contenuto dell'articolo viene aggiornato, e `render` viene eseguito a ogni evento.
- Quando il lettore apre un altro articolo, il widget precedente viene rimosso con `destroy()` e viene creato un nuovo widget per il nuovo articolo.
- Il widget viene posizionato alla fine dell'area del contenuto principale, sotto l'articolo, la richiesta di feedback e gli articoli correlati.
- La home page non contiene un articolo, quindi il widget non compare lì.

L'ID elemento `main-content` e il nome elemento `d360-article-content` provengono dal markup dei siti Document360 e non sono descritti nella documentazione di Document360. Se il widget smette di apparire dopo un aggiornamento di Document360, verifica che entrambi esistano ancora in una pagina di articolo.