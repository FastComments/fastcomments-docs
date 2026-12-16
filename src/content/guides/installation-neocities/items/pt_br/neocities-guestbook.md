Um livro de visitas é uma página com um único tópico de comentários que os visitantes assinam. No Neocities, é um arquivo HTML separado que contém o widget do FastComments.

1. No [Dashboard](https://neocities.org/dashboard) do Neocities, clique em `New File`.
2. Digite `guestbook.html` e clique em `Create`.
3. Passe o mouse sobre `guestbook.html` e clique em `Edit`.
4. Substitua o conteúdo do arquivo pela página a seguir.
5. Clique em `Save`.

[inline-code-attrs-start title = 'Página de Livro de Visitas do Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Guestbook</title>
</head>
<body>
    <h1>Guestbook</h1>
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: 'guestbook',
            defaultSortDirection: 'NF',
            showLiveRightAway: true
        });
    </script>
</body>
</html>
[inline-code-end]

A página é publicada em `/guestbook` no site. Crie um link para ela a partir das outras páginas, por exemplo com `<a href="/guestbook">Guestbook</a>`.

O código define três opções:

- `urlId: 'guestbook'` dá ao tópico um identificador fixo. As entradas permanecem vinculadas ao livro de visitas se o arquivo for renomeado ou movido.
- `defaultSortDirection: 'NF'` mostra as entradas mais recentes primeiro.
- `showLiveRightAway: true` adiciona novas entradas à página conforme os visitantes assinam. Sem isso, as novas entradas ficam retidas atrás de um botão como "Show 2 New Comments". Veja [Mostrar Comentários ao Vivo Imediatamente](/guide-customizations-and-configuration.html#show-live-right-away).

Para adicionar o livro de visitas a uma página existente, cole apenas a `<div>` e as duas tags `<script>` nessa página.

As entradas são gerenciadas na página [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) do painel do FastComments. Para reter novas entradas até que sejam aprovadas, veja [Como Funcionam as Aprovações](/guide-moderation.html#moderation-approvals).

A página [Modern Guestbook](https://fastcomments.com/modern-guestbook) descreve o que um livro de visitas do FastComments oferece e mostra o mesmo código para outras plataformas de sites.