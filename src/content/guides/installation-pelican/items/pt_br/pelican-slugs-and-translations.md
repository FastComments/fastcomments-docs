O template usa o slug do artigo como o [urlId](/guide-customizations-and-configuration.html#url-id) do seu tópico de comentários. O tópico permanece vinculado ao artigo quando a data ou a categoria dele mudam, ou quando você altera a configuração `ARTICLE_URL`.

#### Alterando um Slug

Por padrão, o Pelican gera o slug a partir do título quando um artigo não define um. Alterar o título, portanto, altera o slug, e o artigo carrega um novo tópico vazio. Defina o campo `Slug` nos metadados do artigo para manter o slug fixo:

[inline-code-attrs-start title = 'Artigo Com Slug Fixo'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
Title: My Article
Date: 2026-01-15 10:00
Slug: my-article
[inline-code-end]

Os comentários publicados sob um slug anterior são mantidos sob esse slug.

#### Artigos Traduzidos

O Pelican trata artigos com o mesmo slug e valores diferentes de `lang` como traduções uns dos outros. Como as traduções compartilham o slug, todas as versões de idioma de um artigo exibem o mesmo tópico de comentários.

Para dar a cada idioma seu próprio tópico, substitua a linha `urlId` em `theme_overrides/article.html` pelo seguinte:

[inline-code-attrs-start title = 'Um Tópico por Idioma'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
        urlId: {{ (article.slug ~ "-" ~ article.lang)|tojson }},
[inline-code-end]

Faça essa escolha antes de o site receber comentários. Alterar o formato do `urlId` mais tarde desconecta os artigos de seus tópicos existentes.

Se você definir `ARTICLE_TRANSLATION_ID` como um campo diferente de `slug`, as traduções podem ter slugs diferentes, e cada slug tem seu próprio tópico.