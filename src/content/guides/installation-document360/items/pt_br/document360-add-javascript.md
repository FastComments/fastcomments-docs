1. No portal da base de conhecimento, vá para `Settings` > `Knowledge base site`.
2. No painel de navegação à esquerda, abra `Site customization` e clique em `Custom CSS & JavaScript`.
3. Selecione a aba `JavaScript`.
4. Cole o código a seguir. Se o editor já contiver código, cole-o após o código existente.

[inline-code-attrs-start title = 'JavaScript do FastComments para Document360'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // O código de idioma do idioma padrão da sua base de conhecimento.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Retorne false para ocultar os comentários em um artigo.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Apenas as páginas de artigos contêm um elemento d360-article-content.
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

5. Substitua `demo` pelo seu tenant ID, que é exibido no [snippet de código da sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).
6. Se o idioma padrão da sua base de conhecimento não for inglês, substitua `en` pelo seu código de idioma.
7. Clique em `Save`.

A aba `JavaScript` aceita apenas JavaScript. Não adicione tags `<script>` ao redor do código.

Se a sua conta FastComments estiver na região da UE, carregue o script de `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto passado para `window.FastCommentsUI`.

O código se comporta da seguinte forma:

- O script do FastComments é carregado uma única vez. O Document360 dispara o evento `articleload` cada vez que o conteúdo do artigo é atualizado, e `render` é executado a cada evento.
- Quando o leitor abre outro artigo, o widget anterior é removido com `destroy()` e um novo widget é criado para o novo artigo.
- O widget é posicionado no final da área principal de conteúdo, abaixo do artigo, do pedido de feedback e dos artigos relacionados.
- A página inicial não contém um artigo, portanto o widget não aparece nela.

O ID do elemento `main-content` e o nome do elemento `d360-article-content` vêm da marcação dos sites do Document360 e não são descritos na documentação do Document360. Se o widget deixar de aparecer após uma atualização do Document360, verifique se ambos ainda existem em uma página de artigo.