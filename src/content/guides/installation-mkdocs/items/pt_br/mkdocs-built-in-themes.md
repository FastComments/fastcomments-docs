Os temas `mkdocs` e `readthedocs` não possuem um template para comentários. O widget é adicionado estendendo o bloco `content` em `main.html`.

Na pasta raiz do seu projeto (a pasta que contém `mkdocs.yml`), crie uma pasta chamada `overrides`. Defina-a como o `custom_dir` do tema em `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Para o tema Read the Docs, use `name: readthedocs`. Defina `site_url` como o endereço onde o site é publicado, para que o FastComments receba a URL completa de cada página.

Crie `overrides/main.html` com o seguinte conteúdo:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Substitua `demo` pelo seu ID de tenant, que é exibido no [trecho de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` gera o conteúdo original da página do tema, e o widget é colocado após ele. As classes `col-md-9 offset-md-3` alinham o widget com a coluna de conteúdo do tema `mkdocs`. Elas não têm efeito no tema `readthedocs`.

Se `overrides/main.html` já existir, adicione o bloco `content` ao arquivo existente.

#### Escolhendo as Páginas

O widget aparece nas páginas que definem `comments: true` em seu front matter:

[inline-code-attrs-start title = 'Front Matter da Página'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Para mostrar comentários em todas as páginas, exceto naquelas que definem `comments: false`, altere a condição em `main.html`:

[inline-code-attrs-start title = 'Condição para Todas as Páginas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Modo Escuro

O widget detecta um fundo escuro da página quando a página é carregada. Se `user_color_mode_toggle` estiver habilitado no tema `mkdocs` e um visitante alterar o modo de cor, o widget mudará no próximo carregamento da página. Para alterá-lo imediatamente, chame a função `update` do widget conforme descrito em [Alternando o Modo Escuro](/guide-customizations-and-configuration.html#has-dark-background-toggle).