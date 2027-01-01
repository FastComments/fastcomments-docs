O template do Passo 2 mostra o widget nas páginas onde a propriedade `comments` é `true`.

#### Uma Página

Adicione `comments: true` ao front matter no topo do arquivo Markdown da página:

[inline-code-attrs-start title = 'Front Matter da Página'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

#### Todas as Páginas em uma Pasta

O plugin meta aplica front matter a todas as páginas de uma pasta e suas subpastas. Ele está incluído no Material for MkDocs 9.6.0 e posteriores. Habilite-o no `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
plugins:
  - search
  - meta
[inline-code-end]

O MkDocs habilita o plugin `search` por padrão apenas quando a configuração `plugins` está ausente, então liste `search` explicitamente para manter a barra de pesquisa.

Crie um arquivo chamado `.meta.yml` na pasta, por exemplo `docs/guides/.meta.yml`:

[inline-code-attrs-start title = 'docs/guides/.meta.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
comments: true
[inline-code-end]

Para desativar os comentários em uma página da pasta, defina `comments: false` no front matter dessa página.

#### Todas as Páginas

Para mostrar comentários em todas as páginas sem o plugin meta, substitua a primeira linha de `overrides/partials/comments.html` pelo seguinte:

[inline-code-attrs-start title = 'Condição para Todas as Páginas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page.meta.comments != false %}
[inline-code-end]

Páginas que definem `comments: false` em seu front matter não exibem o widget. As páginas de listagem de posts geradas pelo plugin de blog usam um template que não inclui o partial de comentários, então o widget aparece nos posts do blog e não nas listagens.

#### Visualizar o Site

Inicie o servidor local com `mkdocs serve` e abra uma página que tenha comentários habilitados. O widget aparece abaixo do conteúdo da página.

A visualização local e o site publicado usam o mesmo `urlId` para uma página, então os comentários postados na visualização são adicionados ao tópico da página publicada.