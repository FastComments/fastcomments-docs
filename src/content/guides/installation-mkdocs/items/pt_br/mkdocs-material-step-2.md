Material for MkDocs inclui o template `partials/comments.html` no final do conteúdo da página. A versão própria desse arquivo no tema está vazia.

Copie o seguinte código para `overrides/partials/comments.html`:

[inline-code-attrs-start title = 'overrides/partials/comments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments %}
  <h2 id="__comments">{{ lang.t("meta.comments") }}</h2>
  <div
    id="fastcomments-widget"
    data-page='{{ {
      "urlId": page.meta.comments_id or "/" ~ page.url,
      "url": page.canonical_url,
      "pageTitle": page.title | striptags
    } | tojson }}'
  ></div>
{% endif %}
[inline-code-end]

O template gera um título, traduzido pelo tema para o idioma do site, e um contêiner vazio. O atributo `data-page` do contêiner contém os valores da página atual:

- `urlId` identifica o tópico de comentários da página. É o caminho da página dentro do site, por exemplo `/guide/install/`, ou `/` para a página inicial. Uma página pode definir um valor diferente com `comments_id`, conforme descrito em [Movendo ou Renomeando Páginas](#mkdocs-moving-pages).
- `url` é a URL completa da página, gerada a partir de `site_url`.
- `pageTitle` é o título exibido para a página nas ferramentas de moderação.

O filtro `tojson` escapa os valores, então aspas em um título não quebram a marcação. Mantenha as aspas simples ao redor do valor de `data-page`, porque o JSON contém aspas duplas.

`page.url` não inclui o caminho definido em `site_url`. Se você publicar várias cópias da documentação com a mesma conta do FastComments, como uma pasta por versão, páginas com o mesmo caminho compartilham um tópico. Para separá-las, adicione um prefixo ao valor, por exemplo `"/v2/" ~ page.url`.