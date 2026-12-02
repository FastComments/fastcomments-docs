Copie o código a seguir no popup `Custom Code`:

[inline-code-attrs-start title = 'Snippet de Lição do FastComments para Teachable'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Use um valor diferente em cada lição.
        var LESSON_ID = 'my-course-lesson-1';

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageUrl = window.location.href;
            var pageTitle = document.title;
            try {
                pageUrl = window.top.location.href;
                pageTitle = window.top.document.title;
            } catch (e) {
                // Um frame cross-origin não pode ler a página pai; mantenha os valores do frame.
            }
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: LESSON_ID,
                url: pageUrl,
                pageTitle: pageTitle
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Se o snippet contiver `tenantId: 'demo'`, você não está autenticado no FastComments. Faça login e copie o snippet novamente, ou substitua `demo` pelo seu tenant ID.

### Definindo o ID da Lição

Altere `my-course-lesson-1` para um valor exclusivo da lição, como o nome do curso seguido do número da lição. Cada lição que usar o mesmo valor exibirá o mesmo thread de comentários.

O snippet define `urlId` explicitamente em vez de derivá-lo do endereço da página. Isso mantém o thread de comentários de cada lição separado, independentemente de o Teachable renderizar o bloco Custom Code diretamente na página da lição ou dentro de um frame. Os valores `url` e `pageTitle`, usados para vincular os comentários nos e-mails de notificação e nas ferramentas de moderação de volta à lição, são lidos da página da lição quando o navegador permite.

Após colar o código, clique em `Save`.