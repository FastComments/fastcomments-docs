Copie o seguinte trecho de código. Se o `tenantId` for `demo`, faça login na sua conta FastComments e recarregue esta página para que o trecho contenha o seu tenant ID.

[inline-code-attrs-start title = 'Trecho de Código da Página FastComments LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Em seguida:

1. Cole o trecho de código na caixa `Embeddable script` no sideform.
2. Clique em `Update`.
3. Clique em `Save` para salvar a página.

O LearnWorlds renderiza os embeds somente após a página ser atualizada ou durante a visualização prévia, então a área de comentários pode não aparecer no editor até esse momento.

O trecho de código usa o caminho da página como `urlId`, portanto o mesmo trecho pode ser colado em várias páginas e cada página terá seu próprio tópico de comentários.