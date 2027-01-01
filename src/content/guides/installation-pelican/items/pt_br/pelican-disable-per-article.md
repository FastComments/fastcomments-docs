O Pelican disponibiliza metadados personalizados para os templates. O template deste guia lê um campo de metadados chamado `comments` e omite o widget quando seu valor é `false`.

Em um artigo em Markdown, adicione o campo aos metadados no topo do arquivo:

[inline-code-attrs-start title = 'Artigo em Markdown'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
Comments: false

The content of the article.
[inline-code-end]

Em um artigo em reStructuredText, use a sintaxe de lista de campos:

[inline-code-attrs-start title = 'Artigo em reStructuredText'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
My Article
##########

:date: 2026-01-15 10:00
:slug: my-article
:comments: false

The content of the article.
[inline-code-end]

Desativar os comentários remove o widget do artigo. Os comentários existentes não são excluídos e reaparecem se o campo for removido.

Para deixar os comentários desativados por padrão, defina o campo em `DEFAULT_METADATA` no `pelicanconf.py` e adicione `Comments: true` a cada artigo que deve ter comentários:

[inline-code-attrs-start title = 'pelicanconf.py'; type = 'python'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
DEFAULT_METADATA = {
    "comments": "false",
}
[inline-code-end]