Apri il template della voce e aggiungi il seguente codice dove i commenti devono apparire, di solito dopo il corpo della voce.

[inline-code-attrs-start title = 'Snippet per il template delle voci di Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ entry.id }}',
        url: '{{ entry.url|e('js') }}',
        pageTitle: '{{ entry.title|e('js') }}'
    });
</script>
[inline-code-end]

Sostituisci `demo` con il tuo tenant ID, mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se il template estende un layout con `{% extends %}`, inserisci il codice all'interno del `{% block %}` che genera il contenuto della pagina. Twig non consente a un template che estende un altro template di generare contenuto al di fuori dei blocchi.

Lo snippet utilizza queste proprietà della voce:

- `entry.id`: l'ID elemento della voce. Viene usato come [urlId](/guide-customizations-and-configuration.html#url-id), così il thread resta collegato alla voce quando cambiano il suo slug o l'`Entry URI Format` della sezione.
- `entry.url`: l'URL completo della voce. FastComments lo usa per collegarsi alla voce dalle email di notifica e dalla pagina di moderazione.
- `entry.title`: il titolo della voce, memorizzato insieme al thread per l'uso negli strumenti di moderazione.

Il filtro `e('js')` effettua l'escape dei valori in modo che le virgolette in un titolo o URL non interrompano la stringa JavaScript.

Salva il template e carica una voce dalla sezione. Il widget dei commenti apparirà dove è stato aggiunto il codice.