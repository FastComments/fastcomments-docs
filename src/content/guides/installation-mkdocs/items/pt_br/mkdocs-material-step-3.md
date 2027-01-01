Copie o código a seguir para `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Substitua `demo` pelo seu ID de tenant, que é exibido no [trecho de código da sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se a sua conta estiver na região da UE, altere o endereço do script para `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto `config`.

#### Carregamento Instantâneo

Quando o recurso `navigation.instant` está habilitado, o Material for MkDocs substitui o conteúdo da página sem recarregá-la e executa novamente os scripts dentro do conteúdo substituído. O código do FastComments está em um arquivo separado, fora do conteúdo substituído, para que a navegação instantânea não o execute novamente.

O Material for MkDocs fornece o observável `document$`, que emite após o primeiro carregamento da página e após cada navegação instantânea. A cada evento, o código remove o widget da página anterior e cria um para a nova página. O `embed-v2.min.js` é carregado uma única vez, na primeira página que tem comentários habilitados. Se `document$` não estiver disponível, o código é executado quando a página é carregada.

#### Modo Escuro

O Material for MkDocs armazena o esquema de cores ativo no atributo `data-md-color-scheme` do elemento `<body>`. O código define `hasDarkBackground` a partir desse atributo e atualiza o widget quando um visitante usa o alternador de paleta.

`slate` é o esquema de cores escuro do tema. Se o seu site usa um esquema escuro personalizado, substitua `slate` na função `isDark` pelo nome desse esquema.