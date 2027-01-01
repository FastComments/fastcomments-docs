Pelican renderuje strony, takie jak strona „O nas", za pomocą szablonu `page.html` zamiast `article.html`. Aby wyświetlić komentarze na stronach, utwórz plik `theme_overrides/page.html` o następującej zawartości:

[inline-code-attrs-start title = 'theme_overrides/page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/page.html" %}

{% block content %}
{{ super() }}
{% if page.status != "draft" and page.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ ("page-" ~ page.slug)|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ page.url)|tojson }},
        {% endif %}
        pageTitle: {{ page.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Zastąp `demo` swoim identyfikatorem tenant. Prefiks `page-` pozwala utrzymać wątek strony oddzielnie od wątku artykułu o tym samym slugu.

Pole metadanych `Comments: false` działa na stronach w taki sam sposób jak na artykułach.