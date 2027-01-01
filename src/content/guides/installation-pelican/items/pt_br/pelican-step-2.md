Copie o código a seguir para `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Substitua `demo` pelo seu tenant ID, que é exibido no [trecho de código na sua conta FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se a sua conta estiver na região da UE, altere o endereço do script para `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e adicione `region: 'eu'` ao objeto de configuração.

O template funciona da seguinte forma:

- `{% extends "!theme/article.html" %}` estende o template de artigo do tema ativo. `{{ super() }}` gera o artigo original do tema, e o widget é colocado após ele.
- A condição `{% if %}` exclui rascunhos e artigos que [desativam os comentários](#pelican-disable-per-article).
- `urlId` identifica o tópico de comentários do artigo. Ele é definido como o slug do artigo. Veja [Slugs e Traduções](#pelican-slugs-and-translations).
- `url` é a URL completa do artigo, que o FastComments usa para links em e-mails de notificação e na página de moderação. Ela é incluída apenas quando `SITEURL` é um endereço completo.
- O filtro `tojson` gera cada valor como uma string JavaScript entre aspas e com escape, portanto não adicione aspas ao redor dele.
- A classe `body` dá ao widget a largura da coluna de conteúdo no tema `notmyidea`.

#### Temas Com uma Estrutura Diferente

O código requer que o `article.html` do tema defina um bloco chamado `content`, como fazem os temas incluídos `notmyidea` e `simple`. Se o widget não aparecer, abra o `article.html` do tema e use o nome do bloco que contém o artigo.

Se o tema não tiver seu próprio `article.html`, o Pelican usa o do tema `simple`. Nesse caso, altere a primeira linha para `{% extends "!simple/article.html" %}`.