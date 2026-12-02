Copie o seguinte snippet. Se o `tenantId` for `demo`, faça login na sua conta FastComments e recarregue esta página para que o snippet contenha o seu tenant ID.

[inline-code-attrs-start title = 'Snippet de Curso FastComments para LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Change this value for every Embed activity. Each value is a separate comment thread.
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Antes de colar, altere o valor de `threadId`. O valor de `threadId` é passado ao widget como `urlId`, que identifica o tópico de comentários. Use um valor diferente para cada atividade Embed, por exemplo `intro-course-lesson-1`. Duas atividades com o mesmo valor exibirão os mesmos comentários. Consulte [URL ID](/guide-customizations-and-configuration.html#url-id) para mais detalhes.

Cole o snippet no campo de código da atividade de aprendizagem Embed e clique em `Save`.

O snippet lê o endereço e o título da página a partir da janela principal do navegador quando possível, e da sua própria janela caso contrário. Esses valores são armazenados com cada comentário e usados para links nas notificações e no painel de moderação.