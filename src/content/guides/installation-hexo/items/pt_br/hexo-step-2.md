Copie o código a seguir em `scripts/fastcomments.js`:

[inline-code-attrs-start title = 'Script Hexo FastComments'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
hexo.extend.injector.register('body_end', `
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        var container = document.createElement('div');
        container.id = 'fastcomments-widget';
        var article = document.querySelector('article');
        if (article) {
            article.insertAdjacentElement('afterend', container);
        } else {
            document.body.appendChild(container);
        }
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
`, 'post');
[inline-code-end]

Se você estiver autenticado no FastComments, o snippet acima contém o seu tenant ID. Caso contrário, substitua `demo` pelo seu tenant ID.

O script se comporta da seguinte forma:

- `hexo.extend.injector.register` insere o HTML antes da tag de fechamento `</body>` de cada página gerada.
- O terceiro argumento, `post`, limita a injeção às páginas de posts, que são as páginas onde o helper `is_post()` do Hexo é `true`. As páginas iniciais, de arquivo, de categoria, de tag e páginas independentes não recebem o widget. Um post que define um `layout` diferente em seu front-matter é identificado pelo nome desse layout em vez de `post`.
- O contêiner do widget é posicionado após o primeiro elemento `<article>` da página. Se o tema não usar um elemento `<article>`, o contêiner é adicionado ao final do corpo da página.
- `urlId` é definido como o caminho do post, por exemplo `/2026/01/15/hello-world/`. O tópico de comentários de um post é identificado por esse caminho, então o mesmo tópico é carregado tanto no servidor de pré-visualização local quanto no site publicado. Se você alterar posteriormente as configurações `permalink` ou `root` no `_config.yml`, os caminhos mudam e os tópicos existentes deixam de ser associados aos seus posts.

Os valores injetados são gerados uma única vez quando o Hexo é iniciado, por isso o código lê o caminho da página no navegador com `window.location.pathname` em vez de usar variáveis de template como `page.path`.