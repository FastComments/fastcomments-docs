A aba `Templates` das configurações do blog possui as seções `Header HTML` e `Footer HTML`. O HubSpot gera o Footer HTML por meio da variável HubL `standard_footer_includes`, que os templates de página e de blog devem colocar antes da tag de fechamento `</body>`. O código adicionado ali é executado em todas as publicações sem a necessidade de editar o template da publicação do blog.

1. Na sua conta HubSpot, clique no ícone de configurações na barra de navegação superior.
2. Na barra lateral esquerda, vá para `Content` > `Blog`.
3. Se a conta tiver mais de um blog, selecione o blog no menu suspenso `Current view`.
4. Clique na aba `Templates`.
5. Selecione `Use custom header/footer HTML for blog posts`. Sem essa opção, o Footer HTML também se aplica à página de listagem do blog, que então exibiria um tópico de comentários próprio.
6. Cole o snippet abaixo no footer HTML para publicações do blog.
7. Clique em `Save` no canto inferior esquerdo.

[inline-code-attrs-start title = 'Snippet de HTML de Rodapé para Blog do HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // O widget é inserido após o primeiro elemento que corresponde a este seletor.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido no [snippet de código da sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

O script posiciona o widget após o primeiro elemento `<article>` da página. Se o template da sua publicação do blog não envolver a publicação em um elemento `<article>`, defina `afterSelector` como um seletor CSS que corresponda ao elemento após o qual os comentários devem aparecer, como o contêiner do corpo da publicação. Se nenhum elemento corresponder, o widget será anexado ao final do elemento `<main>`, ou ao final da página quando não houver um elemento `<main>`.

Se um elemento com o ID `fastcomments-widget` já existir na página, o script renderiza o widget nesse elemento.

`urlId` é definido como o caminho da página, de modo que cada publicação tenha seu próprio tópico de comentários, e parâmetros de consulta ou um domínio diferente não criam um tópico separado. Alterar o slug da URL de uma publicação muda seu caminho, o que inicia um novo tópico vazio para essa publicação. O método do [template de publicação do blog codificado](#hubspot-blog-post-template) identifica os tópicos pelo ID da publicação.