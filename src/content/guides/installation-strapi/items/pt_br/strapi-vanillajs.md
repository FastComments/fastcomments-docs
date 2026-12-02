Frontends que não usam React, como Astro, Nuxt ou templates renderizados no servidor, podem carregar o widget com o script do FastComments. O template que renderiza a entrada escreve o `documentId` da entrada em um atributo `data-entry-id`, e o script o passa para o widget como `urlId`:

[inline-code-attrs-start title = 'Código FastComments para Strapi'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget" data-entry-id="ENTRY_DOCUMENT_ID"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id'),
            url: window.location.origin + window.location.pathname
        });
    })();
</script>
[inline-code-end]

Se você estiver logado no FastComments, o trecho acima contém seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

Substitua `ENTRY_DOCUMENT_ID` pela expressão do template para o `documentId` da entrada. Por exemplo, em um componente Astro o atributo é escrito como `data-entry-id={article.documentId}`, e em um template Vue como `:data-entry-id="article.documentId"`.

Se sua conta FastComments estiver na região da UE, carregue o script de `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto passado para `window.FastCommentsUI`.

O FastComments também fornece bibliotecas de componentes para outros frameworks, incluindo [Astro](/guide-lib-astro.html), [Vue](/guide-lib-vue-next.html) e [Svelte](/guide-lib-svelte.html). Com essas bibliotecas, passe o `documentId` como a opção `urlId` do widget de comentários.