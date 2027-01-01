O mesmo código é usado em ambos os builders e em todas as páginas que devem ter comentários:

[inline-code-attrs-start title = 'Código FastComments para beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido na [página de código da conta](https://fastcomments.com/auth/my-account/get-acct-code).

#### Threads de Comentários

O código usa o caminho da página, por exemplo `/community`, como o `urlId` que identifica a thread de comentários. Parâmetros de query não fazem parte do caminho. Um leitor que acessa um link de um e-mail com parâmetros como `utm_source` vê a mesma thread que um leitor que abre a página diretamente.

Se o slug de uma página mudar, o caminho dela muda e uma nova thread é usada.

Se uma conta FastComments for usada para vários sites beehiiv, adicione um prefixo diferente para cada site, por exemplo `urlId: 'my-newsletter' + path`. Caso contrário, páginas com o mesmo caminho em ambos os sites compartilharão uma thread. Consulte [URL ID](/guide-customizations-and-configuration.html#url-id) para mais detalhes.

#### Navegação Sem Recarregar a Página

A documentação do beehiiv não informa se um site publicado carrega um novo documento para cada página, ou se os scripts são executados novamente quando um visitante navega entre páginas. O código verifica o caminho da página duas vezes por segundo. Quando o caminho muda, ele remove o widget e carrega a thread para o novo caminho.