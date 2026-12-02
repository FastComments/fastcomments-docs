No HTML do tema, encontre a tag de fechamento `{/block:Posts}`. O Tumblr renderiza tudo entre `{block:Posts}` e `{/block:Posts}` uma vez para cada post. Cole o código a seguir diretamente antes de `{/block:Posts}`:

[inline-code-attrs-start title = 'Código do FastComments para Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Quando você estiver logado no FastComments, o snippet conterá seu tenant ID no lugar de `demo`. Se ele ainda mostrar `tenantId: 'demo'`, faça login e recarregue esta página, ou substitua `demo` pelo seu tenant ID.

Para verificar o resultado, clique em `Update Preview`. Quando terminar, clique na seta de voltar e, em seguida, clique em `Save`.

O código funciona da seguinte forma:

- `{block:PermalinkPage}` renderiza seu conteúdo apenas nas páginas de permalink de posts, então o widget não é adicionado às páginas que listam vários posts.
- `{PostID}` é o ID numérico do post e é usado como `urlId`. O tópico de comentários permanece vinculado ao post se o seu permalink mudar.
- `{JSPermalink}` gera o permalink do post como uma string JavaScript, incluindo as aspas. Ele é armazenado como o link para o post nas notificações e nas ferramentas de moderação.

Para posicionar o widget em outro lugar da página de permalink, mova o código para outra localização dentro do bloco `{block:Posts}`.