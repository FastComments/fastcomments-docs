O tópico de comentários de uma página é identificado pelo seu [urlId](/guide-customizations-and-configuration.html#url-id), que os templates deste guia geram a partir do caminho da página. Alterar o título de uma página ou o domínio do site não afeta seu tópico.

O caminho muda quando você renomeia ou move o arquivo Markdown, ou quando altera a configuração `use_directory_urls`. A página então carrega um tópico novo e vazio. Os comentários existentes são mantidos sob o caminho anterior.

Para manter o tópico ao mover uma página, defina `comments_id` no front matter da página movida com o seu caminho anterior:

[inline-code-attrs-start title = 'Front Matter de uma Página Movida'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
comments_id: /guide/install/
---
[inline-code-end]

O valor deve corresponder exatamente ao `urlId` anterior, incluindo as barras inicial e final. Para uma página gerada a partir de `docs/guide/install.md`, o valor é `/guide/install/`. Se `use_directory_urls` for `false`, o valor é `/guide/install.html`.

`comments_id` é uma propriedade definida pelos templates deste guia e não é uma configuração do MkDocs. Duas páginas com o mesmo `comments_id` exibem o mesmo tópico.